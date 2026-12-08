# KhungBong

Công cụ đóng khung ảnh hàng loạt cho bài đăng fanpage BÔNG.

## Cách dùng
- Mở `index.html` bằng Chrome/Edge (bấm đúp là chạy, không cần cài gì).
- Chọn khung (4 mẫu), thả nhiều ảnh vào, chỉnh Trên/Giữa/Dưới cho từng ảnh.
- Bấm **Tải ảnh** hoặc **Tải tất cả (.zip)**.

Ảnh chỉ xử lý trên máy, không gửi đi đâu. Nút tải .zip cần có mạng lần đầu để tải thư viện JSZip; phông Baloo 2 cũng lấy từ Google Fonts (không có mạng thì dùng phông thay thế).

## Đưa lên GitHub Pages
```
git init
git add .
git commit -m "Khung Bông"
git branch -M main
git remote add origin git@github.com:BongNhaMinh/KhungBong.git
git push -u origin main
```
Sau đó vào repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
Khoảng 1–2 phút sau trang chạy ở: https://bongnhaminh.github.io/KhungBong/
