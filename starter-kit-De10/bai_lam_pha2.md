# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Nguyen Khac Hieu
- **Lớp:** CNTT4
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Claude
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first
https://claude.ai/share/d533ce01-94dd-461b-b173-c654124789ad
> Chấm trực tiếp trên file rangxinh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)
https://claude.ai/share/b6560968-0a04-4424-8de4-8600848b7397

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |@media (min-width: 768) {  |điều kiện không hợp lệ nên trình duyệt bỏ qua toàn bộ khối bên trong. Trên màn hình từ 768px đến 1023px trở lên, .hero vẫn xếp dọc, .hero-img vẫn rộng 100% và .card không được chia 33.33%. |@media (min-width: 768px) { |
| 2 |img {
  width: 100%;
  height: 300px;
} |chiều rộng co giãn theo khung còn chiều cao luôn là 300px, nên ảnh bị méo (kéo giãn hoặc bóp lại), áp dụng cho mọi ảnh trên trang. |img {
  width: 100%;
  height: 300px;
  object-fit: cover; /* giữ tỉ lệ, cắt phần thừa */
} |
| 3 |thiếu display: flex (dòng 6 và 14)

flex-direction chỉ có tác dụng khi phần tử là flex container. |.hero và .footer-inner không chuyển sang hàng ngang, kể cả khi đã đúng breakpoint. flex-basis của .footer-col cũng vô tác dụng. |.hero {
  display: flex;
  flex-direction: column;
}

.footer-inner {
  display: flex;
  flex-direction: column;
} |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | | | |
| 768px | | | |
| 1280px | | | |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
