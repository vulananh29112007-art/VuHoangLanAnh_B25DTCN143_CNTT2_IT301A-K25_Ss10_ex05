# Phân tích và thiết kế: hàng đợi thanh toán MoMo

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem hàng đợi** | Không nhập (`queue`: `PaymentQueue`) | In từng dòng `<mã> \| <sđt> \| <số tiền>` từ đầu hàng tới cuối hàng, dòng cuối in `"Đang chờ: <n> yêu cầu"`. | - Hàng đợi rỗng: in `"Hàng đợi đang trống."`. |
| **2. Gửi yêu cầu** | `phone_text` (`str`), `amount_text` (`str`) | Cấp mã `YCxxxxx` tăng dần, đẩy vào cuối `deque` và in `"Đã nhận <mã>: <số tiền>."`. | - SĐT không đủ 10 chữ số hoặc không bắt đầu bằng `0`: `"Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0"`.<br>- Số tiền không phải số nguyên trong `[1.000, 50.000.000]`: `"Lỗi: Số tiền phải là số nguyên từ 1.000 đến 50.000.000"`. |
| **3. Xử lý yêu cầu** | `k_text` (`str` số nguyên dương) | Lấy tối đa `k` yêu cầu từ đầu hàng bằng `popleft()`, in từng dòng `"Đã xử lý <mã>: <số tiền>"` và tổng kết số đã xử lý / còn lại. | - `k` không phải số nguyên dương (`0`, âm, chữ): `"Lỗi: Số yêu cầu phải là số nguyên dương"`.<br>- Hàng đợi đang trống: `"Lỗi: Không có yêu cầu đang chờ"`.<br>- `k` lớn hơn số yêu cầu hiện có: xử lý hết toàn bộ hàng đợi mà không lỗi. |
| **4. Đo ba cách cài hàng đợi** | Không nhập (`SIZES = (20000, 40000, 80000)`) | In bảng thời gian (ms) xả hết `n` phần tử cho `list.pop(0)`, `LinkedQueue`, `deque` và dòng so sánh số byte của `list` với `deque` tại `80.000` phần tử. | - Dựng sẵn 3 hàng đợi bên ngoài khối bấm giờ để chỉ đo đúng chi phí lấy hết phần tử từ đầu. |
| **Menu chính** | `choice` (`str`: `"1"`–`"5"`) | Điều hướng tới chức năng tương ứng; chọn `"5"` in `"MoMo cảm ơn bạn!"` và thoát chương trình. | - Nhập ngoài `"1"`–`"5"`: `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."`. |

## 2. Luồng chương trình

```text
1. Khởi tạo hàng đợi mẫu queue = make_queue() gồm 4 yêu cầu (YC00001 đến YC00004).
2. Lặp vô tận:
   - In menu chính (1..5) và đọc lựa chọn choice.
   - choice == "1": gọi view_queue(queue) để duyệt qua queue.requests và hiển thị danh sách chờ.
   - choice == "2": nhận SĐT, số tiền -> gọi submit(queue, phone, amount) trong try-except ValueError.
   - choice == "3": nhận số lượng k -> gọi process(queue, k) để popleft tối đa k phần tử đầu hàng trong try-except ValueError.
   - choice == "4": gọi handle_benchmark() -> chạy bench_drain((20000, 40000, 80000)) và memory_report(80000), in kết quả.
   - choice == "5": in "MoMo cảm ơn bạn!" và thoát vòng lặp.
   - Lựa chọn sai: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." và tiếp tục vòng lặp.