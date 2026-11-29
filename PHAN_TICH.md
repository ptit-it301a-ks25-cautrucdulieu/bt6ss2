# Phân tích lỗi: chia lô đơn hàng cho kho trong ngày sale Shopee

Sinh viên thực hiện: **Đỗ Hoàng Sơn**  
Mã sinh viên: **PTIT-HCM-066**  
Môn học: **[IT301A-KS25] Cấu trúc dữ liệu & giải thuật**  

---

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

- **Kiểu dữ liệu của `batch / 2`:**  
  Trong Python 3, toán tử chia `/` luôn thực hiện phép chia dấu phẩy động (float division) và trả về kiểu dữ liệu số thực (`float`), kể cả khi hai toán hạng chia hết cho nhau (ví dụ: `1000 / 2 = 500.0`, `625 / 2 = 312.5`).  
  Trong nghiệp vụ đóng gói kho bãi, đơn hàng là các kiện hàng vật lý rời rạc, không thể tồn tại phần thập phân (như 312,5 đơn) gây khó hiểu cho nhân viên in phiếu và phân loại.

- **Biểu thức chia đôi làm tròn lên (chỉ dùng số nguyên):**  
  Để đảm bảo kết quả là số nguyên và nửa lớn hơn nhận thêm 1 đơn (không làm mất đơn hàng nào), ta sử dụng công thức:
  ```python
  batch = (batch + 1) // 2
  ```
  *(hoặc `-(-batch // 2)`)*

- **Kiểm tra lại với 625 đơn:**  
  Áp dụng công thức: `(625 + 1) // 2 = 626 // 2 = 313` đơn.  
  Nửa còn lại sẽ có: `625 - 313 = 312` đơn.  
  Tổng số đơn hai lô: `313 + 312 = 625` đơn. Toàn bộ đơn hàng được bảo toàn tuyệt đối, không đơn nào bị mất và kích thước các lô đều là số nguyên.

---

## 2. Chạy tay 1.000 đơn, sức chứa 500

Khởi tạo ban đầu trong mã cũ: `batch = 1000`, `capacity = 500`, `splits = 0`.

| Lượt | batch trước | Điều kiện `batch >= capacity` | batch sau | splits | Ghi chú |
|:---:|:---:|:---:|:---:|:---:|---|
| 1 | 1000 | `1000 >= 500` (True) | 500.0 | 1 | Chia đôi lần 1 |
| 2 | 500.0 | `500.0 >= 500` (True) | 250.0 | 2 | Dấu `>=` làm tiếp tục chia |
| 3 | 250.0 | `250.0 >= 500` (False) | 250.0 | 2 | Dừng vòng lặp |

- **Vì sao bị chia thêm một lần:**  
  Do điều kiện dừng sử dụng toán tử `>=`. Khi lô đã đạt kích thước 500 (bằng đúng `capacity`), quy tắc nghiệp vụ quy định đã đạt yêu cầu và không được chia nữa. Tuy nhiên điều kiện `500 >= 500` vẫn cho kết quả `True`, dẫn đến việc chia đôi thêm một lần nữa thành các lô 250 đơn, làm tăng gấp đôi số ca đóng gói không cần thiết.
- **Cách sửa điều kiện:**  
  Đổi điều kiện trong vòng lặp thành:
  ```python
  while batch > capacity:
  ```
  Khi `batch == capacity`, điều kiện trở thành `False` và vòng lặp dừng ngay lập tức.

---

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

Bảng giá trị `batch` khi `capacity = 0` và `n_orders = 100`:

| Lượt | batch trước | Tính toán | batch sau | Ghi chú |
|:---:|:---:|:---:|:---:|---|
| 1 | 100 | `(100 + 1) // 2` | 50 | 50 > 0 |
| 2 | 50 | `(50 + 1) // 2` | 25 | 25 > 0 |
| 3 | 25 | `(25 + 1) // 2` | 13 | 13 > 0 |
| 4 | 13 | `(13 + 1) // 2` | 7 | 7 > 0 |
| 5 | 7 | `(7 + 1) // 2` | 4 | 4 > 0 |
| 6 | 4 | `(4 + 1) // 2` | 2 | 2 > 0 |
| 7 | 2 | `(2 + 1) // 2` | 1 | 1 > 0 |
| 8 | 1 | `(1 + 1) // 2` | 1 | 1 > 0 (bị kẹt mãi mãi) |

- **Giải thích:**  
  - Nếu dùng phép chia thực `/`: giá trị `batch` chia đôi liên tục ($0.5, 0.25, 0.125, \dots$) tiệm cận về 0 nhưng luôn lớn hơn 0, nên điều kiện `batch >= 0` hay `batch > 0` luôn đúng.  
  - Nếu dùng phép chia nguyên làm tròn lên `(batch + 1) // 2`: khi `batch` giảm về 1 thì `(1 + 1) // 2 = 1`, `batch` không bao giờ giảm thêm được nữa và giữ nguyên giá trị 1 mãi mãi.  
  Trong cả hai trường hợp, vòng lặp trở thành vòng lặp vô hạn (infinite loop) khiến chương trình bị treo cứng.
- **Kiểm tra cần thêm trước vòng lặp:**  
  ```python
  if capacity <= 0:
      return None
  ```

---

## 4. Số lần chia đôi theo n

Với sức chứa cố định `capacity = 500`:

| n (Số đơn hàng) | Số lần chia đôi (`splits`) | Kích thước lô lớn nhất sau chia | Số lần chia tăng thêm so với dòng trên |
|:---:|:---:|:---:|:---:|
| **1.000** | 1 | 500 | - |
| **10.000** | 5 | 313 | +4 lần |
| **100.000** | 8 | 391 | +3 lần |
| **1.000.000** | 11 | 489 | +3 lần |

- **Nhận xét quy luật:**  
  Mỗi khi số đơn hàng $n$ tăng gấp **10 lần**, số lần chia đôi chỉ tăng thêm khoảng **$3$ đến $4$ lần** (chính xác là $\log_2(10) \approx 3.32$ lần). Tốc độ tăng trưởng của số bước chia là cực kỳ chậm so với mức độ bùng nổ đơn hàng.

---

## 5. Vì sao là O(log n)

- **Bản chất toán học:**  
  Tại mỗi bước lặp, số đơn hàng trong lô giảm đi một nửa ($batch \leftarrow \lceil batch / 2 \rceil$).  
  Sau $k$ lần chia, kích thước lô xấp xỉ $\frac{n}{2^k}$.  
  Vòng lặp dừng khi kích thước lô không vượt quá sức chứa:
  $$\frac{n}{2^k} \le capacity \iff 2^k \ge \frac{n}{capacity} \iff k \ge \log_2\left(\frac{n}{capacity}\right) = \log_2 n - \log_2(capacity)$$
  Vì `capacity` là một cấu hình tham số cố định, số bước lặp $k$ phụ thuộc theo hàm $\log_2 n$. Do đó, độ phức tạp thời gian của giải thuật là **$O(\log n)$**, hoàn toàn không phải $O(n)$.
- **Vì sao tài liệu không cần ghi cơ số của log:**  
  Theo công thức đổi cơ số logarit:
  $$\log_a n = \frac{\log_b n}{\log_b a} = \left(\frac{1}{\log_b a}\right) \cdot \log_b n$$
  Hệ số $\frac{1}{\log_b a}$ là một hằng số độc lập với $n$. Trong ký hiệu tiệm cận Big-O, mọi hằng số nhân đều được giản lược ($O(C \cdot f(n)) = O(f(n))$). Do vậy, $O(\log_2 n) = O(\log_{10} n) = O(\ln n) = O(\log n)$, ta chỉ cần viết ngắn gọn là $O(\log n)$ mà không cần chỉ định cơ số.

---

## 6. Ước lượng với 8.000.000 đơn

- **Ước lượng lý thuyết:**  
  - Với $n = 1.000.000$ đơn, số lần chia là $11$ lần.  
  - Khi tăng từ $1.000.000$ lên $8.000.000$ đơn, số đơn tăng gấp:
    $$\frac{8.000.000}{1.000.000} = 8 = 2^3 \text{ lần}$$
  - Cứ mỗi lần gấp đôi ($2^1$), số lần chia đôi tăng thêm 1. Khi gấp $8 = 2^3$ lần, số lần chia đôi cần tăng thêm đúng **3 lần**.  
  - Ước tính số lần chia: $11 + 3 = 14$ lần chia đôi.
- **Kiểm chứng bằng chương trình:**  
  Chạy `split_batches(8000000, 500)` trả về:
  ```python
  (14, 489)
  ```
  Kết quả thực tế hoàn toàn trùng khớp với ước lượng lý thuyết (14 lần chia đôi, lô lớn nhất có 489 đơn).
