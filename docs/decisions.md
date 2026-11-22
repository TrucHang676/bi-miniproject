# Quyết định thiết kế: khóa & nạp incremental (BS-5)

> Ngày chốt: 10/10/2026 · DB: PostgreSQL 17 (đổi từ SQL Server ngày 14/10/2026) · Căn cứ: [data_profiling.md](data_profiling.md) và kết quả chạy `py scripts/check_keys.py`
> (mọi số liệu dưới đây lấy từ script này, chạy trên 9 file gốc trong `data/raw/`).
> Mỗi quyết định gồm: **Quyết định / Lý do / Số liệu chứng minh / Rủi ro**.

## Tóm tắt

| # | Chủ đề | Quyết định ngắn |
|---|---|---|
| D1 | Khóa chính | 8 bảng có khóa unique đã kiểm chứng; `order_reviews` dùng khóa ghép (`review_id`, `order_id`); `geolocation` không có khóa và **không nạp** |
| D2 | Khóa ngoại | 6 FK bắt buộc (0 mồ côi), 1 FK mềm (cho phép không khớp, LEFT JOIN) |
| D3 | Phân loại bảng | Giao dịch (theo tháng): `orders`, `order_items`, `order_payments`, `order_reviews`, `customers`. Tham chiếu (1 lần): `products`, `sellers`, `category_translation`. Không nạp: `geolocation` |
| D4 | Watermark | `orders.order_purchase_timestamp`, cửa sổ theo tháng `[đầu tháng, đầu tháng sau)`; nạp bằng **MERGE theo khóa chính** |
| D5 | Bảng con | `order_items`, `order_payments`, `customers` đi theo batch **đầu tiên** của đơn; `order_reviews` đi theo tháng khách **trả lời** review |
| D6 | Ranh giới batch | Full Load = đơn mua đến hết **2017-12**; Incremental = 8 batch **2018-01 … 2018-08** + batch cuối **2018-09+** (đơn mới + đối soát về trạng thái gốc) |
| D7 | Khách hàng | `dim_customer` khóa nghiệp vụ = `customer_unique_id`, khóa thay thế `customer_key`; SCD type 1 cho địa chỉ |
| D8 | Mô phỏng cập nhật | **Phương án B**: mỗi batch chỉ chứa những gì đã biết đến cuối tháng đó; đơn cũ có thay đổi được gửi lại ở batch sau → MERGE có cả INSERT và UPDATE |

---

## D1. Khóa chính của từng bảng

**Quyết định**

| Bảng | Khóa chính | Ghi chú |
|---|---|---|
| `orders` | `order_id` | |
| `order_items` | (`order_id`, `order_item_id`) | `order_item_id` = số thứ tự 1..n trong đơn |
| `order_payments` | (`order_id`, `payment_sequential`) | |
| `order_reviews` | (`review_id`, `order_id`) | **Không** dùng riêng `review_id` |
| `customers` | `customer_id` | Mã theo đơn – xem D7 |
| `sellers` | `seller_id` | |
| `products` | `product_id` | |
| `category_translation` | `product_category_name` | |
| `geolocation` | *(không có)* | **Không nạp** (chốt 16/10/2026 – bảng cuối file) |

**Lý do:** chọn khóa nhỏ nhất vừa unique vừa không NULL trên dữ liệu thật; với bảng con, khóa phải chứa `order_id` để MERGE theo batch (D4, D5).

**Số liệu chứng minh** (số dòng = số khóa khác nhau, 0 dòng trùng, 0 NULL trong cột khóa):

| Bảng | Số dòng | Khóa khác nhau | Trùng | NULL |
|---|---|---|---|---|
| orders | 99.441 | 99.441 | 0 | 0 |
| order_items | 112.650 | 112.650 | 0 | 0 |
| order_payments | 103.886 | 103.886 | 0 | 0 |
| order_reviews | 99.224 | 99.224 | 0 | 0 |
| customers | 99.441 | 99.441 | 0 | 0 |
| sellers | 3.095 | 3.095 | 0 | 0 |
| products | 32.951 | 32.951 | 0 | 0 |
| category_translation | 71 | 71 | 0 | 0 |

Các cột "trông giống khóa" nhưng **không** unique: `order_reviews.review_id` (814 dòng trùng), `order_reviews.order_id` (551), `customers.customer_unique_id` (3.345), `order_items.order_id` (13.984), `geolocation.zip` (981.148), `geolocation`(zip, lat, lng) (280.009).

**Rủi ro**
- Khóa của `order_reviews` đúng trên dữ liệu hiện tại nhưng là khóa *suy ra*, không phải khóa do nguồn công bố. → dbt test `dbt_utils.unique_combination_of_columns` trên (`review_id`, `order_id`) ở mỗi lần chạy.
- `payment_sequential` có 80 đơn bị đứt quãng (VD 1, 3) – vẫn unique nên dùng làm khóa được, nhưng không dùng để đếm số lần thanh toán.

## D2. Khóa ngoại

**Quyết định**

| Bảng con.cột | → Bảng cha.cột | Loại | Xử lý |
|---|---|---|---|
| `orders.customer_id` | `customers.customer_id` | Bắt buộc | dbt test `relationships` |
| `order_items.order_id` | `orders.order_id` | Bắt buộc | dbt test `relationships` |
| `order_items.product_id` | `products.product_id` | Bắt buộc | dbt test `relationships` |
| `order_items.seller_id` | `sellers.seller_id` | Bắt buộc | dbt test `relationships` |
| `order_payments.order_id` | `orders.order_id` | Bắt buộc | dbt test `relationships` |
| `order_reviews.order_id` | `orders.order_id` | Bắt buộc | dbt test `relationships` |
| `products.product_category_name` | `category_translation.product_category_name` | Mềm | LEFT JOIN; bổ sung 2 bản dịch bằng dbt seed; NULL → `unknown` |

**Lý do:** FK bắt buộc khớp 100% trên dữ liệu thật nên kiểm tra được bằng test; FK mềm có dòng không khớp từ nguồn nên không thể ép buộc mà không mất dữ liệu.

**Số liệu chứng minh:** dòng mồ côi / dòng kiểm tra – 6 FK bắt buộc: **0** cho tất cả. FK mềm: category 13 / 32.341.
(Hai FK mềm zip `customers` / `sellers` → `geolocation` – không khớp 278 / 99.441 và 7 / 3.095 – đã bỏ từ 16/10/2026 vì không nạp `geolocation`.)

**Rủi ro**
- Không tạo FK constraint vật lý trên bảng `staging` (Mage nạp từng bảng, thứ tự có thể đổi khi chạy lại) – FK chỉ kiểm tra bằng dbt test và đặt constraint ở tầng `dds` nếu cần.
- Nếu D3 thay đổi (VD nạp `products` theo tháng) thì FK `order_items.product_id` có thể tạm mồ côi giữa các batch.

## D3. Phân loại bảng

**Quyết định**

| Loại | Bảng | Cách nạp |
|---|---|---|
| **Giao dịch** | `orders`, `order_items`, `order_payments`, `order_reviews`, `customers` | Full Load phần lịch sử, sau đó Incremental theo tháng mua (D6) |
| **Tham chiếu / chiều** | `products`, `sellers`, `category_translation` | Nạp **toàn bộ 1 lần** trong Full Load |
| **Không nạp** | `geolocation` | Không câu hỏi nào cần tọa độ (chốt 16/10/2026 – bảng cuối file) |

**Lý do**
- 4 bảng đầu là sự kiện gắn với một đơn và một thời điểm mua.
- `customers` xếp vào nhóm giao dịch vì `customer_id` là mã **theo từng đơn** (quan hệ 1–1 với `orders`): nạp toàn bộ một lần sẽ đưa vào staging khách của những đơn chưa xảy ra.
- 3 bảng tham chiếu không có cột thời gian, nên không có căn cứ để chia theo tháng; nạp trước giúp mọi batch giao dịch luôn thỏa FK.

**Số liệu chứng minh**
- `orders.customer_id` → mỗi customer_id có tối đa **1** đơn; 99.441 customer_id = 99.441 đơn.
- Không bảng tham chiếu nào có cột ngày; `category_translation` 71 dòng.

**Rủi ro**
- *(Đã cân nhắc nạp `products` / `sellers` theo lần bán đầu tiên – thực tế hơn nhưng phức tạp và dễ vướng FK giữa các batch. Nhóm chốt 10/10/2026: **giữ nạp 1 lần**.)*
- Dimension chứa sẵn thực thể "của tương lai": **47,0%** sản phẩm (15.500 / 32.951) và **41,5%** người bán (1.284 / 3.095) chỉ bán lần đầu sau Full Load. → KPI như *số người bán đang hoạt động* phải đếm từ fact (có đơn trong kỳ), **không** đếm số dòng của dimension.
- Không lưu được thay đổi thuộc tính sản phẩm/người bán theo thời gian (nguồn cũng không có lịch sử).

## D4. Cột watermark cho Incremental

**Quyết định**
1. Watermark = `orders.order_purchase_timestamp`. Một batch = các đơn có `order_purchase_timestamp >= đầu tháng` **và** `< đầu tháng sau` (khoảng nửa mở).
2. Ghi vào `etl_log` cho mỗi lần chạy: `batch_id`, `lset`, `cet`, `started_at`, `finished_at`, số dòng từng bảng, trạng thái, lỗi.
   Tên cột theo thuật ngữ nạp tăng dần: **LSET** (Last Successful Extraction Time) = đầu khoảng, **CET** (Current Extraction Time) = cuối khoảng; batch lấy các đơn trong `[LSET, CET)`, chạy thành công thì CET thành LSET của lần sau. Vì dữ liệu tĩnh, CET là **mốc cắt của batch** (D8) chứ không phải giờ chạy thật.
   Giờ chạy thật ghi riêng ở `started_at`, `finished_at` (lần chạy bắt đầu / kết thúc lúc nào, mất bao lâu) – dùng cho dashboard theo dõi ETL ở Seminar 3.
3. Mọi bảng giao dịch nạp vào staging bằng **`MERGE` theo khóa chính (D1)**, không dùng `INSERT` thuần → chạy lại cùng batch không sinh trùng; batch sau gửi lại đơn cũ thì đơn đó được **cập nhật**. MERGE **không xóa** dòng vắng mặt trong batch (không dùng `WHEN NOT MATCHED BY SOURCE ... DELETE`), vì mỗi batch chỉ là một phần dữ liệu.
4. Watermark quyết định đơn **mới** thuộc batch nào. Nội dung batch theo **phương án B (D8)**: chỉ chứa thông tin đã biết đến cuối tháng; đơn cũ có thay đổi trong tháng được gửi lại.

**Lý do**
- Là cột thời gian duy nhất **không NULL** ở mọi đơn và xảy ra **đầu tiên** trong vòng đời đơn – mỗi đơn rơi vào đúng 1 batch, không bao giờ đổi batch.
- Nguồn **không có** cột `updated_at` / `last_modified` nào, nên không có watermark kiểu "thay đổi gần nhất".
- Cột khác đều có NULL: `order_approved_at` 160, `order_delivered_carrier_date` 1.783, `order_delivered_customer_date` 2.965 → đơn chưa giao sẽ không thuộc batch nào.
- Cắt theo khoảng nửa mở `[LSET, CET)` thay vì "`> giá trị lớn nhất đã nạp`": 556 mốc thời gian dùng chung bởi 1.122 đơn, so sánh `>` trên timestamp có nguy cơ bỏ sót đơn trùng giây nếu batch bị cắt giữa chừng.

**Số liệu chứng minh – điểm yếu: dữ liệu đến muộn so với cuối batch** (% đơn / review có mốc xảy ra **sau** ngày cuối của tháng batch):

| Batch | approved_at | delivered_carrier | delivered_customer | review_answer |
|---|---|---|---|---|
| FULL | 1,8% | 10,7% | 39,5% | 51,9% |
| 2018-01 | 1,9% | 10,1% | 39,7% | 52,5% |
| 2018-02 | 2,3% | 11,6% | 51,7% | 64,3% |
| 2018-03 | 1,1% | 10,4% | 48,5% | 54,8% |
| 2018-04 | 3,4% | 9,3% | 37,1% | 47,0% |
| 2018-05 | 0,6% | 6,7% | 34,1% | 38,2% |
| 2018-06 | 0,7% | 8,1% | 27,1% | 39,8% |
| 2018-07 | 2,6% | 10,5% | 31,7% | 46,0% |
| 2018-08 | 0,0% | 0,0% | 0,6% | 9,3% |

→ Trung bình **34,2%** đơn của các batch 2018-01…08 nhận hàng *sau* khi batch của nó kết thúc. Ngoài thực tế, những đơn này lúc nạp phải ở trạng thái `shipped`/`invoiced` và được cập nhật ở các lần chạy sau; dataset chỉ có trạng thái cuối nên nếu giữ nguyên, mỗi batch đã "biết trước" kết quả → lý do chọn phương án B (D8).

**Rủi ro**
- **Không có lịch sử trạng thái gốc**: phương án B tái tạo trạng thái trung gian từ các mốc ngày, nhưng đó là **suy diễn** (chi tiết và giới hạn ở D8). Phải ghi rõ trong báo cáo (mục 15 data_profiling.md).
- **Dữ liệu bị cắt cuối kỳ (right-censoring)**: số đơn/ngày tháng 2018-08 trung bình 273 đơn ở ngày 1–22 rồi rơi còn 144 → 1 đơn ở ngày 23–31; mốc giao vận chuyển muộn nhất 2018-09-11, chỉ 37 đơn giao sau 2018-09-03. Hệ quả: thời gian giao TB theo tháng mua giảm dần 11,5 (04) → 9,2 (06) → 9,0 (07) → **7,7 ngày (08)** – một phần do đơn giao chậm của các tháng cuối chưa/không có trong dữ liệu, không hẳn là vận hành tốt lên. Dashboard không được diễn giải mức giảm này là cải thiện nếu chưa kiểm chứng.
- Timestamp là giờ địa phương Brazil, không có múi giờ; có ngày chuyển giờ mùa hè (15/10/2017). Giữ nguyên, không quy đổi.

## D5. Bảng con đi theo đơn trong tháng

**Quyết định**
- **Batch đầu tiên** của một đơn được xác định **duy nhất từ `orders`**: tháng chứa `order_purchase_timestamp` (đơn đến hết 2017-12 → `FULL`).
- `order_items`, `order_payments`, `customers` là thông tin có ngay lúc mua → đi theo **batch đầu tiên** của đơn (semi-join theo `order_id` / `customer_id`), chỉ gửi 1 lần, **bỏ qua** cột ngày riêng (`shipping_limit_date`, …).
- `order_reviews` chỉ tồn tại sau khi khách trả lời → đi theo batch chứa **`review_answer_timestamp`** (D8), thường là batch sau batch đầu tiên của đơn. Đơn của review đã có ở staging từ batch trước nên FK luôn thỏa.
- `orders` có thể xuất hiện ở **nhiều batch**: lần đầu (đơn mới) và các lần sau khi có mốc mới (D8).
- Thứ tự nạp trong 1 batch: `customers` → `orders` → `order_items`, `order_payments` → `order_reviews` (bảng tham chiếu đã có từ Full Load).
- Đơn không có item (775), không có thanh toán (1), không có review (768) vẫn nạp vào `orders` như bình thường.

**Lý do:** mọi dòng con có đúng 1 `order_id` hợp lệ (0 mồ côi) → mỗi dòng items/payments/customers thuộc đúng 1 batch, tổng khớp tuyệt đối với file gốc. Review tách riêng theo thời điểm trả lời vì đó là lúc review thực sự "xuất hiện" (D8).

**Số liệu chứng minh** – số **đơn mới** và dòng con của chúng theo batch đầu tiên (cột `order_reviews` ở đây tính theo batch của *đơn*; theo phương án B, review đi theo batch chứa ngày trả lời – số dòng thực tế ở D8, mục "Số liệu chứng minh"):

| Batch | Khoảng mua | orders | order_items | order_payments | order_reviews | customers |
|---|---|---|---|---|---|---|
| FULL | 2016-09-04 → 2017-12-31 | 45.430 | 51.234 | 47.871 | 45.370 | 45.430 |
| 2018-01 | 2018-01-01 → 01-31 | 7.269 | 8.208 | 7.563 | 7.245 | 7.269 |
| 2018-02 | 2018-02-01 → 02-28 | 6.728 | 7.672 | 6.952 | 6.758 | 6.728 |
| 2018-03 | 2018-03-01 → 03-31 | 7.211 | 8.217 | 7.512 | 7.187 | 7.211 |
| 2018-04 | 2018-04-01 → 04-30 | 6.939 | 7.975 | 7.209 | 6.894 | 6.939 |
| 2018-05 | 2018-05-01 → 05-31 | 6.873 | 7.925 | 7.135 | 6.848 | 6.873 |
| 2018-06 | 2018-06-01 → 06-30 | 6.167 | 7.078 | 6.419 | 6.147 | 6.167 |
| 2018-07 | 2018-07-01 → 07-31 | 6.292 | 7.092 | 6.507 | 6.269 | 6.292 |
| 2018-08 | 2018-08-01 → 08-31 | 6.512 | 7.248 | 6.698 | 6.487 | 6.512 |
| 2018-09+ | 2018-09-03 → 10-17 | 20 | 1 | 20 | 19 | 20 |
| **Tổng** | | **99.441** | **112.650** | **103.886** | **99.224** | **99.441** |

Tổng từng cột = đúng số dòng file gốc; số dòng con không gán được batch = 0 ở cả 3 bảng.

**Rủi ro**
- **31 `review_id`** dùng chung cho các đơn nằm ở **2 batch khác nhau** (1 khảo sát cho giỏ hàng bị tách đơn). Vì khóa là (`review_id`, `order_id`) nên MERGE không xung đột; nhưng KPI *số lượt đánh giá* (`COUNT(DISTINCT review_id)`) cộng dồn theo batch sẽ lệch nhẹ nếu tính riêng từng batch rồi cộng lại → luôn tính trên toàn bộ fact.
- Review của đơn tháng T ngoài thực tế thường đến ở tháng T+1 (47,8% trả lời sau tháng mua) – cùng hạn chế ảnh chụp như D4.

## D6. Ranh giới Full Load / Incremental

**Quyết định**
- **Full Load**: mọi đơn mua từ đầu dữ liệu đến hết **2017-12-31** (batch `FULL`). Lõi là **12 tháng dày 2017-01 → 2017-12**; 4 tháng thưa của 2016 (329 đơn) đi kèm làm lịch sử thay vì bỏ đi.
- **Incremental**: 8 batch theo tháng **2018-01 → 2018-08**.
- **Batch cuối `2018-09+`**: gộp 2018-09 và 2018-10 (20 đơn mới), chạy sau cùng, đồng thời là **batch đối soát** (D8): không cắt mốc thời gian nào và gửi lại mọi đơn/review chưa ở trạng thái gốc → sau batch này staging khớp hoàn toàn với file gốc.

**Lý do**
- 2017-01 là tháng đầu tiên dữ liệu liên tục (trước đó: 2016-11 = 0 đơn, 2016-12 = 1 đơn).
- Full Load gồm trọn năm 2017 → có đủ mùa vụ, kể cả đỉnh Black Friday 2017-11 (7.544 đơn, cao nhất cả dataset); sau Incremental, dashboard so sánh được cùng kỳ 2018 vs 2017 (tháng 1–8).
- 8 batch incremental có kích thước đều nhau (6.167 → 7.269 đơn), đủ lớn để demo và kiểm tra log số dòng.
- Giữ batch `2018-09+` thay vì bỏ: tổng các batch khớp file gốc (không mất dữ liệu âm thầm); với phương án B, batch này gần như chỉ gồm **cập nhật** (20 đơn mới) – ca kiểm thử tốt cho nhánh UPDATE.

**Số liệu chứng minh:** FULL 45.430 đơn (45,7%) · 8 batch 2018-01…08 tổng 53.991 đơn (54,3%) · 2018-09+ 20 đơn (16 + 4). Số đơn từng tháng: xem mục 13 data_profiling.md.

**Rủi ro**
- Batch `2018-09+` gần như toàn đơn hủy (15/16 đơn tháng 9 và 4/4 đơn tháng 10 là canceled/unavailable; chỉ 1 dòng order_items) → loại khỏi phân tích xu hướng (giữ khoảng 2017-01 → 2018-08 như data_profiling.md).
- Batch 2018-08 bị cắt cuối tháng (D4) – số đơn tuần cuối và thời gian giao của tháng này không đại diện.
- Full Load lớn hơn mỗi batch incremental ~7 lần; nếu demo cần nhanh có thể chia nhỏ Full Load, ranh giới 2017-12 vẫn giữ nguyên.

## D7. Khách hàng: `customer_id` vs `customer_unique_id`

**Quyết định**
- `customer_id` = mã khách **theo từng đơn** → chỉ dùng ở staging để nối `orders` ↔ `customers`.
- `customer_unique_id` = **khách hàng thật** → khóa nghiệp vụ (business key) của `dim_customer`.
- `dim_customer` có khóa thay thế `customer_key` (INT, sinh ở dbt), unique trên `customer_unique_id`.
- Thuộc tính địa chỉ (zip, thành phố, bang): **SCD type 1** – lấy theo đơn **gần nhất** của khách. Vị trí *tại thời điểm mua* (dùng cho phân tích theo vùng) lấy từ dòng `customers` của chính đơn đó và gắn vào fact qua chiều địa lý, không phụ thuộc SCD.
- Khi incremental, `dim_customer` được **MERGE theo `customer_unique_id`** (khách cũ quay lại → cập nhật, khách mới → thêm).
- KPI *tỉ lệ khách mua lại* tính theo **lần mua** (gộp các đơn cùng khách cách nhau ≤ 10 phút), không theo số đơn.

**Lý do**
- Mỗi `customer_id` chỉ có đúng 1 đơn → dựng chiều khách trên `customer_id` thì tỉ lệ mua lại luôn = 0%.
- Rất ít khách đổi địa chỉ nên SCD type 2 không đáng độ phức tạp; vị trí theo đơn đã được giữ ở fact.
- Giỏ hàng nhiều người bán bị tách thành nhiều đơn cách nhau vài giây (xem giải thích `review_id` trong data_dictionary.md) → đếm theo đơn làm tỉ lệ mua lại bị thổi phồng.

**Số liệu chứng minh**

| Chỉ số | Giá trị |
|---|---|
| `customer_id` / `customer_unique_id` | 99.441 / **96.096** |
| Phân bố số đơn mỗi khách | 1 đơn: 93.099 · 2: 2.745 · 3: 203 · 4: 30 · 5: 8 · 6: 6 · 7: 3 · 9: 1 · 17: 1 |
| Khách mua lại – đếm theo **đơn** (≥ 2 đơn) | 2.997 = 3,12% khách (chiếm 6.342 đơn = 6,38% đơn) |
| Khách mua lại – chỉ đơn delivered | 2.801 / 93.358 = 3,00% |
| Khách mua lại – theo **lần mua** (đơn cách nhau > 10 phút) | **2.245 = 2,34%** ← dùng cho KPI |
| Khách mua lại – theo ngày mua khác nhau | 2.149 = 2,24% |
| Khách có > 1 đơn tại cùng 1 thời điểm (giỏ hàng tách đơn) | 290 |
| Khách có > 1 zip / > 1 thành phố / > 1 bang | 250 / 122 / 39 |
| Khách xuất hiện ở > 1 batch | 1.251 |
| Khách quay lại (đã có ở batch trước) trong từng batch incremental | 2018-01: 141 · 02: 118 · 03: 150 · 04: 171 · 05: 192 · 06: 188 · 07: 159 · 08: 189 · 09+: 11 |

**Rủi ro**
- Tỉ lệ mua lại rất thấp (~2–3%) → phân tích cohort / vòng đời khách ít giá trị; nên nêu như một *insight* (Olist phụ thuộc khách mới) thay vì xây dashboard riêng.
- Ngưỡng 10 phút để gộp lần mua là quy ước của nhóm, cần ghi trong định nghĩa KPI. Theo ngày cho kết quả gần như nhau (2,24% vs 2,34%) nên quy ước này không nhạy.
- SCD type 1 làm mất địa chỉ cũ của 250 khách (0,26%) ở `dim_customer`; chấp nhận được vì vị trí theo đơn vẫn lưu ở fact.

## D8. Mô phỏng cập nhật trạng thái (phương án B)

**Quyết định**

1. **Mốc cắt (cutoff)** của batch T = 00:00 ngày đầu tháng sau T (batch `FULL`: 2018-01-01 00:00). Batch T chỉ chứa những gì **đã xảy ra trước cutoff**. Batch cuối `2018-09+` **không cắt** – gửi trạng thái gốc.
2. **Ảnh chụp một đơn tại cutoff c**:
   - Giữ nguyên `order_purchase_timestamp`, `order_estimated_delivery_date` (biết ngay lúc mua).
   - `order_approved_at`, `order_delivered_carrier_date`, `order_delivered_customer_date`: giữ nếu `< c`, ngược lại để **NULL**.
   - `order_status` = mốc **muộn nhất có timestamp trước c**, không vượt quá trạng thái gốc:

     | Trạng thái gốc | Điều kiện tại cutoff c | `order_status` gửi đi |
     |---|---|---|
     | `canceled`, `unavailable` | – (nguồn không có ngày hủy) | Giữ trạng thái gốc ngay từ batch đầu |
     | bất kỳ trạng thái còn lại | `delivered_customer_date < c` và gốc = `delivered` | `delivered` |
     | | `delivered_carrier_date < c` | `shipped` |
     | | `approved_at < c` | `approved`; riêng đơn gốc kẹt ở `invoiced` / `processing` → giữ trạng thái gốc |
     | | không mốc nào trước c | `created` |

3. **Đơn được gửi ở batch T** nếu: (a) là đơn **mới** (watermark D4), hoặc (b) là đơn cũ có **ảnh chụp tại cutoff T khác ảnh chụp tại cutoff T-1** (có mốc mới rơi vào tháng T). Batch `2018-09+` gửi mọi đơn có trạng thái gốc khác ảnh chụp cuối 2018-08.
4. **Review** được gửi ở batch chứa `review_answer_timestamp`; nếu batch đó sớm hơn batch đầu tiên của đơn thì dời về batch đầu tiên của đơn (= batch muộn hơn trong hai batch). Review chỉ INSERT, không cập nhật.
5. `order_items`, `order_payments`, `customers`: không mô phỏng, gửi 1 lần ở batch đầu tiên của đơn (D5).
6. Mỗi dòng trong file batch có cột `batch_id`; staging lưu thêm `_batch_id`, `_loaded_at` của lần nạp gần nhất. `etl_log` ghi **số dòng INSERT và số dòng UPDATE** riêng cho từng bảng (lấy từ `RETURNING merge_action()` của MERGE – có từ PostgreSQL 17).

**Ví dụ** – đơn `82a35d13f3b95427d47aa11e4afde83b` (mua 27/01/2018, giao vận chuyển 30/01, khách nhận 20/02, trả lời review 3★ ngày 23/02):

| Batch | Đơn có trong batch? | `order_status` | `delivered_carrier_date` | `delivered_customer_date` | Review | Tác động MERGE |
|---|---|---|---|---|---|---|
| 2018-01 (cutoff 01/02) | Có – đơn mới | `shipped` | 2018-01-30 | NULL | – | INSERT |
| 2018-02 (cutoff 01/03) | Có – có mốc mới | `delivered` | 2018-01-30 | 2018-02-20 | 3★ | UPDATE đơn, INSERT review |
| 2018-03 trở đi | Không | | | | | |

**Lý do**
- Đúng với cách ETL chạy ngoài thực tế: đơn mới chưa hoàn tất, được cập nhật ở các lần chạy sau → nhánh UPDATE của MERGE thật sự được dùng.
- Đề yêu cầu "cho phép chạy lại pipeline và kiểm tra kết quả": sau mỗi batch thấy rõ đơn nào đổi trạng thái.
- Seminar 3 (dashboard theo dõi từng lần chạy ETL) có số liệu *thêm / cập nhật* thật thay vì cột cập nhật luôn bằng 0.
- Toàn bộ logic nằm trong **script chia batch**; pipeline Mage và dbt không đổi so với phương án A.

**Số liệu chứng minh**
- Tỉ lệ đơn có mốc rơi **sau** cutoff của batch đầu tiên (bảng ở D4): giao vận chuyển 6,7–11,6%, khách nhận 27,1–51,7%, trả lời review 38,2–64,3% (các batch 2018-01…07) → mỗi batch incremental sẽ có một lượng lớn UPDATE đơn cũ và INSERT review của đơn tháng trước.
- Các mốc dùng để suy trạng thái đều có sẵn: NULL ở `order_approved_at` 160, `order_delivered_carrier_date` 1.783, `order_delivered_customer_date` 2.965 (chủ yếu đơn chưa giao / hủy – data_profiling.md mục 12).
- **Số dòng thực tế** do `scripts/split_batches.py` sinh (BS-19, 18/10/2026 – định dạng file: `data/batches/README.md`). `order_items`, `order_payments`, `customers` giữ đúng bảng D5 (chỉ gửi theo đơn mới):

  | Batch | `orders` mới (INSERT) | `orders` gửi lại (UPDATE) | `order_reviews` | – trong đó của đơn batch trước |
  |---|---|---|---|---|
  | FULL | 45.430 | 0 | 42.381 | 0 |
  | 2018-01 | 7.269 | 2.456 | 6.272 | 2.834 |
  | 2018-02 | 6.728 | 2.853 | 6.096 | 3.686 |
  | 2018-03 | 7.211 | 3.465 | 7.655 | 4.405 |
  | 2018-04 | 6.939 | 3.698 | 7.621 | 3.968 |
  | 2018-05 | 6.873 | 2.741 | 7.516 | 3.283 |
  | 2018-06 | 6.167 | 2.423 | 6.366 | 2.664 |
  | 2018-07 | 6.292 | 1.687 | 5.822 | 2.438 |
  | 2018-08 | 6.512 | 2.010 | 8.810 | 2.928 |
  | 2018-09+ | 20 | 67 | 685 | 666 |
  | **Tổng** | **99.441** | **21.400** | **99.224** | 26.872 |

  → 120.841 dòng `orders` qua 10 batch (21.400 lượt UPDATE). Batch `2018-09+` gửi lại 67 đơn để đối soát = 59 đơn có mốc từ 01/09/2018 trở đi + 8 đơn `delivered` thiếu ngày nhận (xem Rủi ro). Đơn ví dụ ở trên ra đúng như bảng ví dụ.
- **Review trả lời trước lúc mua**: nguồn có 63 review có `review_answer_timestamp` < `order_purchase_timestamp` (chủ yếu đơn `canceled` 08–09/2018; 39 review dùng chung `review_id` với đơn khác – giỏ hàng tách đơn). 28 review trong số đó rơi vào batch sớm hơn batch của đơn → **dời về batch của đơn** theo mục 4, để review không bao giờ đến trước đơn.
- Script **tự kiểm tra 9 điều** sau khi ghi (đọc lại file, phát lại 10 batch): đủ file, số dòng khớp manifest, không trùng khóa trong 1 file, bảng con chỉ gửi 1 lần, không mốc nào sau cutoff, dòng cha luôn có trước dòng con, trạng thái không đi lùi, số INSERT / UPDATE khớp manifest, **phát lại hết = file gốc mọi bảng, mọi cột** → 9/9 PASS. Đã thử cố tình làm hỏng file theo 8 cách – đều bị bắt. Chạy trên Windows (pandas 2.3) và trong container Mage (pandas 1.5) cho kết quả giống hệt từng byte.

**Rủi ro**
- **Trạng thái trung gian là suy diễn**: nguồn không có ngày chuyển sang `invoiced` / `processing` nên đơn đi `approved` → `shipped` sẽ bỏ qua 2 trạng thái này; đơn `canceled` (625) / `unavailable` (609) hiện trạng thái hủy ngay từ batch đầu vì không có ngày hủy. Báo cáo và video phải nói rõ đây là **dữ liệu mô phỏng**.
- **Mốc ngày sai thứ tự** sinh chuỗi trạng thái lạ: 1.359 đơn giao vận chuyển trước khi duyệt → có thể có ảnh chụp `shipped` với `approved_at` NULL; 8 đơn `delivered` thiếu ngày nhận không bao giờ tới `delivered` trong ảnh chụp – 7 đơn ở `shipped`, 1 đơn không có cả ngày giao vận chuyển ở `approved` – cho tới batch đối soát. Các đơn này đã được gắn cờ ngày không hợp lệ (data_profiling.md vấn đề #7).
- **Kiểm tra bắt buộc sau batch cuối**: staging phải khớp file gốc (số dòng từng bảng và giá trị từng cột của `orders`) – đặt trong `sql/checks/`. Nếu lệch là script chia batch hoặc MERGE có lỗi.
- **dbt phải xử lý cập nhật**: fact dựng từ staging đã được cập nhật tại chỗ. Cách an toàn nhất là materialize `table` (dựng lại mỗi lần chạy); nếu dùng `incremental` phải có `unique_key` và chiến lược cập nhật phù hợp (`dbt-postgres` hỗ trợ `merge` và `delete+insert`).
- Ảnh chụp giữa kỳ làm KPI tháng gần nhất "chưa đầy đủ" (VD tỉ lệ giao trễ chỉ tính trên đơn đã giao). Ngoài thực tế cũng vậy, nhưng phải giải thích khi demo.

---

## Quyết định đã chốt sau thảo luận

| Ngày | Câu hỏi | Kết luận |
|---|---|---|
| 10/10/2026 | Có mô phỏng cập nhật trạng thái không? | **Có – phương án B** (D8) |
| 10/10/2026 | Nạp `products` / `sellers` theo lần xuất hiện đầu tiên? | **Không** – giữ nạp 1 lần ở Full Load (D3) |
| 14/10/2026 | Giữ SQL Server hay đổi sang PostgreSQL? | **Đổi sang PostgreSQL 17** – dùng lại được cấu hình Mage + Postgres đã chạy thử trước đó, `dbt-postgres` là adapter chính thức của dbt Labs, nhẹ hơn khi chạy Docker. Các quyết định D1–D8 giữ nguyên (MERGE có trong Postgres từ bản 15, `RETURNING merge_action()` và `WHEN NOT MATCHED BY SOURCE` từ bản 17) |
| 16/10/2026 | Có nạp `geolocation` không? | **Không** – Q1–Q6 chỉ phân tích theo vùng / bang / thành phố lấy từ `customers`, `sellers` (Q5 nội bang / liên bang so bang khách với bang người bán); `dim_geography` không có tọa độ. Bảng nguồn lại bẩn nhất (26% dòng trùng, trung bình 52,6 dòng/zip) mà không phục vụ câu hỏi nào. Staging còn **8 bảng**; file CSV vẫn giữ trong `data/raw/` nếu sau này cần bản đồ điểm |
| 17/10/2026 | Có giữ cột `dim_delivery_status.delay_bucket_order` (thứ tự hiển thị nhóm trễ) trong `dds` không? | **Không** – cột chỉ phục vụ hiển thị, không thuộc khóa, không KPI nào dùng. Thứ tự nhóm trễ (Đúng hạn → Trễ 1–3 ngày → … → Không xác định) tạo bằng cột tính toán DAX trong Power BI rồi đặt *Sort by column* cho `delay_bucket` (xem `powerbi/README.md`). Đánh đổi: đổi tên nhóm trong dbt thì phải sửa cả DAX |
| 17/10/2026 | Đặt tên cột khoảng nạp trong `etl_log` thế nào? | **`lset`, `cet`** (thay `watermark_from`, `watermark_to` ở D4) cho khớp thuật ngữ nạp tăng dần (LSET, CET). Viết thường vì PostgreSQL tự hạ chữ hoa của tên không đặt trong ngoặc kép |
| 17/10/2026 | `etl_log` có ghi giờ chạy thật không? | **Có** – thêm `started_at`, `finished_at`. `lset`, `cet` là thời gian **mô phỏng** của dữ liệu (phát lại lịch sử 2016–2018, D4/D8), dùng giờ thật làm LSET/CET thì lần đầu lấy hết dữ liệu, các lần sau lấy 0 dòng → không có Incremental. Giờ thật vẫn cần để biết pipeline chạy lúc nào, mất bao lâu |
| 17/10/2026 | Có đưa cột kỹ thuật của staging (`_batch_id`, `_loaded_at` – D8) vào `dds` không? | **Không** – Q1–Q6 và KPI không dùng; theo dõi từng batch đã có `etl_log`; `fact_delivery` dựng lại toàn bộ mỗi lần chạy nên `_loaded_at` không mang thông tin; fact gộp nhiều bảng staging có `_batch_id` khác nhau. `_loaded_at` giữ ở `staging`, làm vai trò cột "last_updated" nếu sau này nạp `staging` → `dds` gia tăng theo LSET/CET – khi đó LSET/CET đọc từ metadata, `dds` vẫn không cần cột này |
| 17/10/2026 | `dim_customer` lấy thành phố / bang theo "đơn gần nhất" trong những đơn nào? | **Mọi đơn**, kể cả đơn hủy; sắp `order_purchase_timestamp DESC, order_id DESC` để mọi lần chạy cho cùng kết quả. Trên CSV gốc, so với cách "chỉ đơn hợp lệ" thì 0 khách khác địa chỉ, nhưng cách đó bỏ trống địa chỉ của **1.113 khách không có đơn hợp lệ nào** – nhóm này vẫn có trong `fact_delivery` (đơn hủy có sản phẩm) và `fact_review`. Kèm theo: `customer_type` thêm giá trị **"Chưa có đơn hợp lệ"** cho nhóm này (`purchase_count = 0`, `first_purchase_date` = NULL) |
| 18/10/2026 | Chuẩn hóa tên thành phố thế nào để `dim_geography`, `dim_customer`, `dim_seller` và lookup `geography_key` khớp nhau? | **Một macro dbt `normalize_city(city, state)` dùng chung**, 7 bước: bỏ dấu + chữ thường → cắt từ `/` `\` `,` → bỏ `(...)` → `-` thành khoảng trắng → gộp khoảng trắng → bỏ mã bang của chính dòng ở cuối → NULL nếu chỉ là mã bang / email / chuỗi số (chi tiết: R1 trong `source_to_target_mapping.md`). Trên CSV gốc: khách vẫn 4.309 tổ hợp, 0 NULL; người bán 636 → 610, 7 dòng "Không xác định". 77 dòng người bán còn gõ sai / viết tắt / lệch bang **giữ nguyên** vì không câu hỏi nào phân tích theo thành phố người bán – ghi vào phần hạn chế |
| 18/10/2026 | `is_latest_review` chọn review nào khi trùng thời điểm trả lời? `fact_review` nạp thế nào? | Sắp `review_answer_timestamp DESC, review_creation_date DESC, review_id DESC` – hiện 0 đơn bị trùng, `review_id` đứng cuối để mọi lần chạy cho cùng kết quả. `fact_review` materialize **`table`** như `fact_delivery`: 88 đơn có review trả lời ở tháng khác nhau nên đến ở batch khác nhau (D8), review mới đến thì `is_latest_review` của review cũ phải đổi `TRUE` → `FALSE`; `delivery_status_key` thuộc khóa cũng đổi theo batch |
| 17/10/2026 | Đổi tên cột sai chính tả `product_name_lenght`, `product_description_lenght` ở lớp nào? | **Ở model dbt `stg_products`** (→ `product_name_length`, `product_description_length`). Schema `staging` do Mage nạp giữ nguyên tên như CSV: Mage chỉ lo nạp + kiểm tra cấu trúc (làm sạch / chuẩn hóa là việc của dbt theo đề bài), và đối soát `staging` với file gốc sau batch cuối (D8) không phải ánh xạ tên. Sửa ở model dbt đầu tiên nên mọi model phía sau chỉ thấy tên đúng; `dim_product` đổi tiếp thành `name_length`, `description_length` |
| 18/10/2026 | Bảng nhật ký `etl_log` thiết kế mấy bảng? | **3 bảng** (`sql/init/02_etl_log.sql`): `pipeline_run` (1 dòng = 1 lần chạy: `batch_id`, `lset`, `cet`, `triggered_by`, `started_at`, `finished_at`, `status` RUNNING → SUCCESS / FAILED, `error_message`) 1──n `table_load` (1 dòng = 1 bảng / lần chạy: `rows_source`, `rows_inserted`, `rows_updated`, `rows_rejected`) và 1──n `quality_check` (1 dòng = 1 phép kiểm tra / bảng / lần chạy: `check_name`, `failed_rows`, `status` PASS / WARN / FAIL). So với 1–2 bảng: có bằng chứng cho yêu cầu "kiểm tra chất lượng" của đề, dashboard Seminar 3 vẽ được cả lỗi chất lượng theo batch, thông tin lần chạy không bị lặp. `quality_check` trỏ khóa ngoại về `pipeline_run` (không phải `table_load`) để ghi được kết quả kiểm tra cả khi bảng dừng trước bước MERGE |
| 18/10/2026 | Giờ chạy thật (`started_at`, `finished_at`, `_loaded_at`) theo múi giờ nào? | **Giờ Việt Nam**: `00_schemas.sql` đặt múi giờ mặc định của database = `Asia/Ho_Chi_Minh` (Postgres trong Docker mặc định UTC, chậm 7 tiếng) → `now()` trả giờ VN, dashboard theo dõi ETL hiển thị đúng giờ chạy. Không ảnh hưởng dữ liệu Olist vì cột `TIMESTAMP` (không múi giờ) không bị quy đổi |
| 19/10/2026 | Có lưu lại **chính các dòng dữ liệu hỏng** (ô *DQ database* trong kiến trúc Single DDS) không? | **Có – lưu ở cả 2 khâu kiểm tra, chung một schema riêng `dq`**: (1) **Mage**: dòng bị loại trước khi nạp `staging` cất vào bảng `dq.rejected_rows` (gợi ý cột: `run_id` → `etl_log.pipeline_run`, `table_name`, `check_name`, `reason`, `row_data JSONB` = nguyên dòng gốc – 8 bảng khác cột nên dùng 1 bảng chung). Không cất thì dòng mất hẳn: nó không bao giờ vào database nên dbt không thấy được. (2) **dbt**: bật `store_failures` cho dbt test, đặt `+schema` của tests về `dq` → dòng vi phạm lưu vào bảng riêng theo từng test (dbt ghi đè mỗi lần chạy, không giữ lịch sử; dbt test chỉ phát hiện, dòng sai vẫn nằm trong bảng đích). Lý do: slide Single DDS có *DQ database – stores the bad data detected by the data firewall*, còn `etl_log` (Control + Audit) chỉ **đếm** dòng hỏng (`rows_rejected`, `failed_rows`), không giữ nội dung để người phụ trách xem và sửa nguồn. Tách schema `dq` để mỗi ô trong slide khớp 1 schema: `staging` = Stage, `dds` = DDS, `etl_log` = Control + Audit, `dq` = DQ database. Đối soát: `etl_log.table_load.rows_rejected` = số dòng `dq.rejected_rows` cùng `run_id` + `table_name`. Lưu ý: khóa của 8 bảng đã kiểm chứng unique (D1) nên khi chạy thật `rejected_rows` có thể rỗng → demo bằng cách cố tình làm hỏng 1 file batch. **Đã tạo (19/10/2026)**: schema `dq` trong `sql/init/00_schemas.sql`, bảng `dq.rejected_rows` trong `sql/init/03_dq.sql` (8 cột: `rejected_id`, `run_id`, `table_name`, `check_name`, `source_row`, `row_data JSONB`, `reason`, `rejected_at`; khóa ngoại (`run_id`, `table_name`, `check_name`) → `etl_log.quality_check` nên Mage ghi `quality_check` trước rồi mới ghi dòng lỗi). Yến chỉnh cấu trúc nếu cần khi làm BS-21 / BS-24 |
| 19/10/2026 | Đơn bị **xóa ở nguồn** thì Incremental Load xử lý thế nào? | **Xóa mềm theo báo xóa của nguồn.** Incremental chỉ thấy dòng có mặt trong batch nên không tự phát hiện được đơn bị xóa, và không thể coi "vắng mặt" là "bị xóa" vì mỗi batch chỉ là một phần dữ liệu (D4). Trong 3 cách xử lý xóa thường gặp: trigger không dùng được (nguồn là file, không có database nguồn); so khóa nguồn – kho quá tốn (mỗi lần phải gửi toàn bộ danh sách khóa); chọn **soft delete**: (1) nguồn gửi file tùy chọn `deleted_orders.csv` (`order_id`, `deleted_at`, `batch_id`) trong thư mục batch Incremental – `split_batches.py` **không** sinh vì Olist không có nghiệp vụ xóa (đơn hủy là đổi trạng thái `canceled`, bản thân đã là soft delete), chỉ tạo tay khi demo; (2) Mage **không xóa hẳn** mà đặt `staging.orders._is_deleted = TRUE`, `_deleted_at`, sau khi MERGE xong cả batch, đếm vào `etl_log.table_load.rows_deleted`; đơn không tồn tại / đã xóa / `deleted_at` ngoài `[LSET, CET)` bị loại vào `dq`; MERGE không bao giờ đặt lại `_is_deleted`; (3) dbt lọc đơn đã xóa ngay ở lớp `stg_` (R10 trong `source_to_target_mapping.md`), bảng con theo `order_id`, `customers` không lọc (dimension giữ thành viên); (4) **`fact_sales` đổi `incremental` → `table`** vì `incremental` không xóa dòng cũ. Script: `sql/init/04_soft_delete.sql` (`ALTER ... ADD COLUMN IF NOT EXISTS` – DB đã có chạy tay file này, không cần dựng lại). Kịch bản demo: `mage/README.md` mục Cơ chế Incremental, `scripts/demo_faults.py`. Rủi ro: demo xóa làm lệch đối soát "staging = `data/raw/`" sau batch cuối → demo xong chạy lại Full Load |
| 19/10/2026 | Quy tắc vận hành pipeline Mage còn thiếu khi viết quy tắc cho pipeline | (1) **Chọn batch Incremental**: LSET = `cet` của lần chạy `SUCCESS` gần nhất (theo `run_id`), batch = dòng manifest có `lset` = LSET (thay cho "batch có `seq` nhỏ nhất chưa SUCCESS" – hai cách như nhau khi chạy bình thường, nhưng cách mới đúng nguyên tắc LSET, CET và vẫn đúng sau khi Full Load làm lại). (2) **Full Load = làm lại từ đầu**: `TRUNCATE` 8 bảng `staging` rồi nạp `FULL`, giữ nguyên `etl_log` / `dq` – MERGE `FULL` lên staging đã có batch sau sẽ đưa đơn về trạng thái cũ; sau đó dbt chạy `--full-refresh`. (3) **Chỉ chạy lại batch của lần SUCCESS gần nhất** (ra 0 INSERT / 0 UPDATE); chạy lại batch cũ hơn sẽ ghi đè trạng thái mới → muốn quay lui thì Full Load lại. (4) LSET chỉ tiến khi SUCCESS; lần chạy lỗi ghi `FAILED`, lần sau nạp lại đúng batch đó. (5) Kiểm tra chất lượng chạy theo thứ tự, mỗi dòng lỗi ghi 1 lần theo phép đầu tiên nó không qua → `rows_rejected` = số dòng `dq.rejected_rows`; khóa trùng trong file thì loại **mọi** dòng mang khóa đó. (6) Khuyến nghị MERGE chỉ UPDATE khi dữ liệu khác (`IS DISTINCT FROM`). Câu MERGE mẫu và câu xóa mềm đã chạy thử trên Postgres 17 của đồ án (trong transaction, ROLLBACK). **Đã xác nhận** (Hằng, 19/10/2026) mục (1)–(3) và quy tắc loại mọi dòng trùng khóa ở (5) – Yến làm BS-21 → BS-24 theo các quy tắc này |
| 23/10/2026 | Khởi tạo project dbt: các tầng đặt ở schema nào, chạy thế nào? | Project `olist_dw` ở `dbt/` (hướng dẫn: `dbt/README.md`). (1) **Schema theo tầng**: view `stg_` + seed → `dbt_stg`, view `int_` → `dbt_int`, dim / fact → `dds`, dòng vi phạm dbt test → `dq` (`store_failures`); macro `generate_schema_name` dùng đúng các tên này thay vì kiểu ghép mặc định của dbt (`dbt_stg_dds`). Lý do tách 2 schema mới: `staging` chỉ chứa bảng Mage nạp (= ô Stage của Single DDS), `dds` chỉ chứa dim / fact Power BI đọc; view trung gian của dbt là phần việc bên trong khâu DDS ETL nên để riêng, dbt tự tạo. (2) **Kết nối**: `profiles.yml` đọc `POSTGRES_*` từ `.env` qua `env_var` (như `io_config.yaml` của Mage); vẫn chỉ commit `profiles.yml.example` theo quy ước cũ. `compose.yaml` đặt `DBT_PROJECT_DIR`, `DBT_PROFILES_DIR` = `/home/src/dbt` để lệnh vẫn là `docker compose exec mage dbt ...`. (3) Package `dbt_utils` 1.3.x (chạy với dbt-core 1.8 của image), bản cụ thể ghi ở `package-lock.yml`. (4) **Tên seed** giữ như đề xuất: `seed_brazil_states` (27 dòng), `seed_category_translation_extra` (2 dòng). (5) Test trên nguồn chỉ gồm 6 khóa ngoại D2 + mã bang khớp seed; khóa chính D1 không test lại vì `staging` đã có ràng buộc `PRIMARY KEY`. (6) `int_` là view (không ephemeral) để test được và xem được trong DBeaver khi gỡ lỗi |
| 24/10/2026 | Nối dbt vào pipeline Mage thế nào (BS-34)? | **Block Python cuối mỗi pipeline gọi `dbt build`, đặt ngay trước bước ghi `SUCCESS`** (`full_load`: `load_full_batch` → `dbt_build_full` → `finish_full_run`; `incremental_load`: `extract_load` → `dbt_build` → `set_lset`) – theo trình tự nạp stage → dbt → chốt watermark. (1) **Gọi dbt bằng tiến trình con** (`mage/olist_etl/utils/dbt_runner.py`), đúng lệnh vẫn gõ tay vì dbt nằm sẵn trong container Mage; `full_load` thêm `--full-refresh` (staging làm lại từ đầu thì dựng lại cả 2 dimension incremental – B2.1). Không dùng block dbt có sẵn của Mage vì block đó chỉ chạy lệnh dbt: không ghi được `etl_log`, không kiểm tra `run_id` còn `RUNNING` (`StaleRunError`) và không ghi `FAILED` khi lỗi nếu không viết thêm callback. (2) **LSET chỉ tiến khi dbt xong**: dbt lỗi (model lỗi, test FAIL, không chạy được) → `pipeline_run` `FAILED` + `error_message` (số node theo trạng thái + vài node lỗi), `set_lset` / `finish_full_run` không chạy. Staging **đã commit** ở bước trước nên không hoàn tác: Incremental lần sau chọn lại đúng batch đó (MERGE ra 0 INSERT / 0 UPDATE) rồi chạy dbt lại. (3) **Chặn 2 trường hợp staging đi trước LSET** (`etl_log.check_staging_in_sync`, gọi ở `get_lset` và `set_cet`; nhận biết bằng lần chạy sau lần SUCCESS gần nhất có `table_load` `SUCCESS`): Full Load lỗi ở bước dbt (staging đã bị làm lại từ đầu, LSET cũ còn trỏ batch sau → Incremental sẽ nạp nhảy cóc) → báo lỗi, phải chạy lại `full_load`; `rerun_last = true` khi staging đã có batch mới hơn batch của lần SUCCESS → báo lỗi (nạp batch cũ đè lên đưa đơn về trạng thái cũ – B2.3). Cũng bắt được trường hợp pipeline bị ngắt sau khi staging đã commit. (4) **Bảng nhật ký thứ 4 `etl_log.dbt_result`** (`sql/init/05_dbt_log.sql`): 1 dòng = 1 seed / model / test trong 1 lần chạy, lấy từ `dbt/target/run_results.json` (`status` giữ chữ của dbt, `rows_affected`, `failures`, `relation_name` = bảng `dq` chứa dòng vi phạm của test). Không ghi chung vào `table_load` / `quality_check` vì 2 bảng đó mô tả việc nạp staging (`rows_inserted` / `rows_updated`, PASS / WARN / FAIL do Mage đặt). Dashboard ETL ở Seminar 3 đọc được cả khâu dbt theo từng lần chạy. Đánh đổi: mỗi lần chạy lâu thêm ~30–45 giây (phần dbt); dbt test FAIL làm cả lần chạy FAILED cho tới khi sửa dữ liệu. Chi tiết: `mage/README.md` mục Bước dbt, `mage/README.md` mục Bước dbt |
| 29/10/2026 | Cột DAX `delay_bucket_order` (thứ tự hiển thị của `delay_bucket` ở Power BI) tính thế nào? | **`MOD ( dim_delivery_status[delivery_status_key] - 1, 7 ) + 1`** (thay công thức `SWITCH` trên `delay_bucket` ghi ngày 17/10/2026). Lý do: Power BI báo *circular dependency* (`delay_bucket` → `delay_bucket_order` → `delay_bucket`) khi cột dùng để sắp xếp (`delay_bucket`) được cột tính tham chiếu ngược lại, nên công thức không được đọc `delay_bucket`. `delivery_status_key` do dbt đánh số bằng `row_number()` theo `order_status`, `handover_status`, `route_type`, `delay_bucket` (7 nhóm ở vị trí trong cùng, mỗi nhóm lặp lại đủ 96 lần) nên `MOD(key - 1, 7) + 1` ra đúng 1…7 theo thứ tự Đúng hạn → Trễ 1–3 → Trễ 4–7 → Trễ 8–14 → Trễ > 14 → Chưa giao → Không xác định. Đánh đổi: công thức **phụ thuộc thứ tự các danh sách trong `dbt/models/marts/dim_delivery_status.sql`** – đổi thứ tự hoặc số nhóm `delay_bucket` thì phải sửa số 7 (và thứ tự) ở Power BI; vẫn không đưa cột thứ tự vào `dds`. Chi tiết: `powerbi/README.md` mục Cột sắp xếp |
| 29/10/2026 | K13 "top 10% người bán": làm tròn số người bán lên (`ROUNDUP`) hay làm tròn thường (`ROUND`)? | **Giữ `ROUNDUP`** – "top 10%" hiểu là *ít nhất* 10% số người bán. Đã thử cả hai trong Power BI (`dds` đủ 10 batch): **trong kỳ 01/2017 – 08/2018** cả hai cùng ra **67,38%** (3.029 người bán × 10% = 302,9 → cùng lấy 303 người bán nên không phân biệt được); **bỏ lọc** `ROUNDUP` = 67,50% (306 người bán) so với `ROUND` = 67,43% (305 người bán; 3.053 × 10% = 305,3). Dashboard dùng số trong kỳ nên chọn cách nào cũng không đổi kết quả hiển thị. Measure: `Tỷ trọng doanh thu top 10% người bán` (`powerbi/measures.dax`) |
| 05/11/2026 | Lập lịch ETL (Seminar 3): 3 điểm còn mở khi thiết kế lập lịch | **Theo đúng đề xuất, không sửa code pipeline.** (1) Lần chạy theo lịch mà **không có batch mới** (B6 #3): **không ghi** vào `etl_log` (giữ như hiện tại). Ghi thì phải thêm trạng thái mới (VD `NO_DATA`), sửa `CHECK`, sửa `get_lset` / `set_cet` / `set_lset` và dashboard ETL; tab **Runs** của Mage vẫn thấy các lần này. (2) **Không gửi thông báo** khi chạy lỗi (email / Slack qua `notification_config` của Mage), ghi vào "hướng phát triển" trong báo cáo: cần tài khoản email / Slack, còn dashboard ETL đã cho thấy lần `FAILED`. (3) **Chưa thêm khóa chống chạy chồng trong code** (VD `pg_try_advisory_lock` ở `get_lset`), chỉ dựa vào cài đặt "Skip run if previous run still in progress" (B3) và quy tắc B6 #8, #9 (muốn chạy tay hoặc gõ `dbt` thì tắt trigger trước). Xem lại sau kiểm thử T5: nếu Run@once tay vẫn chạy chồng được với lần theo lịch thì mới thêm (sửa nhỏ ở `get_lset` + `set_lset`, báo Yến vì là block của Yến) |
| 05/11/2026 | Lập lịch ETL (Seminar 3) làm thế nào? | **Trigger theo lịch của Mage cho riêng `incremental_load`, lưu trong code** `mage/olist_etl/pipelines/incremental_load/triggers.yaml` (commit ở trạng thái `inactive`): `incremental_demo` `*/5 * * * *` (kiểm thử, video) và `incremental_monthly` `0 0 1 * *` (00:00 UTC = 07:00 VN ngày 1, lịch thật). Runtime variables `triggered_by = schedule`, `rerun_last = false`; bật "Skip run if previous run still in progress". **Không lập lịch `full_load`** (TRUNCATE staging + `--full-refresh`, lặp lại sẽ kéo Incremental về `2018-01`). Code pipeline không sửa. Kiểm thử T1–T8 đạt trên máy Hằng (`mage/README.md` mục Lập lịch): 9 batch do lịch nạp, lỗi dữ liệu thì lịch tự nạp lại sau khi sửa, restart / tắt Docker không làm nhảy batch (Mage chạy bù 1 lần), Mage tính cron theo UTC, cuối đợt 9 bảng `dds` giống hệt (md5) lượt nạp tay. **T5: ô "skip" chỉ đếm lần chạy của cùng trigger** → chạy tay khi trigger đang bật vẫn chạy chồng (run 52 tay `FAILED` vì 2 lần dbt đụng nhau, run 53 lịch `SUCCESS`; dữ liệu đúng, log có 1 FAILED giả) → điều kiện "xem lại sau T5" ở dòng trên đã xảy ra; **chốt (05/11/2026): không thêm `pg_try_advisory_lock`, giữ quy tắc vận hành "tắt trigger trước khi chạy tay (Run@once, `mage run`) hoặc gõ `dbt`"** – dữ liệu vẫn đúng khi lỡ chạy chồng (MERGE idempotent, lần sau dbt dựng lại), không phải sửa block của Yến; khóa trong code ghi vào hướng phát triển của báo cáo (6.4.3). T9 (máy khác pull không tự chạy) còn chờ Thanh / Yến |
| 06/11/2026 | Dashboard theo dõi mỗi lần chạy ETL (Seminar 3, BS-54) dựng bằng gì, đọc số liệu thế nào? | **App Streamlit `monitor/` (cổng 8502) + 3 view trong `etl_log`** (`sql/init/06_etl_monitor.sql`: `v_run`, `v_batch_progress`, `v_quality_issue`), tone màu theo mockup Power BI (theme Olist Lime Soft). Đã cân nhắc: (1) Power BI file riêng DirectQuery + tự làm mới trang – đúng công cụ BI nhưng `.pbix` không lên Git, khó kiểm thử tự động; (2) trang mới trong file Power BI chung – Import nên phải Refresh mới thấy lần chạy mới, trộn model phân tích với model log; (3) **Streamlit** – code nằm hết trong Git, tự làm mới 30 giây (thấy lần chạy theo lịch hiện ra trong lúc quay video), dùng lại cách dựng của app AI, kiểm thử tự động được. Giảng viên không ràng buộc công nghệ cho phần này → chọn (3). **View, không bảng mới**: số liệu vẫn chỉ ở 4 bảng log + `dq.rejected_rows`; view dùng chung cho app, DBeaver và phần AI giải thích ETL (task riêng). **Ngữ nghĩa đã chốt**: INSERT / UPDATE = số **đã commit** (chỉ `table_load` SUCCESS – lần chạy lỗi ở khâu nạp bị rollback cả batch nên tính 0, số đã hoàn tác để riêng `rows_*_rollback`); dòng bị loại = đếm thẳng `dq.rejected_rows` (gồm cả dòng của `deleted_orders`); **lượt nạp** (`cycle_no`) = mỗi Full Load có ít nhất 1 bảng commit mở 1 lượt mới, 1 lượt = 10 batch; thời gian 1 lần chạy tách 4 khâu: nạp staging / dbt khởi động-parse (~17–20 giây, không có trong `dbt_result`) / dbt build / Mage (khởi động block, ghi log); trạng thái dbt lạ tính là lỗi. App chỉ đọc (phiên `default_transaction_read_only`). Không sửa code pipeline, không đổi bảng log. Kiểm chứng: `monitor/kiem_tra_so_lieu.py` so số app với SQL độc lập trên bảng gốc + 1 lượt QA độc lập (chi tiết `monitor/README.md`) |
