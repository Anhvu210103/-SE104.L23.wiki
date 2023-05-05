# Xây đựng trang web bán đồ điện tử 
## Thành viên 
### 1. Phạm Anh Vũ
### 2. Lê Quốc Trung
### 3. Nguyễn Trọng Doanh
# Vấn đề thực tế

## Tổng quan
### Yêu cầu chung
* xây dựng trang web mua bán các món hàng điện tử một cách dễ dàng thuận tiện
* xây dựng trang web quản lí trang web bán hàng 
* Tìm hiểu và tham kháo cách tạo một trang web bán hàng
### Mục tiêu phần mềm
* Hiểu biết hình thức kinh doanh trên sàn thương mại điện tử
* Hiểu biết về các giải pháp xây dựng một website thương mại điện tử
* Xây dựng một website mang lại thuận tiện cho người dùng, tiết kiệm thời gian khi có nhu cầu mua một sản phẩm
* Xây dựng Website giúp cho nhân viên quản lý thông tin một cách trực quan, thuận tiện
* Đối tượng người dùng : Phục vụ cho tất cả mọi người có nhu cầu mua sắm các sản phẩm thể thao

## Phân tích thiết kế
### User stories
Sau đây là những yêu cầu của tôi về trang web
* tôi mong muốn mình có thể đăng kí tài khoản để theo dõi đơn hàng của mình và nhận được các thông báo về những mặt hàng mình muốn.
* tôi mông muốn mình có thể thêm sản phẩm vào giỏ hàng và mua hàng trực tuyến để dễ dàng mua những gì tôi cần.
* tôi muốn có thể lọc sản phẩm theo danh mục, thương hiệu, giá cả và các thuộc tính khác để tìm sản phẩm phù hợp với nhu cầu và sở thích của mình.
* tôi muốn có thể đọc đánh giá và xếp hạng sản phẩm để có thể đưa ra quyết định mua hàng thông minh.
* tôi muốn có thể theo dõi trạng thái đơn hàng của mình và nhận thông báo về cập nhật giao hàng để biết khi nào nhận hàng.
* tôi muốn có thể lưu thông tin thanh toán và giao hàng để sử dụng cho các đơn hàng sau và thanh toán nhanh chóng và dễ dàng hơn.
* Với vai trò là người dùng, tôi muốn có thể truy cập trang web từ điện thoại để có thể tìm kiếm và mua hàng thuận tiện hơn.
* Với vai trò là người dùng, tôi muốn có thể dễ dàng liên hệ với dịch vụ khách hàng thông qua trang web nếu tôi có bất kỳ câu hỏi hoặc thắc mắc nào về đơn hàng của mình.
* Với vai trò là người dùng, tôi muốn có thể duyệt sản phẩm đang được giảm giá hoặc có các khuyến mãi đặc biệt để tìm được các ưu đãi tốt trên trang web.
* Phân tích quy trình nghiệp vụ
Các nghiệp vụ:
### Khách hàng :
*Khách hàng duyệt những sản phần trên website, các sản phẩm được bố trí theo từng mục. Khi đã lựa chọn được sản phẩm thì khách hàng có thể click vào sản phẩm hoặc tên để xem thông tin chi tiết. Sau đó khách chàng có thể chọn nút “Mua Ngay” để đưa sản phẩm vào giỏ hàng của mình, giỏ hàng chỉ đơn giản là danh sách cả sản phẩm bao gồm những thông tin như mã sản phẩm, tên sản phẩm, đơn giá, số lượng, thành tiền.
* Các giỏ hàng cung cấp các tùy chọn như : xóa tất cả sản phẩm, xóa một sản phẩm, tiếp tục mua sản phẩm, cập nhật số lượng
* Sau khi khách hàng có các sản phẩm mong muốn, nhấn nút “ Đặt mua”. Trang đơn hàng gồm các thông tin về khách hàng ( họ tên, sđt, email, địa chỉ, …) thông tin về địa chỉ giao hàng ( địa chỉ, ngày giao,..) phương thức thanh toán ( trực tiếp, trực tuyến), thông tin về giỏ hàng ( thông tin sản phẩm đặt mua)
* Sau khi điền đầy đủ thông tin nhất nút “Đặt Hàng” để hoàn tất quá trình mua hàng
Các dịch vụ hỗ trợ khách hàng thêm : phản hồi, tìm kiếm
### Admin :
* Người toàn quyền trong hệ thống, cung cấp giao diện quản lý thông tin của khách hàng, nhân viên bán hàng, trực tiếp điều phối cho quá trình buôn bán trang web diễn ra suôn sẻ
* Cần cung cấp thống kê doanh thu + số lượng sản phẩm để website có thể hoạt động một cách ổn định
### Nhân viên bán hàng :
* Cung cấp giao diện cho nhân viên bán hàng trực tiếp đăng bán các sản phẩm lên trang web, quản lý kiểm tra số lượng hàng tồn kho, quản lý các đơn đặt hàng và tiến hành giao hàng cho khách hàng, thống kê bán hàng theo chu kỳ theo yêu cầu của admin, phản hồi các ý kiến của khách hàng về sản phẩm và cải thiện
* Nhận lương từ admin theo số lượng sản phẩm bán được
## Yêu cầu hệ thống
### Yêu cầu chức năng :
### Guest User:
* Đăng ký tài khoản : Khi khách hàng muốn mua thì có thể thực hiện chức năng đăng ký để trở thành thành viên, tiến hành mua hàng
Xem các danh mục sản phẩm : Khi đăng nhập vào website thì hệ thống hiển thị các danh mục và sản phẩm, có thể click vào từng danh mục để xem rõ thông tin sản phẩm
* Tìm kiếm sản phẩm : Khi cần tìm kiếm một sản phẩm nào đó thì nhập thông tin sản phẩm vào ô tìm kiếm, các thông tin sản phẩm sẽ hiện rõ nếu tồn tại sản phẩm đó
* Xem thông tin sản phẩm : Khách hàng có thể click vào sản phẩm để xem thông tin chi tiết của sản phẩm
### Member User: Có tất cả chức năng của Guest User, bổ sung thêm các chức năng :
* Đăng nhập : Khách hàng có thể đăng nhập để có thể có thêm các chức năng để tiến hành mua hàng
* Xem/Update thông tin tài khoản : Khách hàng có thể cập nhật, thay đổi thông tin tài khoản nếu cần
* Đưa sản phẩm vào giỏ hàng : Sau khi tìm thấy sản phẩm phù hợp thì có thể đưa sản phẩm vào giỏ hàng tiến hành thanh toán và đặt hàng
* Cập nhật giỏ hàng : Khách hàng có thể thêm, xóa sản phẩm ở trong giỏ hàng
* Quản lý đơn đặt hàng : Khách hàng có thể xem tình trạng đơn hàng của mình, xem thống kê lịch sử đặt hàng
* Thanh toán đơn hàng : Khách hàng có thể chọn các phương thức thanh toán trực tuyến hoặc trực tuyến, trong quá trình thanh toán phải điền rõ các thông tin cá nhân để tiến hành giao hàng
* Phản hồi, bảo hành sản phẩm : Khách hàng có thể để lại các feedback sản phẩm ở danh mục sản phẩm
### Nhân viên bán hàng: Có tất cả chức năng của User, bổ sung thêm các chức năng
* Thêm/Xóa/Cập nhật thông tin sản phẩm : Nhân viên đăng nhập hệ thống riêng dành cho các nhân viên bán hàng, thực hiện các thao tác thêm/xóa/cập nhật với đầy đủ thông tin sản phẩm
* Quản lý đơn đặt hàng : Kiểm tra số lượng đơn hàng, chốt đơn, giao, lịch sử đơn hàng bán được
* Phản hồi các thông tin liên quan đến sản phẩm đến khách hàng : Nhân viên trực tiếp phản hồi các thông tin từng sản phẩm nếu có feedback từ khách hàng ở mục chi tiết sản phẩm
### Admin : Toàn quyền trong hệ thống
* Xem thống kê doanh thu : Admin sẽ đăng nhập trên hệ thống riêng, nắm bắt các hoạt động trên trang web, xem được chi tiết trong kê doanh thu theo từng khoảng thời gian
* Quản lý thông tin nhân viên bán hàng/User : Admin có thể trực tiếp nắm bắt các thông tin nhân viên và user, thực hiện tuyển nhân viên để cho trang web có thể được quản lý hiệu quả
* Kiểm tra số lượng sản phẩm tồn kho : Admin nắm bắt được tình trạng số lượng sản phẩm để trang web có thể hoạt động một cách ổn định không bị gặp các tình trạng thiếu hụt sản phẩm hay các vấn đề liên quan khác
### Yêu cầu phi chức năng :

* Cần xây dựng một hệ thống với giao diện đẹp, dễ nhìn, dễ thao tác, tốc độ xử lý nhanh, chính xác. CSDL phải được đảm bảo khi hệ thống hoạt động, bảo mật thông tin khách hàng
* Mô hình use case

Phạm vi
Phạm vi của đề tài sẽ tập trung vào:

Phát triển ứng dụng di động sử dụng React Native
Tích hợp các chức năng đăng nhập, tìm kiếm và đặt hàng sản phẩm thời trang
Tối ưu hóa trải nghiệm người dùng trên ứng dụng
Kết luận
Đề tài này sẽ giúp chúng ta hiểu rõ hơn về cách phát triển ứng dụng di động sử dụng React JS và cải thiện trải nghiệm người dùng trên ứng dụng.```



