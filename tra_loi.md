# Trả lời bài N2

## 1. Chiều cao phần đầu trang (`.site-header`) ở các bề rộng
- 390 px: 168 px (3 khối `.site-name`, `.search-form`, `.site-nav` xếp dọc thành 3 hàng với `gap: 1rem` và `padding: 1rem` trên dưới).
- 768 px: 113.6 px (`.site-name` và `.search-form` nằm ở hàng đầu, `.site-nav` bị `flex-wrap: wrap` đẩy xuống hàng thứ hai nên tổng chiều cao gồm `padding` 32 px + hàng 1 + `gap` 16 px + hàng 2).
- 1024 px: 72 px (cả 3 khối nằm gọn trên một hàng: `padding` trên dưới 32 px + chiều cao hàng 40 px).
- 1280 px: 72 px (vẫn nằm gọn trên một hàng).

## 2. Bề rộng nhỏ nhất để ba khối nằm gọn một hàng và lý do khác 768 px
- Bề rộng nhỏ nhất: khoảng 835–850 px (tùy phông chữ `Manrope` và bề rộng mặc định của ô `<input>` trên trình duyệt; khi kéo dần từ 768 px lên qua ngưỡng này thì `.site-nav` mới nhảy lên cùng hàng với `.site-name` và `.search-form`).
- Vì sao số đó khác 768 px:
  - Khối `@media (min-width: 768px)` chỉ đổi hướng xếp sang hàng ngang (`flex-direction: row`) và cho phép xuống dòng (`flex-wrap: wrap`), chứ không ép cả 3 khối phải nằm trên 1 hàng.
  - Ở `768 px`, tổng bề rộng nội tại của 3 khối (`.site-name` + `.search-form` gồm nhãn, ô `<input>` mặc định và nút bấm + `.site-nav` gồm 4 liên kết cách nhau `1rem`) cộng với 2 khoảng `gap` (`2rem = 32 px`) và `padding` hai bên của `.site-header` (`2rem = 32 px`) lớn hơn `768 px`, nên khối cuối (`.site-nav`) tự động xuống dòng. Chỉ khi khung nhìn rộng hơn tổng bề rộng tối thiểu đó (điểm ngắt theo nội dung), cả 3 khối mới nằm gọn trên một hàng.
