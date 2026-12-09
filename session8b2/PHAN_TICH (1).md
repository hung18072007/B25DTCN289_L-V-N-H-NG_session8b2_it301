# Phân tích lỗi: gộp danh sách phát được chia sẻ

## 1. Hình vẽ hai danh sách sau lệnh target.tail.next = source.head


mine:   ZM001 -> ZM002 -> ZM003 -> ZM003 -> ZM004 -> ZM005 -> None
                                  ^
shared:                           |
                                  +-> ZM003 -> ZM004 -> ZM005 -> None


Các node ZM003 thứ hai, ZM004, ZM005 được dùng chung giữa hai danh sách.

## 2. Vì sao ZM006 xuất hiện trong danh sách của tôi?

Vì hai danh sách dùng chung node. Khi shared thêm ZM006, mine cũng nhìn thấy node mới thông qua liên kết chung.

## 3. mine.tail trỏ tới đâu sau lệnh nối? Gọi mine.add_last("ZM007") thì hai danh sách ra sao?

mine.tail vẫn trỏ tới ZM003 đầu tiên.

Khi gọi mine.add_last("ZM007"), ZM007 được nối sau ZM003 đầu tiên, làm mất liên kết tới ZM003 thứ hai, ZM004 và ZM005 trong mine. Danh sách shared vẫn giữ các node đó.

## 4. Cách đưa từng bài của source vào target để hai danh sách độc lập

Duyệt source bằng biến current và dùng target.add_last(current.value) để tạo node mới cho target.

## 5. Cách kiểm tra bài đã có; khi nào tăng biến đếm

Dùng  target.find(current.value) để kiểm tra.

Nếu kết quả là None thì bài chưa có. Chỉ tăng biến đếm sau khi thêm bài thành công.

## 6. Vì sao target rỗng báo AttributeError? Cách mới có cần xử lý riêng không?

target.tail là None nên truy cập target.tail.next gây AttributeError.

Cách mới dùng add_last nên tự xử lý danh sách rỗng, không cần trường hợp riêng.

## 7. Chi phí của cách làm đúng theo n và m; phần tốn nhất

Độ phức tạp thời gian là O(m × n), với n là số bài trong target và m là số bài trong source.

Phần tốn nhất là tìm kiếm từng bài trong target để kiểm tra trùng.

## 8. Khi nào nối thẳng hai danh sách là chấp nhận được?

Khi hai danh sách được phép dùng chung node, không cần độc lập, không cần loại trùng và việc chia sẻ dữ liệu được quản lý rõ ràng.
