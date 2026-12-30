# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 01
- **Họ tên:** Trần Tuấn Anh
- **Lớp:** CNTT4
- **Link repository:** https://github.com/tuananh55555555555-a11y/test01
- **Công cụ AI đã dùng:** ChatGPT
- **Link trò chuyện (Share):** [Bổ sung link chia sẻ cuộc trò chuyện sau khi tạo]

## 4.7. Responsive mobile-first

- [x] Ảnh co giãn theo chiều rộng, giữ tỉ lệ
- [x] Khối thẻ: 1 thẻ mỗi hàng trên điện thoại, 2 thẻ từ 768px, 4 thẻ từ 1024px
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả | Cách sửa |
|---|---|---|---|
| 1 | `img { height: 300px; }` | Ép mọi ảnh về chiều cao 300px; ảnh có thể bị méo vì tỉ lệ gốc không được giữ. | Dùng `height: auto`; nếu cần khung ảnh đồng nhất, kết hợp `aspect-ratio` và `object-fit: cover`. |
| 2 | `@media (min-width: 768px)` được đặt sau khối 1024px | Ở màn hình từ 1024px, quy tắc 2 thẻ ghi sau sẽ ghi đè quy tắc 4 thẻ. | Đặt breakpoint 768px trước 1024px hoặc tổ chức quy tắc theo thứ tự tăng dần. |
| 3 | `@media (min-width: 768)` | Thiếu đơn vị `px`, media query không hợp lệ nên header không chuyển sang hàng ngang theo điều kiện này. | Sửa thành `@media (min-width: 768px)`. |

## 4.9. Kết quả kiểm tra kỹ thuật

### a) Kiểm tra cấu trúc và mã nguồn

| Hạng mục | Kết quả |
|---|---|
| Trang chủ khai báo `lang="vi"` và `meta viewport` | Đạt |
| Có đủ `header`, `nav`, `main`, `footer` | Đạt |
| Bảng giá có 3 ô tiêu đề trong `thead` | Đạt |
| Form đặt hoa sử dụng `method="post"` | Đạt |
| Trường `dien_thoai` có `pattern="[0-9]{10}"` | Đạt |
| Màu chữ `body` là `#333333` | Đạt |
| Box sizing áp dụng `border-box` | Đạt |
| `.card-list` sử dụng Flexbox | Đạt |
| Có breakpoint 768px và 1024px theo thứ tự tăng dần | Đạt |
| Ảnh sản phẩm giữ tỉ lệ với `height: auto` | Đạt |

### b) Kiểm tra hiển thị trên trình duyệt

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trạng thái cuộn ngang |
|---|---:|---:|---|
| 390px | 1 theo cấu hình CSS | Chưa đo trên trình duyệt | Chưa xác nhận |
| 768px | 2 theo cấu hình CSS | Chưa đo trên trình duyệt | Chưa xác nhận |
| 1280px | 4 theo cấu hình CSS | Chưa đo trên trình duyệt | Chưa xác nhận |

### c) W3C Validator

| Trang | Số lỗi (Error) | Số cảnh báo (Warning) |
|---|---:|---:|
| index.html | Chưa có kết quả Validator | Chưa có kết quả Validator |
| dat-hoa.html | Chưa có kết quả Validator | Chưa có kết quả Validator |

**Ghi chú:** Các tiêu chí trong mục a đã được đối chiếu trực tiếp với nội dung HTML/CSS trong repository. Số đo chiều rộng thẻ, tình trạng cuộn ngang và số lỗi/cảnh báo W3C cần được xác nhận bằng Chrome DevTools và W3C Validator; không thay thế bằng số liệu ước lượng.
