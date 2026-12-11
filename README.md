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

## Nguyên tắc: không thêm, không bớt chữ nào

- Chỉ dàn trang và xếp chữ lại: font, cỡ chữ, giãn dòng, lề, căn đều, thụt đầu dòng, in đậm tiêu đề,
  bảng, chia trang A4.
- Không thêm tiêu ngữ, quốc hiệu, gạch trang trí, số trang hay bất kỳ chữ nào (số trang chỉ có khi
  bật ô "Đánh số trang"). Không đổi chữ thường ↔ chữ in hoa.
- Header / footer của file Word không được đưa vào (nền mẫu đã có đầu trang, chân trang).
- Số thứ tự tự động của Word (I., 1., a), 1.1.…) được giữ đúng như Word hiển thị.
- Chỉ chỉnh khoảng trắng (bỏ khoảng trắng thừa, khoảng trắng trước dấu câu) nếu bật ô chuẩn hoá.
- Sau mỗi lần dàn trang, app **tự so khớp từng ký tự** giữa các trang và file Word (bỏ qua khoảng trắng)
  rồi hiện "✓ Nội dung giữ nguyên 100%". Nếu có chênh lệch sẽ hiện cảnh báo đỏ.
- Ô "Xoá cả logo, địa chỉ, hotline… trùng với nền" mặc định TẮT; chỉ khi bật mới xoá các dòng đó.

## Hai kiểu trình bày

- *Hiện đại – theo mẫu biểu phí*: Be Vietnam Pro 11 pt, tiêu đề xanh navy, bảng tiêu đề nền navy.
- *Đúng thể thức văn bản hành chính (NĐ 30/2020/NĐ-CP)*: Times New Roman 13 pt, lề trái 30 mm, phải
  18 mm, thụt đầu dòng 1,27 cm, cách đoạn 6 pt, căn đều, chữ đen; khối quốc hiệu – tiêu ngữ, nơi nhận,
  chữ ký (nếu có sẵn trong file) được canh theo thể thức.

## Cấu trúc

- `index.html` – toàn bộ ứng dụng
- `assets/letterhead.jpg` – nền trang (300 dpi) tách từ file PDF biểu phí: logo, tên trường,
  dải màu, mây, chân trang
- `vendor/mammoth.browser.min.js` – thư viện đọc `.docx` (mammoth 1.13.1, BSD-2-Clause)

Lưu ý: chưa hỗ trợ `.doc` (Word 97-2003) – hãy lưu lại thành `.docx`.
