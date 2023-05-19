# 1. Tính năng dành cho khách 
-mọi người đều có thể truy cập
## 1.1 Tìm kiếm
 Mô tả : Thanh tìm kiếm giúp khách hàng tìm sản phẩm mong muốn, có bộ lọc để có thể dễ dàng lọc ra những sản phẩm cùng hãng, trong giá tiền mong muốn có chức năng gì, có linh kiện gì, bảo hành như thế nào,...
Yêu cầu tính năng : 
YC1: Có đủ các thông tin mà khách hàng mong muốn khi tìm kiếm : tên sản phẩm , giá tiền , linh kiện .....
YC2: Chứa các thông tin cơ bản
   + Hình ảnh tổng quát sản phẩm 
   + Tên sản phẩm 
   + Hãng sản xuất 
   + Giá tiền 

*User stories tương ứng :  
## 1.2 Danh mục sản
* Danh mục sản phẩm

3.1.1	Mô tả: Là nơi sẽ hiển thị tất cả các sản phẩm của cửa hàng, các sản phẩm sẽ được hiển thị theo từng danh mục khác nhau, tùy thuộc vào tính năng của chúng. Các sản phẩm được hiển thị sẽ bao gồm các thông tin cơ bản như: Hình ảnh, tên sản phẩm, giá cả, thông số nổi bật.

3.1.2	Tiếp cận/ use case
		Tiếp cận: Khi users vào trang chủ của cửa hàng.
Use case: Khi vào trang chủ của cửa hàng, lướt xuống sẽ tìm thấy danh sách các sản phẩm.	
			
3.1.3 	Yêu cầu của tính năng
YC1: Có thể thao tác với các ưu đãi, giảm giá đi cùng trên các sản phẩm trong danh sách	
YC2: Chứa các thông tin cơ bản:
	+ Hình ảnh
	+ Tên
	+ Hãng sản xuất
	+ Giá tiền
	+ Ưu đãi (nếu có)
YC3: Có tính năng bộ lọc: lọc theo hãng, giá tiền, …

3.1.4 	User stories tương ứng:
US2, US5

3.1.5 	Quyền truy cập:
		(tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng
Đăng nhập, đăng ký
3.2.1 	Mô tả
Là nơi giúp users đăng nhập tài khoản của cá nhân, dùng để lưu trữ các đơn hàng, nhận các khuyến mãi. Hoặc cũng có thể là nơi để đăng ký một tài khoản mới, bắt đầu một hành trình mua hàng khác.

3.2.2 	Tiếp cận/ use case
Tiếp cận: khi ở trang chủ, có hai trường hợp:
+ Tài khoản khách: ấn vào nút đăng nhập/ đăng ký để mở trang đăng nhập/ đăng ký, đó là nơi có tính năng đăng nhập, đăng ký tài khoản.
+ Đã đăng nhập tài khoản cá nhân: ấn vào mục cá nhân, chọn mục đăng xuất để mở trang đăng nhập/ đăng ký.
Use case:
Sau khi đăng ký tài khoản, có thể nhập tài khoản và mật khẩu vừa đăng ký để đăng nhập vào trang web. Sau khi đăng nhập vào trang web có thể ấn mua hàng ở trang chi tiết sản phẩm, từ đó sản phẩm sẽ được thêm vào trang giỏ hàng (các trang/ tính năng điều hướng được đề cập sẽ nhắc đến ở mục sau).

3.2.3	 Yêu cầu tính năng
	YC1:  có thể cho phép users đăng nhập bằng tài khoản khách.

3.2.4 	User stories tương ứng:
	US7

3.2.5 Phân quyền truy cập:
		(tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng

Chi tiết sản phẩm
3.3.1 	Mô tả
	Là nơi hiển thị chi tiết của một sản phẩm nào đó trên website cửa hàng.

3.3.2 	Tiếp cận/ use case
Tiếp cận: khi ấn vào một sản phẩm nào đó trong danh sách sản phẩm có trên trang chủ website.
	Use case:
Sau khi tìm kiếm ra được sản phẩm có vẻ hợp với bản thân, users có thể ấn vào sản phẩm đó để được điều hướng sang một trang khác, trang này sẽ hiển thị chi tiết sản phẩm mà users đó vừa ấn vào.
3.3.3 	Yêu cầu tính năng
	

3.3.4 	User stories tương ứng:
	US3

3.3.5 	Phân quyền truy cập:
		(tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng

Tìm kiếm
 	3.4.1	 Mô tả
Đây là nơi giúp users tìm kiếm các sản phẩm mình cần bằng tên sản phẩm, hãng sản xuất. Đồng thời cũng cung cấp một số tính năng phụ để giúp việc tìm kiếm dễ dàng hơn.

	3.4.2 	Tiếp cận/ use case
Tiếp cận: sẽ có một thanh tìm kiếm được ghim ở một số trang của cửa hàng để users có thể ấn vào tìm kiếm sản phẩm.
		Use case:
Khi ở trang chủ, users muốn tìm kiếm một sản phẩm nào đó thì có thể ấn vào thanh tìm kiếm, rồi nhập tên của nó vào. Khi ấn nút tìm kiếm thì sẽ được điều hướng đến một trang khác hiển thị các kết quả tìm được.

	3.4.3 	Yêu cầu tính năng
		YC1: có tính năng bộ lọc (lọc theo giá tiền, hãng sx, loại thiết bị…)

	3.4.4 	User stories tương ứng:
		US4

	3.4.5 	Phân quyền truy cập:
		(tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng
Ưu đãi 
3.5.1	Mô tả
Đây là tính năng giúp điều chỉnh giá của sản phẩm, thông qua nhiều phương thức khác nhau. Các ưu đãi cũng có nhiều dạng khác nhau (Chi tiết sẽ được thiết kế sau)

3.5.2	Tiếp cận/ use case
Tiếp cận: ưu đãi sẽ tự động được thêm vào các danh mục sản phẩm khi được tạo ra, ngoài ra còn có các ưu đãi khác như mã giảm giá, thẻ thành viên.
	Use case: 
ở trang giỏ hàng, khi đến bước thanh toán có thể nhập các mã giảm giá đang có sẵn, các mã giảm giá cho các đối tượng nhất định thì giá tiền của sản phẩm sẽ được điều chỉnh.

3.5.3 	Yêu cầu tính năng:

3.5.4 	User stories tương ứng:
	US13

3.5.5	Phân quyền truy cập:
(*users) Tùy thuộc vào các loại ưu đãi mà quyền truy cập sẽ được điều chỉnh cho các users, những chỉ những users có tài khoản mới được ưu đãi.
Trợ giúp, trao đổi
3.6.1 	Mô tả
Đây là tính năng giúp người dùng nhận được trợ giúp từ hệ thống website, hoặc từ nhân viên của cửa hàng.

3.6.2 	Tiếp cận/ Use case
Tiếp cận: Sẽ có một mục trợ giúp được ghim ở một số trang trên website, khi ấn vào sẽ được điều hướng đến phần trợ giúp, trao đổi.

3.6.3 	Yêu cầu tính năng:
	YC1: Danh mục câu hỏi/ câu trả lời có sẵn
	YC2: Trao đổi trực tiếp với nhân viên tư vấn
	YC3: Danh mục hướng dẫn sử dụng website 

3.6.4 	User stories tương ứng:
	US8

3.6.5 	Phân quyền truy cập:
		(tất cả) Đây là tính năng mà ai cũng có thể truy cập để sử dụng
FeedBack
3.7.1 	Mô tả
Đây là tính năng giúp các users đã mua hàng tại cửa hàng có thể cho đánh giá, góp ý đối với sản phẩm, cách liên lạc, giao hàng…

3.7.2 	Tiếp cận/ Use case
Tiếp cận: Trong trang lịch sử mua hàng, trong một sản phẩm đã mua nào đó sẽ hiển thị phần feedback, khi ấn vào sẽ được điều hướng đến trang feedback để dùng tính năng này.
	Use case: 
Sau khi mua hàng xong, cảm thấy muốn góp một số ý kiến cho cửa hàng, ấn vào mục feedback trong sản phẩm đã mua rồi gửi lại feedback cho cửa hàng.

3.7.3 	Yêu cầu tính năng:
	YC1: Ràng buộc chỉ có khách hàng đã mua hàng mới có quyền feedback

3.7.4 	User stories tương ứng
	US14

3.7.5 	Phân quyền truy cập:
(*Users) Tùy thuộc vào đơn hàng mà quyền truy cập của users sẽ khác nhau, nhưng chỉ những users đăng ký tài khoản mới được quyền feedback.
Quản lý sản phẩm
3.8.1 	Mô tả
Đây là tính năng giúp nhân viên, chủ cửa hàng có thể thêm, bớt, xóa các sản phẩm trên website cửa hàng.

3.8.2 Tiếp cận/ Use case
Tiếp cận: Trong ứng dụng quản lý website nhà hàng, ấn vào mục quản lý nhân viên sẽ được điều hướng đến tính năng.
	Use case:	
Khi một đơn hàng đã không còn bán nữa, có thể truy cập vào phần quản lý sản phẩm để có thể xóa nó đi.

3.8.3 	Yêu cầu tính năng: 
	YC1: cho phép xem lại danh sách các mặt hàng hiện đang có trên website cửa hàng.

3.8.4 	User stories tương ứng
	US10

3.8.5 	Phân quyền truy cập:
(NV, ADMIN) chỉ có nhân viên và chủ cửa hàng mới có quyền truy cập vào tính năng này.
 
Giỏ hàng
3.9.1 	Mô tả:
Đây là tính năng giúp lưu trữ các sản phẩm khách hàng đã chọn, hiển thị các sản             phẩm dưới dạng danh sách. Khách hàng có thể gỡ bỏ các sản phẩm đang có trong giỏ hàng hoặc quyết định thanh toán

	3.9.2 	Tiếp cận / Use case
Tiếp cận: Nhấn vào icon giỏ hàng trên thanh navigation bar ở trang chủ sẽ điều hướng đến trang giỏ hàng
Use case: 
Khi khách hàng lựa sản phẩm, khách hàng click thêm sản phẩm đó vào giỏ hàng.
Các sản phẩm đã được đưa vào giỏ hàng cỏ thể bị loại bỏ tùy theo ý muốn của khách hàng.Khách hàng quyết định thanh toán, nhấn nút thanh toán

3.9.3 	Yêu cầu tính năng:
YC1: cho phép chỉnh sửa số lượng muốn mua của sản phẩm
YC2: rằng buộc không cho phép hiển thị 1 sản phẩm 2 lần, thay vào đó là hiển thị số lượng sản phẩm
YC3: cho phép xóa sản phẩm khỏi giỏ hàng

3.9.4 	User story tương ứng:
	US17, US18

3.9.5 	Phân quyền truy cập:
	Chỉ có khách hàng mới có chức năng này.
Thanh toán
3.10.1 	Mô tả:
Đây là tính năng giúp khách hàng xác nhận thanh toán cho các mặt hàng đã chọn trong giỏ hàng. Đây là nơi khách hàng cung cấp thông tin vận chuyển cho shop.

3.10.2 Tiếp cận/ Use case
Tiếp cận: Nhấn vào nút thanh toán ở cuối giỏ hàng sẽ điều hướng đến trang thanh toán.
Use case: Khi khách hàng tiến thành thanh toán cho sản phẩm. Khách hàng điền thông tin địa chỉ cá nhân và lựa chọn phương thức thanh toán.

3.10.3 Yêu cầu tính năng:
YC1: cho phép tạo và lưu lại nhiều địa chỉ giao hàng
YC2: rằng buộc phải điền đầy đủ thông tin trước khi xác nhận thanh toán
YC3: hiển thị tổng số tiền khách cần phải thanh toán

3.10.4 User story tương ứng:
US19

3.10.5 Phân quyền truy cập:
Chỉ có khách hàng mới có chức năng này.
 