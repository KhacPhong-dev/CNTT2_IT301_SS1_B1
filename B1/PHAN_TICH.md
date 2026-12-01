PHÂN TÍCH LỖI HÀM find_order
1. Điều kiện vòng lặp
Với danh sách hôm nay có 4 đơn, điều kiện i < len(orders) - 1 tương đương i < 3. Vì vậy, i chỉ nhận các giá trị 0, 1, 2. Đơn ở vị trí 3 (DH1004) không bao giờ được xét.

2. Phân tích vòng lặp vô hạn khi tìm DH0903
Danh sách tuần trước:

Vị trí	Mã đơn	Trạng thái
0	DH0901	Đã giao
1	DH0902	Đã hủy
2	DH0903	Đang giao
Bảng chạy tay:

Lượt	i	checked	Đơn đang xét	Diễn biến
1	0	1	DH0901	Không khớp; i tăng lên 1
2	1	1	DH0902	Gặp đơn hủy; continue bỏ qua i += 1
3	1	1	DH0902	Lặp lại, i vẫn bằng 1
4	1	1	DH0902	Lặp lại, i vẫn bằng 1
...	1	1	DH0902	Tiếp tục vô hạn
Từ lượt thứ 2, i không còn thay đổi. Lệnh continue chuyển ngay về đầu vòng lặp, bỏ qua lệnh i += 1. Vì thế điều kiện i < len(orders) - 1 luôn đúng và vòng lặp không dừng.

3. Dòng lệnh gây lỗi và cách sửa
Dòng gây lỗi là:

continue
Khi gặp đơn đã hủy, lệnh này bỏ qua phần còn lại của lượt lặp, bao gồm i += 1.

Cách sửa: không dùng continue; kiểm tra trạng thái và mã đơn trong một điều kiện, sau đó luôn tăng i ở cuối lượt:

while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
return None, checked
4. Đơn đã hủy có được tính vào checked không?
Trong mã cũ, không. Lệnh continue được thực hiện trước checked += 1, nên đơn hủy không được cộng vào bộ đếm.

Theo quy tắc đề bài, mỗi đơn được đọc đều phải tính là 1, kể cả đơn đã hủy. Vì vậy, bản sửa tăng checked ngay khi đọc mỗi đơn.

5. Kết quả khi tra DH0902
Kết quả đúng là:

(None, 3)
DH0902 ở vị trí 1 đã bị hủy nên không được trả về vị trí 1. Hàm tiếp tục duyệt để xác định không có đơn hợp lệ nào mang mã đó; do đó cả 3 đơn đều được xét.

6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Với khách có n đơn:

Tốt nhất: 1 đơn, khi mã cần tìm nằm ở vị trí đầu tiên và đơn đó không bị hủy.
Xấu nhất: n đơn, khi không có đơn hợp lệ mang mã cần tìm (bao gồm trường hợp mã chỉ xuất hiện ở đơn đã hủy), hoặc đơn hợp lệ cần tìm nằm cuối danh sách.
7. Ba bộ dữ liệu kiểm thử
Bộ 1 – Mã có trong danh sách
orders = [
    {"code": "DH1001", "status": "Đang giao"},
    {"code": "DH1002", "status": "Đã giao"}
]
code = "DH1002"
Kết quả mong đợi: (1, 2).

Bộ 2 – Mã không có trong danh sách
orders = [
    {"code": "DH1001", "status": "Đang giao"},
    {"code": "DH1002", "status": "Đã giao"}
]
code = "DH9999"
Kết quả mong đợi: (None, 2).

Bộ 3 – Danh sách rỗng
orders = []
code = "DH1001"
Kết quả mong đợi: (None, 0).
