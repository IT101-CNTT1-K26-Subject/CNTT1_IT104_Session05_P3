# P3. Bốn cách nhúng phông

## 1. Dự đoán trước khi mở trình duyệt

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---:|---|
| `ban-link` | `Merriweather` đậm 700 / `Source Sans 3` thường 400 / `Source Sans 3` nghiêng (trình duyệt có thể tổng hợp kiểu nghiêng) | 2 phông được khai báo, có thể tải nhiều tệp theo bộ ký tự | Trước `style.css` |
| `ban-import` | `Merriweather` đậm 700 / `Source Sans 3` thường 400 / `Source Sans 3` nghiêng (trình duyệt có thể tổng hợp kiểu nghiêng) | 2 phông được khai báo, có thể tải nhiều tệp theo bộ ký tự | Sau `style.css` |
| `ban-import-sau` | `Georgia` / `Arial` / `Arial` nghiêng; Merriweather và Source Sans 3 không tải được | 0 | Sau `style.css`, nhưng `@import` không hợp lệ nên CSS Google không được tải |
| `ban-moi-kieu` | `Merriweather` đậm 700 / `Source Sans 3` thường 400 / `Source Sans 3` nghiêng | Nhiều kiểu phông được khai báo, có thể tải nhiều tệp theo bộ ký tự | Trước `style.css` |

Lưu ý: không dự đoán 5–8 tệp chỉ dựa trên số tên phông; số tệp thực tế phụ thuộc bộ ký tự cần dùng.

## 2. Kết quả đo bằng trình duyệt

Đã tắt bộ nhớ đệm, lọc `Font`, bật mô phỏng mạng Slow 3G (latency 400 ms, download/upload 50 KB/s) và đo mỗi bản hai lần.

| Bản | Lần đo | Thứ tự tải đáng chú ý | Số yêu cầu tệp phông |
|---|---:|---|---:|
| `ban-link` | 1 | CSS Google xuất hiện gần như cùng lúc với `style.css`, CSS Google được bắt đầu trước; sau đó 6 tệp phông `.woff2` | 6 |
| `ban-link` | 2 | Thứ tự các yêu cầu lặp lại giống lần 1 | 6 |
| `ban-import` | 1 | `style.css` tải xong trước, rồi CSS Google; sau đó 6 tệp phông `.woff2` | 6 |
| `ban-import` | 2 | Thứ tự các yêu cầu lặp lại giống lần 1 | 6 |
| `ban-import-sau` | 1 | Chỉ tải `css/style.css`, không yêu cầu CSS Google hay tệp phông | 0 |
| `ban-import-sau` | 2 | Chỉ tải `css/style.css`, không yêu cầu CSS Google hay tệp phông | 0 |
| `ban-moi-kieu` | 1 | CSS Google xuất hiện gần như cùng lúc với `style.css`, CSS Google được bắt đầu trước; sau đó 8 tệp phông `.woff2` | 8 |
| `ban-moi-kieu` | 2 | Thứ tự các yêu cầu lặp lại giống lần 1 | 8 |

Ở các bản tải được phông, mục Rendered Fonts cho thấy `h1` dùng Merriweather, đoạn văn và câu thơ dùng Source Sans 3. Câu thơ có `font-style: italic`, còn bản tải Google chỉ khai báo kiểu thường nên trình duyệt dùng kiểu nghiêng tổng hợp hoặc kiểu nghiêng được CSS Google cung cấp tùy nội dung yêu cầu.

## 3. Giải thích chỗ dự đoán lệch số đo

Dự đoán hai phông cho bản `ban-link`, `ban-import` và `ban-moi-kieu` là dự đoán theo họ phông, không phải dự đoán theo số tệp tải xuống. Google Fonts có thể trả về các tệp riêng cho từng bộ ký tự và từng kiểu phông. Trên trang tiếng Việt này, trình duyệt tải 6 tệp `.woff2` cho hai bản chỉ khai báo Merriweather 700 và Source Sans 3 400, trong khi bản `ban-moi-kieu` khai báo thêm nhiều độ đậm và kiểu nghiêng nên tải 8 tệp. Số tệp còn có thể khác trên các máy trình duyệt/ngôn ngữ khác.

Bản `ban-import-sau` lệch nhiều nhất: `@import` phải đứng ở đầu stylesheet. Vì câu `@import` nằm sau `body { ... }`, trình kiểm CSS và trình duyệt xem đây là quy tắc không hợp lệ và bỏ qua. Vì vậy Merriweather và Source Sans 3 không tải, `h1`/đoạn văn/câu thơ dùng các phông dự phòng.

Thông báo khi gửi `css/style.css` của `ban-import-sau` tới trình kiểm CSS W3C:

> `@import` is not at the beginning of the style sheet. The `@import` rule must precede all other rules in the style sheet except `@charset` and `@layer`.

## 4. Chọn bản

Chọn **`ban-link`**.

1. Nhanh và tiết kiệm băng thông hơn: Google Fonts tải được Merriweather 700 và Source Sans 3 400 bằng 6 tệp phông, ít hơn bản `ban-moi-kieu` là 8 tệp.
2. CSS Google bắt đầu tải ngay trong `head`, trước `style.css`, do đó không phải chờ stylesheet tự bản tải xong rồi mới biết cần tải Google Fonts như bản `ban-import`. Bản `ban-import-sau` không phù hợp vì `@import` sai vị trí làm phông dự phòng được dùng thay cho Merriweather và Source Sans 3.
