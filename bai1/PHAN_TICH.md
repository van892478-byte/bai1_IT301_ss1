# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Danh sách hôm nay có 4 đơn nên len(orders) - 1 = 3. Điều kiện i < 3 chỉ cho i chạy các giá trị 0, 1, 2.
Đơn không bao giờ được xét là đơn cuối cùng ở vị trí 3, tức là đơn DH1004.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 | khác mã, tăng checked lên 1 và i lên 1 |
| 2 | 1 | 1 | DH0902 | đơn đã hủy nên gặp continue, bỏ qua checked và i |
| 3 | 1 | 1 | DH0902 | lặp lại như lượt 2, i vẫn là 1 |

Từ lượt 2 trở đi giá trị của i không còn thay đổi nữa (cứ ở mãi 1).
Vì sao vòng lặp không dừng: khi gặp đơn DH0902 có trạng thái "Đã hủy" ở i = 1, lệnh continue nhảy về đầu vòng while nên bỏ qua luôn i += 1. Biến i cứ bằng 1 mãi nên điều kiện i < 2 luôn đúng, vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh làm bỏ qua i += 1 là dòng continue trong if orders[i]["status"] == "Đã hủy":.

Viết lại phần thân vòng lặp:
```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không. Vì trong code cũ, đoạn kiểm tra đơn "Đã hủy" rồi continue nằm trước dòng checked += 1 nên đơn đã hủy không được cộng vào checked.

## 5. Tra mã DH0902 phải trả về gì

Tra mã DH0902 phải trả về (None, 3).
Không được trả về vị trí 1 vì theo đề bài đơn "Đã hủy" coi như không có, nên phải bỏ qua và duyệt hết cả 3 đơn trong danh sách rồi trả về None.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với danh sách có n đơn:
- Tốt nhất: xét 1 đơn (khi đơn cần tìm nằm ngay vị trí đầu và chưa bị hủy; danh sách rỗng thì 0 đơn).
- Xấu nhất: xét n đơn. Xảy ra khi đơn cần tìm ở cuối danh sách, mã không có trong danh sách, hoặc mã đó là của đơn đã hủy.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | week, mã DH0903 | (2, 3) | (2, 3) |
| Mã không có | today, mã DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | [], mã DH1001 | (None, 0) | (None, 0) |
