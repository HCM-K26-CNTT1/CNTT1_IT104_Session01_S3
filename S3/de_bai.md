## S3. Bảng chi tiêu chung của phòng trọ

- Mức: Sáng tạo (nâng cao, bắt buộc khi được giao)
- Mức AI: AI-0
- Kiến thức: ba phần của bảng, gộp ô đúng với dữ liệu, đếm số cột từng hàng (Lesson 04)

**Bối cảnh.** Phòng trọ ba người của bạn góp quỹ chung cho điện, nước, mạng, gạo. Cuối tháng nào cũng cãi nhau vì bảng chi tiêu ghi trong tin nhắn bị lệch cột, không ai chắc tổng là bao nhiêu và ai đã ứng tiền. Cả phòng thống nhất: mỗi tháng một trang, một bảng, đọc trên điện thoại vẫn rõ.

**Giao diện tham khảo.** Đây là một phương án đạt yêu cầu, để bạn hình dung mức độ cần làm. Không bắt làm giống: bạn tự viết nội dung và tự thiết kế; chép lại nội dung trong ảnh thì không được tính. Chấm theo ràng buộc và bảng tiêu chí.

![Giao diện tham khảo S3 ở 390 px](mau/tham_khao_390.png)

![Giao diện tham khảo S3 ở 1280 px](mau/tham_khao_1280.png)

Sơ đồ ô của bảng trong phương án tham khảo (viền và nền vàng chỉ để nhìn ô; bài nộp không có viền):

![Sơ đồ ô của bảng tham khảo S3](mau/so_do_o.png)


**Yêu cầu.** Tự đặt số liệu một tháng (hư cấu), tự thiết kế bảng. Trước khi viết mã, vẽ lưới ô vào `thiet_ke.md`, ghi số cột mỗi hàng chiếm. Ràng buộc tối thiểu:

- Trang HTML chuẩn của môn; một `h1`; ngoài bảng có một danh sách ngắn ghi quy ước góp quỹ.
- Bảng đủ đầu bảng, thân bảng, chân bảng: ít nhất 3 cột, 4 hàng khoản chi; chân bảng ghi tổng, cộng đúng.
- Ít nhất một ô gộp xuất phát từ dữ liệu (ví dụ một người ứng hai khoản liền nhau); không gộp cho đủ.
- Mọi hàng chiếm cùng số cột.

Tệp phát: `S3.zip` (link sẽ gắn trên LMS).

**Đầu vào.** Không có mã khởi đầu. Gói tệp phát có khung `thiet_ke.md` để điền, ảnh tham khảo trong `mau/`.

**Đầu ra.** `index.html`, `thiet_ke.md` (lưới ô, bảng tự kiểm ít nhất 4 dòng). Ví dụ một dòng tự kiểm:

| Điều cần kiểm | Công cụ | Kết quả |
|---|---|---|
| Cố ý thêm thừa một ô ở hàng bị ô gộp trải xuống | Trình kiểm W3C | 1 cảnh báo về số cột; đã xóa ô thừa |

**Cách chấm.** Theo bảng tiêu chí chấm của bài (100 điểm, năm tiêu chí; xem mục tiêu chí chấm trên trang bài tập); giảng viên chạy thêm bộ kiểm cấu trúc không công bố.
