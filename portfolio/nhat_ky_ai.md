# Nhật ký làm việc cùng AI

| Phần | AI đề xuất | Quyết định (Giữ / Sửa / Loại bỏ) | Bằng chứng |
|---|---|---|---|
| Bố cục `.contact-layout` | Dùng Flexbox xếp dọc ở điện thoại và máy tính bảng; từ 1024 px đổi sang `flex-direction: row`, `align-items: flex-start`, `gap: 48px`, `.contact-info` `flex: 1`, `.contact-form` `flex: 2`. | Giữ | Đúng mục 5 và mục 7 của `thiet_ke.md`; kiểm tra ở 1280 px cột thông tin và biểu mẫu chia tỷ lệ 1 : 2 (332,7 px và 707,3 px). |
| Kích thước ô nhập `.form-field input, .form-field textarea` | Đặt `width: 100%`, `padding: 10px 12px`, `font-size: 1rem`, `line-height: 1.6`, `textarea` cao `160px`. | Giữ | Ở 390 px: ô nhập rộng hết khung biểu mẫu (khoảng 316 px), cao 47,6 px (>= 44 px); vùng văn bản cao 160 px. |
| Nút gửi và nhãn biểu mẫu | Giữ thẻ `label` đứng riêng có `for` trùng `id` và dùng lớp `.button-primary` cho nút `Gửi lời nhắn`. | Sửa | Bổ sung kiểm tra `border-radius: 8px`, `border: 2px solid #0b6e65` và font `'Be Vietnam Pro'` trên nút `button` để không bị trình duyệt ghi đè phông mặc định; đo được nút cao 49,6 px (>= 44 px). |

## Câu lệnh đã gửi AI

Viết CSS thuần cho khối Liên hệ gồm các lớp: .contact, .contact-layout, .contact-info, .contact-list, .contact-form, .form-hint, .form-field, nhãn, ô nhập, vùng văn bản. Yêu cầu: ưu tiên điện thoại trước, chỉ dùng @media (min-width: 768px) và @media (min-width: 1024px), không dùng CSS Grid, không dùng max-width trong truy vấn, không dùng biến CSS hay thuộc tính chưa học tới Session 12, chỉ dùng màu trong bảng màu của thiet_ke.md. Điện thoại và máy tính bảng xếp dọc, từ 1024 px thông tin bên trái và biểu mẫu bên phải theo tỷ lệ 1 : 2; ô nhập rộng hết khung biểu mẫu và cao từ 44 px.