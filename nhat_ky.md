# Nhật ký rà soát P4

## Cách đối chiếu

- Kiểm tra HTML và CSS bằng Nu Html Checker `26.12.22` chạy cục bộ. Trình kiểm trực tuyến không trả kết quả. HTML, CSS ban đầu và CSS sau sửa đều có `messages: []`. Nu cũng kiểm tra được tệp CSS khi dùng `--css`.
- Trong Edge DevTools, đặt Responsive lần lượt ở 390, 768 và 1280 px. Đo vị trí và kích thước bằng `getBoundingClientRect()`, kiểm tra chiều rộng trang bằng `document.documentElement.scrollWidth`.
- Bấm Tab từ đầu trang. Thứ tự focus ban đầu là Trang chủ, Suất diễn, Giá vé, Đặt vé, trong khi chữ hiển thị theo chiều ngược lại.
- Đối chiếu thứ tự liên kết trong HTML dòng 17–20 với vị trí chữ trên màn hình. Bản sửa đặt các liên kết theo chiều từ trái sang phải giống HTML.

## Nhật ký giữ, sửa, loại bỏ

| Đoạn mã trong CSS ban đầu | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `body` (dòng 5–12) | Giữ | Nunito Sans cho chữ thường, có phông dự phòng. | `font-family` khai báo Nunito Sans và HTML nạp phông ở dòng 9. |
| `.site-name` (dòng 24–30) | Giữ | Tên nhà hát dùng Lora đậm. | `font-family: 'Lora', serif` và `font-weight: 700`. |
| `.site-header` (dòng 14–22) | Giữ | Hai khối nằm giữa theo chiều dọc, có thể xuống dòng khi thiếu chỗ. | 390 px cho tên ở trên, điều hướng ở dưới. 768 và 1280 px cho hai khối cùng hàng. |
| `.site-nav a` (dòng 42–46) | Giữ | Liên kết có màu vàng nhạt và chữ đậm. | Màu `#ffe9a8` trên nền đầu trang `#1b4d2e` hiển thị ở cả ba chiều rộng. |
| `.site-nav ul` (dòng 32–40) | Sửa | `row-reverse` đảo vị trí nhìn thấy, khiến thứ tự đọc ngược thứ tự Tab. Dùng `row` và cho phép xuống dòng khi hẹp. | Ở 390 px trước sửa, x của Trang chủ là 261 và Đặt vé là 24. Sau sửa, x lần lượt là 24 và 285. |
| `.show-list` với `justify-content: space-between` (dòng 64–70) | Loại bỏ | Bỏ cách dàn đều khoảng trống và dùng `flex-start` để hàng cuối dồn trái. | Ở 1280 px, x của hàng đầu từ 24, 480, 936 đổi thành 24, 360, 696. Hàng sau bắt đầu ở 24 và 360. |
| `.show-list` với `align-items: flex-start` (dòng 64–70) | Sửa | Thẻ có nội dung dài cao hơn thẻ bên cạnh. Dùng `stretch` để các thẻ cùng hàng cao bằng nhau. | Ở 1280 px, chiều cao hàng đầu trước sửa khoảng 159, 210, 159 px. Sau sửa cả ba khoảng 210 px. |
| `.show-card` (dòng 72–78) | Sửa | Giữ độ rộng cơ sở 20rem, thêm giới hạn theo hộp cha và cho phép co khi màn hình rất hẹp. | Sau sửa, thẻ rộng 320 px ở 390, 768 và 1280 px. Chiều rộng trang lần lượt là 390, 768 và 1280 px. |
| `.show-list` với `gap: 1rem` (dòng 64–70) | Giữ | Khoảng cách giữa các thẻ do `gap` tạo ra. | Sau sửa ở 768 px, hai thẻ đầu bắt đầu tại x=24 và x=360, mỗi thẻ rộng 320 px, cách nhau 16 px. |

## Kết quả sau sửa

| Chiều rộng | Bố cục thẻ | Chiều rộng trang |
|---|---|---|
| 390 px | 1 thẻ mỗi hàng | 390 px |
| 768 px | 2, 2, 1 thẻ | 768 px |
| 1280 px | 3, 2 thẻ | 1280 px |

Mỗi thẻ rộng 320 px ở các kích thước đã đo. Tại 1280 px, các thẻ trong hàng đầu cao khoảng 210 px và hàng thứ hai cao khoảng 185 px. HTML được giữ nguyên.
