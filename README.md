# Trình định dạng văn bản – Mẫu nền Tân Phú

Ứng dụng web chạy ngay trong trình duyệt: tải file Word (`.docx`) lên, toàn bộ nội dung được giữ
nguyên nhưng trình bày lại chữ cho gọn đẹp, đặt trên nền mẫu của trường (logo, chân trang, tông
màu xanh), chia trang A4 tự động và in / lưu thành PDF.

## Cách dùng

1. Mở `index.html` bằng Chrome hoặc Edge (nhấp đúp là được, không cần cài đặt).
2. Bấm **Chọn file Word (.docx)** hoặc kéo thả file vào.
3. Chọn **font nội dung**, **font tiêu đề**, cỡ chữ, giãn dòng và các tuỳ chọn trình bày.
4. Bấm **In / Lưu thành PDF** → chọn “Lưu dưới dạng PDF”, khổ A4, lề *Không có*, bật *Đồ hoạ nền*.

File được xử lý hoàn toàn trên máy, không tải lên đâu. Cần mạng để tải font Google
(nếu không có mạng, chữ dùng font dự phòng của máy).

## Ứng dụng làm gì với file Word

- **Bỏ** đầu trang (header), chân trang (footer) của file Word, cùng các thông tin trùng với nền
  dán trong thân bài: logo, tên trường ở đầu, địa chỉ / hotline / website / fanpage, số trang gõ tay.
- **Giữ đúng số thứ tự tự động** của Word (I., II., 1., 2., a), b), 1.1.…) bằng cách chuyển thành chữ.
- Hai kiểu trình bày:
  - *Hiện đại – theo mẫu biểu phí*: Be Vietnam Pro 11 pt, tiêu đề xanh navy.
  - *Đúng thể thức văn bản hành chính (NĐ 30/2020/NĐ-CP)*: Times New Roman 13 pt, lề trái 30 mm,
    phải 18 mm, thụt đầu dòng 1,27 cm, cách đoạn 6 pt, căn đều, chữ đen; khối quốc hiệu – tiêu ngữ,
    tên cơ quan, số ký hiệu, địa danh ngày tháng, tên loại & trích yếu, nơi nhận, chức vụ và người ký
    được trình bày theo thể thức; số trang ở giữa lề trên từ trang 2.

- Giữ: tiêu đề, đoạn văn, in đậm / nghiêng / gạch chân, danh sách gạch đầu dòng & đánh số,
  bảng (kể cả ô gộp), hình ảnh, liên kết, căn giữa / căn phải.
- Chỉnh lại: một kiểu chữ thống nhất, cỡ chữ & khoảng cách đều, tiêu đề màu xanh navy của mẫu,
  bảng có hàng tiêu đề nền navy, số căn giữa, bỏ khoảng trắng / dòng trống thừa, sửa khoảng trắng
  quanh dấu câu.
- Tự chia trang A4: bảng dài được tách và lặp lại hàng tiêu đề, tiêu đề không bị bỏ lại cuối trang.

## Cấu trúc

- `index.html` – toàn bộ ứng dụng
- `assets/letterhead.jpg` – nền trang (300 dpi) tách từ file PDF biểu phí: logo, tên trường,
  dải màu, mây, chân trang
- `vendor/mammoth.browser.min.js` – thư viện đọc `.docx` (mammoth 1.13.1, BSD-2-Clause)

Lưu ý: chưa hỗ trợ `.doc` (Word 97-2003) – hãy lưu lại thành `.docx`.
