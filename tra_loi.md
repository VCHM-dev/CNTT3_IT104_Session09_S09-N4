# Trả lời bài N4

## 1. Kích thước ba thẻ `.stat-card`

**Ở 390 px** (thẻ 1 và 2 cùng hàng, thẻ 3 xuống dòng):

- Thẻ 1 (`126 loài cá nước ngọt`): rộng `171 px`, cao `109.2 px`
- Thẻ 2 (`2 lần cho cá ăn mỗi ngày`): rộng `171 px`, cao `109.2 px`
- Thẻ 3 (`1 bể chạm tay`): rộng `358 px`, cao `86.8 px`

**Ở 1280 px** (cả ba thẻ cùng một hàng):

- Thẻ 1: rộng `405.3 px`, cao `86.8 px`
- Thẻ 2: rộng `405.3 px`, cao `86.8 px`
- Thẻ 3: rộng `405.3 px`, cao `86.8 px`

## 2. Vì sao hai thẻ cùng hàng cao bằng nhau mà không đặt `height`?

Vì giá trị mặc định của `align-items` trong Flexbox là `stretch` (trục phụ là trục dọc khi `flex-direction: row`). Các thẻ cùng hàng tự giãn theo chiều dọc bằng thẻ cao nhất trong hàng đó (như ở 390 px, thẻ 1 tự giãn theo thẻ 2 lên `109.2 px`, còn thẻ 3 ở hàng riêng nên chỉ cao `86.8 px`).
