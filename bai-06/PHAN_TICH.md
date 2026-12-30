# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Với `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, tổng ban đầu là `40 + 55 + 70 = 165`. Giờ được đánh chỉ số từ 0.

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| Khởi tạo | — | `165` | Giờ `0–2`: `40 + 55 + 70 = 165` |
| 3 | 120 | `165 + 120 = 285` | Giờ `1–3`: `55 + 70 + 120 = 245` |
| 4 | 90 | `285 + 90 = 375` | Giờ `2–4`: `70 + 120 + 90 = 280` |
| 5 | 60 | `375 + 60 = 435` | Giờ `3–5`: `120 + 90 + 60 = 270` |
| 6 | 30 | `435 + 30 = 465` | Giờ `4–6`: `90 + 60 + 30 = 180` |
| 7 | 85 | `465 + 85 = 550` | Giờ `5–7`: `60 + 30 + 85 = 175` |

## 2. Lỗi làm tổng chỉ tăng

Dòng `total += counts[i]` chỉ cộng giờ mới mà không trừ giờ vừa rời cửa sổ, trái với **B3**. Vì lượt tìm kiếm không âm, tổng cũ không thể giảm và trở thành tổng cộng dồn. Tại `i = 3`, giờ `i - k = 0` rời cửa sổ, nên phải trừ `counts[0] = 40` sau khi tính thêm `counts[3] = 120`.

## 3. Vì sao k = 8 vẫn đúng

Với `k = n = 8`, tổng ban đầu `550` là tổng của cửa sổ duy nhất. `range(8, 8)` rỗng nên không có lượt trượt sai nào chạy. Trung bình `550 / 8 = 68.75` hiển thị thành `68.8`. Cần thử thêm `1 <= k < n` để thực sự chạy bước cập nhật cửa sổ, và thử cả `k > n` lẫn `k <= 0` để kiểm tra điều kiện biên.

## 4. k lớn hơn số giờ

Với `k = 9`, `counts[:9]` lấy cả 8 giờ mà không báo lỗi. Mã cũ tính tổng `550`, trả `[550]` vì `range(9, 8)` rỗng; `moving_average()` vẫn chia cho 9 nên biểu đồ in `61.1`. Theo đặc tả phải trả `[]`: kích thước 9 là số dương hợp lệ, nhưng dữ liệu chưa đủ để tạo cửa sổ. Danh sách rỗng cho phép `average_line()` hiển thị `(không đủ dữ liệu)` mà không coi đây là nhập sai.

## 5. k = 0

Mã cũ tính `sum(counts[:0]) = 0`, đưa `0` vào `result`, rồi vẫn chạy vòng lặp từ `i = 0`. `ZeroDivisionError` phát sinh trong `moving_average()` ngay tại phép chia `0 / 0` của phần tử đầu. Cần ném `ValueError("k phải lớn hơn 0")` ngay đầu `window_sums()` vì cửa sổ không thể có kích thước 0 hoặc âm. Như vậy hàm kiểm tra đầu vào trước khi tính toán và đoạn demo bắt được đúng loại lỗi.

## 6. Chạy tay sau khi sửa (k = 3)

| Giờ trong cửa sổ (chỉ số từ 0) | Cách tính tổng | Tổng | Trung bình hiển thị |
|---|---|---:|---:|
| `0–2` | `40 + 55 + 70` | 165 | 55.0 |
| `1–3` | `165 + 120 - 40` | 245 | 81.7 |
| `2–4` | `245 + 90 - 55` | 280 | 93.3 |
| `3–5` | `280 + 60 - 70` | 270 | 90.0 |
| `4–6` | `270 + 30 - 120` | 180 | 60.0 |
| `5–7` | `180 + 85 - 90` | 175 | 58.3 |

Sáu tổng là `[165, 245, 280, 270, 180, 175]`. Trung bình cao nhất là `280 / 3 ≈ 93,3` lượt/giờ, ở các giờ có chỉ số **2, 3 và 4** (`70`, `120`, `90` lượt).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` và `k = 50.000`, có `n - k + 1 = 150.001` cửa sổ. Đếm mỗi tổng từ giá trị khởi tạo 0:

- **Tính lại từng cửa sổ:** `150.001 × 50.000 = 7.500.050.000` phép cộng (khoảng 7,5 tỷ), thời gian `Θ(k × (n - k + 1))`.
- **Cửa sổ trượt:** `50.000` phép cộng để khởi tạo, rồi `150.000` lần trượt, mỗi lần một phép cộng và một phép trừ. Tổng là **200.000 phép cộng và 150.000 phép trừ**, thời gian `Θ(n)` vì `k + (n - k) = n`. Không tính phép chia lấy trung bình hay phép tính chỉ số trong hai con số trên.

Biến giữ tổng và chỉ số dùng `O(1)` bộ nhớ. Cách cài hiện tại tạo lát cắt đầu `counts[:k]` nên dùng thêm `O(k)` bộ nhớ tạm, không tính danh sách kết quả có `n - k + 1` phần tử.

## 8. Bộ dữ liệu thử

Dãy mẫu có 8 giờ. Bảng đối chiếu trực tiếp kết quả của `window_sums()` hoặc ngoại lệ nếu đầu vào sai.

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Dãy mẫu, `k = 1` | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| Dãy mẫu, `k = n = 8` | `[550]` | `[550]` |
| Dãy mẫu, `k = n + 1 = 9` | `[]` | `[]` |
| Dãy rỗng `[]`, `k = 1` | `[]` | `[]` |
| Dãy mẫu, `k = 0` | `ValueError: k phải lớn hơn 0` | `ValueError: k phải lớn hơn 0` |

Năm ca đều khớp kỳ vọng. Đoạn chạy thử gốc in đúng năm dòng mẫu, và bộ `pytest` gốc đạt 6/6 test, gồm ca 200.000 giờ.
