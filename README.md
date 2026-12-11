# Xuất PDF có nền – Tân Phú

## `index.html` – Xuất PDF có nền (dùng chính)

Tải lên **một hoặc nhiều file Word (.docx)** đã soạn chuẩn. App giữ nguyên câu chữ, font, cỡ chữ,
lề, vị trí và chỗ ngắt trang như trong Word, chỉ đặt nền của trường (logo, chân trang, tông màu)
phía sau mỗi trang, rồi xuất PDF:

- **Xuất từng file thành PDF riêng**: hộp thoại in mở lần lượt cho từng file, tên PDF điền sẵn theo tên file Word.
- **Gộp tất cả thành 1 PDF**.
- Tuỳ chọn bỏ header / footer của file Word (mặc định bật, vì nền đã có đầu trang, chân trang).
- Cảnh báo khi lề trên / dưới quá nhỏ (chữ có thể đè logo, chân trang), khi khổ giấy không phải A4,
  hoặc khi file thiếu thông tin ngắt trang (mở bằng Word, bấm Lưu rồi tải lại).

Máy người dùng cần có các font dùng trong file Word (Times New Roman, Arial… có sẵn trên Windows / macOS).

## `dinh-dang.html` – Trình định dạng văn bản (dàn trang lại chữ)

Ứng dụng web chạy ngay trong trình duyệt: tải file Word (`.docx`) lên, toàn bộ nội dung được giữ
nguyên nhưng trình bày lại chữ cho gọn đẹp, đặt trên nền mẫu của trường (logo, chân trang, tông
màu xanh), chia trang A4 tự động và in / lưu thành PDF.

## Cách dùng

1. Mở `dinh-dang.html` bằng Chrome hoặc Edge (nhấp đúp là được, không cần cài đặt).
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

- `index.html` – xuất PDF có nền, giữ nguyên bố cục Word (docx-preview 0.4.1, JSZip 3.10.2)
- `dinh-dang.html` – trình định dạng văn bản
- `assets/letterhead.jpg` – nền trang (300 dpi) tách từ file PDF biểu phí: logo, tên trường,
  dải màu, mây, chân trang
- `vendor/mammoth.browser.min.js` – thư viện đọc `.docx` (mammoth 1.13.1, BSD-2-Clause)

Lưu ý: chưa hỗ trợ `.doc` (Word 97-2003) – hãy lưu lại thành `.docx`.
