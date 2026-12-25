# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Với `keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]` (`len(keys) = 7`):

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `"KH03"` | 7 | `keys[3] == "KH03"` → `return 3` ngay |

- **Kết quả mã hiện tại trả về:** `3` (đơn cuối của `"KH03"`, tức `"GH10088"`).
- **Kết quả đúng phải là:** `1` (đơn đầu tiên của `"KH03"`, tức `"GH10047"`).

## 2. Lỗi làm thiếu đơn

- **Dòng gây lỗi:** dòng 8–9 (`if keys[mid] == target:` và `return mid`), đi kèm dòng 10 chỉ dùng dấu `>` thay vì `>=`.
- **Trái với bước nào của giải thuật:** trái với **bước B3** trong đặc tả (*không có nhánh dừng khi bằng nhau; nếu `keys[mid] >= target` thì ghi `ket_qua = mid` rồi tìm tiếp bên trái bằng `hi = mid - 1`*). Do gặp `"KH03"` ở chỉ số `3` là dừng luôn, hàm bỏ sót hai đơn đầu ở chỉ số `1` (`GH10047`) và `2` (`GH10052`).
- **Vì sao tra `"KH01"` vẫn đúng:** khách `"KH01"` chỉ có **một đơn duy nhất** (ở chỉ số `0`), không có đơn trùng phía bên trái. Chạy tay: vòng 1 (`0..6, mid = 3`, `"KH03" > "KH01"` → `ket_qua = 3, hi = 2`); vòng 2 (`0..2, mid = 1`, `"KH03" > "KH01"` → `ket_qua = 1, hi = 0`); vòng 3 (`0..0, mid = 0`, `"KH01" == "KH01"` → `return 0`). Vị trí dừng sớm tình cờ trùng đúng với vị trí đầu tiên.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Trước khi vào vòng `while`, `insert_position(keys, "KH07")` trả về `5` (vòng 1: `0..6, mid = 3`, `"KH03" < "KH07"` → `lo = 4`; vòng 2: `4..6, mid = 5`, `"KH07" == "KH07"` → `return 5`). Với `len(keys) = 7` (chỉ số hợp lệ từ `0` đến `6`):

- **Vòng `while` 1:** `i = 5`, `keys[5] = "KH07"` (`== "KH07"` đúng) → thêm `"GH10160"`, tăng `i = 6`.
- **Vòng `while` 2:** `i = 6`, `keys[6] = "KH07"` (`== "KH07"` đúng) → thêm `"GH10194"`, tăng `i = 7`.
- **Vòng `while` 3:** `i = 7`, đọc `keys[7]` → **gây lỗi `IndexError: list index out of range`** (vì list chỉ có chỉ số `0..6`).

## 4. Lỗi IndexError và điều kiện while đúng

- **Vì sao lỗi `IndexError` chỉ xảy ra với khách có đơn ở cuối list (trong kịch bản đề):** với khách ở giữa hoặc đầu (`"KH01"`, `"KH03"`), sau đơn cuối của họ luôn còn đơn của khách khác (`"KH03"`, `"KH05"`), nên vòng `while` gặp `keys[i] != customer` và dừng trước khi `i` chạm `len(keys)`. Với `"KH04"` (không có đơn nhưng nhỏ hơn `"KH05"`), `insert_position` trả `4` (`keys[4] = "KH05" != "KH04"`), nên cũng dừng ngay từ đầu. Riêng `"KH07"` ở cuối list, sau khi lấy hết đơn thì `i` tăng lên bằng `7 == len(keys)` rồi vẫn cố đọc `keys[7]`. *(Lưu ý: list rỗng hoặc mã khách lớn hơn mọi mã như `"KH99"` cũng trả `i = len(keys)` và gây cùng lỗi `IndexError`.)*
- **Điều kiện `while` đúng:**

```python
while i < len(keys) and keys[i] == customer:
```

- **Vì sao thứ tự hai vế quan trọng:** Python đánh giá toán tử `and` theo kiểu **ngắn mạch (short-circuit)** từ trái sang phải. Khi đặt `i < len(keys)` ở vế trái, nếu `i == len(keys)` thì vế trái `False` và Python dừng ngay mà **không** thực hiện vế phải `keys[i] == customer`, tránh được `IndexError`. Nếu đảo ngược thành `keys[i] == customer and i < len(keys)`, chương trình vẫn truy cập `keys[i]` trước nên vẫn bị lỗi vượt biên.

## 5. Chạy tay bản đã sửa

`insert_position(keys, "KH03")` trên `keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]`:

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---|---|---|---|---|---|
| 1 | 0 | 6 | 3 | `"KH03"` | 7 → 3 | `"KH03" >= "KH03"` → ghi `ket_qua = 3`, `hi = 2` |
| 2 | 0 | 2 | 1 | `"KH03"` | 3 → 1 | `"KH03" >= "KH03"` → ghi `ket_qua = 1`, `hi = 0` |
| 3 | 0 | 0 | 0 | `"KH01"` | 1 | `"KH01" < "KH03"` → `lo = 1` |

Kết thúc vòng lặp do `lo = 1 > hi = 0`, trả về `ket_qua = 1`. Khi đó `orders_of` đi sang phải từ `i = 1` đến `i = 3` (`"KH03"`) rồi gặp `keys[4] = "KH05"` nên dừng, thu đúng `['GH10047', 'GH10052', 'GH10088']`.

## 6. Số bước của orders_of

Gọi `n = len(orders)` và `k` là số đơn của khách đang tra:

- **Riêng phần tìm và gom đơn (khi đã có `keys`):** `insert_position` tốn `O(log n)` bước, vòng `while` đi qua đúng `k` đơn của khách và dừng ở phần tử khác đầu tiên nên tốn `O(k)` bước → tổng cộng **`O(log n + k)`** bước. So với duyệt cả list `O(n)`, cách này nhanh hơn rõ rệt khi `n` lớn và `k` nhỏ.
- **Tính cả dòng tạo `keys` trong hàm hiện tại:** câu lệnh `keys = [o[0] for o in orders]` duyệt qua toàn bộ `n` đơn để tách mã khách nên tốn `O(n)`. Vì vậy, mỗi lần gọi lẻ `orders_of(orders, customer)` như mã hiện tại có tổng chi phí **`O(n + log n + k) = O(n)`**, cùng bậc với duyệt cả list; muốn thật sự hưởng lợi `O(log n + k)` cho nhiều lần tra, cần dựng sẵn `keys` một lần bên ngoài hoặc tìm nhị phân trực tiếp trên `orders[mid][0]`.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Không cần vòng `while` đi sang phải từng đơn; dùng hai lần tìm nhị phân biên trái và biên phải (tương đương `bisect_left` và `bisect_right`):

1. **Lần 1 (biên trái — `left`):** gọi `insert_position(keys, customer)`, tìm chỉ số nhỏ nhất `i` có `keys[i] >= customer`.
2. **Lần 2 (biên phải — `right`):** viết thêm biến thể `upper_bound(keys, customer)` giống hệt `insert_position` nhưng đổi điều kiện `keys[mid] >= target` thành **`keys[mid] > target`**, tìm chỉ số nhỏ nhất `i` có `keys[i] > customer`.

**Công thức:**

```text
so_don = right - left
```

Cách này chỉ tốn **`O(log n)`** (không phụ thuộc vào `k`); nếu khách không có đơn thì `left == right` nên hiệu bằng `0`. Ví dụ với dữ liệu đề: `"KH03"` có `left = 1, right = 4` → `4 - 1 = 3` đơn; `"KH07"` có `left = 5, right = 7` → `7 - 5 = 2` đơn; `"KH04"` có `left = 4, right = 4` → `0` đơn.

## 8. Bộ dữ liệu thử

*(Với `orders` gồm 7 đơn mẫu của đề khi không ghi `orders = []`.)*

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: `orders = []`, `customer = "KH01"` | `[]` | `[]` |
| Khách nhỏ hơn mọi mã: `orders`, `customer = "KH00"` | `[]` | `[]` |
| Khách lớn hơn mọi mã: `orders`, `customer = "KH99"` | `[]` | `[]` |
| Khách nhiều đơn ở giữa: `orders`, `customer = "KH03"` | `['GH10047', 'GH10052', 'GH10088']` | `['GH10047', 'GH10052', 'GH10088']` |
| Khách nhiều đơn ở cuối: `orders`, `customer = "KH07"` | `['GH10160', 'GH10194']` | `['GH10160', 'GH10194']` |