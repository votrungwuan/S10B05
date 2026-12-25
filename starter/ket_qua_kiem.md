# Phiếu kết quả kiểm

Họ tên: ...
Lớp: ...
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ... 

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) | Không kiểm được: dịch vụ W3C đang offline do sự cố; cần kiểm lại khi dịch vụ hoạt động trở lại |
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) | Không kiểm được: dịch vụ W3C đang offline do sự cố; cần kiểm lại khi dịch vụ hoạt động trở lại |
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ mỗi dòng (8 dòng); 2 cột chân trang mỗi dòng (2 dòng); không có thanh cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159,2 px (khoảng 159 px) |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu trắng (`#ffffff`). Bộ chọn `.footer-col h2` có 1 lớp và 1 thẻ (0-1-1), mạnh hơn `h1, h2, h3` có 0 lớp và 1 thẻ (0-0-1), nên màu trắng thắng dù quy tắc xuất hiện ở đầu tệp |
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Màu xanh mưa (`#1f5f8b`). Bộ chọn `h2` có 0 lớp và 1 thẻ (0-0-1), cùng độ ưu tiên với `h1, h2, h3` (0-0-1); quy tắc `h1, h2, h3` viết sau trong tệp nên thắng |
