# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | Cách xem; cách 2 thêm số voucher k | Cách 1 in hết kèm Tổng số voucher và tổng giá trị; cách 2 in k voucher gần nhất, mới nhất trước | Lô rỗng: Lô voucher đang trống. k sai: Lỗi: Số voucher phải là số nguyên dương. Chọn sai: Lựa chọn không hợp lệ |
| 2 | Mã voucher, giá trị nghìn đồng | Phát vào cuối lô, in Đã phát kèm mã, giá trị và tổng số voucher | Giữ nguyên lô và báo lỗi: sai định dạng mã LZ và 8 ký tự chữ số, hoặc giá trị khác 10, 20, 50, 100 |
| 3 | Cách kiểm tra | In Mã trùng kèm số lần theo thứ tự mã tăng dần, không đổi lô gốc | Không có trùng, lô rỗng hoặc 1 voucher: Không có mã trùng. Chọn sai: Lựa chọn không hợp lệ |
| 4 | Không nhập | Bảng thời gian và tỉ lệ tăng của hai giải pháp với n = 1000, 2000, 4000 | Không có |
| Menu chính, menu phụ | Lựa chọn chức năng | Chạy chức năng 1 đến 4; chọn 5 in Đã khóa lô voucher. Tạm biệt! và thoát | Menu chính sai: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. Menu phụ sai: Lựa chọn không hợp lệ |

## 2. Luồng chương trình

Tạo lô voucher mẫu gồm 7 voucher
Lặp lại việc in menu chính và đọc lựa chọn từ 1 đến 5
Chọn 1: nếu lô rỗng thì thông báo; ngược lại hiện menu phụ xem toàn bộ kèm tổng giá trị hoặc xem k voucher gần nhất
Chọn 2: nhập mã và giá trị, kiểm tra hợp lệ rồi thêm vào cuối lô
Chọn 3: hiện menu phụ chọn giải pháp 1 hoặc giải pháp 2, tìm và in các mã trùng theo thứ tự tăng dần
Chọn 4: chạy benchmark bằng timeit trên 3 cỡ dữ liệu rồi in bảng so sánh
Chọn 5: in lời chào và thoát. Chọn sai menu thì báo lỗi rồi hỏi lại

## 3. Hai giải pháp tìm mã trùng

### Giải pháp 1

Ý tưởng: Lấy danh sách các mã từ lô, duyệt từng mã; nếu mã chưa xét thì dò toàn bộ danh sách để đếm số lần xuất hiện, nếu từ 2 lần trở lên thì lưu vào kết quả, cuối cùng sắp xếp kết quả tăng dần theo mã. Không dùng dict hay set và không làm đổi lô gốc.

Minh họa trên lô mẫu (LZ8K2Q1A, LZ3M9P0B, LZ8K2Q1A, LZ7T4R2C, LZ3M9P0B, LZ1X5W6D, LZ8K2Q1A):
Xét LZ8K2Q1A: đếm cả lô được 3 lần, ghi
Xét LZ3M9P0B: đếm cả lô được 2 lần, ghi
Gặp lại LZ8K2Q1A: đã xét nên bỏ qua
Xét LZ7T4R2C và LZ1X5W6D: chỉ có 1 lần nên không ghi
Sắp xếp kết quả thu được: LZ3M9P0B, LZ8K2Q1A

Mã giả:
Tạo list codes chứa mã của các voucher, list checked rỗng, list duplicates rỗng
Với mỗi code trong codes: nếu code đã có trong checked thì bỏ qua; ngược lại thêm code vào checked, đếm số lần code xuất hiện trong codes, nếu lớn hơn hoặc bằng 2 thì thêm vào duplicates
Sắp xếp duplicates tăng dần theo mã và trả về

### Giải pháp 2

Ý tưởng: Tạo một list mới chỉ chứa mã rồi sắp xếp tăng dần bằng sorted() để mọi mã giống nhau đứng liền kề nhau. Sau đó duyệt một lượt duy nhất để đếm độ dài từng đoạn mã giống nhau; đoạn nào từ 2 trở lên thì thêm vào kết quả. Kết quả tự động tăng dần theo mã, không dùng dict hay set và không làm đổi lô gốc.

Minh họa trên lô mẫu:
Sắp xếp các mã: LZ1X5W6D, LZ3M9P0B, LZ3M9P0B, LZ7T4R2C, LZ8K2Q1A, LZ8K2Q1A, LZ8K2Q1A
Duyệt đếm từng nhóm liền kề: LZ1X5W6D có 1 lần, LZ3M9P0B có 2 lần nên ghi, LZ7T4R2C có 1 lần, LZ8K2Q1A có 3 lần nên ghi
Kết quả: LZ3M9P0B, LZ8K2Q1A

Mã giả:
Nếu lô có ít hơn 2 voucher thì trả về list rỗng
Tạo sorted_codes là danh sách mã đã sắp xếp tăng dần
Đặt current_code là phần tử đầu, count = 1, duyệt từ phần tử thứ hai: nếu trùng current_code thì tăng count; nếu khác thì kiểm tra count >= 2 để ghi vào duplicates rồi gán lại current_code và count = 1
Sau vòng lặp, kiểm tra lần cuối nếu count >= 2 thì ghi vào duplicates và trả về

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
| --- | --- | --- |
| Tốc độ | O(n^2), chậm nhanh khi n lớn | O(n log n), rất nhanh |
| Bộ nhớ phụ | O(n) cho danh sách mã và danh sách đã xét | O(n) cho bản sao danh sách mã đã sắp xếp |
| Độ dễ đọc | Rất dễ hiểu, suy nghĩ trực tiếp | Khá dễ đọc, thêm bước gộp nhóm liền kề |
| Dễ bảo trì | Dễ sửa nhưng khó tối ưu thêm | Dễ bảo trì, cấu trúc rõ ràng 2 bước |
| Phù hợp lô 200.000 mã | Không phù hợp | Rất phù hợp |

Phiên bản Python, máy đo: Python 3.14.4, máy Windows.

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
| --- | --- | --- |
| 1.000 | 16.4 | 0.1 |
| 2.000 | 58.8 (x3.6) | 0.2 (x1.8) |
| 4.000 | 281.6 (x4.8) | 0.4 (x1.9) |

Lựa chọn và lý do: Chọn Giải pháp 2 cho lô 200.000 mã. Khi n gấp đôi, Giải pháp 1 tăng khoảng 4 lần (O(n^2)) nên lên 200.000 mã sẽ không thể xong trước giờ mở bán; còn Giải pháp 2 chỉ tăng khoảng 2 lần (O(n log n)), nhanh hơn hàng trăm lần ở 4.000 mã và xử lý 200.000 mã chỉ trong chưa tới 1 giây trong khi vẫn giữ nguyên lô gốc và không cần dict hay set
