# PHẦN 1: Thông tin sinh viên

| **Hạng mục**| **Nội dung**|
|:--:| :--:|
| **Họ và tên** | Hoàng Nhất Long |
| **MSSV** | K235480106046| 
| **Lớp**| K59KTP.K01| 
---

# PHẦN 2: Trình bày bài tập
## Bài 1: Thông tin về Mit App Inventor
### Khái niệm
- MIT App Inventor là môi trường phát triển tích hợp (IDE) chạy trực tiếp trên nền tảng đám mây, ban đầu do Google khởi xướng và hiện được Viện Công nghệ Massachusetts (MIT) duy trì phát triển. Nền tảng này sử dụng ngôn ngữ lập trình trực quan dạng khối lắp ghép (dựa trên thư viện Google Blockly), cho phép xây dựng ứng dụng Android (và thử nghiệm trên iOS) hoàn chỉnh mà không cần viết cú pháp mã nguồn truyền thống như Java, Kotlin hay Dart.

- Trong môi trường làm việc của MIT App Inventor, người lập trình chuyển đổi linh hoạt giữa chế độ thiết kế giao diện (Designer) và không gian lắp ghép logic (Blocks) ở góc trên bên phải, nơi các khối sự kiện, biến toàn cục và hàm gọi API được ghép nối trực quan theo màu sắc.

### Mục đích
- MIT App Inventor được tạo ra nhằm đơn giản hóa quá trình phát triển ứng dụng di động, giúp người học và nhà phát triển tập trung vào tư duy thiết kế hệ thống và xử lý logic thay vì phải vật lộn với cú pháp code phức tạp hay cấu hình môi trường phát triển nặng nề.

- Hình thành tư duy lập trình hướng sự kiện (Event-Driven): Giúp người mới tiếp cận hiểu cách một ứng dụng di động phản hồi lại thao tác người dùng (chạm nút, vuốt màn hình) và sự kiện hệ thống (nhận dữ liệu mạng, thay đổi vị trí GPS, đọc cảm biến).

- Tạo nguyên mẫu nhanh (Rapid Prototyping): Dùng để dựng nhanh bản chạy thử nhằm kiểm chứng ý tưởng, luồng màn hình và trải nghiệm người dùng trước khi quyết định đầu tư viết mã chuyên sâu.

- Điều khiển phần cứng và IoT: Làm giao diện điều khiển từ xa trên điện thoại cho các dự án nhúng (Arduino, ESP32, robot) thông qua Bluetooth hoặc Wi-Fi một cách nhanh gọn.

- Chứng minh kiến trúc ứng dụng hoàn chỉnh: Một app mẫu trên MIT App Inventor thể hiện đầy đủ cả 3 lớp cốt lõi của lập trình di động gồm Giao diện (UI), Xử lý nghiệp vụ (Logic) và Dữ liệu (TinyDB, CloudDB, REST API).

- Khai thác tính năng đặc thù của thiết bị di động: Giúp dễ dàng tích hợp các phần cứng như GPS, camera, máy quét QR/Barcode, cảm biến gia tốc hay giọng nói mà không cần viết hàng trăm dòng code xin quyền (Permissions) phức tạp.

- Đóng gói và bàn giao thuận tiện: Xuất trực tiếp ra tệp cài đặt .apk để chạy demo thực tế trên điện thoại Android của giảng viên, kèm tệp dự án .aia để nộp mã nguồn khối lệnh.

### Kiến trúc và quy trình phát triển ứng dụng
Một dự án trên MIT App Inventor được tổ chức xoay quanh 3 giai đoạn khép kín:

1. Thiết kế giao diện (Designer): Cung cấp bảng thành phần (Palette) để kéo thả các đối tượng hiển thị trực quan (Button, TextBox, Label, ListView, Image, Canvas...) cùng các bộ bố cục (HorizontalArrangement, VerticalArrangement, TableArrangement) lên khung màn hình điện thoại ảo. Tại đây, thêm các thành phần chạy ngầm (Non-visible components) như cảm biến, cơ sở dữ liệu hay kết nối mạng.

2. Lập trình hành vi (Blocks): Hoạt động theo mô hình lập trình hướng sự kiện (Event-Driven Programming). Mỗi thành phần trên giao diện đều có sẵn các khối sự kiện riêng (ví dụ: khi nhấn nút, khi màn hình khởi tạo, khi nhận dữ liệu từ Web/Bluetooth) để ghép với các khối logic điều kiện (if-then-else), vòng lặp (for, while), danh sách (Lists) và thủ tục (Procedures).

3. Kiểm thử thời gian thực & Đóng gói (Build):

    -  Chạy thử tức thì: Kết nối điện thoại thật qua Wi-Fi bằng ứng dụng MIT AI2 Companion (quét mã QR) để kiểm tra giao diện và gỡ lỗi ngay lập tức mỗi khi thay đổi khối lệnh.

    - Xuất bản: Đóng gói trực tiếp dự án thành tệp cài đặt .apk (cài thẳng lên thiết bị Android để nộp bài/demo) hoặc .aab (chuẩn phát hành lên Google Play), đồng thời cho phép xuất mã nguồn dự án dưới dạng tệp .aia để lưu trữ.

### Ưu và nhược điểm
#### Ưu điểm 

- Tốc độ phát triển cực nhanh (Rapid Prototyping): Cơ chế kéo thả giao diện kết hợp ghép khối lệnh giúp loại bỏ hoàn toàn lỗi cú pháp (syntax error). Có thể dựng xong một ứng dụng có đủ giao diện, lưu trữ dữ liệu và gọi API chỉ trong vài giờ thay vì mất nhiều ngày cấu hình.

- Không đòi hỏi cấu hình máy tính cao: Toàn bộ môi trường thiết kế, biên dịch và đóng gói chạy trực tiếp trên trình duyệt web thông qua máy chủ đám mây của MIT, giúp lập trình mượt mà ngay cả trên laptop văn phòng cấu hình trung bình.

- Kiểm thử tức thì trên thiết bị thật (Live Testing): Thông qua ứng dụng MIT AI2 Companion, chỉ cần quét mã QR qua Wi-Fi để thấy mọi thay đổi về giao diện lẫn thuật toán cập nhật trực tiếp lên điện thoại mà không phải chờ xuất file cài đặt sau mỗi lần sửa.

- Khai thác phần cứng, cảm biến và IoT dễ dàng: Các tính năng vốn phức tạp khi viết code thuần (như xin quyền truy cập GPS, Camera, máy quét mã QR/Barcode, cảm biến gia tốc, nhận diện giọng nói, kết nối Bluetooth/BLE với Arduino hoặc ESP32) đều được đóng gói thành các khối lệnh trực quan, dễ dùng.

- Đáp ứng trọn vẹn kiến trúc ứng dụng mẫu cơ bản: Hỗ trợ sẵn lưu trữ cục bộ (TinyDB), lưu trữ đám mây thời gian thực (CloudDB), đọc/ghi tệp và giao tiếp RESTful API (Web component hỗ trợ HTTP GET/POST và phân tích cú pháp JSON).

- Khả năng mở rộng qua Extension (.aix): Khi các thành phần mặc định chưa đủ dùng, có thể nhập thêm các gói mở rộng do cộng đồng viết bằng Java/Kotlin để bổ sung tính năng nâng cao cho Android.

#### Hạn chế 
- Tùy biến giao diện (UI/UX) ở mức cơ bản: Hệ thống bố cục (Layout) và thành phần hiển thị còn đơn giản, khó tạo hiệu ứng chuyển cảnh mượt mà, danh sách cuộn hiệu năng cao (tương đương RecyclerView) hay các thành phần giao diện hiện đại theo chuẩn Material Design 3.

- Khó mở rộng với dự án lớn và làm việc nhóm: Khi ứng dụng vượt quá khoảng 8–10 màn hình (Screen) hoặc có quá nhiều khối lệnh trong một màn hình, trình duyệt web dễ bị giật lag. Ngoài ra, mã nguồn lưu dưới dạng tệp nén .aia nên rất khó quản lý phiên bản hoặc ghép code (merge) trên Git khi làm việc nhóm đông người.

- Hiệu năng và xử lý ngầm còn yếu: Ứng dụng chạy đơn luồng là chủ yếu, không phù hợp để làm game đồ họa nặng, xử lý video/âm thanh thời gian thực hoặc chạy các tiến trình ngầm (Background Service) phức tạp khi người dùng thoát ứng dụng.

- Hỗ trợ iOS chưa đồng đều với Android: Dù đã hỗ trợ chạy thử qua iOS Companion và xuất gói .ipa, phiên bản dành cho iPhone/iPad vẫn tồn tại một số lỗi tương thích riêng lẻ theo từng thành phần và hoàn toàn không sử dụng được các tệp mở rộng .aix của Android.

- Hạn chế cho mục đích thương mại hóa: Không tích hợp sẵn các dịch vụ chuyên sâu như cổng thanh toán in-app, xác thực người dùng đa nền tảng phức tạp hay khả năng can thiệp sâu vào API cấp hệ thống của hệ điều hành.

## bài 2: Thiết kế app đơn giản
*Xây dựng ứng dụng Giải phương trình bậc nhất* Có 3 màn hình 
- Screen1 (Màn hình chính): Giới thiệu đề bài, gồm nút chuyển sang màn hình giải toán và nút xem thông tin tác giả.
- Screen_TacGia (Màn hình 2): Hiển thị thông tin sinh viên thực hiện và nút quay lại.
- Screen_GiaiToan (Màn hình 3): Nhập hệ số $a, b$ (Input), nút bấm thực hiện tính toán và khung hiển thị nghiệm (Output).

### Bước 1: Tạo dự án và khởi tạo 3 màn hình
- Truy cập ai2.appinventor.mit.edu, đăng nhập tài khoản Google 
![alt text](images/image.png)

- Chọn Projects $\rightarrow$ Start new project, đặt tên là GiaiPTB1.
![alt text](images/image-1.png)

- Mặc định dự án có sẵn Screen1. Trên thanh công cụ phía trên, nhấn nút Add Screen... hai lần để tạo thêm 2 màn hình mới.
![alt text](images/image-2.png)

### Bước 2: Xây dựng Màn hình 1 (Screen1 – Thông báo bài toán)
1. Thiết kế giao diện (Tab Designer): Chọn Screen1 ở danh sách màn hình, kéo từ cột Palette (bên trái) vào khung điện thoại các thành phần sau và đổi tên (Rename) ở cột Components cho dễ quản lý:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Label | lblTieuDe1 | Text: ỨNG DỤNG GIẢI TOÁN, FontSize: 22, tích chọn FontBold|
| Label | lblDeBai |Text: Bài toán: Giải phương trình bậc nhất có dạng ax + b = 0 với các hệ số a, b nhập từ bàn phím., FontSize: 16| 
| Button | btnMoGiaiToan | Text: Bắt đầu giải bài, BackgroundColor: Blue, TextColor: White|
| Button | btnMoTacGia | Text: Xem thông tin tác giả, BackgroundColor: Yellow, TextColor: Red|

![alt text](images/image-4.png)

2. Lập trình chuyển màn hình (Tab Blocks): Chuyển sang góc trên bên phải, nhấn nút Blocks.
![alt text](images/image-3.png)

### Bước 3: Xây dựng Màn hình 2 (Screen_TacGia – Thông tin tác giả)
1. Thiết kế giao diện (Tab Designer) Chuyển sang màn hình Screen_TacGia, kéo thả 3 thành phần:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Label | lblTieuDe2 | Text: THÔNG TIN TÁC GIẢ, FontSize: 24, tích chọn FontBold|
| Label | lblThongTin | Text: Họ và tên: Hoàng Nhất Long \n Mã sinh viên: K235480106046 \n Lớp: K59KTP.K01 \n Học phần: Phát triển ứng dụng trên thiết bị di động \n Cảm ơn đã ghé qua! | 
| Button | btnQuayLai1 | Text: Quay lại màn hình chính|

![alt text](images/image-5.png)
2. Lập trình nút quay lại (Tab Blocks): Trong mục Blocks của Screen_TacGia, ghép khối lệnh đóng màn hình hiện tại để tự động trở về Screen1:
![alt text](images/image-7.png)

### Bước 4: Xây dựng Màn hình 3 (Screen_GiaiToan – Nhập Input & Xuất Output)
1. Thiết kế giao diện (Tab Designer): Chuyển sang màn hình Screen_GiaiToan, kéo thả các thành phần phục vụ nhập liệu, xử lý và hiển thị kết quả:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Label | lblTieuDe3 | Text: GIẢI PHƯƠNG TRÌNH ax + b = 0, FontSize: 20, tích chọn FontBold|
| TextBox | txtHeSoA | Hint: Nhập hệ số a, tích chọn NumbersOnly (chỉ hiện bàn phím số) |
| TextBox | txtHeSoB | Hint: Nhập hệ số b, tích chọn NumbersOnly | 
| Button | btnGiai | Text: GIẢI BÀI TOÁN, BackgroundColor: Green, TextColor: Black, tích chọn FontBold|
| Label | lblKetQua | Text: Kết quả sẽ hiển thị tại đây..., FontSize: 18, TextColor: Red|
| Button | btnQuayLai2 | Text: Quay lại trang chủ|

![alt text](images/image-8.png)

2. Lập trình thuật toán giải toán (Tab Blocks): Chuyển sang tab Blocks của Screen_GiaiToan

![alt text](images/image-9.png)

### Bước 5: Chạy thử trực tiếp và Xuất 
- Sau khi bấm Build $\rightarrow$ Android App (.apk) trên MIT App Inventor, hệ thống biên dịch dự án thành một ứng dụng Android độc lập hoàn chỉnh. 
- File .apk (Android Package): Là tệp cài đặt ứng dụng hoàn chỉnh dành cho hệ điều hành Android (tương tự tệp .exe trên máy tính Windows). Dùng tệp này để cài đặt ứng dụng lên điện thoại thật hoặc trình giả lập để chạy độc lập mà không cần mở trình duyệt web hay kết nối Wi-Fi với máy tính nữa. 
- Mã QR hiển thị trên màn hình: Là đường dẫn tải trực tiếp tệp .apk từ máy chủ của MIT. Quét mã này để tải thẳng bộ cài về máy mà không cần cắm cáp USB hay gửi tệp qua mạng. Lưu ý: Mã QR khi Build APK chỉ có hiệu lực trong 2 giờ (khác với mã QR ở mục Connect $\rightarrow$ AI Companion dùng để chạy thử trực tiếp).

## Đánh giá
- Ưu điểm đạt được: 
    - Kiến trúc đa màn hình rõ ràng: Phân tách rành mạch 3 màn hình theo chức năng (Trang chủ giới thiệu bài toán, Trang thông tin tác giả, Trang xử lý nghiệp vụ), sử dụng cơ chế close screen khi quay lại giúp tối ưu bộ nhớ thiết bị.
    - Xử lý logic chặt chẽ và an toàn: Bắt được ngoại lệ khi người dùng bỏ trống dữ liệu đầu vào (is empty), khóa bàn phím nhập chữ bằng thuộc tính NumbersOnly, đồng thời biện luận đầy đủ cả 3 trường hợp của phương trình bậc nhất ($a = 0, b = 0$; $a = 0, b \neq 0$; $a \neq 0$).
    - Tính đóng gói và triển khai thực tế: Xuất thành công tệp cài đặt .apk độc lập, chạy ổn định trên cả thiết bị Android thật lẫn trình mô phỏng.

- Hạn chế và hướng nâng cấp: 
    - Khi nghiệm là số thập phân vô hạn tuần hoàn (ví dụ $a = 3, b = -1$ cho ra $x = 0.33333...$), kết quả chưa được làm tròn gọn đến 5 chữ số thập phân.
    - Chưa có nút Xóa nhanh (Reset) để làm trống cả hai ô nhập liệu và kết quả cũ cho lượt tính tiếp theo.

# Phần 3: Ứng dụng .apk
![alt text](images/image-10.png)

![alt text](images/image-11.png)

![alt text](images/image-12.png)