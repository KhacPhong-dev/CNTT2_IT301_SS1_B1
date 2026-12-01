# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Với danh sách 4 đơn thì `len(orders) = 4`, nên điều kiện `i < len(orders) - 1` thành `i < 3`. Biến `i` chỉ chạy qua các giá trị 0, 1, 2.

Đơn cuối danh sách ở vị trí i = 3 (đơn DH1004) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

Ban đầu i = 0, checked = 0. Kết quả sau từng lượt lặp trên danh sách `week`:

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 (Đã giao) | Xét week[0], khác mã DH0903 nên tăng i lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Xét week[1], gặp đơn hủy nên dính continue |
| 3 | 1 | 1 | DH0902 (Đã hủy) | Vẫn ở week[1], lại gặp continue quay lên đầu vòng lặp |
| 4 | 1 | 1 | DH0902 (Đã hủy) | Lặp lại giống hệt lượt 2 và 3 |

Từ lượt 2 trở đi, giá trị của i giữ nguyên bằng 1 không đổi nữa.

Vì sao vòng lặp không dừng: Khi gặp đơn DH0902 bị hủy ở vị trí i = 1, lệnh `continue` làm vòng lặp quay thẳng lên kiểm tra điều kiện `while` mà bỏ qua dòng `i += 1` ở dưới. Vì i cứ bằng 1 mãi (luôn nhỏ hơn `len(orders) - 1` là 2) nên vòng lặp chạy mãi không thoát được.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh `continue` trong nhánh `if orders[i]["status"] == "Đã hủy":` làm vòng lặp nhảy sang lượt mới ngay và bỏ qua lệnh `i += 1` phía dưới.

Viết lại thân vòng lặp để lượt nào i cũng tăng:

```python
while i < len(orders):
    order = orders[i]
    checked += 1
    if order["status"] != "Đã hủy":
        if order["code"] == code:
            return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không được cộng. Do dòng `checked += 1` đặt ở sau khối `if` kiểm tra `"Đã hủy"`, nên lúc gặp đơn hủy chương trình đã `continue` luôn mà chưa cộng `checked`.

## 5. Tra mã DH0902 phải trả về gì

Phải trả về `(None, 3)`.

Không trả về vị trí 1 được vì DH0902 có trạng thái `"Đã hủy"`, theo đề bài thì đơn hủy coi như không có. Lúc duyệt qua vị trí 1 hàm bỏ qua đơn này và đi tiếp tới hết 3 đơn trong danh sách, không tìm thấy đơn hợp lệ nào khớp mã nên kết quả trả về `None`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi khách có n đơn (với n >= 1):
- Tốt nhất: xét 1 đơn (đơn cần tìm nằm ngay đầu danh sách và chưa bị hủy). Nếu danh sách rỗng (n = 0) thì số đơn đã xét là 0.
- Xấu nhất: xét hết n đơn.

Trường hợp xấu nhất xảy ra lúc đơn cần tìm nằm ở cuối danh sách, hoặc tra một mã không có trong danh sách (kể cả tra trúng mã của đơn đã hủy, vì đơn đó bị bỏ qua nên hàm vẫn phải chạy tiếp đến hết n đơn).

## 7. Ba bộ dữ liệu thử

Cho danh sách `ds = [{"code": "VN241105", "status": "Đã hủy"}, {"code": "VN241108", "status": "Chờ lấy hàng"}, {"code": "VN241112", "status": "Đã giao"}]`:

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(ds, "VN241112")` | `(2, 3)` | `(2, 3)` |
| Mã không có | `find_order(ds, "VN249999")` | `(None, 3)` | `(None, 3)` |
| Danh sách rỗng | `find_order([], "VN241108")` | `(None, 0)` | `(None, 0)` |
