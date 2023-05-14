# **Xây dựng trang web bán đồ điện tử**
## Thành viên 
1. Phạm Anh Vũ
2. Lê Quốc Trung
3. Nguyễn Trọng Doanh
## 1. Giới thiệu
### 1.1 Mục tiêu
Mô tả chi tiết các tính năng của hệ thống bán hàng online. Giúp các lập trình viên dự án, khách hàng của dự án rõ hơn về sản phẩm.
### 1.2 Phạm vi phần mềm
### 1.3 Các thuật ngữ
* User: Khách hàng sử dụng website cho mục đích mua sắm.
* *User: Khách hàng có tài khoản tại website của cửa hàng.
* Use cases: Trường hợp sử dụng tính năng.
* User Stories: nhu cầu của khách hàng phần mềm.
## 2. Mô tả chung
### 2.1 Mô tả hệ thống
Hệ thống bao gồm 3 đối tượng truy cập vào hệ thống: User, nhân viên làm tại cửa hàng, chủ cửa hàng. User sẽ là người truy cập vào hệ thống bán hàng thông qua website của cửa hàng. Nhân viên và chủ cửa hàng sẽ truy cập vào hệ thống bán hàng.
_Hình ảnh mô tả trực quan quyền và cách truy cập của các đối tượng_
![doanh](https://github.com/Anhvu210103/-SE104.L23/assets/102360639/57c07dc2-2b47-4727-9594-f96f3ad79835)
### 2.2 User stories
* Về website của cửa hàng dành cho khách hàng:  
+US1: Có một trang web trên mạng để bán hàng online cho khách hàng dễ tiếp cận hơn với cửa hàng.  
+US2: Trang web phải hiển thị các sản phẩm ở khi vào trang web để thu hút khách hàng.  
+US3: Phải có thông tin chi tiết các chức năng của sản phẩm khi click vào.  
+US4: Có chức năng tìm kiếm sản phẩm.  
+US5: Các sản phẩm phải hiện thị theo nhóm để dễ tìm kiếm sản phẩm.   
+US6: Có tính năng lưu trữ những thông tin mặt hàng mà khách hàng có nhu cầu mua trên website.  
+US7: Phải có chức năng tài khoản để tiện quản lý.  
+US8: Có trung tâm hỗ trợ khách online.  
+US13: Có tính năng tích điểm để giảm giá cho những khách hàng ủng hộ cửa hàng nhiều.  
+US14: Trang web phải có phần đánh giá sản phẩm của khách hàng.  
+US18: Có chức năng giỏ hàng để tiện thêm, xóa sản phẩm. 
+US19: Khi khách đặt hàng phải điền đầy đủ thông tin giao hàng, hình thức thanh toán.  
+US17: Các sản phẩm mà được chọn mua phải được tổng hợp lại hiện thị đầy đủ.  
* Về hệ thống quản lý:  
+US9: 
+US10: Phải có chức năng thêm, xóa, chỉnh sửa sản phẩm.  
+US11: Tính năng thống kê doanh thu của từng sản phẩm.  
+US12: 
+US15: Có hệ thống quản lý nhân viên làm tại cửa hàng.  
+US16:  
### 2.3 Môi trường hoạt động
Hệ thống bán hàng online cơ bản được chia làm hai phần chính: website của cửa hàng, Hệ thống quản lý website cửa hàng. Website của cửa hàng sẽ là một trang web để users tiếp cận thông qua internet, về hệ thống quản lý website cửa hàng, đây sẽ là một ứng dụng trên máy tính để quản lý website.
## 3. Các tính năng và yêu cầu của hệ thống
| Tên tính năng | Mô tả                       | Các tính năng phụ | User stories đáp ứng | Quyền truy cập | Bình luận |
| :------------ | :---------------------------| :---------------- | :------------------- | :------------- | :-------- | 
| Danh mục sản phẩm | Chứa các sản phẩm bày bán tại cửa hàng | Sắp xếp theo giá, tên, hãng… | US2, US5 | Tất cả | n/a |
| Đăng nhập, đăng ký | Nơi tạo tài khoản, đăng nhập tài khoản, tìm lại tài khoản. | Đăng nhập bằng tải khoản khách | US7 | Tất cả | n/a |
| Chi tiết sản phẩm | Nơi hiển thị thông tin chi tiết của một sản phẩm nhất định. | n/a | US3 | Tất cả | n/a |
|  |  |  |  |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  |  |


# Vấn đề thực tế
Anh khách hàng của chúng tôi vừa được bố cho quản lí một cửa hàng bán đồ điện tử, vì cửa hàng trước giờ chỉ bán hàng trực tiếp tại cửa hàng nên bây giờ anh ấy muốn mở rộng mô hình kinh doanh là bán hàng online.
## Tổng quan
### Yêu cầu chung
* Xây dựng trang web mua bán các món hàng điện tử một cách dễ dàng thuận tiện
* Xây dựng trang web quản lí trang web bán hàng 
* Tìm hiểu và tham kháo cách tạo một trang web bán hàng
### Mục tiêu phần mềm
* Hiểu biết hình thức kinh doanh trên sàn thương mại điện tử
* Hiểu biết về các giải pháp xây dựng một website thương mại điện tử
* Xây dựng một website mang lại thuận tiện cho người dùng, tiết kiệm thời gian khi có nhu cầu mua một sản phẩm
* Xây dựng Website giúp cho nhân viên quản lý thông tin một cách trực quan, thuận tiện
* Đối tượng người dùng: Phục vụ cho tất cả mọi người có nhu cầu mua sắm các sản phẩm thể thao

## Phân tích thiết kế
### User stories
Sau đây là những yêu cầu của ông chủ về trang web:
* Tôi mong muốn mình có thể mua và đặt hàng tới nới mình muốn nhận với các hình thức thanh toán như là chuyển khoản qua ngân hàng, momo, zalpay,...
* Tôi mong muốn mình có thể đăng kí tài khoản để theo dõi đơn hàng của mình và nhận được các thông báo về những mặt hàng mình muốn hay những món đồ giảm giá mà tôi quan tâm.
* Tôi mong muốn mình có thể thêm sản phẩm vào giỏ hàng và mua hàng trực tuyến để dễ dàng mua những gì tôi cần.
* Để có thể thuận tiện cho việc chọn hàng, tôi mong muốn mình có thể lọc các món hàng với giá tiền, loại hàng và chức năng nhất định.
* Để có thể than phiền hay hỏi đáp về vấn đề mua hàng hay tham khảo các mặt hàng trên web tôi mong muốn có thể giao tiếp trực tiếp với các chuyên viên chăm sóc khách hàng một cách nhanh chóng trên trang web.
* Với vai trò là người quản lí tôi mong muốn mình có thể nhập chỉnh sửa thêm bớt các mặt hàng trên trang web.
* Với vai trò là người quản lí tôi mong muốn mình có thể 
### Phân tích quy trình nghiệp vụ
## Các nghiệp vụ:
## Khách hàng: 
* Khách hàng tìm kiếm những sản phẩm trên website, các sản phẩm được sắp xếp và bố trí theo từng mục. Khi đã lựa chọn được sản phẩm mình cầm tìm thì khách hàng sẽ nhấn vào sản phẩm để tham khảo thông tin chi tiết của sản phẩm gồm mã sản phẩm, tên sản phẩm, số lượng và đơn giá.
* Khách hàng sẽ thêm nhưng sản phẩm mình đã chọn lựa vào giỏ hàng 
* Khi cần thay đổi các sản phẩm trong giỏ hàng khác hàng có thể chỉnh sửa bằng các lựa chọn như : xóa sản phẩm , cập nhật số lượng 
* Khách hàng khi đã cập nhật đủ thông tin cho sản phẩm mong muốn có thể nhấn "Mua Hàng " . Khi đặt hàng bao gồm thông tin khách hàng ( họ tên , sdt ,email ...) thông tin địa chỉ giao hàng và phương thức thanh toán (trực tiếp bằng tiền mặt hoặc chuyển khoản qua tài  ngân hàng ) . Sau khi đầy đủ thông tin khách hàng có thể nhấn " Đặt Hàng  " để hoàn tất quá trình mua hàng 
* Khách hàng có thể dùng các dịch vụ hỗ trợ khách hàng : phản hồi , tham khảo ý kiến nhân viên bán hàng .
* Khách hàng có thể sửa chữa hoặc báo cáo lỗi kỹ thuật về thiết bị cho bộ phận kỹ thuật viên để được hỗ trợ . Khi xảy ra vấn đề với sản phẩm, khách hàng ấn vào mục "Sửa chữa" để được bộ phận hỗ trợ .
* Khách hàng nhận được phản hồi từ bộ phận có thể đem sản phẩm đến cửa hàng để được kỹ thuật viên tư vấn và tiến hành sửa chữa.
### ADMIN: 
* Người làm chủ hệ thống, cung cấp nhưng giao diện trong việc quản lí thông tin khách hàng, nhân viên bán hàng và xử lí hệ thống bán hàng 
* Cung cấp những sản phậm, thông tin sản phẩm ( đơn giá , các thông tin về số hiệu, nhãn hàng .....)
* Thực hiện thống kê số lượng sản phẩm bán được ,số lượng sản phậm còn lại trong kho và tính toán doanh thu mỗi tháng 
### Nhân viên bán hàng 
* Được cấp phép bán hàng trên các trang web mạng xã hội như facebook ,zalo ,instagram,... và được thu lợi nhuận dựa trên những đơn hàng bán được.
* Quản lí số lượng hàng hóa xuất , nhập để cập nhật cho admin thống kê , quản lí các đơn đặt hàng và tư vấn cho khách hàng qua các tin nhắn từ phần hỗ trợ nhận được , thống kê các phản ánh của khách hàng về sản phẩm để cập nhật cho admin để cải thiện mặt hàng 
* Nhận lương dựa trên những sản phẩm bán được trong vòng một tháng 
### Kỹ thuật viên 
* Nhận thông tin về sản phẩm cần được sửa chữa từ khách hàng , xem xét về tính chất của công việc được nhận nếu vượt ngào khả năng có thể sửa chữa phải nói chuyện thỏa thuận với khách hàng trước khi tiến hành sữa chữa .
* Được trang bị đầy đủ kiến thức nhằm phục vụ khách hàng trong những công việc kỹ thuật điện tử ( lắp ráp , tháo dỡ , sửa chữa ...) , báo cáo số lượng những linh kiện thiết bị cần thiết cho admin để phục vụ tốt nhất cho việc sửa chữa nhằm đem lại cảm giác tốt nhất cho khách hàng 
* Nhận lương từ admin hàng tháng theo như mức lương quy định khi nhận việc làm .
## Yêu cầu hệ thống 
### Guest User
* Đăng ký tài khoản: Khi khách hàng muốn mua sắm tại cửa hàng có thể ấn vào mục" Đăng ký " để tạo tài khoản để tiến hành mua hàng.
* Xem các danh mục: Khi vào website hệ thống sẽ hiện thị các danh mục để khách hàng click vào mục để xem rõ những thông tin mà mình muốn tìm 
* Xem danh mục sản phẩm: Để xem danh mục sản phẩm khách hàng sẽ click vô mục " Mua sắm " để thấy tất cả các mặt hàng và thực hiện tìm kiếm mặt hàng .
* Tím kiếm sản phẩm: Khi cần tìm kiếm sản phẩm có thể nhập tên sản phẩm vào phần tìm kiếm hoặc có thể lướt để tìm sản phẩm trong danh mục sản phẩm để lựa chọn đúng sản phẩm mình mong muốn
* Xem thông tin sản phẩm: Khi đã tìm thấy sản phẩm khách hàng click tên hoặc ảnh sản phẩm để có thể xem được thông tin chi tiết của sản phẩm 
* Xem danh mục sửa chữa: Để xem danh mục sửa chữa khách hàng click vô mục " Sửa Chữa " để thấy tất cả các lựa chọn nhằm phục vủ cho việc sửa chữa của khách hàng .
### Member User: Nhận được tất cả chức năng của Guest User , bổ sung thêm những chức năng : 
* Đăng nhập tài khoản: Để tham gia mua hàng khi đã có tài khoản , khách hàng có thể ấn vào mục "Đăng nhập" để vào website 
* Xem/Update thông tin tài khoản: Khách hàng có thể xem được thông tin và có thể thay đổi thông tin như là mật khẩu, ngày sinh, địa chỉ giao hàng nếu cần
* Kiểm tra lịch sử đơn hàng, theo dõi quá trình vẫn chuyển của đơn hàng hiện đang di chuyển
* Nhận thông về các sản phẩm mình quan tâm, qua đó cá nhân hóa các thông báo về ưu đãi, sản phẩm mới được ra
* Ngày sinh nhật mua hàng tại cửa hàng sẽ được giảm 10%
### Manager: Nhận được tất chức năng của Member User
* Thêm, xóa, cập nhập thông tin sản phẩm: Có tài khoản đăng nhập riêng dành cho manager.
* Quản lý đơn hàng: Kiểm tra số lượng đơn hàng, chốt đơn, giao, lịch sử đơn hàng bán được.
### Admin: Toàn quyền trong hệ thống
* Xem thống kê doanh thu: Tài khoản riêng, xem được doanh thu từng sản phẩm cũng như tổng thể.
* Quản lý thông tin nhân viên: Bao gồm các thông tin cơ bản về nhân viên, chức vụ, các ca trong ngày, lương thưởng.
* Quản lý kho: Xem được số lượng hàng còn trong kho, thời gian nhập từng lô hàng.


 



