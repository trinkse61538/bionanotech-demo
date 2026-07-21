# TÀI LIỆU BÀN GIAO — BIO NANO TECH v1.0.0

## 1. Danh sách trang đã tạo

1. Trang chủ — `index.html`
2. Về Nano Tech — `ve-chung-toi.html`
3. Danh mục sản phẩm — `san-pham/index.html`
4–12. Chín trang chi tiết: Tech One, Tech 2, Nano Bạc Chitosan, Nano Shield, Nano Zap, Canxi Bo Kẽm, Nano DO, Tech Solid, Tech RH
13–15. Giải pháp cho lúa, cây ăn trái và rau màu
16. Hoạt động / mô hình thực tế
17. Trung tâm kiến thức
18–20. Ba bài SEO mẫu
21. Câu hỏi thường gặp
22. Khu vực phục vụ
23. Chính sách
24. Liên hệ và form nhận tư vấn
25. Tìm kiếm nội bộ
26. Trang 404

## 2. Những thành phần đã triển khai

- Responsive desktop, tablet và mobile.
- Menu mobile, điều hướng đa trang và liên kết nội bộ.
- Nút gọi, Zalo, Messenger và nút lên đầu trang.
- Bộ lọc danh mục sản phẩm.
- Công cụ gợi ý sản phẩm theo cây trồng ở dạng demo.
- FAQ accordion.
- Title, meta description, canonical, Open Graph và schema riêng.
- `robots.txt`, `sitemap.xml`, `llms.txt`, favicon và ảnh OG.
- Lazy loading, ảnh WebP dự phòng và không dùng thư viện JavaScript nặng.
- Form nói rõ chưa có backend và không hiển thị thông báo gửi thành công giả.

## 3. Kết nối form ở bản chính thức

### Google Apps Script + Google Sheets — đề xuất ưu tiên

Phù hợp khi doanh nghiệp muốn lưu lead miễn phí, nhận thông báo email và theo dõi trạng thái tư vấn. Cần tạo Google Sheet, triển khai Apps Script dưới dạng Web App, sau đó gửi dữ liệu bằng `fetch()` trong `assets/js/main.js`. Trước khi chạy thật nên thêm CAPTCHA/honeypot, checkbox đồng ý và kiểm tra dữ liệu.

### Formspree

Triển khai nhanh cho website tĩnh. Thay `action` của form bằng endpoint Formspree và xác minh email nhận. Cần kiểm tra giới hạn submission của gói sử dụng.

### Chỉ dùng email

Liên kết `mailto:` đơn giản nhưng không phải backend đáng tin cậy vì phụ thuộc ứng dụng email trên thiết bị khách.

## 4. Mức giá bán đề xuất

### Gói Cơ bản — 6–8 triệu đồng

- 5–7 trang.
- Thiết kế responsive.
- Danh mục sản phẩm cơ bản.
- Nút liên hệ và form đơn giản.
- SEO nền tảng và triển khai GitHub Pages.

### Gói Tiêu chuẩn — 10–14 triệu đồng

- Cấu trúc nhiều trang tương tự demo.
- 9 trang sản phẩm và 3 trang giải pháp cây trồng.
- 3 bài SEO mẫu.
- Kết nối form Email + Google Sheets.
- Cài GA4, Search Console và đo nhấn nút liên hệ.
- Một vòng cập nhật nội dung và ảnh do doanh nghiệp cung cấp.

### Gói Nâng cao — 18–28 triệu đồng

- Toàn bộ gói Tiêu chuẩn.
- Bản đồ hoặc cơ sở dữ liệu đại lý.
- Bộ lọc/tìm kiếm sản phẩm nâng cao.
- Dashboard lead và tự động hóa thông báo.
- Thêm bài SEO và landing page theo địa phương/cây trồng.
- Theo dõi chuyển đổi, bảo trì và báo cáo định kỳ.

GitHub Pages có thể miễn phí hosting cho website tĩnh. Tên miền, dịch vụ form/email, bảo trì và nội dung phát sinh được báo riêng.

## 5. Cách cập nhật website

- Nội dung từng trang nằm trong file `.html` tương ứng.
- Giao diện chung: `assets/css/styles.css`.
- Tương tác, form demo, bộ lọc và tìm kiếm: `assets/js/main.js`.
- Hình ảnh: `assets/images/`.
- Khi thêm hoặc đổi URL, cập nhật `sitemap.xml`.
- Giữ title, description và canonical riêng cho từng trang.
- Các lần sửa tiếp theo nên đóng thành ZIP patch riêng, chỉ chứa file thay đổi và ghi phiên bản rõ ràng.

## 6. Kiểm tra trước bàn giao

- 26/26 trang có title, description, canonical và đúng một H1.
- Không phát hiện link nội bộ hoặc file ảnh/CSS/JS cục bộ bị thiếu.
- Không phát hiện tên miền mẫu hoặc chuỗi giữ chỗ trong source.
- `CNAME` đúng `bionanotech.khaitringuyen.com`.
- File ẩn `.nojekyll` có trong source và ZIP.
