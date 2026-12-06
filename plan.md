### 1. Tech stack

Snowflake (warehouse XS), Python (ingestion), dbt-snowflake, Apache Airflow chạy bằng Docker Compose, Streamlit, Git/GitHub và VS Code.

Tài liệu gồm `README.md`, `DECISIONS.md` và sơ đồ kiến trúc bằng FigJam.

### 2. Cấu trúc repo

```text
retail-pipeline/
├── ingestion/        # Python: xlsx → parquet → stage → COPY INTO
├── dbt/              # models/{bronze,silver,gold}, snapshots, tests, macros
├── airflow/          # docker-compose.yml, dags/
├── dashboard/        # Streamlit app + data/ (Parquet fallback)
├── sql/              # DDL: database, schema, role, stage, warehouse
├── docs/             # Sơ đồ kiến trúc, data dictionary, kết quả EDA
├── DECISIONS.md
├── .env.example
└── README.md
```

### 3. Các bước thực hiện

**Bước 0 – Khảo sát dữ liệu, chưa cần Snowflake**

- Tải Online Retail II: khoảng 1,07 triệu dòng, 2 sheet, dữ liệu từ 01/12/2009 đến 09/12/2011, gồm Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID và Country.
- Kiểm tra dữ liệu thiếu, hóa đơn hủy (Invoice bắt đầu bằng `C`), quantity âm, giá bằng 0, dòng trùng và mã không phải sản phẩm như `POST`, `D`, `M`, `BANK CHARGES`.
- Kiểm tra một `StockCode` có nhiều `Description` và khách hàng có thay đổi thuộc tính giữa hai sheet hay không.
- Ghi kết quả EDA và các quyết định làm sạch vào `docs/`.

**Bước 1 – Thiết kế**

- Chốt grain, cột, khóa, quy tắc làm sạch, quy tắc dedup và cách tính doanh thu.
- Chốt cách phân loại dòng để mỗi dòng Bronze thuộc đúng một nhóm Silver.
- Xác định cách xử lý hóa đơn hủy, hàng trả lại, quantity âm, giá 0, thiếu Customer ID và mã dịch vụ.
- Kiểm tra dữ liệu có phù hợp để demo SCD2 giữa hai sheet không. Nếu không có thay đổi thuộc tính phù hợp, dùng dữ liệu demo riêng và ghi rõ.
- Vẽ sơ đồ kiến trúc bản nháp; tạo repo, `.gitignore` và `.env.example`. Không đưa secret vào repo.

**Bước 2 – Setup Snowflake**

Thực hiện sau Bước 0–1 để hạn chế thời gian dùng trial.

- Tạo database `RETAIL_DB` với các schema `BRONZE`, `SILVER`, `GOLD`, `OPS`.
- Tạo warehouse XS, đặt auto-suspend 60 giây.
- Cấu hình resource monitor để cảnh báo và suspend warehouse theo ngưỡng credit đã chọn. Resource monitor hỗ trợ kiểm soát warehouse nhưng không bảo đảm chặn mọi loại credit.
- Tạo role riêng cho loader, transformer và reader. Role reader chỉ có quyền đọc Gold.
- Tạo internal stage và file format.
- Lưu DDL vào `sql/` để có thể dựng lại môi trường.

**Bước 3 – Ingestion vào BRONZE**

- Python đọc hai sheet, gắn cột `source_sheet`, xuất Parquet hoặc CSV, `PUT` lên stage rồi chạy `COPY INTO`.
- Giữ dữ liệu nguồn nguyên trạng; thêm metadata như `_loaded_at`, `_source_file`, `batch_id`.
- Lưu manifest nạp, gồm tên file và checksum, để xác định file đã nạp và hỗ trợ chạy lại.
- Chốt cách nhận diện dòng trùng. Không dùng `DISTINCT` mặc định vì các dòng giống nhau vẫn có thể là giao dịch riêng.
- Nạp từng sheet riêng để hỗ trợ kiểm tra dữ liệu và thử nghiệm snapshot.

**Bước 4 – SILVER bằng dbt**

- Tạo staging models để ép kiểu, trim và chuẩn hóa tên cột.
- Phân loại mỗi dòng vào đúng một nhóm: bán hàng hợp lệ, hóa đơn hủy/trả hàng, mã không phải sản phẩm hoặc rejects.
- Nếu một dòng có nhiều lỗi, lưu một trạng thái phân loại chính và các cột lý do riêng.
- Tạo bảng `rejects` để lưu dòng bị loại cùng lý do.
- Đối soát số dòng: tổng Bronze bằng tổng các nhóm Silver không chồng lặp.

**Bước 5 – GOLD bằng dbt**

- Tạo `dim_date`, `dim_country`, `dim_product` và `dim_customer`.
- Chọn một `Description` chuẩn cho mỗi `StockCode` theo quy tắc được ghi trong `DECISIONS.md`.
- Tạo snapshot SCD2 cho `dim_customer`, với nguồn đầu vào chỉ có một trạng thái hiện hành cho mỗi khách hàng và `unique_key` ổn định.
- Nếu dữ liệu cho phép demo: nạp sheet 1, chạy snapshot; nạp sheet 2, chạy lại snapshot; kiểm tra khách hàng có thay đổi thuộc tính. Nếu không, dùng dữ liệu demo riêng.
- Tạo `fact_sales` với **grain là một dòng sản phẩm trong hóa đơn**. Mỗi dòng giữ mã hóa đơn, mã sản phẩm, khách hàng, ngày, quantity và đơn giá.
- Quy định rõ cách tính doanh thu, ví dụ `Quantity × Price`. Tách dòng hủy/trả hàng khỏi doanh thu bán hàng và có thể tạo `fact_cancellations`.
- Tạo các bảng phân tích `rfm_customer`, `monthly_revenue` và `product_affinity`.
- Với `product_affinity`, loại hóa đơn hủy và mã dịch vụ; đặt ngưỡng support tối thiểu và giới hạn dữ liệu đầu vào nếu số cặp sản phẩm quá lớn.

**Bước 6 – Test và chất lượng dữ liệu**

- Thêm các test `not_null`, `unique`, `relationships` và `accepted_values`.
- Kiểm tra quantity và price theo quy tắc của bảng bán hàng hợp lệ.
- Viết singular tests cho đối soát số dòng và doanh thu Silver–Gold.
- Ghi trạng thái, thời gian chạy và số dòng xử lý của từng bước vào `OPS.pipeline_run_log`.

**Bước 7 – Benchmark**

- Chốt baseline trước khi đo: ví dụ dbt full refresh so với incremental, hoặc pandas và dbt thực hiện cùng quy tắc làm sạch trên cùng dữ liệu.
- Tách thời gian đọc/upload dữ liệu khỏi thời gian xử lý; nếu đo end-to-end thì ghi rõ phạm vi.
- Tắt result cache khi đo, chạy mỗi cấu hình nhiều lần và lấy trung vị.
- Ghi số lần chạy, warehouse size, trạng thái cache và phương pháp đo vào README.

**Bước 8 – Orchestration bằng Airflow và Docker**

- Tạo Docker Compose để chạy Airflow; truyền secret qua biến môi trường hoặc Airflow Connections.
- Tạo DAG theo thứ tự: đọc XLSX → upload stage → COPY vào Bronze → chạy dbt Silver → dbt test → dbt snapshot → chạy dbt Gold → dbt test → ghi log.
- Thêm cảnh báo khi DAG lỗi.
- Chạy DAG hai lần liên tiếp để kiểm tra tính idempotent và xác nhận số dòng không tăng ngoài dự kiến.

**Bước 9 – Dashboard bằng Streamlit**

- Kết nối Snowflake bằng role chỉ đọc và dùng `st.cache_data`.
- Tạo trang KPI tổng quan, doanh thu theo tháng, top sản phẩm/quốc gia, sản phẩm thường được mua cùng và phân bố nhóm RFM.
- Xuất các bảng Gold cần thiết ra Parquet trong `dashboard/data/` trước khi trial hết để dashboard có thể chạy offline.

**Bước 10 – Đóng gói**

- README gồm mục tiêu, kiến trúc, stack, cách dựng lại và chạy từng bước, benchmark và ảnh dashboard.
- Bổ sung data dictionary, `DECISIONS.md`, kết quả EDA, ảnh hoặc video demo.
- Vẽ sơ đồ kiến trúc bản cuối bằng FigJam.

### 4. Tiêu chí hoàn thành

- Clone repo mới và chạy lại theo README mà không phải sửa tay.
- Các nhóm dữ liệu Silver không chồng lặp; đối soát số dòng khớp.
- Toàn bộ dbt tests pass.
- Có log thời gian chạy và benchmark với phương pháp đo rõ ràng.
- Dashboard xem được sau khi trial Snowflake hết hạn.

### 5. Module tùy chọn

Làm sau khi hoàn thành pipeline chính:

- K-Means trên RFM bằng Snowpark hoặc scikit-learn.
- GitHub Actions chạy `dbt compile` và lint SQL.
- `dbt docs generate` để xem lineage.

### 6. Các điểm cần lưu ý

- Hoàn thành khảo sát và thiết kế trước khi mở Snowflake trial.
- Airflow và Docker có thể khá nặng trên Mac; theo dõi mức RAM khi chạy.
- Kiểm tra cách đọc ngày giờ và `Customer ID`, tránh để mã khách hàng bị chuyển thành số thực.
- Không commit `.env` hoặc thông tin tài khoản lên GitHub.
- Lưu ý resource monitor chủ yếu kiểm soát warehouse; kiểm tra thêm các chi phí có thể phát sinh từ dịch vụ serverless.
