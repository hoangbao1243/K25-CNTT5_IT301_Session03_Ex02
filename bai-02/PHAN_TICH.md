# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | Từng đầu sách kèm STT và `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng: `Kho sách đang trống.` |
| 2 | `mã sách` (str); nếu có rồi nhập `số lượng` (str -> int > 0); nếu mới nhập `tên`, `giá bán`, `số lượng` | `Đã cộng thêm sách. Tồn mới: <n>.` hoặc `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | `Lỗi: <thông báo>` (mã/tên trống, giá hoặc số lượng `<= 0`/không phải số nguyên), kho giữ nguyên |
| 3 | `mã sách` (str), `số lượng bán` (str -> int > 0) | `Đã bán. <tên sách> còn <n> cuốn.` (bán hết thì còn 0) | `Lỗi: Mã sách <MÃ> không có trong kho`, `Lỗi: Số lượng phải là số nguyên dương`, `Lỗi: Không đủ sách: còn <n> cuốn` |
| 4 | Không cần nhập | `Top 3 sách tồn nhiều nhất:` và tối đa 3 dòng (không đổi thứ tự kho) | Kho rỗng: `Kho sách đang trống.` |
| Menu | Lựa chọn `1`..`5` (str) | Chạy chức năng tương ứng; chọn `5` in `Đã đóng sổ kho. Hẹn gặp lại!` và dừng | Nhập sai: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo `books = make_books()`.
2. Lặp vô hạn:
   - In menu và đọc `choice` (cắt khoảng trắng).
   - Chọn `"1"`: in danh sách sách và tổng kết (hoặc báo trống).
   - Chọn `"2"`: nhập mã sách; nếu mã có sẵn thì chỉ hỏi số lượng để cộng dồn, nếu mã mới thì hỏi thêm tên, giá bán, số lượng để thêm vào cuối kho. Mọi lỗi `ValueError` đều bắt lại và in `Lỗi: ...`.
   - Chọn `"3"`: nhập mã và số lượng bán, gọi `sell_book`; nếu thiếu sách, sai số lượng hoặc không có mã thì in `Lỗi: ...`.
   - Chọn `"4"`: lấy top 3 tồn nhiều nhất qua `top_stock` và in ra.
   - Chọn `"5"`: in lời chào và `break`.
   - Khác `"1"`..`"5"`: báo không hợp lệ và lặp lại.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- Không được gọi `books.sort()` trực tiếp trên `books` vì làm thay đổi thứ tự các đầu sách đang lưu trong kho (ảnh hưởng khi xem kho ở chức năng 1 và thứ tự ưu tiên khi có sách tồn bằng nhau).
- Hàm `top_stock` dùng `sorted(books, key=..., reverse=True)[:k]`: tạo ra một danh sách mới chứa tham chiếu tới `n` đầu sách rồi cắt lấy `k` phần tử đầu, giữ nguyên danh sách `books` ban đầu và giữ thứ tự gốc cho các sách bằng tồn nhau. Bộ nhớ phụ tốn thêm là **O(n)** theo số đầu sách `n`.

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | O(n) | Duyệt qua toàn bộ n đầu sách để in và tính tổng số cuốn, tổng trị giá |
| 2. Nhập sách | O(n) | Phải duyệt tối đa n đầu sách để tìm mã trong kho trước khi cộng dồn hoặc thêm cuối |
| 3. Bán sách | O(n) | Phải duyệt tối đa n đầu sách để tìm mã cần bán rồi trừ tồn tại chỗ |
| 4. Top 3 tồn nhiều nhất | O(n log n) | Sắp xếp bản sao gồm n đầu sách theo số tồn giảm dần rồi lấy 3 phần tử đầu |
