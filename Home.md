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

### 2.4 User stories
* Về website của cửa hàng dành cho khách hàng:  
+US1: Trang web phải hiện sản phẩm theo từng nhóm có liên quan với nhau để khách hàng dễ dàng tìm kiếm.    
+US2: Phải có thông tin chi tiết của sản phẩm khi click vào hình sản phẩm.    
+US3: Có chức năng tìm kiếm sản phẩm.     
+US4: Phải có chức năng tài khoản để tiện quản lý khách hàng.  
+US5: Có trung tâm hỗ trợ khách online.  
+US6: Có tính năng tích điểm để giảm giá cho những khách hàng ủng hộ cửa hàng nhiều.  
+US7: Trang web phải có phần đánh giá sản phẩm của khách hàng.  
+US8: Có chức năng giỏ hàng để tiện thay đổi số lượng, thêm, xóa sản phẩm. 
+US9: Khi khách đặt hàng phải điền đầy đủ thông tin giao hàng, hình thức thanh toán.  
+US10: Khi thanh toán khách hàng sẽ được xem kỹ lại số lượng sản phẩm một lần nữa trước khi đặt hàng.  
* Về hệ thống quản lý:  
+US11: Phải có chức năng thêm, xóa, chỉnh sửa sản phẩm.  
+US12: Tính năng thống kê doanh thu (từng sản phẩm, theo ngày, tháng,...).  
+US13: Có hệ thống quản lý khách hàng mua hàng tại cửa hàng.    
+US14: Có hệ thống quản lý nhân viên làm tại cửa hàng.  
+US15: Biết được tình trạng của món hàng khi bán (đang ship, đã thanh toán,...).  
+US16: Có hệ thống quản lý số lượng sản phẩm còn lại trong kho.
### 2.4 Môi trường hoạt động
Hệ thống bán hàng online cơ bản được chia làm hai phần chính: website của cửa hàng, Hệ thống quản lý website cửa hàng. Website của cửa hàng sẽ là một trang web để users tiếp cận thông qua internet, về hệ thống quản lý website cửa hàng, đây sẽ là một ứng dụng trên máy tính để quản lý website.
## 3. Các tính năng của hệ thống và yêu cầu tính năng<br>
_Bảng tóm gọn các tính năng_
| Tên tính năng | Mô tả | Các tính năng phụ | User stories đáp ứng | Quyền truy cập | Bình luận |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Danh mục sản phẩm | Chứa các sản phẩm bày bán tại cửa hàng | Sắp xếp theo giá, tên, hãng,… | US1 | Tất cả |  |
| Đăng nhập, đăng ký | Nơi tạo tài khoản, đăng nhập tài khoản, tìm lại tài khoản | Đăng nhập bằng tải khoản khách | US4 | Tất cả |  |
| Chi tiết sản phẩm | Nơi hiển thị thông tin chi tiết của một sản phẩm nhất định |  | US2 | Tất cả |  |
| Tìm kiếm | Nơi tìm kiếm các sản phẩm | Bộ lọc | US3 | Tất cả | Tìm kiếm theo tên, hãng,… |
| Giỏ hàng | Chứa các sản phẩm được khách hàng chọn để mua | Sắp xếp theo danh sách | US8, US10 | Khách hàng |  |
| Thanh toán | Nơi điền thông tin giao hàng, xác nhận thanh toán | Điền thông tin, lựa chọn phương thức thanh toán | US9 | khách hàng |  |
| Ưu đãi | Ưu đãi sẽ ảnh hưởng đến giá tiền của sản phẩm | Rank | US6 | Users nhất định |  |
| Trợ giúp/ trao đổi | Giúp trao đổi thông tin với cửa hàng| - Danh mục câu hỏi có sẵn<br>- Trao đổi trực tiếp<br>- Hướng dẫn dùng web | US5 | Tất cả | |
| Feedback | Giúp khách hàng đã mua hàng đánh giá sản phẩm mình mua |  | US7 | Tất cả | Chỉ có khách hàng mua hàng mới được quyền feedback |
| Quản lý sản phẩm | Giúp thêm, bớt, xóa các sản phẩm của cửa hàng | Danh sách các mặt hàng | US11 | Nhân viên, Chủ cửa hàng | Các thông tin về sản phẩm bao gồm: Hình ảnh, tên, giá tiền, thông tin chi tiết |
| Quản lý nhân viên | Giúp thêm, bớt, xóa các nhân viên của cửa hàng | Danh sách nhân viên | US14 | Chủ cửa hàng | Các thông tin về nhân viên bao gồm: Hình ảnh, tên, Vị trí công việc, mức lương |
|Thống kê/Doanh thu|Giúp tính toán các khoản thu chi, từ đó tính toán được danh thu của cửa hàng|Các sản phẩm bán ra nhiều nhất|US12|Chủ cửa hàng|Các thông tin bao gồm:<br>- Doanh thu theo tháng <br>- Doanh số bán được|
|Theo dõi đơn|Giúp xem tình trạng của các đơn hàng đã được đặt|Trạng thái đơn hàng|US15|Nhân viên, chủ cửa hàng||
|Quản lý users|Giúp tìm kiếm, thống kê các tài khoản được đăng ký tại cửa hàng||US13|Chủ cửa hàng||
|Quản lý kho|Thống kê số lượng sản phẩm còn lại trong kho||US16|Chủ cửa hàng||

### 3.1 Danh mục sản phẩm
1. Mô tả  
Là nơi sẽ hiển thị tất cả các sản phẩm của cửa hàng, các sản phẩm sẽ được hiển thị theo từng nhóm khác nhau. Các sản phẩm được hiển thị sẽ bao gồm các thông tin cơ bản như: Hình ảnh, tên sản phẩm, giá cả,...

2. Tiếp cận/ use case  
Tiếp cận: Khi users vào trang chủ của cửa hàng.  
Use case: Khi vào trang chủ của cửa hàng, lướt xuống sẽ tìm thấy danh sách các sản phẩm.  

3. Yêu cầu của tính năng  
   YC1: Có thể thao tác với các ưu đãi, giảm giá đi cùng trên các sản phẩm trong danh sách.	  
   YC2: Chứa các thông tin cơ bản:
          + Hình ảnh
	  + Tên
	  + Hãng sản xuất
	  + Giá tiền
	  + Ưu đãi (nếu có)

   YC3: Có tính năng bộ lọc: lọc theo hãng, giá tiền,…
4. Quyền truy cập  
(Tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng.

### 3.2	Đăng nhập, đăng ký
1. Mô tả  
Là nơi giúp users đăng nhập tài khoản của cá nhân, dùng để lưu trữ các đơn hàng, nhận các khuyến mãi. Hoặc cũng có thể là nơi để đăng ký một tài khoản mới, bắt đầu một hành trình mua hàng khác.

2. Tiếp cận/ use case  
   Tiếp cận: khi ở trang chủ, có hai trường hợp:
     + Tài khoản khách: ấn vào nút đăng nhập/ đăng ký để mở trang đăng nhập/ đăng ký, đó là nơi có tính năng đăng nhập, đăng ký tài khoản.
     + Đã đăng nhập tài khoản cá nhân: ấn vào mục cá nhân, chọn mục đăng xuất để mở trang đăng nhập/ đăng ký.

   Use case: Sau khi đăng ký tài khoản, có thể nhập tài khoản và mật khẩu vừa đăng ký để đăng nhập vào trang web. Sau khi đăng nhập vào trang web có thể ấn mua hàng ở trang chi tiết sản phẩm, từ đó sản phẩm sẽ được thêm vào trang giỏ hàng (các trang/ tính năng điều hướng được đề cập sẽ nhắc đến ở mục sau).

3. Yêu cầu tính năng  
YC1:  có thể cho phép users đăng nhập bằng tài khoản khách.

4. Phân quyền truy cập:  
(Tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng

### 3.3	Chi tiết sản phẩm
1. Mô tả  
Là nơi hiển thị chi tiết của một sản phẩm nào đó trên website cửa hàng.

2. Tiếp cận/ use case  
Tiếp cận: khi ấn vào một sản phẩm nào đó trong danh sách sản phẩm có trên trang chủ website.  
Use case: Sau khi tìm kiếm ra được sản phẩm có vẻ hợp với bản thân, users có thể ấn vào sản phẩm đó để được điều hướng sang một trang khác, trang này sẽ hiển thị chi tiết sản phẩm mà users đó vừa ấn vào.

3. Yêu cầu tính năng

4. Phân quyền truy cập:  
(Tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng.

### 3.4	Tìm kiếm
1. Mô tả  
Đây là nơi giúp users tìm kiếm các sản phẩm mình cần bằng tên sản phẩm, hãng sản xuất. Đồng thời cũng cung cấp một số tính năng phụ để giúp việc tìm kiếm dễ dàng hơn.

2. Tiếp cận/ use case  
Tiếp cận: sẽ có một thanh tìm kiếm được ghim ở một số trang của cửa hàng để users có thể ấn vào tìm kiếm sản phẩm.  
Use case: Khi ở trang chủ, users muốn tìm kiếm một sản phẩm nào đó thì có thể ấn vào thanh tìm kiếm, rồi nhập tên của nó vào. Khi ấn nút tìm kiếm thì sẽ được điều hướng đến một trang khác hiển thị các kết quả tìm được.

3. Yêu cầu tính năng  
YC1: có tính năng bộ lọc (lọc theo giá tiền, hãng sx, loại thiết bị…)

4. Phân quyền truy cập:  
(Tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng.










