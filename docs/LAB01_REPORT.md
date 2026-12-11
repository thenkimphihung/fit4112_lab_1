# FIT4112 – Lab 1: Báo cáo ngắn

**Họ tên:** Thèn Kim Phi Hùng  
**Lớp:** CNTT 18-04  
**Mã sinh viên:** 1871020270  
**Dữ liệu:** `transactions_demo.csv`  
**Link mã nguồn (nếu có):** https://github.com/thenkimphihung/fit4112_lab_1/tree/lab1_TKPH

---

## 1. Làm sạch và tạo giỏ hàng

- **Số dòng trước / sau làm sạch:** `152` / `149`
- **Vì sao phải loại bỏ hóa đơn hủy và số lượng âm?**  
  Hóa đơn hủy (mã hóa đơn bắt đầu bằng `C`, ví dụ `C600041`) và các dòng có `Quantity <= 0` hoặc `UnitPrice <= 0` là giao dịch trả hàng, hủy đơn hoặc dữ liệu lỗi, không phản ánh hành vi mua hàng thực tế. Nếu giữ lại sẽ làm sai lệch tần suất xuất hiện sản phẩm và tạo ra các luật kết hợp không chính xác.
- **Kích thước ma trận basket (hóa đơn × sản phẩm):** `40 × 9` (40 hóa đơn × 9 sản phẩm: `Apples`, `Bread`, `Butter`, `Coffee`, `Cookies`, `Eggs`, `Milk`, `Rice`, `Tea`).
- **5 hàng đầu của ma trận basket (`basket_bool.csv`):**

| InvoiceNo | Apples | Bread | Butter | Coffee | Cookies | Eggs | Milk | Rice | Tea |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 600001 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600002 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 1 |
| 600003 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 0 | 1 |
| 600004 | 0 | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 1 |
| 600005 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

- **Ý nghĩa của giá trị 0 và 1:**  
  Mỗi **hàng** là một hóa đơn (`InvoiceNo`), mỗi **cột** là một sản phẩm. Giá trị `1` biểu thị hóa đơn đó **có mua** sản phẩm tương ứng, giá trị `0` biểu thị **không mua**. Việc chuyển số lượng về dạng nhị phân `0/1` là cần thiết vì thuật toán Apriori chỉ xét sự xuất hiện hay không của sản phẩm trong giỏ hàng.

---

## 2. Năm luật kết hợp đáng chú ý

*(Chạy trên dữ liệu `transactions_demo.csv` với `MIN_SUPPORT = 0.10`, `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3`)*

| STT | Nếu mua (`antecedents`) | Thì thường mua (`consequents`) | Support | Confidence | Lift |
|---:|---|---|---:|---:|---:|
| 1 | Cookies, Rice | Eggs | 0.175 | 1.000 | 5.0 |
| 2 | Rice, Tea | Eggs | 0.200 | 1.000 | 5.0 |
| 3 | Eggs | Rice, Tea | 0.200 | 1.000 | 5.0 |
| 4 | Eggs | Cookies, Rice | 0.175 | 0.875 | 5.0 |
| 5 | Eggs | Rice | 0.200 | 1.000 | 4.0 |

---

## 3. Thử thay đổi `min_support`

*(Cùng cấu hình `MIN_CONFIDENCE = 0.30`, `MAX_LEN = 3` trên `transactions_demo.csv`)*

| `min_support` | Số tập mục phổ biến | Số luật |
|---:|---:|---:|
| 0.10 | 70 | 211 |
| 0.20 | 35 | 84 |

- **Nhận xét:** Khi tăng `min_support` từ `0.10` lên `0.20`, yêu cầu về tần suất xuất hiện tối thiểu trong tổng số hóa đơn tăng gấp đôi (từ tối thiểu 4/40 hóa đơn lên 8/40 hóa đơn). Do đó, các sản phẩm và nhóm sản phẩm ít xuất hiện hơn bị loại bỏ, làm số tập mục phổ biến giảm một nửa (từ 70 xuống 35) và kéo theo số luật kết hợp giảm mạnh (từ 211 xuống 84).
- **Vì sao cần xem cả `confidence` và `lift`?**  
  Một luật có thể đạt `confidence` cao chỉ vì sản phẩm ở vế phải vốn đã rất phổ biến trong toàn bộ cửa hàng (ai cũng hay mua). Khi đó, `lift` có thể xấp xỉ `1` hoặc nhỏ hơn `1`, tức là việc mua vế trái thực tế không làm tăng thêm khả năng mua vế phải.

---

## 4. Diễn giải 2 luật

- **Luật 1 (`Eggs` → `Rice`):**  
  Trong dữ liệu mẫu, 20% tổng số hóa đơn có đồng thời cả Trứng (`Eggs`) và Gạo (`Rice`) (`support = 0.200`). Trong số các hóa đơn có mua Trứng, 100% đều có mua kèm Gạo (`confidence = 1.000`), và tỷ lệ xuất hiện Gạo trong hóa đơn có Trứng cao gấp 4 lần mức chung của toàn bộ dữ liệu (`lift = 4.0`). Đây là mối liên hệ đồng xuất hiện trong giỏ hàng, không thể kết luận rằng việc mua Trứng là nguyên nhân khiến khách hàng mua Gạo.
- **Luật 2 (`Rice, Tea` → `Eggs`):**  
  Có 20% tổng số hóa đơn chứa đồng thời cả Gạo (`Rice`), Trà (`Tea`) và Trứng (`Eggs`) (`support = 0.200`). Tất cả các hóa đơn trong dữ liệu mẫu đã mua Gạo và Trà đều có mặt Trứng (`confidence = 1.000`, `lift = 5.0`), cho thấy nhóm sản phẩm này có xu hướng đi cùng nhau rất rõ rệt trong tập dữ liệu khảo sát.

---

## 5. Đề xuất và giới hạn

- **Đề xuất một hành động bán lẻ:**  
  Bố trí quầy Trứng (`Eggs`) gần khu vực trưng bày Gạo (`Rice`) hoặc Trà (`Tea`), hoặc tạo gói combo ưu đãi nhẹ cho nhóm `Rice + Tea + Eggs` để kích thích khách hàng mua trọn bộ (áp dụng thử nghiệm tại cửa hàng có cơ cấu khách hàng tương đồng và theo dõi doanh số trước/sau khi triển khai).
- **Dựa vào luật nào và vì sao:**  
  Dựa vào hai luật `Eggs → Rice` (`support = 0.200`, `confidence = 1.000`, `lift = 4.0`) và `Rice, Tea → Eggs` (`support = 0.200`, `confidence = 1.000`, `lift = 5.0`) vì đây là những luật vừa có độ phổ biến tương đối cao (20% hóa đơn) vừa có chỉ số `lift` rất cao (4.0–5.0).
- **Một hạn chế của kết luận:**  
  Kết quả được rút ra từ dữ liệu giả lập kích thước nhỏ (chỉ 40 hóa đơn và 9 sản phẩm), thiếu thông tin về thời điểm mua sắm, giá trị hóa đơn và đặc điểm khách hàng; ngoài ra, luật kết hợp chỉ phản ánh sự đồng xuất hiện chứ không chứng minh quan hệ nhân quả.
