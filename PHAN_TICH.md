# Phân tích và thiết kế hệ thống điều hướng bài báo VnExpress

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem bài đang đọc | Không có | `Đang đọc: A100` hoặc mã bài hiện thời | Không phát sinh lỗi |
| `visit(reader, text)` | `Reader`, `str` | Quy đổi mã thành chữ hoa, lưu `current`, trả về mã định danh | Mã không đúng quy cách: `Mã bài phải có dạng A và 3 chữ số`; đọc trùng bài đang mở: `Bạn đang đọc bài A202`; truy cập mới sẽ xóa sạch `forward`; lịch sử `back` tối đa 5 bài |
| `go_back(reader)` | `Reader` | Quay về bài gần nhất trong lịch sử `back`, trả về mã bài | `Không có bài để quay lại` khi danh sách `back` trống |
| `go_forward(reader)` | `Reader` | Tiến tới bài vừa rời đi trước đó, trả về mã bài | `Không có bài để tiến tới` khi danh sách `forward` trống |
| `history(reader, which)` | `Reader`, `str` (`back` hoặc `forward`) | Trả về danh sách mã bài, bài sẽ đến trước đặt ở đầu | Không có dữ liệu: trả về `[]`, giao diện in `(trống)`; không làm thay đổi `back`, `forward` |
| Thoát | Lựa chọn `6` (`str`) | `Cảm ơn bạn đã đọc VnExpress!` | Menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 6.`; menu con: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo đối tượng `Reader` với `current = A100`, `back = deque(maxlen=5)`, `forward = []`.
2. Chức năng xem bài: in ra mã bài tại biến `current`.
3. Chức năng mở bài: chuẩn hóa chuỗi và kiểm tra tính hợp lệ; nếu trùng với `current` thì báo lỗi; ngược lại, đưa `current` cũ vào ngăn xếp `back`, cập nhật mã mới vào `current` và dọn sạch ngăn xếp `forward`.
4. Chức năng quay lại: nếu `back` trống thì báo lỗi; nếu có dữ liệu, đưa `current` hiện tại vào `forward`, lấy phần tử cuối từ `back` làm `current` mới.
5. Chức năng tiến tới: nếu `forward` trống thì báo lỗi; nếu có dữ liệu, đưa `current` hiện tại vào `back`, lấy phần tử cuối từ `forward` làm `current` mới.
6. Chức năng xem lịch sử: gọi hàm `history()` theo hướng yêu cầu và xuất danh sách sắp xếp theo thứ tự bài sẽ tới trước; hàm `history()` bảo toàn nguyên trạng hai ngăn xếp.
7. Vòng lặp điều hướng tiếp tục chạy cho đến khi người dùng chọn phím `6`.

## 3. Trạng thái sau từng thao tác

| Thao tác | current | back (cũ -> mới) | forward (đáy -> đỉnh) |
|---|---|---|---|
| Khởi tạo | A100 | [] | [] |
| Quay lại khi rỗng | A100 | [] | [] |
| Mở A201 | A201 | [A100] | [] |
| Mở A202 | A202 | [A100, A201] | [] |
| Mở lại A202 hoặc mã sai | A202 | [A100, A201] | [] |
| Quay lại | A201 | [A100] | [A202] |
| Quay lại | A100 | [] | [A202, A201] |
| Xem lịch sử Tiến tới | A100 | [] | [A202, A201] |
| Tiến tới A201 | A201 | [A100] | [A202] |
| Mở A305 | A305 | [A100, A201] | [] |
| Tiến tới khi rỗng | A305 | [A100, A201] | [] |
| Mở A306 | A306 | [A100, A201, A305] | [] |
| Mở A307 | A307 | [A100, A201, A305, A306] | [] |
| Mở A308 | A308 | [A100, A201, A305, A306, A307] | [] |
| Mở A309 | A309 | [A201, A305, A306, A307, A308] | [] |
| Xem lịch sử Quay lại | A309 | [A201, A305, A306, A307, A308] | [] |
| Xem lịch sử Tiến tới | A309 | [A201, A305, A306, A307, A308] | [] |

## 4. deque(maxlen) và Big-O

Sử dụng cấu trúc danh sách thông thường kèm theo thao tác xóa phần tử đầu bằng `pop(0)` khi đầy sẽ bắt buộc dịch chuyển các phần tử còn lại sang bên trái, gây tốn kém O(n) mỗi lần thao tác. Khi lịch sử duyệt trang vượt ngưỡng liên tục, việc dời chỗ lặp lại làm giảm hiệu năng chương trình.

Cấu trúc `deque(maxlen=5)` tự động khống chế số lượng phần tử không quá 5. Khi thực hiện `append()` khi đã đủ dung lượng, phần tử cũ nhất ở đầu tự động bị loại bỏ; phần tử mới luôn được bảo toàn. Các thao tác thêm và bớt ở hai đầu deque đạt độ phức tạp tối ưu O(1).

| Thao tác | Big-O | Lý do |
|---|---|---|
| `visit` | O(f) | Xác thực mã và đưa vào `back` là O(1); lệnh `forward.clear()` giải phóng f phần tử đang chờ |
| `go_back` | O(1) | Lấy phần tử cuối deque và đưa vào danh sách |
| `go_forward` | O(1) | Lấy phần tử cuối danh sách và đưa vào deque giới hạn 5 |
| `history` | O(b) hoặc O(f) | Duyệt và kết xuất danh sách theo chiều đảo ngược của ngăn yêu cầu |

Trong bảng trên, b là số lượng bài trong `back` (tối đa 5), f là số lượng bài trong `forward`. Hàm `history()` chỉ đọc thông tin và không làm biến đổi trạng thái `back` hay `forward`.
