# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Giá trị ban đầu là `[259, 99, 149, 389, 129, 99, 459, 75, 199]`.

| Lượt | `min_index` sau khi dò | List sau lượt                                |
| ---- | ---------------------- | -------------------------------------------- |
| 0    | 7 (`75`)               | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| 1    | 1 (`99`)               | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| 2    | 5 (`99`)               | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

Sau 3 lượt, phần đầu đã là 3 giá thấp nhất theo thứ tự tăng dần, nên `prices[:3]` là `[75, 99, 99]`. Đây là kết quả đúng. Trang shop vẫn bị lỗi vì hàm đổi `prices` ngay trong các phép swap: sau lời gọi, list gốc không còn giữ thứ tự đăng bán ban đầu.

## 2. Lỗi đổi list gốc

Dòng 9 của mã lỗi, `prices[i], prices[min_index] = prices[min_index], prices[i]`, hoán đổi trực tiếp phần tử của list gốc. Sửa bằng cách tạo vùng làm việc `working = prices[:]`, rồi chỉ đọc/ghi `working`; cuối cùng trả `working[:limit]`. Cách này vẫn dùng đúng Selection sort: mỗi lượt tìm min trong phần còn lại và đưa nó về vị trí `i`.

## 3. Lỗi với k âm

Với `k = -2`, `range(-2)` là range rỗng nên vòng `for` chạy 0 lượt. Tuy nhiên `prices[:-2]` là slice từ đầu đến trước 2 phần tử cuối, tức trả toàn bộ list trừ 2 phần tử cuối. Vì vậy hàm trả sai thay vì `[]`.

`k = 0` lại tình cờ đúng vì `range(0)` chạy 0 lượt và `prices[:0]` trả `[]`. Đúng ở trường hợp này không chứng tỏ slicing âm cũng đúng.

## 4. Lỗi khi k lớn hơn số món

Với list 4 món và `k = 10`, vòng `for` chạy lượt thứ 5 với `i = 4`. Tại dòng 9 của mã lỗi, `prices[i], prices[min_index] = ...`, `min_index` cũng là 4; truy cập `prices[4]` vượt ngoài index hợp lệ (index lớn nhất là 3). Lỗi xảy ra ở lượt này vì mã không giới hạn số lượt theo độ dài list.

## 5. Số phép so sánh của k lượt

Sau sửa, mỗi lượt `i` có `n - i - 1` phép so sánh. Chạy `k` lượt trên `n` món (với `k <= n`) tốn:

`k*n - k*(k + 1)/2`

phép so sánh. Với `n = 2.000`, `k = 5`, số phép là `5*2.000 - 5*6/2 = 9.985`.

Xếp cả list bằng Selection sort tốn `n*(n - 1)/2 = 2.000*1.999/2 = 1.999.000` phép so sánh. Vì vậy chạy 5 lượt ít hơn `1.989.015` phép so sánh và chỉ bằng khoảng `0.499%` số phép của xếp cả list.

## 6. Khi nào chạy k lượt

Khi chỉ cần `k` phần tử nhỏ nhất và `k` nhỏ hơn nhiều so với `n`, chạy `k` lượt tốt hơn vì số phép giảm từ `O(n^2)` xuống `O(k*n)`. Khi cần toàn bộ thứ tự hoặc `k` gần `n`, xếp cả list có thể đơn giản hơn. Hai cách tốn như nhau về số phép so sánh khi `k = n - 1` (hoặc `k = n`; lượt cuối không có phép so sánh), vì cả hai đều thực hiện `n*(n-1)/2` phép so sánh.

## 7. Bộ nhớ phụ

Sau sửa, `working = prices[:]` chép toàn bộ list nên bộ nhớ phụ là `O(n)` theo số món. Có thể giữ list gốc mà không chép cả list bằng heap kích thước `k`: duyệt từng phần tử, giữ `k` phần tử nhỏ nhất trong heap, rồi sắp thứ tự heap để trả kết quả. Cách này dùng `O(k)` bộ nhớ phụ, nhưng thay đổi độ phức tạp thời gian thành `O(n log k)`.

## 8. Bộ dữ liệu thử

Các dữ liệu dưới đây đã được tự chạy bằng hàm sau khi sửa.

| Dữ liệu                       | Kết quả mong đợi    | Kết quả thật        |
| ----------------------------- | ------------------- | ------------------- |
| `[]`, `k = 3`                 | `[]`                | `[]`                |
| `[3, 1, 2]`, `k = 0`          | `[]`                | `[]`                |
| `[3, 1, 2]`, `k = -2`         | `[]`                | `[]`                |
| `[120, 80, 95, 60]`, `k = 10` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| `[4, 1, 3, 1, 2, 1]`, `k = 3` | `[1, 1, 1]`         | `[1, 1, 1]`         |
