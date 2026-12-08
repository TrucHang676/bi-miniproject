# Yen_BoSung.md – Ghi chú phần bổ sung báo cáo `03.docx` (Trần Kim Yến)

Ngày sửa: 08/12/2026. File đã sửa: `docs/03.docx`. Bản trước khi sửa được sao lưu ở `docs/report/03_backup_truoc_khi_bo_sung_yen.docx`.

Yêu cầu nhận được:

1. **Phần modeling**: giải thích measure, công thức, dùng vào đâu, tại sao; ví dụ grain, ví dụ công thức tính; vì sao chọn fact tích lũy (accumulating snapshot) hay transaction; dim, measure loại nào (additive, semi-additive, non-additive), dùng trong phân tích nào, có dẫn chứng và ví dụ.
2. **Phần giám sát ETL**: minh họa cụ thể các tình huống giám sát.

Mọi số liệu mới đều được truy vấn lại trên kho `olist_dw` (đã nạp đủ 10 batch) ngày 08/12/2026, giai đoạn phân tích 01/2017 – 08/2018. Số khớp với số nghiệm thu đã có trong báo cáo (K1 = 13.449.529,68; K6 = 6,79%; K8 = 4,09; K12 = 8,90%; K13 = 67,38% …).

---

## 1. Chương 5 – Thiết kế Data Warehouse (yêu cầu 1)

| Vị trí | Loại | Nội dung đã thêm |
|---|---|---|
| **5.2.4** Ví dụ minh họa grain trên một đơn hàng (mục mới) | Đoạn văn + **Bảng 5.3** | Lấy một đơn thật `79675ac7…` (3 dòng order_items, 2 người bán, 2 lần đánh giá 2★ rồi 5★) và cho thấy nó thành 2 dòng `fact_sales` (2 đơn vị cùng sản phẩm gộp thành `quantity = 2`), 2 dòng `fact_delivery`, 4 dòng `fact_review`. Rút ra 4 ví dụ tính đúng theo grain: doanh thu đơn = 195,70 (cộng được); thời gian giao 8,09 ngày (cộng 2 dòng sẽ ra 16,18 – sai); điểm của đơn = 5★ (trung bình 4 dòng ra 3,5★ – sai); K12 tính theo từng người bán. |
| **5.2.5** Lựa chọn loại bảng fact (mục mới) | **Bảng 5.4**, **Bảng 5.5**, đoạn văn | Bảng 5.4 so sánh 3 loại fact của Kimball (transaction / periodic snapshot / accumulating snapshot): một dòng ghi gì, cập nhật thế nào, measure điển hình, nhóm dùng ở đâu. Giải thích vì sao `fact_sales`, `fact_review` là transaction và `fact_delivery` là accumulating snapshot; 2 phương án bị loại cho giao hàng (transaction mỗi mốc một dòng; periodic snapshot cuối tháng) và lý do. Bảng 5.5 lấy đơn thật `64ea4c51…` cho thấy **một dòng `fact_delivery` được cập nhật qua 3 đợt nạp** (approved → shipped → delivered; `delivery_status_key` 139 → 349 → 431; các measure từ NULL thành có giá trị), kèm kết luận chẩn đoán kiểu Q5 đọc được từ một dòng. |
| **5.4** (sau đoạn mở đầu) | **Bảng 5.9**, đoạn văn | Định nghĩa 3 loại measure (additive / semi-additive / non-additive), cách gộp đúng, ví dụ trong kho `dds`; giải thích vì sao tỉ lệ, trung bình, đếm riêng biệt không lưu sẵn trong kho mà tính bằng DAX. |
| **5.4.1** fact_sales (sau Bảng 5.10) | 5 gạch đầu dòng | Ví dụ và nơi dùng của `revenue` (doanh thu 5 vùng cộng lại = K1), `quantity`, `unit_price` (trung bình theo dòng 124,12 ≠ giá bình quân đúng 120,35), `freight_value`, và các phép đếm riêng biệt K2/K4/K10 (cộng số khách 2 năm ra 95.366 ≠ 94.703; cộng số đơn theo danh mục ra 98.706 ≠ 97.905). |
| **5.4.2** fact_delivery (sau đoạn semi-additive) | 4 gạch đầu dòng | Ví dụ và nơi dùng của `delivery_days` (K7: 12,54 theo đơn so với 12,49 theo dòng; 1.272 đơn nhiều người bán), `transit_days` (M4, thời gian xử lý – Q5), `late_days` (nhóm trễ – Q3, Q4), `handover_delay_days` (K12, M5). |
| **5.4.3** fact_review (sau đoạn review_score) | Đoạn văn | Tổng điểm 408.058 vô nghĩa; trung bình mọi dòng 4,07 so với K8 đúng 4,09; dùng cho K8, K9 (14.382 / 98.330 = 14,63%), biểu đồ phân tán Q6. |
| **5.4.5** Kiểm chứng tính cộng dồn và phạm vi sử dụng của measure (mục mới) | **Bảng 5.13**, **Bảng 5.14**, đoạn văn | Bảng 5.13: 6 measure, so **cách gộp đúng và cách gộp sai trên dữ liệu thật** (VD tỉ lệ giao trễ 2018: đúng 7,73%, trung bình 8 tháng 7,57%, cộng 8 tháng 60,58%). Rút ra 3 quy tắc viết measure. Bảng 5.14: mỗi measure → loại → KPI → câu hỏi/phân tích sử dụng (Q1–Q6). |

## 2. Mục 7.1.3 – DAX Measures (yêu cầu 1, phần công thức)

| Vị trí | Loại | Nội dung đã thêm |
|---|---|---|
| Cuối 7.1.3, đề mục **e. Chi tiết các measure KPI** | **Bảng 7.6, 7.7, 7.8** | 20 measure KPI theo 3 trang dashboard. Mỗi measure: công thức DAX thật (lấy từ `powerbi/measures.dax`), loại cộng dồn, dùng ở thẻ/biểu đồ nào, vì sao viết công thức như vậy, kết quả có phép tính (VD K3 = 13.449.529,68 / 97.905 = 137,37; K13: ROUNDUP(3.029 × 10%) = 303 người bán, 67,38%). |
| Cuối 7.1.3, đề mục **f. Ví dụ tính toán theo ngữ cảnh lọc** | 5 gạch đầu dòng | Giải thích filter context bằng ví dụ thật: K6 tháng 03/2018 (1.328 / 7.003 = 18,96%) và năm 2018 (7,73%, không phải trung bình tháng); K7 trên đơn nhiều người bán; K5 với khách có giỏ hàng tách đơn (khách 1827; 729 khách không được tính mua lại, nếu đếm theo đơn K5 bị thổi lên 3,03%); K13 tự tính lại khi lọc; M5 trên người bán thật `7c67e1` (982 đơn, bàn giao trễ 29,59%, điểm 3,49 → bị gắn cờ, đứng đầu bảng cần xử lý). |

## 3. Mục 6.3.5 – Giám sát ETL bằng dashboard (yêu cầu 2)

Thêm đề mục **e. Minh họa các tình huống giám sát** sau Bảng 6.52 (cuối 6.3.5):

- Đoạn mở đầu + nguồn số liệu + **Bảng 6.53** tóm tắt 9 tình huống.
- 9 tình huống, mỗi tình huống 3 ý: **Bối cảnh – Dashboard hiển thị – Cách đọc và xử lý**, có số liệu cụ thể (run_id, số dòng, số phép kiểm tra, thời gian):

| # | Tình huống | Nguồn | Hình mới |
|---|---|---|---|
| 1 | Lần chạy theo lịch thành công | run 103, `olist_dw` | – |
| 2 | Thành công nhưng có dòng dữ liệu hỏng (WARN, dòng vào `dq`) | run 102, `olist_dw` | Hình 6.25 |
| 3 | Lỗi ở khâu nạp staging, cả batch hoàn tác | run 4, `olist_dw` | dùng lại Hình 6.24 |
| 4 | Lỗi ở khâu dbt rồi tự phục hồi khi chạy theo lịch | run 99–101, `olist_dw` | Hình 6.26 (+ Hình 6.23 cũ) |
| 5 | Một batch lỗi lặp lại → 2 cảnh báo đỏ | run 134–136, **bản sao `olist_mon`** | Hình 6.27 |
| 6 | Lần chạy bị kẹt + lịch bật nhưng không chạy → cảnh báo đỏ + vàng | run 137, **bản sao `olist_mon`** | Hình 6.28 |
| 7 | Lần chạy bị ngắt được dọn ở lần sau | run 137–138, **bản sao `olist_mon`** | Hình 6.29 |
| 8 | Xóa mềm đơn hàng | run 16, `olist_dw` | Hình 6.30 |
| 9 | Theo dõi thời gian chạy (dbt chiếm ~70%) | lượt nạp 5, `olist_dw` | dùng lại Hình 6.21 |

**Cách tạo tình huống 5–7 (để không làm hỏng kho chính):** ngày 08/12/2026 tạo bản sao `CREATE DATABASE olist_mon TEMPLATE olist_dw`, chạy pipeline thật trên bản sao (`docker compose exec -e POSTGRES_DB=olist_mon -e OLIST_BATCH_DIR=/tmp/bmon mage mage run ...`, file batch lỗi là bản sao trong `/tmp` của container), rồi:
- TH5: thêm 1 dòng `payment_type = pix` vào bản sao file `2018-02/order_payments.csv`, chạy 2 lần (run 134, 135 FAILED), trả file đúng, chạy lại (run 136 SUCCESS).
- TH6: chạy run 137 rồi `docker compose kill mage` khi dbt đang chạy (node 73/177); tạm bật `incremental_demo` trong `triggers.yaml` khi Mage đang tắt; chờ 15 phút để dashboard hiện cảnh báo.
- TH7: trả `triggers.yaml` về gốc (`git restore`), bật lại Mage, chạy run 138 lúc 18:26:19 → run 137 được đổi sang FAILED “Bị ngắt giữa chừng” (thời lượng ghi 17 phút 23 giây); run 138 SUCCESS sau 39 giây, MERGE 0/0 (staging của run 137 đã commit), dbt PASS=177.
- Sau khi chụp ảnh: `DROP DATABASE olist_mon`, xóa `/tmp/bmon`. Kho `olist_dw`, file batch thật và `triggers.yaml` không bị thay đổi.

Ảnh dashboard chụp bằng trình duyệt Edge (Playwright, độ rộng 1600 px, giống các ảnh cũ), ngày 08/12/2026. Ảnh run 102 lấy từ `docs/images/etl_monitor/03_chi_tiet_run_102.png` (cắt bớt phần dbt); ảnh run 101, run 16 chụp mới trên `olist_dw` (cắt bớt phần cuối trang). Các ảnh này chỉ nằm trong `03.docx`, không thêm vào `docs/images/`.

