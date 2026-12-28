# SUMI YAKINIKU Sơn La — web công khai

Trang tĩnh tiếng Việt giới thiệu SUMI YAKINIKU (Chiềng Sinh, Sơn La), thực đơn gọn giá tham khảo trước khai trương, ảnh phối cảnh quán, nút đặt bàn Messenger Page SUMI Yakiniku Sơn La.

## Chạy thử tại máy
```bash
cd ~/workspace/sumi-web
python3 -m http.server 8080
# mở http://localhost:8080
```

## Triển khai Render (gói miễn phí)
Cách 1 — Static Site từ GitHub (khuyên dùng):
1. Đẩy thư mục này lên một repo GitHub của Nam (ví dụ `sumi-web`).
2. Vào https://dashboard.render.com → New → Static Site → nối repo đó.
3. Build Command: để trống hoặc `echo ok`. Publish Directory: `.`
4. Create Static Site. Render cấp địa chỉ dạng `https://sumi-yakiniku-son-la.onrender.com`.

Cách 2 — Blueprint: repo có sẵn `render.yaml`, vào Render → New → Blueprint → chọn repo.

Lưu ý gói miễn phí: web tĩnh Render không ngủ như web service động, nhưng băng thông/build minutes có giới hạn gói free. Dịch vụ cầu nối `sumi-messenger-bridge` là web service Node riêng, không đụng vào khi tạo static site này.

## Nội dung cần Nam chốt trước khai trương
- Giờ mở cửa chính thức (web đang ghi “Sắp khai trương”).
- Số điện thoại quán (web cố ý không ghi số chưa chốt).
- Giá chính thức (web ghi rõ giá tham khảo).
- Ảnh thật của quán thay ảnh phối cảnh.
