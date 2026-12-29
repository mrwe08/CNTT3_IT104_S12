# Phiếu kết quả kiểm

Họ tên: Nguyễn Thế Huy
Lớp: CNTT3
Trình duyệt và phiên bản (chrome://version hoặc edge://version): Chrome

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 106 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Lỗi web |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Lỗi web |
| 390 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; khung lọc ẩn; 1 thẻ mỗi dòng |
| 768 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Xếp dọc; khung lọc ẩn; 2 thẻ mỗi dòng |
| 1024 px: phần đầu trang xếp dọc hay một hàng; khung lọc rộng bao nhiêu; số thẻ mỗi dòng; nút Giỏ hàng cao bao nhiêu | Một hàng; khung lọc 220 px; 4 thẻ mỗi dòng; nút Giỏ hàng cao 45,6 px |
| 1280 px: phần đầu trang xếp dọc hay một hàng; khung lọc ẩn hay hiện; số thẻ mỗi dòng | Một hàng; khung lọc hiện, 220 px; 4 thẻ mỗi dòng |
| Kéo bề rộng từ 320 px tới 1400 px: có lúc nào hiện thanh cuộn ngang không | Không, quy tắc tự kiểm ước lượng không phát hiện tràn ngang |
| Ngăn Styles ở 1024 px, chọn một thẻ: dòng `flex-basis` nào đang thắng, nằm trong khối `@media` nào; dòng nào bị gạch | `flex-basis: 20%` trong `@media (min-width: 1024px)` thắng; `flex-basis: 40%` trong khối 768 px bị gạch; `flex: 1 1 100%` ở quy tắc gốc được thay cơ sở |
