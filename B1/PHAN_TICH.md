# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Danh sách hôm nay có 4 đơn nên `len(orders) = 4`, điều kiện `i < len(orders) - 1` trở thành `i < 3`. Khi chạy từ đầu mà chưa gặp mã khớp, `i` chỉ lần lượt nhận các giá trị `0`, `1`, `2`.

Đơn nằm cuối danh sách ở vị trí `i = 3` (mã `DH1004`) không bao giờ được xét tới.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` gồm 3 đơn (`len(week) - 1 = 2`), ban đầu `i = 0`, `checked = 0`. Giá trị sau mỗi lượt lặp:

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 (đầu lượt là 0) | 1 | `DH0901` (`Đã giao`) | Không bị hủy, mã khác `DH0903`, tăng `i` lên 1 |
| 2 | 1 | 1 | `DH0902` (`Đã hủy`) | Gặp trạng thái `"Đã hủy"` nên chạy `continue` quay lại đầu vòng lặp |
| 3 | 1 | 1 | `DH0902` (`Đã hủy`) | Vẫn xét `week[1]`, lại dính `continue` |
| 4 | 1 | 1 | `DH0902` (`Đã hủy`) | Lặp lại y hệt lượt 2 và 3 |

Từ lượt 2 trở đi, giá trị của `i` đứng yên ở `1`, không còn thay đổi.

Vì sao vòng lặp không dừng: Tại `i = 1`, điều kiện `i < 2` luôn đúng. Mỗi lượt vào thân vòng lặp, chương trình đọc lại đơn `DH0902` có trạng thái `"Đã hủy"` rồi nhảy ngược lên đầu `while` do lệnh `continue`, không bao giờ đi xuống được dòng `i += 1` ở cuối để vượt qua vị trí `1`.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh `continue` đặt bên trong `if orders[i]["status"] == "Đã hủy":` làm chương trình bỏ qua toàn bộ phần thân phía dưới của lượt hiện tại, bao gồm cả `checked += 1` lẫn `i += 1`.

Cách viết lại thân vòng lặp (bỏ `continue`, tăng `checked` ngay khi đọc đơn và chỉ so khớp mã nếu đơn chưa bị hủy để mọi lượt không `return` đều chạy tới `i += 1`):

```python
while i < n:
    order = orders[i]
    checked += 1
    if order["status"] != "Đã hủy":
        if order["code"] == code:
            return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Trong mã cũ, đơn đã hủy không được cộng vào `checked`. Nguyên nhân là lệnh `checked += 1` được viết sau khối `if orders[i]["status"] == "Đã hủy": continue`, nên hễ gặp đơn hủy là chương trình quay lên lượt mới trước khi kịp cộng biến đếm.

## 5. Tra mã DH0902 phải trả về gì

Tra mã `DH0902` trên danh sách `week` phải trả về `(None, 3)`.

Không được trả về vị trí `1` vì quy tắc nghiệp vụ quy định đơn `"Đã hủy"` coi như không có. Khi đi qua vị trí `1`, hàm phải bỏ qua đơn này và xét tiếp đơn cuối cùng (tổng cộng đọc qua cả 3 đơn), hết danh sách vẫn không có đơn hợp lệ nào khớp mã nên kết quả vị trí phải là `None`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có `n` đơn (`n >= 1`):
- Trường hợp tốt nhất: xét `1` đơn (đơn cần tìm nằm ngay đầu danh sách ở `i = 0` và có trạng thái khác `"Đã hủy"`). Nếu danh sách rỗng (`n = 0`) thì xét `0` đơn.
- Trường hợp xấu nhất: phải xét đủ `n` đơn.

Trường hợp xấu nhất xảy ra khi đơn cần tìm nằm ở vị trí cuối cùng (`i = n - 1`), hoặc mã đơn không có trong danh sách, hoặc mã đó có trong danh sách nhưng chỉ thuộc về đơn mang trạng thái `"Đã hủy"` nên bị bỏ qua tới hết danh sách.

## 7. Ba bộ dữ liệu thử

Dùng danh sách mẫu `ds = [{"code": "VN241105", "status": "Đã hủy"}, {"code": "VN241108", "status": "Chờ lấy hàng"}, {"code": "VN241112", "status": "Đã giao"}]`:

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(ds, "VN241112")` (đơn cuối, đứng sau 1 đơn đã hủy) | `(2, 3)` | `(2, 3)` |
| Mã không có | `find_order(ds, "VN249999")` | `(None, 3)` | `(None, 3)` |
| Danh sách rỗng | `find_order([], "VN241108")` | `(None, 0)` | `(None, 0)` |
