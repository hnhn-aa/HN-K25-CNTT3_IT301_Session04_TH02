# Phân tích và thiết kế: Thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập và kiểu | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| :--- | :--- | :--- | :--- |
| Menu chính | Lựa chọn chức năng kiểu chuỗi ký tự, ép sang số nguyên từ 1 đến 5 | Hiển thị menu và chuyển sang chức năng tương ứng | Bẫy 4 khi menu sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và hỏi lại |
| 1. Xem lịch sử và điểm | Không nhập thêm, sử dụng danh sách bills kiểu list số nguyên | Danh sách từng hóa đơn có số thứ tự như 1. 45.000đ, cuối cùng in Điểm: p - Hạng: hạng | Bẫy 1 khi lịch sử rỗng: Chưa có hóa đơn nào. Bẫy 2 khi dưới 10.000đ: Hóa đơn vẫn hiện trong lịch sử nhưng cộng 0 điểm |
| 2. Thêm hóa đơn | Số tiền hóa đơn kiểu chuỗi ký tự, chuyển thành số nguyên trong khoảng 1.000 đến 5.000.000 | Đã thêm hóa đơn tiền. Điểm mới: p. | Bẫy 2 khi dưới 10.000đ: Thêm bình thường, điểm cộng thêm 0, ví dụ 5.000đ cộng 0 điểm, 10.000đ cộng 1 điểm. Bẫy 3 khi số tiền sai: Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000 |
| 3. Đếm hóa đơn lớn | Ngưỡng tiền kiểu chuỗi ký tự, chuyển thành số nguyên dương lớn hơn 0 | Có k hóa đơn từ ngưỡng trở lên. | Bẫy 1 khi lịch sử rỗng: Có 0 hóa đơn từ ngưỡng trở lên. Bẫy 3 khi ngưỡng sai: Lỗi: Ngưỡng phải là số nguyên dương |
| 4. Hóa đơn lớn nhất | Không nhập thêm, sử dụng danh sách bills kiểu list số nguyên | Hóa đơn lớn nhất: tiền | Bẫy 1 khi lịch sử rỗng: Chưa có hóa đơn nào. |
| 5. Thoát | Không nhập thêm | Cảm ơn quý khách. Hẹn gặp lại! và kết thúc chương trình | Không có |

## 2. Luồng chương trình

1. Khởi tạo: Nạp danh sách hóa đơn ban đầu SAMPLE_BILLS hoặc danh sách rỗng tùy cấu hình chạy.
2. Vòng lặp chính while True:
   - In tiêu đề và 5 lựa chọn của menu chính.
   - Đọc chuỗi lựa chọn từ người dùng.
   - Kiểm tra lựa chọn: Nếu không phải số nguyên từ 1 đến 5, in thông báo lỗi Bẫy 4 và quay lại đầu vòng lặp.
   - Điều hướng chức năng:
     - Chọn 1: Kiểm tra danh sách rỗng, nếu rỗng in Chưa có hóa đơn nào.; ngược lại duyệt in từng hóa đơn kèm định dạng tiền, gọi hàm total_points và hàm tier để in tổng điểm và hạng thẻ.
     - Chọn 2: Nhập chuỗi số tiền, kiểm tra hợp lệ là số nguyên từ 1000 đến 5000000. Nếu sai in lỗi Bẫy 3; nếu đúng thêm vào cuối danh sách bills, tính lại tổng điểm bằng hàm total_points và in kết quả.
     - Chọn 3: Nhập chuỗi ngưỡng, kiểm tra hợp lệ là số nguyên lớn hơn 0. Nếu sai in lỗi Bẫy 3; nếu đúng gọi hàm count_big và in số lượng hóa đơn đạt ngưỡng.
     - Chọn 4: Gọi hàm largest, nếu kết quả là None do danh sách rỗng thì in Chưa có hóa đơn nào.; ngược lại in giá trị hóa đơn lớn nhất đã định dạng.
     - Chọn 5: In Cảm ơn quý khách. Hẹn gặp lại! và thoát vòng lặp bằng lệnh break.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
| :--- | :--- | :--- | :--- |
| total_points | Danh sách rỗng thì trả về 0. | Lấy phần tử đầu chia lấy nguyên cho 10000 cộng với lời gọi đệ quy cho phần còn lại từ vị trí 1 trở đi. | Mỗi lần gọi cắt bỏ phần tử đầu, độ dài danh sách giảm đi 1 đơn vị là số nguyên không âm hữu hạn nên chắc chắn tiến về 0. |
| count_big | Danh sách rỗng thì trả về 0. | Cộng 1 nếu phần tử đầu lớn hơn hoặc bằng ngưỡng, ngược lại cộng 0, rồi cộng tiếp kết quả đệ quy phần còn lại. | Mỗi lần gọi truyền danh sách con ngắn hơn 1 phần tử; sau đúng số bước bằng độ dài danh sách sẽ chạm trường hợp cơ sở danh sách rỗng. |
| largest | Danh sách rỗng trả về None. Danh sách có 1 phần tử trả về chính phần tử đầu tiên. | Gọi đệ quy tìm giá trị lớn nhất của phần còn lại lưu vào max_rest; trả về phần tử đầu nếu nó lớn hơn max_rest, ngược lại trả về max_rest. | Độ dài danh sách giảm 1 sau mỗi lần gọi, chắc chắn thu gọn về danh sách 1 phần tử hoặc 0 phần tử nếu ban đầu rỗng và dừng. |

### Chuỗi lời gọi của total_points cho danh sách 45000, 120000, 59000

- Bước 1: Gọi total_points cho danh sách 45000, 120000, 59000 bằng 4 cộng total_points của danh sách 120000, 59000
- Bước 2: Gọi total_points cho danh sách 120000, 59000 bằng 12 cộng total_points của danh sách 59000
- Bước 3: Gọi total_points cho danh sách 59000 bằng 5 cộng total_points của danh sách rỗng
- Bước 4: Gọi total_points cho danh sách rỗng chạm trường hợp cơ sở nên trả về 0
- Bước 5: Trả ngược kết quả lên trên: 5 cộng 0 bằng 5, tiếp tục 12 cộng 5 bằng 17, cuối cùng 4 cộng 17 bằng 21

## 4. Hội viên có 5.000 hóa đơn

- Hiện tượng xảy ra: Chương trình sẽ bị dừng đột ngột và ném ra ngoại lệ RecursionError do vượt quá độ sâu đệ quy tối đa.
- Nguyên nhân:
  1. Mỗi lần gọi đệ quy trong các hàm trên chỉ giảm kích thước bài toán đi 1 phần tử, tạo ra chuỗi lời gọi lồng nhau sâu tới 5.001 tầng trên ngăn xếp lời gọi Call Stack.
  2. Theo mặc định, trình thông dịch Python giới hạn độ sâu đệ quy tối đa là 1.000 tầng để bảo vệ bộ nhớ khỏi tràn ngăn xếp Stack Overflow. Khi vượt ngưỡng này ở khoảng tầng thứ 1.000, Python tự động ngắt thực thi.
  3. Ngoài ra, việc cắt lát danh sách ở mỗi bước tạo ra 5.000 bản sao danh sách nhỏ dần, gây tốn bộ nhớ và giảm hiệu năng.