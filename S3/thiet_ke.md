# Kế hoạch trang

## Dàn ý

- Tiêu đề lớn nhất: Bảng chi tiêu phòng trọ - Tháng 12/2026
  - Mục lớn 1: Quy ước góp quỹ
  - Mục lớn 2: Chi tiết các khoản chi
    - Bảng chi tiêu gồm ngày, khoản chi, người ứng và số tiền
    - Chân bảng ghi tổng chi, tổng quỹ và quỹ còn lại
  - Mục lớn 3: Thông tin quản lý quỹ

## Lưới ô: Bảng chi tiêu

Bảng có 4 cột:
- Cột 1: Ngày
- Cột 2: Khoản chi
- Cột 3: Người ứng
- Cột 4: Số tiền

| Cột 1 | Cột 2 | Cột 3 | Cột 4 | Số cột hàng chiếm |
|---|---|---|---|---|
| Ngày | Khoản chi | Người ứng | Số tiền | 4 |
| 02/12 | Tiền điện | An (gộp dọc 2 hàng) | 450.000 | 4 |
| 05/12 | Tiền nước | Ô thuộc An ở hàng trên | 120.000 | 4 |
| 08/12 | Tiền Internet | Bình | 180.000 | 4 |
| 12/12 | Mua gạo | Chi | 250.000 | 4 |
| 18/12 | Nước uống | An | 90.000 | 4 |
| 22/12 | Đồ vệ sinh | Bình | 110.000 | 4 |
| Tổng chi tiêu | colspan="3" | colspan="3" | 1.200.000 | 4 |
| Tổng quỹ đóng góp | colspan="3" | colspan="3" | 1.500.000 | 4 |
| Quỹ còn lại | colspan="3" | colspan="3" | 300.000 | 4 |

### Kiểm tra phép tính

- Tổng chi: 450.000 + 120.000 + 180.000 + 250.000 + 90.000 + 110.000 = 1.200.000 đồng.
- Tổng quỹ: 500.000 × 3 = 1.500.000 đồng.
- Quỹ còn lại: 1.500.000 - 1.200.000 = 300.000 đồng.

## Bảng tự kiểm

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| HTML có đầy đủ cấu trúc chuẩn | W3C HTML Validator | Không có lỗi |
| Chỉ có một thẻ h1 | VS Code | Đạt |
| Bảng có thead, tbody và tfoot | VS Code | Đạt |
| Các hàng đều chiếm đủ 4 cột | Kiểm tra cấu trúc bảng | Đạt |
| Ô An gộp dọc đúng 2 hàng | Trình duyệt | Đạt |
| Tổng chi tiêu cộng đúng | Máy tính | 1.200.000 đồng |
| Bảng đọc được trên điện thoại | Trình duyệt ở 390px | Đạt |