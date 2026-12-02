# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Không có | Danh sách đánh số thứ tự từng đầu sách và dòng Tổng: <a> đầu sách, <b> cuốn, trị giá <c> | Kho rỗng: Kho sách đang trống. |
| 2. Nhập sách | code (str), qty_text (str); nếu mã mới nhập thêm title (str), price_text (str) | Mã cũ: Đã cộng thêm sách. Tồn mới: <n>.<br>Mã mới: Đã thêm sách mới <MÃ>. Kho có <n> đầu sách. | Lỗi: Mã sách không được để trống<br>Lỗi: Tên sách không được để trống<br>Lỗi: Giá bán phải là số nguyên dương<br>Lỗi: Số lượng phải là số nguyên dương |
| 3. Bán sách | code (str), qty_text (str) | Đã bán. <Tên sách> còn <n> cuốn. | Lỗi: Mã sách <MÃ> không có trong kho<br>Lỗi: Số lượng phải là số nguyên dương<br>Lỗi: Không đủ sách: còn <n> cuốn |
| 4. Top 3 tồn | Không có | Top 3 sách tồn nhiều nhất: kèm tối đa 3 dòng đánh số thứ tự | Kho rỗng: Kho sách đang trống. |
| Menu | choice (str) | Thực thi chức năng tương ứng (1-4) hoặc in Đã đóng sổ kho. Hẹn gặp lại! (5) | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo danh sách books bằng make_books().
2. Bắt đầu vòng lặp vô hạn while True:
   - Gọi show_menu() và nhận chuỗi lựa chọn choice từ người dùng.
   - Nếu choice == "1": gọi show_books(books) để duyệt in danh sách và gọi stock_summary(books) tính tổng.
   - Nếu choice == "2": gọi receive_menu(books), tìm sách bằng find_book(); nếu có gọi add_stock(), nếu chưa có nhập đủ thông tin và gọi add_book(); bắt ValueError để in lỗi.
   - Nếu choice == "3": gọi sell_menu(books), nhận mã và số lượng rồi gọi sell_book(); bắt ValueError để in lỗi.
   - Nếu choice == "4": gọi top_menu(books) lấy danh sách từ top_stock(books, 3) và in ra.
   - Nếu choice == "5": in thông báo thoát và break khỏi vòng lặp.
   - Trường hợp khác: in thông báo lựa chọn không hợp lệ và lặp lại bước 2.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không sắp xếp thẳng trên danh sách kho:** Danh sách books lưu thứ tự nhập/quản lý gốc của cửa hàng. Nếu dùng books.sort() trực tiếp sẽ làm xáo trộn vị trí các đầu sách trong kho và phá vỡ thứ tự hiển thị ở Chức năng 1. Ngoài ra, thuật toán Timsort của Python (sorted()) có tính ổn định (stable), nên khi dùng sorted(books, key=lambda b: b[2], reverse=True) các đầu sách bằng số tồn tự động giữ nguyên thứ tự gốc mà không làm thay đổi books.
- **Bộ nhớ phụ:** Hàm sorted(books, ...) tạo một danh sách bản sao mới chứa tham chiếu tới $n$ phần tử của kho và mảng tạm phục vụ trộn của Timsort, do đó tốn thêm bộ nhớ phụ là $O(n)$ (lát cắt [:3] tốn $O(1)$).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem kho sách | $O(n)$ | Duyệt qua toàn bộ $n$ đầu sách một lần để in chi tiết và cộng dồn tổng số cuốn, tổng giá trị. |
| 2. Nhập sách | $O(n)$ | Tìm kiếm tuyến tính mã sách qua $n$ phần tử bằng find_book(); thao tác cộng tồn hoặc append() cuối list tốn $O(1)$. |
| 3. Bán sách | $O(n)$ | Tìm kiếm tuyến tính mã sách qua $n$ phần tử bằng find_book(); kiểm tra tồn kho và trừ số lượng tốn $O(1)$. |
| 4. Top 3 sách tồn nhiều nhất | $O(n \log n)$ | Sắp xếp bản sao danh sách $n$ đầu sách theo số lượng tồn giảm dần bằng hàm sorted() (Timsort), sau đó cắt 3 phần tử đầu tốn $O(1)$. |