# Phân tích lỗi phân trang lịch sử đơn hàng

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang, `7 // 3 = 2` và còn dư 1 đơn. Đơn còn dư cần một trang riêng. Với `size > 0`, công thức làm tròn lên bằng phép tính số nguyên là `(n_orders + size - 1) // size`.

| Số đơn | Chia lấy phần nguyên | Tính số trang với `size = 3` |
|---|---|---|
| 6 | `6 // 3 = 2` | `(6 + 3 - 1) // 3 = 2` |
| 7 | `7 // 3 = 2` | `(7 + 3 - 1) // 3 = 3` |
| 0 | `0 // 3 = 0` | `(0 + 3 - 1) // 3 = 0` |

## 2. Vị trí bắt đầu của trang 1

Mã cũ tính `start = page * size = 1 * 3 = 3` nên trang 1 bắt đầu từ `DH8004`. Đơn mới nhất `DH8007` nằm ở chỉ số `0` trong `newest_first`. Số đơn cần bỏ qua là `(page - 1) * size`, vì vậy trang 1 bắt đầu từ `0`.

## 3. Kiểm tra số trang hợp lệ

Khi `page = 0`, mã cũ tính `start = 0 * 3 = 0`. Lát cắt `newest_first[0:3]` lấy ba đơn mới nhất. Trước khi lấy đơn, cần bảo đảm `1 <= page <= total_pages(len(orders), size)`. Mã sửa trả về `[]` nếu `page < 1` hoặc nếu chỉ số bắt đầu trong `orders` nhỏ hơn `0`. Với `size > 0`, chỉ số âm ở đây nghĩa là số đơn cần bỏ qua đã bằng hoặc vượt tổng số đơn.

## 4. Bộ nhớ phụ của `orders[::-1]`

Với 50.000 đơn, `orders[::-1]` tạo một list mới chứa 50.000 tham chiếu đến các đơn hiện có. Lát cắt trả về còn tạo thêm một list chứa các đơn của trang. Nếu có `n` đơn và kết quả có `k` phần tử, bộ nhớ phụ của mã cũ là `O(n + k)`, tương đương `O(n)` vì `k <= n`.

## 5. Lấy trực tiếp các đơn của trang 2

Trong `orders`, đơn mới nhất nằm ở chỉ số `n - 1`. Sau khi bỏ qua `(page - 1) * size` đơn mới hơn, chỉ số bắt đầu là `start = n - 1 - (page - 1) * size`. Duyệt theo chỉ số giảm dần và dừng sau `size` đơn hoặc khi đã lấy đơn ở chỉ số `0`. List kết quả chứa đúng các đơn của trang.

Với `n = 7`, `size = 3` và `page = 2`, ta có `start = 7 - 1 - (2 - 1) * 3 = 3`.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `DH8004` |
| 2 | 2 | `DH8003` |
| 3 | 1 | `DH8002` |

Kết quả là `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

Gọi `n` là tổng số đơn, `size` là số đơn tối đa mỗi trang và `k` là số đơn thực tế được trả về. Bảng tính cả list kết quả vào bộ nhớ phụ.

| Phiên bản | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | `O(1 + n + k)`, tức `O(n)` khi `n > 0` | `O(1 + n + k)`, tức `O(n)` khi `n > 0` |
| Sau khi sửa | `O(1 + k)`, tối đa `O(1 + min(n, size))` | `O(1 + k)`, tối đa `O(1 + min(n, size))` |

Khi trang đủ `size` đơn, thời gian và bộ nhớ phụ sau khi sửa đều là `O(size)`. Trang cuối thiếu đơn chỉ duyệt `k` chỉ số. Trang không hợp lệ được xử lý trong thời gian và bộ nhớ `O(1)`.
