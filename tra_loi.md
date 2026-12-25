1. Bề rộng và chiều cao của ba thẻ số liệu (`.stat-card`)

 Ở màn hình điện thoại (390 px)
- **Thẻ 1 ("126 loài cá nước ngọt"):** rộng `171 px`, cao `109.2 px` (cùng hàng với thẻ 2).
- **Thẻ 2 ("2 lần cho cá ăn mỗi ngày"):** rộng `171 px`, cao `109.2 px` (cùng hàng với thẻ 1).
- **Thẻ 3 ("1 bể chạm tay"):** xuống dòng dưới, rộng `358 px`, cao `86.8 px`.

 Ở màn hình máy tính (1280 px)
- **Thẻ 1 ("126 loài cá nước ngọt"):** rộng `405.3 px`, cao `86.8 px`.
- **Thẻ 2 ("2 lần cho cá ăn mỗi ngày"):** rộng `405.3 px`, cao `86.8 px`.
- **Thẻ 3 ("1 bể chạm tay"):** rộng `405.3 px`, cao `86.8 px`.
- Cả ba thẻ cùng nằm trên một hàng và có kích thước bằng nhau.

 2. Vì sao hai thẻ cùng hàng cao bằng nhau mà không cần đặt `height`?

Trong Flexbox, khi `flex-direction` ở giá trị mặc định là `row` (trục chính nằm ngang), thuộc tính `align-items` (căn chỉnh theo trục phụ thẳng đứng) có giá trị mặc định là `stretch`. Nhờ đó, tất cả các thẻ `.stat-card` nằm trên cùng một hàng sẽ tự động kéo giãn chiều cao bằng với thẻ cao nhất trong hàng đó mà không cần khai báo `height` cố định.