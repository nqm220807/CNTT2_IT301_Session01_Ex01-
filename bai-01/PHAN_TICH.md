# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
Với danh sách 4 đơn thì len(orders) - 1 = 3 nên i chỉ chạy các giá trị 0, 1, 2. Đơn ở vị trí cuối là DH1004 (vị trí 3) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | DH0901 (Đã giao) | Không khớp, tăng checked và i lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp continue nên không tăng checked và i |
| 3 | 1 | 1 | DH0902 (Đã hủy) | Vẫn xét lại DH0902, i không đổi |

Vì sao vòng lặp không dừng: Từ lượt 2 trở đi giá trị của i không thay đổi nữa và cứ bằng 1 mãi. Do đơn DH0902 có trạng thái Đã hủy nên lệnh continue bỏ qua i += 1, làm điều kiện i < 2 luôn đúng nên vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh làm bỏ qua i += 1 là continue trong nhánh if orders[i]["status"] == "Đã hủy".

Viết lại thân vòng lặp:
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1

## 4. Đơn đã hủy có được cộng vào checked không
Trong code hiện tại đơn đã hủy không được cộng vào checked vì dòng kiểm tra Đã hủy và continue đứng trước dòng checked += 1.

## 5. Tra mã DH0902 phải trả về gì
Tra mã DH0902 phải trả về (None, 3). Không được trả về vị trí 1 vì đơn này có trạng thái Đã hủy nên theo quy định coi như không có, hàm duyệt qua hết 3 đơn nên số đơn đã xét là 3.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Khi khách có n đơn, trường hợp tốt nhất xét 1 đơn (đơn cần tìm nằm ngay vị trí đầu tiên và không bị hủy). Trường hợp xấu nhất xét n đơn, xảy ra khi đơn cần tìm nằm ở cuối danh sách, mã không tồn tại hoặc mã thuộc về đơn đã hủy.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | today, DH1004 | (3, 4) | (3, 4) |
| Mã không có | today, DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | [], DH1001 | (None, 0) | (None, 0) |
