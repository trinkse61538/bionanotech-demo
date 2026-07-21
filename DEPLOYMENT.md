# TRIỂN KHAI GITHUB PAGES BẰNG GIT SSH

## 1. Tạo repository

Tạo repository GitHub mới tên đề xuất: `bionanotech-demo` trong tài khoản `trinkse61538`. Không chọn tạo sẵn README vì gói ZIP đã có file này.

## 2. Giải nén ZIP

Giải nén toàn bộ file. **Quan trọng:** gói có file ẩn `.nojekyll`. Trên macOS, nhấn `Command + Shift + .` trong Finder để hiện file ẩn.

## 3. Push bằng SSH

```bash
cd /duong-dan-den/bionanotech-demo-v1.0.0
git init
git branch -M main
git add .
git commit -m "Publish Bio Nano Tech demo v1.0.0"
git remote add origin git@github.com:trinkse61538/bionanotech-demo.git
git push -u origin main
```

Nếu repository đã có remote khác:

```bash
git remote -v
git remote set-url origin git@github.com:trinkse61538/bionanotech-demo.git
git push -u origin main
```

## 4. Bật GitHub Pages

1. Mở repository → **Settings**.
2. Chọn **Pages**.
3. Trong **Build and deployment**, chọn **Deploy from a branch**.
4. Branch: `main`; folder: `/ (root)`.
5. Nhấn **Save** và đợi site deploy.

## 5. Tạo DNS CNAME

Tại nơi quản lý DNS của `khaitringuyen.com`, tạo bản ghi:

- Type: `CNAME`
- Name/Host: `bionanotech`
- Target/Value: `trinkse61538.github.io`
- TTL: Auto
- Nếu dùng Cloudflare: nên để **DNS only** trong giai đoạn GitHub xác minh domain và cấp chứng chỉ.

File `CNAME` trong repository đã chứa chính xác:

```text
bionanotech.khaitringuyen.com
```

## 6. Bật HTTPS

Sau khi DNS phân giải, vào **Settings → Pages** và bật **Enforce HTTPS**. Tùy thời điểm, GitHub có thể cần từ vài phút đến vài giờ để cấp chứng chỉ.

## 7. Cập nhật về sau

```bash
git add .
git commit -m "Update Bio Nano Tech website"
git push
```

Với ZIP patch, chỉ chép đè các file nằm trong patch. Luôn kiểm tra patch có file ẩn bắt đầu bằng dấu chấm hay không.
