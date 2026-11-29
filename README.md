# Tiệm Hoa T - Mon

Landing page giới thiệu mâm quả rồng phụng, cổng hoa lễ cưới và các lớp tráp cưới hiện đại, cắm hoa của Tiệm Hoa T - Mon.

- [Xem trang công khai](https://web-shop-hoa.pages.dev/)
- [Nhắn Zalo · Gặp Tuyền](https://zalo.me/0902542123) · 0902542123

## Chạy trên máy

Mở trực tiếp `index.html` trong trình duyệt, hoặc chạy lệnh sau tại thư mục gốc của repo.

```bash
python3 -m http.server 8000
```

Sau đó mở [localhost:8000](http://localhost:8000).

## Cấu trúc

- `index.html` chứa nội dung, catalogue và các liên kết.
- `style.css` chứa bố cục và kiểu chữ.
- `bloom.png`, `mam-rong-phung.webp` và `cong-cuoi.webp` là các ảnh dùng trên trang.

## Cập nhật Cloudflare Pages

Project `web-shop-hoa` dùng Direct Upload. Sau khi cập nhật mã nguồn, đóng gói các tệp HTML, CSS và ảnh sao cho `index.html` nằm ở gốc tệp ZIP. Trong Cloudflare Pages, mở `web-shop-hoa`, chọn **Create deployment**, tải ZIP lên môi trường **Production** rồi kiểm tra trang live.
