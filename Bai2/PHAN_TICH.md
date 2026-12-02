Phân tích và thiết kế: kho sách Fahasa

1. Input / Output
| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho sách | Danh sách sách (list) | Hiển thị mã sách, tên sách, số lượng tồn, giá bán và tổng số đầu sách, tổng số cuốn, tổng giá trị tồn kho. | Nếu kho trống: Kho sách đang trống. |
| 2. Nhập sách | Mã sách (str), tên sách (str), giá bán (str), số lượng (str) | Nếu mã đã có thì cộng thêm số lượng. Nếu mã mới thì thêm sách vào cuối kho. | Mã sách không được để trống; Mã sách FB001 đã có trong kho; Tên sách không được để trống; Giá bán phải là số nguyên dương; Số lượng phải là số nguyên dương. |
| 3. Bán sách | Mã sách (str), số lượng bán (str) | Trừ số lượng tồn và thông báo số sách còn lại. | Mã sách FB999 không có trong kho; Số lượng phải là số nguyên dương; Không đủ sách: còn 12 cuốn. |
| 4. Top 3 sách tồn nhiều nhất | Danh sách sách (list), số lượng cần lấy (int) | Hiển thị 3 đầu sách có số lượng tồn cao nhất. | Nếu kho trống: Kho sách đang trống. |
| Menu | Lựa chọn (str) | Gọi chức năng tương ứng hoặc thoát chương trình. | Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

2. Luồng chương trình

1. Khởi tạo danh sách sách mẫu bằng hàm make_books().
2. Hiển thị menu chính gồm 5 chức năng.
3. Nhận lựa chọn từ người dùng.
4. Nếu chọn 1: Hiển thị danh sách sách và thống kê kho.
5. Nếu chọn 2: Nhập mã sách, kiểm tra mã đã tồn tại chưa. Nếu có thì cộng số lượng, nếu chưa có thì thêm sách mới.
6. Nếu chọn 3: Tìm sách theo mã, kiểm tra số lượng bán và cập nhật số lượng tồn.
7. Nếu chọn 4: Sắp xếp sách theo số lượng tồn giảm dần và hiển thị 3 sách đầu tiên.
8. Nếu chọn 5: In thông báo đóng sổ kho và kết thúc chương trình.
9. Nếu lựa chọn không hợp lệ: In thông báo lỗi và quay lại menu chính.

3. Top 3 và thứ tự của kho; bộ nhớ phụ
Hàm top_stock() sử dụng sorted() để sắp xếp sách theo số lượng tồn giảm dần.
Ví dụ, kết quả Top 3 ban đầu là:
- FB002 – Nhà Giả Kim: 25 cuốn.
- FB004 – Cây Cam Ngọt Của Tôi: 25 cuốn.
- FB001 – Đắc Nhân Tâm: 12 cuốn.
Nếu hai sách có số lượng tồn bằng nhau thì giữ thứ tự xuất hiện ban đầu trong kho.
Sử dụng sorted() thay vì books.sort() vì sorted() tạo ra danh sách mới, không làm thay đổi thứ tự của danh sách kho ban đầu.
Hàm top_stock() cần bộ nhớ phụ O(n) vì tạo danh sách mới để sắp xếp.
Hàm stock_summary() chỉ sử dụng các biến để cộng dồn tổng số sách, tổng số cuốn và tổng giá trị, không tạo danh sách phụ nên bộ nhớ phụ là O(1).


4. Big-O
| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| stock_summary() | O(n) | Duyệt qua toàn bộ danh sách sách để tính tổng. |
| find_book() | O(n) | Tìm kiếm lần lượt từng sách trong danh sách. |
| add_stock() | O(1) | Chỉ cộng số lượng vào một đầu sách. |
| add_book()| O(n) | Phải kiểm tra mã sách đã tồn tại chưa trước khi thêm. |
| sell_book() | O(n) | Phải tìm sách theo mã trước khi bán. |
| top_stock() | O(n log n) | Sắp xếp toàn bộ danh sách sách theo số lượng tồn. |

