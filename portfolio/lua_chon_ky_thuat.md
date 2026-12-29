# Lựa chọn kỹ thuật

## 1. Dựng lưới dự án 1, 2, 4 thẻ mỗi dòng bằng Flexbox

* **Lựa chọn:** Dùng `display: flex; flex-wrap: wrap; gap: 24px;` trên `.project-list`, và thay đổi `flex-basis` của `.project-card` theo từng khung màn hình: `flex: 1 1 300px` (điện thoại), `flex: 1 1 320px` (từ `768px`), `flex: 1 1 200px` (từ `1024px`).
* **Lý do:** Quy định môn học không cho phép dùng CSS Grid hay `calc()`, nên Flexbox kết hợp `flex-wrap: wrap` và `flex-basis` cố định là cách phù hợp nhất. Với vùng nội dung rộng `358px` ở màn hình `390px`, cơ sở `300px` buộc mỗi dòng chỉ chứa 1 thẻ và tự giãn hết bề ngang. Ở `768px` (vùng nội dung `704px`, trừ `gap: 24px` còn `680px`), `320px` giúp xếp vừa đúng 2 thẻ mỗi dòng. Ở `1024px` (vùng nội dung `960px`, trừ 3 khoảng `gap` là `72px` còn `888px`), mỗi thẻ rộng `222px` nên `flex-basis: 200px` giữ cả 4 thẻ trên một hàng và lấp kín đều. Đã kiểm tra bằng DevTools ở 390, 768, 1024 và 1280 px.

## 2. Đặt điểm ngắt và chia việc theo hướng ưu tiên điện thoại trước

* **Lựa chọn:** Đặt toàn bộ quy tắc giao diện điện thoại ở ngoài cùng (quy tắc gốc), sau đó chỉ khai báo phần thay đổi trong đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` đặt ở cuối `css/style.css`, không dùng `max-width` trong truy vấn.
* **Lý do:** Có thể viết kiểu máy tính trước rồi ghi đè bằng `max-width`, nhưng cách đó làm CSS dài và dễ xung đột quy tắc trên thiết bị nhỏ. Viết theo hướng ưu tiên điện thoại trước giúp trình duyệt màn hình nhỏ nạp đúng kiểu gốc nhẹ nhàng, còn các điểm ngắt `768px` và `1024px` chỉ ghi những thuộc tính thay đổi (hướng xếp `row`, kích thước ảnh Hero, số cột thẻ, khoảng đệm `padding: 64px 0`). Đã kiểm bằng cách thu phóng trình duyệt và kiểm tra mã không chứa `max-width` trong `@media`.

## 3. Căn giữa vùng nội dung và tránh thanh cuộn ngang

* **Lựa chọn:** Dùng `* { box-sizing: border-box; }`, `img { display: block; max-width: 100%; height: auto; }` và `.container { max-width: 1152px; margin: 0 auto; padding: 0 16px; }` (tăng đệm ngang lên `32px` từ `768px`).
* **Lý do:** Có thể đặt `width: 1152px` cố định, nhưng sẽ gây tràn màn hình và xuất hiện thanh cuộn ngang trên điện thoại và máy tính bảng. Dùng `max-width: 1152px` kết hợp `margin: 0 auto` giúp nội dung luôn nằm giữa trên màn hình lớn (ở `1280px`, vùng nội dung rộng `1088px`, cách lề trái `96px`) và tự co giãn gọn gàng trên màn hình nhỏ. Thuộc tính `box-sizing: border-box` đảm bảo `padding` và `border` không làm vượt kích thước thẻ, kiểm tra không có thanh cuộn ngang từ `320px` đến `1400px`.