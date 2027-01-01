# Đọc Ký PDF

App đọc PDF và ký tên, giao diện tiếng Việt, nút to dễ bấm trên điện thoại.

## Tính năng

- Miễn phí hết tính năng: mở PDF từ máy, lật trang, phóng to thu nhỏ, ảnh thu nhỏ các trang, tìm chữ, đánh dấu trang, nhớ trang đang đọc.
- Ký tên bằng vẽ tay hoặc gõ tên thành chữ ký, kéo đặt đúng chỗ, chỉnh to nhỏ, chèn họ tên/ngày tháng, lưu thành file PDF mới, file gốc giữ nguyên.
- Xử lý trên máy, không tải file lên mạng, không đăng nhập.

## Quảng cáo và gói phí

- Quảng cáo banner ở đáy, không che nút bấm.
- Quảng cáo chuyển trang chỉ hiện khi đóng file hoặc lưu PDF đã ký xong, cách nhau tối thiểu 2 phút, không hiện mỗi lần lật trang.
- Gói tắt quảng cáo: 39.000đ/3 tháng, mã sản phẩm `doc_ky_pdf_no_ads_3m_39k`.
- Cầu nối: `AndroidBilling.purchase(productId)`, `AndroidBilling.restore()`, `AndroidAds` cho banner/chuyển trang. Chỉ tắt quảng cáo khi native xác nhận mua/khôi phục thành công, không mở khóa giả.

## Đóng gói

- Aistudio chỉ bọc WebView + AdMob + Billing, không can thiệp sửa app/giao diện/nội dung làm sai.
- Khóa cứng màu UI xanh dương, logo xanh và bố cục trong `index.html` giữ nguyên 100%, ép chế độ sáng, cấm tự đổi theme/nền/màu chữ/font.
- Icon: `app-icon-512.png` cắt từ logo xanh.
- Tệp gỡ rối đầy đủ: `nativeDebugSymbolLevel FULL`, tải mapping.txt + debug symbols lên Play Console cùng AAB.
- SDK target API 35 trở lên ưu tiên 36, Billing 8.x, cầu nối gắn trước load trang, keep R8 cho `@JavascriptInterface`, quyền BILLING, Billing reconnect/xác nhận/khôi phục.
- Repo Public phục vụ đóng gói, không token/key/mật khẩu/dữ liệu riêng. App xuất bản xong chuyển repo Private ngay.

## AdMob

- Tên app AdMob: PDF - Trình Đọc & Ký Tên
- App ID: ca-app-pub-3785297962335569~5567861602
- Banner: ca-app-pub-3785297962335569/8684979537
- Quảng cáo xen kẽ: ca-app-pub-3785297962335569/4554162833
- Banner không hiện chồng khi quảng cáo xen kẽ đang hiện.
- Mã AdMob là mã quảng cáo công khai trong app, không phải token/key/mật khẩu.
## Sửa lỗi preview/logo/banner (2027-01-01)
- Ép sáng cố định, nội dung chính hiện đúng trên WebView điện thoại, không trắng màn hình/dark mode.
- Logo `object-fit:contain`, khung vuông, không cắt.
- Banner neo cố định đáy (`position:fixed;bottom:0`), nội dung `padding-bottom` theo chiều cao banner + `env(safe-area-inset-bottom)`, không che nút đọc/ký; nút Tắt QC 39.000đ/3 tháng nằm trong banner đáy. Gói/màu/logo giữ nguyên.
