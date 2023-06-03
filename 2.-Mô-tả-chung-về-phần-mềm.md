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

*  User
Khách vãng lai sẽ dùng được các chức năng cơ bản của web như tìm kiếm, tra cứu, so sánh các sản phẩm qua đó lựa chọn được sản phẩm mong muốn -> qua đó thực hiện thanh toán sản phẩm ở trong giỏ hàng - để có thể thanh toán khách hàng cần đăng ký tài khoản(Bắt buộc)
* Member User 
Thêm chức năng các sản phẩm đã thích, cá nhân hóa các sản phẩm được quan tâm và hiển thị ở trên web. 
* Chủ quản lý cửa hàng
thêm bớt chỉnh sửa sản phẩm. kiểm tra thông tin nhân viên, thống kê số lượng sản phẩm, doanh số của cửa hàng.
* Giao diện web
thao tác dễ dàng, tiện dụng với tốc độ phản hồi nhanh và trực quan.