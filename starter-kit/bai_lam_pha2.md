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

## 4.9. Kiểm chứng bằng DevTools và W3C

### a) Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---:|---:|---|
| 390px | Chưa đo trực tiếp | Chưa đo trực tiếp | Cần kiểm tra trên Chrome DevTools |
| 768px | Chưa đo trực tiếp | Chưa đo trực tiếp | Cần kiểm tra trên Chrome DevTools |
| 1280px | Chưa đo trực tiếp | Chưa đo trực tiếp | Cần kiểm tra trên Chrome DevTools |

### b) Kết quả W3C Validator

| Trang | Số lỗi (Error) | Số cảnh báo (Warning) |
|---|---:|---:|
| index.html | Chưa chạy Validator | Chưa chạy Validator |
| dat-hoa.html | Chưa chạy Validator | Chưa chạy Validator |

**Lưu ý:** Các ô kiểm chứng cần được ghi theo kết quả thực tế sau khi mở trang bằng Live Server, đo ở 390px / 768px / 1280px và tải từng trang lên W3C Validator. Không điền số liệu ước lượng thay cho kết quả kiểm tra.
