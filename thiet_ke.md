# Kế hoạch trang (điền trước khi viết mã)

## Dàn ý

- Tiêu đề lớn nhất: Chi tiêu phòng 204 tháng 11
  - Mục lớn 1: Chi tiêu
  - Mục lớn 2: Quy ước

## Lưới ô: Bảng chi tiêu

Ghi chữ của từng ô; ô gộp ghi rõ rộng mấy cột hoặc cao mấy hàng.

| Cột 1 | Cột 2 | Cột 3 | Số cột |
|---|---|---|---|
| Khoản | Tiền | Người ứng | 3 |
| Điện | 360.000 đ | Khánh | 3 |
| Nước | 120.000 đ | Hùng | 3 |
| Mạng | 210.000 đ | Duy (cao 2 hàng) | 3 |
| Gạo | 270.000 đ | (ô Duy) | 3 |
| Tổng | 960.000 đ (rộng 2 cột) | (gộp vào ô trước) | 3 |

## Bảng tự kiểm (ít nhất 4 dòng)

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Đủ `thead`, `tbody`, `tfoot`, 3 cột/hàng | Thẻ Elements | Đạt |
| Không lỗi, không cảnh báo ô gộp | W3C Validator | 0 lỗi, 0 cảnh báo |
| Xem ở 390 px không tràn ngang | DevTools (390 px) | Đạt |
| Tổng cộng đúng 4 khoản chi | Tự tính lại | 360+120+210+270 = 960 |
