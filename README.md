# Chụp bài kiểm tra

App chụp bài kiểm tra trên điện thoại. Mỗi bài có 2–3 trang, app gộp các trang thành **một file PDF** (Bài 01, Bài 02…) và lưu vào Google Drive của thầy cô. Chụp xong, mở app Chấm bài trên Claude, bấm **Lấy bài từ Drive** và chọn thư mục, Claude tự lấy bài về chấm. Claude đọc tên học sinh ngay trên bài làm.

**Mở app:** https://vtthinh28.github.io/chup-bai-drive/

## App làm gì

- Chạy ngay trên trình duyệt điện thoại (Chrome, Safari), không cần cài.
- Thầy cô gõ **tên thư mục** (ví dụ "Cuối kì 1 lớp 6-7"), rồi bấm **Chụp bài mới**.
- Mỗi bài thành 1 file PDF: `Bài 01.pdf`, `Bài 02.pdf`…
- File nằm trong `Chụp bài (app) / <tên thư mục> /` trên Drive. Bài chụp bằng bản trước 1.4 nằm ở `Chụp bài (app) / HK1 - <tên bài> / Lớp <lớp> /`.
- Chụp lại một trang thì app gửi lại file PDF mới, file cũ vào thùng rác Drive.
- Mất mạng vẫn chụp được. Có mạng lại, app tự gửi tiếp.

## Cài đặt lần đầu (khoảng 10 phút, nên làm trên máy tính)

### Bước 1. Tạo máy chủ lưu bài trên Google Apps Script

1. Trên máy tính, mở app, bấm **⚙** (Cài đặt) → **Chép mã máy chủ**. App tự tạo một mã bí mật, điền sẵn vào mã máy chủ và chép toàn bộ mã.
2. Mở https://script.google.com bằng tài khoản Google muốn lưu bài, bấm **Dự án mới** (New project). Xoá hết mã có sẵn, dán mã vừa chép vào (Ctrl+V).
3. Bấm biểu tượng **Lưu**. Đặt tên dự án, ví dụ "Chụp bài → Drive".
4. Chọn hàm `kiemTra` trên thanh công cụ, bấm **Chạy** (Run). Google báo "chưa xác minh ứng dụng": bấm **Nâng cao** (Advanced) → dòng có chữ **(không an toàn)** → tick **Chọn tất cả** nếu có → **Cho phép** (Allow). Đây là mã của chính thầy cô, chỉ chạy trong tài khoản của mình. Nhật ký hiện dòng "Thư mục lưu bài: Chụp bài (app) → …" là được.
5. Bấm **Triển khai** (Deploy) → **Tùy chọn triển khai mới** (New deployment) → bánh răng cạnh "Chọn loại" → **Ứng dụng web** (Web app), rồi chọn:
   - Thực thi với tư cách (Execute as): **Tôi** (Me)
   - Người có quyền truy cập (Who has access): **Bất kỳ ai** (Anyone)
6. Bấm **Triển khai**. Chép **URL ứng dụng web**, dạng `https://script.google.com/macros/s/…/exec`.

Nút **Chép mã máy chủ** không dùng được thì chép tay: mở [mã máy chủ dạng văn bản thuần](https://raw.githubusercontent.com/VTThinh28/chup-bai-drive/main/apps-script/Code.gs), bấm Ctrl+A rồi Ctrl+C, dán vào script.google.com. Sửa dòng `const MA_BI_MAT = 'doi-ma-nay';` thành mã riêng, ví dụ `const MA_BI_MAT = 'ma-rieng-6789';` (ít nhất 6 kí tự, giữ nguyên hai dấu nháy), rồi gõ đúng mã đó vào ô **Mã bí mật** trong Cài đặt của app.

### Bước 2. Kết nối app với máy chủ

1. Quay lại app trên máy tính, mở **⚙ Cài đặt**, dán URL ở bước 1 vào ô **Địa chỉ máy chủ** (mã bí mật đã có sẵn), bấm **Lưu và kiểm tra**. Thấy "✓ Đã kết nối" là được.
2. Bấm **Mã QR cho điện thoại** và dùng camera điện thoại quét mã. App mở trên điện thoại với cài đặt có sẵn.
3. Thêm app ra màn hình chính cho tiện: Chrome → ⋮ → **Thêm vào màn hình chính**; Safari → nút Chia sẻ → **Thêm vào MH chính**.

## Chụp bài

1. Gõ **tên thư mục**, mỗi lớp một thư mục, ví dụ "Cuối kì 1 lớp 6-7" (dấu / tự đổi thành -).
2. Bấm **📷 Chụp bài mới**. Camera mở ngay, chụp trang 1.
3. Chụp xong mỗi trang, app hiện ngay bảng 3 nút:
   - **📷 Chụp tiếp trang 2** (3, 4…): camera mở luôn.
   - **✓ Hoàn thành bài này, chụp em tiếp ›**: app gộp các trang vừa chụp thành 1 file PDF, lưu lên Drive, rồi mở camera cho em kế tiếp.
   - **Hoàn thành, nghỉ chụp**: lưu bài vừa chụp và về màn hình chính.
4. Chụp xong cả lớp, bấm **Hoàn thành, nghỉ chụp**. Màn hình chính có nút **✓ Mở app Chấm bài để chấm** (đợi app báo đã lưu hết rồi hãy bấm). Trong app Chấm bài bấm **Lấy bài từ Drive**, chọn thư mục vừa chụp, Claude tự lấy từng file về chấm. Link app Chấm bài đổi được trong ⚙ Cài đặt.

Mẹo chụp: đặt bài trên mặt bàn, chụp thẳng từ trên xuống, đủ sáng, không có bóng tay, thấy đủ 4 góc giấy. Bấm vào ảnh nhỏ để xem lớn, kiểm tra chữ có rõ không.

## Trạng thái của mỗi bài

| Trạng thái | Nghĩa |
|---|---|
| chưa lưu | Đang chụp bài này, chưa gửi |
| đang xử lý ảnh | App đang thu nhỏ ảnh vừa chụp. Thầy cứ chụp tiếp, không cần chờ |
| chờ gửi, đang lưu | App đang gửi lên Drive |
| đã lưu ✓ | File PDF đã nằm trên Drive |
| lỗi | Bấm nút trạng thái trên cùng → **Thử lại tất cả**. Lỗi mạng thì app tự thử lại |

## Gặp lỗi

- **"Máy chủ trả về trang web thay vì dữ liệu"**: lúc triển khai chưa chọn "Bất kỳ ai", hoặc URL không có đuôi `/exec`.
- **"Sai mã bí mật"**: mã trong app khác dòng `MA_BI_MAT`.
- **"Máy chủ chưa đổi mã bí mật"**: mã dán vào script.google.com vẫn còn dòng `'doi-ma-nay'`. Bấm lại **Chép mã máy chủ** rồi dán đè, hoặc sửa tay dòng đó.
- **Máy chủ bản 1.0 (cài trước 14/12/2026)** chưa hiểu "tên thư mục": bài sẽ nằm trong `<tên thư mục> / Lớp chưa rõ /`. Dán Code.gs mới rồi triển khai phiên bản mới như dòng dưới.
- **Sửa Code.gs sau khi đã triển khai** (đổi mã, đổi thư mục): **Triển khai → Quản lý các tùy chọn triển khai** (Manage deployments) → biểu tượng bút chì → Phiên bản: **Phiên bản mới** (New version) → **Triển khai**. URL giữ nguyên.
- **Muốn lưu vào thư mục có sẵn**: điền mã thư mục vào dòng `ID_THU_MUC_GOC` trong Code.gs, rồi triển khai phiên bản mới.
- **Đổi điện thoại**: mở app trên máy mới, quét lại mã QR trong Cài đặt của máy đang dùng.

## Về dữ liệu

- Kho GitHub này chỉ chứa mã của app, không có ảnh bài làm hay tên học sinh.
- Ảnh tạm, địa chỉ máy chủ và mã bí mật chỉ lưu trong trình duyệt của máy đang dùng. Ảnh của các bài đã lưu lên Drive có thể dọn trong Cài đặt.
- File PDF lưu trong Google Drive của chính thầy cô. Máy chủ chỉ nhận lệnh khi có đúng mã bí mật.

## Dành cho chủ kho GitHub

App chạy trên GitHub Pages. Bật một lần: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, thư mục `/ (root)` → Save**. Khoảng 1–2 phút sau, app có ở địa chỉ `https://<tên-tài-khoản>.github.io/chup-bai-drive/`.

## Thành phần

- `index.html`: toàn bộ app. App tự gộp ảnh thành PDF, không dùng thư viện ngoài.
- `apps-script/Code.gs`: máy chủ nhỏ trên Google Apps Script, nhận file và lưu vào Drive.
- `vendor/qrcode.js`: tạo mã QR, thư viện [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) của Kazuhiko Arase, giấy phép MIT.
