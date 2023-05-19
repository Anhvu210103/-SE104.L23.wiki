# **Xây dựng trang web bán đồ điện tử**
## <br>Thành viên 
1. Phạm Anh Vũ
2. Lê Quốc Trung
3. Nguyễn Trọng Doanh


## <br>1. Giới thiệu


### 1.1 Mục tiêu
Mục đích của tài liệu này là đê cung cấp mô tả chi tiết về các yêu cầu cho website/phần mềm hỗ trợ cho việc bán hàng online. Nó sẽ minh họa mục đích cụ thể và thông tin chi tiết cho việc phát triển phần mềm bao gồm: các ràng buộc của phần mềm, giao diện người dùng, tương tác với các ứng dụng bên ngoài. Nó được đề xuát cho khách hàng phê duyệt và là tài liệu tham khảo đầu vào cho các giai đoạn thiết kế, lập trình, kiểm thử trong quy trình xây dựng website/phần mềm này.

### 1.2 Phạm vi phần mềm
Website bán hàng online sẽ giúp cho việc khách hàng thanh toán, tìm sản phẩm, tìm hiểu về sản phẩm,... dễ dàng hơn, tiện lợi hơn, tiết kiệm thời gian hơn. Đồng thời cũng giúp cho người quản lý dễ dàng trong việc thống kế, kiểm soát doanh thu của cửa hàng cũng như là nhân viên.
### 1.3 Yêu cầu chung
* Xây dựng trang web mua bán các món hàng điện tử một cách dễ dàng thuận tiện
* Xây dựng trang web quản lí trang web bán hàng 
* Tìm hiểu và tham kháo cách tạo một trang web bán hàng

### 1.4 Các thuật ngữ
|   Thuật ngữ  |      Định nghĩa       |                         Giải thích                       | 
| :----------- | :-------------------- | :------------------------------------------------------- | 
| User         | Người dùng            | Khách hàng sử dụng website cho mục đích mua sắm          |
| *Users       | Người dùng đặc biệt   | Khách hàng đã đăng ký tài khoản tại website của cửa hàng |
| Use cases    | Trường hợp sử dụng    | Trường hợp sử dụng các tính năng của website             |
| User Stories | Câu chuyện người dùng | Các yêu cầu của chủ về website của cửa hàng              | 


## <br>2. Mô tả chung

### 2.1 Mục tiêu phần mềm
* Hiểu biết hình thức kinh doanh trên sàn thương mại điện tử
* Hiểu biết về các giải pháp xây dựng một website thương mại điện tử
* Xây dựng một website mang lại thuận tiện cho người dùng, tiết kiệm thời gian khi có nhu cầu mua một sản phẩm
* Xây dựng Website giúp cho nhân viên quản lý thông tin một cách trực quan, thuận tiện
* Đối tượng người dùng: Phục vụ cho tất cả mọi người có nhu cầu mua sắm các sản phẩm thể thao
### 2.2 Mô tả hệ thống
Hệ thống bao gồm 3 đối tượng truy cập vào hệ thống: User, nhân viên làm việc tại cửa hàng, chủ quản lý cửa hàng. User sẽ là người truy cập vào hệ thống bán hàng thông qua website của cửa hàng. Nhân viên và chủ cửa hàng sẽ truy cập vào hệ thống bán hàng.  
_Hình ảnh mô tả trực quan quyền và cách truy cập của các đối tượng_  
![doanh](https://github.com/Anhvu210103/-SE104.L23/assets/102360639/57c07dc2-2b47-4727-9594-f96f3ad79835)

### 2.3 Yêu cầu chung của hệ thống
Hệ thống bao gồm 2 phần: Quản lý hệ thống bán hàng trên website và Quản lý thông tin hệ thống bao gồm: nhân viên, khách hàng, doanh thu của cửa hàng.
1. Quản lý hệ thống bán hàng trên website: 
 * Hiển thị các sản phẩm cửa hàng có (tên sản phẩm, số lượng còn lại, loại, màu, giá,...).
 * Nhận thông tin sản phẩm đặt mua (tên sản phẩm, loại, màu, số lượng,...).
 * Nhận thông tin cần thiết để gửi sản phẩm đi (tên, phường, thị xã, tỉnh, số điện thoại, hình thức thanh toán,...).

> _Chèn hình ảnh_

2. Quản lý thông tin hệ thống:
 * Lưu trữ thông tin về các loại sản phẩm cửa hàng đang có (Tên sản phẩm, loại, số lượng còn lại,...)
 * Lưu trữ thông tin về nhân viên (Họ tên, số điện thoại, địa chỉ cư trú, chức vụ,..).
 * Lưu trữ thông tin về các khách hàng mua sản phẩm của cửa hàng (Họ tên, số điện thoại, các sản phẩm đã mua,...).
 * Lưu trữ thông tin về doanh thu của cửa hàng (Ngày, tháng, quý,...).

### 2.3 Yêu cầu phi chức năng
Dung lượng website vừa phải, thiết kế đơn giản, dễ sử dụng, tốc độ nhanh. Hệ thống thông tin phải được bảo mật. Cơ sở dữ liệu phải được đảm bảo khi hệ thống đang hoạt động.Khi người dùng thực hiện việc đăng nhập vào hệ thống phải thông qua các bước sau: nhập tên đăng nhập và mật khẩu. Nếu khách hàng lần đầu tiên tham gia mua hàng thì yêu cầu đăng ký khách hàng và khách hàng đó được gán một mã số riêng biệt. Khi đăng ký khách hàng cần điền đầy đủ thông tin đăng nhập gồm Email, mật khẩu và nhập lại mật khẩu ngoài ra cần phải cho biết thêm thông tin về địa chỉ và số điện thoại.





