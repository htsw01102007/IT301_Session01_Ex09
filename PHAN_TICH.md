# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | `text: str` — chuỗi thời điểm đặt hàng | `int` từ `0` đến `23` (giờ đặt) | Thừa khoảng trắng hai đầu (`" 09:05 "`): vẫn trả về `9`. Sai độ dài, thiếu số `0` đầu (`"9:05"`), không phải số, giờ `> 23` hoặc phút `> 59`: trả về `None`. |
| `count_by_hour(times)` | `times: list[str]` — danh sách chuỗi thời điểm | `tuple[list[int], int]` gồm list 24 số đếm theo giờ `0..23` và số dòng lỗi | Dòng lỗi được bỏ qua khi cộng ô đếm và tăng biến đếm lỗi. Danh sách rỗng trả về `([0]*24, 0)`. |
| `peak_hour_message(times)` | `times: list[str]` — danh sách chuỗi thời điểm | `str` dạng `"Giờ cao điểm: HH:00 - HH:59 (X đơn). Bỏ qua Y dòng lỗi."` | Nhiều giờ bằng nhau: chọn giờ sớm hơn. Giờ `< 10`: thêm `0` ở đầu (`00`, `08`). Rỗng hoặc toàn dòng lỗi: `"Chưa có đơn hàng hợp lệ. Bỏ qua Y dòng lỗi."` |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

- Một ngày chỉ có đúng 24 khung giờ (`0` đến `23`), và bài toán chỉ cần **tổng số đơn của mỗi giờ** chứ không cần biết chi tiết phút hay thứ tự từng đơn. Vì vậy chỉ cần tăng trực tiếp ô `counts[hour]` khi đọc từng dòng.
- Các ô khác `0` sau danh sách mẫu (8 đơn hợp lệ, 3 dòng lỗi `"24:10"`, `"07:60"`, `"9:05"`):

| Giờ | Số đơn |
|---|---|
| 9 | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour

1. Dùng `text.strip()` xóa khoảng trắng ở hai đầu.
2. Kiểm tra độ dài đúng bằng `5` và ký tự thứ 3 (`cleaned[2]`) là dấu `':'`.
3. Kiểm tra 2 ký tự đầu (`cleaned[:2]`) và 2 ký tự cuối (`cleaned[3:]`) đều là chữ số (`isdigit()`).
4. Đổi sang `int` và kiểm tra `0 <= hour <= 23`, `0 <= minute <= 59`.

**Lý do phải kiểm tra độ dài và dấu `:` trước `int()`:** Tránh cắt sai vị trí chuỗi (như `"123:4"` hay `"9:05"`) và tránh lỗi `ValueError` làm dừng chương trình khi chuỗi chứa chữ cái hoặc ký tự lạ (`"ab:cd"`, `""`).

## 4. Mã giả của peak_hour_message

```text
Hàm peak_hour_message(times):
    counts, invalid_count = count_by_hour(times)
    peak_hour = 0
    max_orders = counts[0]

    Cho hour chạy từ 1 đến 23:
        Nếu counts[hour] > max_orders:      # Dùng dấu > (không dùng >=) để khi bằng nhau vẫn giữ giờ sớm hơn
            max_orders = counts[hour]
            peak_hour = hour

    Nếu max_orders == 0:
        Trả về "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    Định dạng HH = peak_hour đủ 2 chữ số (thêm 0 ở đầu nếu < 10)
    Trả về "Giờ cao điểm: {HH}:00 - {HH}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."
```

## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | `O(1)` | `O(1)` |
| `count_by_hour` | `O(n)` | `O(1)` |
| `peak_hour_message` | `O(n)` | `O(1)` |

*(Ghi chú: 24 ô đếm có kích thước cố định không đổi khi `n` tăng lên hàng trăm nghìn đơn, nên bộ nhớ phụ là `O(1)`.)*

**So với cách lưu tất cả các giờ rồi sắp xếp:** Lưu vào list rồi sắp xếp tốn **`O(n log n)` thời gian** và **`O(n)` bộ nhớ phụ**, trong khi cách dùng 24 ô đếm nhanh hơn (**`O(n)`**) và gần như không tốn thêm bộ nhớ (**`O(1)`**).

## 6. Thêm khung giờ vắng nhất

- **Cần thêm:** Sau khi có mảng `counts` 24 ô, duyệt `hour` từ `0` đến `23`, chỉ xét các ô có `counts[hour] >= 1` và tìm giá trị nhỏ nhất (dùng dấu `<` nghiêm ngặt để ưu tiên giờ sớm hơn khi bằng nhau).
- **Độ phức tạp:** **Không đổi** — chỉ duyệt thêm 24 ô cố định (`O(1)`), nên tổng thể vẫn là thời gian `O(n)` và bộ nhớ phụ `O(1)`.
