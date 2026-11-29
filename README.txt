RemoteD 0.3 — Quick Launch (bản giao diện/cấu hình cục bộ)

Nội dung:
- index.html: kế thừa giao diện RemoteD 0.2 do người dùng cung cấp; bổ sung Quick Launch.
- manifest.json: cập nhật phiên bản truy vấn tài nguyên, giữ tên và icon.
- sw.js: cập nhật cache name để trình duyệt nhận bản mới.

Quick Launch:
- Cho phép lưu tối đa 10 tên ứng dụng và tên/đường dẫn ứng dụng Windows.
- Danh sách lưu cục bộ trong trình duyệt trên thiết bị đang dùng.
- Chạm vào mục chỉ xác nhận lựa chọn; chưa thể mở ứng dụng Windows thật vì RemoteD Agent/chức năng kết nối chưa được triển khai.

Cài đặt:
1. Giải nén ZIP.
2. Đặt index.html, manifest.json, sw.js cùng thư mục với 3 tài nguyên ảnh gốc của bạn:
   - icon.PNG
   - icon.2..PNG
   - background.PNG
3. Không đổi tên hoặc đổi chữ hoa/chữ thường của các ảnh.
4. Đưa các tệp lên cùng thư mục gốc GitHub Pages hiện tại.
5. Mở lại PWA sau khi Service Worker cập nhật.

Lưu ý về tài nguyên:
ZIP không chứa các ảnh gốc vì chúng chưa được đính kèm trong tin nhắn hiện tại. Hãy giữ nguyên ảnh đang có trong repository; không thay bằng ảnh mẫu.

Phạm vi:
Đây là mốc 0.3 phần Quick Launch UI và lưu danh sách. Điều khiển chuột, truyền màn hình, và khởi chạy app thật vẫn cần Windows Agent ở các mốc sau.
