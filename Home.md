# **Xây dựng trang web bán đồ điện tử**
## Thành viên 
1. Phạm Anh Vũ
2. Lê Quốc Trung
3. Nguyễn Trọng Doanh
## 1. Giới thiệu
### 1.1 Mục tiêu
Mô tả chi tiết các tính năng của hệ thống bán hàng online. Giúp các lập trình viên dự án, khách hàng của dự án rõ hơn về sản phẩm.
### 1.2 Phạm vi phần mềm
Hiện nay mạng xã hội phát triển mạnh. Dẫn đến việc bán hàng online rất dễ tiếp cận đến người tiêu dùng. Vậy nên các cửa hàng đều nên có một website để giúp việc kinh doanh trở nên thuật lợi hơn. Cũng như việc người mua tiếp cận, mua dùng sản phẩm một cách dễ dàng hơn.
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
+US9: Có chỗ để quản lý website, để có thể thống kê, điều chỉnh cho phù hợp.  
+US10: Phải có chức năng thêm, xóa, chỉnh sửa sản phẩm.  
+US11: Tính năng thống kê doanh thu của từng sản phẩm.  
+US12: Vì có quá nhiều người mua hàng nên cần một chức năng có thể tìm được những thông tin về khách hàng cũng như hàng đã mua.    
+US15: Có hệ thống quản lý nhân viên làm tại cửa hàng.  
+US16: Biết được món hàng đang trong tình trạng như thế nào (chuyển tới kho nào, tới tay người tiêu dùng,..)  
### 2.3 Môi trường hoạt động
Hệ thống bán hàng online cơ bản được chia làm hai phần chính: website của cửa hàng, Hệ thống quản lý website cửa hàng. Website của cửa hàng sẽ là một trang web để users tiếp cận thông qua internet, về hệ thống quản lý website cửa hàng, đây sẽ là một ứng dụng trên máy tính để quản lý website.
## 3. Các tính năng và yêu cầu của hệ thống
| Tên tính năng | Mô tả                       | Các tính năng phụ | User stories đáp ứng | Quyền truy cập | Bình luận |
| :-- | :---------------------------| :---------------- | :--------------- | :------------- | :----------------------------------------------- | 
| Danh mục sản phẩm | Chứa các sản phẩm bày bán tại cửa hàng | Sắp xếp theo giá, tên, hãng… | US2, US5 | Tất cả | N/a |
| Đăng nhập, đăng ký | Nơi tạo tài khoản, đăng nhập tài khoản, tìm lại tài khoản | Đăng nhập bằng tải khoản khách | US7 | Tất cả | N/a |
| Chi tiết sản phẩm | Nơi hiển thị thông tin chi tiết của một sản phẩm nhất định | N/a | US3 | Tất cả | N/a |
| Tìm kiếm | Nơi tìm kiếm các sản phẩm | Bộ lọc | US4 | Tất cả | Tìm kiếm theo tên, hãng, …|
| Giỏ hàng | Chứa các sản phẩm được khách hàng chọn để mua | Sắp xếp theo danh sách | US17,US18 | Khách hàng | N/a |
| Thanh toán | Nơi điền thông tin giao hàng, xác nhận thanh toán |  Điền thông tin, lựa chọn phương thức thanh toán| US19 | Khách hàng | |
| Ưu đãi | Ưu đãi sẽ ảnh hưởng đến giá tiền của sản phẩm | N/a | US13 | Users nhất định | |
|Trợ giúp/ trao đổi|Giúp trao đổi thông tin với cửa hàng|- Danh mục câu hỏi có sẵn<br>- Trao đổi trực tiếp<br>- Hướng dẫn dùng web| US8 | Tất cả |||
| Feedback | Giúp khách hàng đã mua hàng đánh giá sản phẩm mình mua | N/a | US14 | Tất cả | Chỉ có khách hàng mua hàng mới được quyền feedback |
| Quản lý sản phẩm | Giúp thêm, bớt, xóa các sản phẩm của cửa hàng | Danh sách các mặt hàng | US10 | Nhân viên, Chủ cửa hàng | Các thông tin về sản phẩm bao gồm: Hình ảnh, tên, giá tiền, thông tin chi tiết |
| Quản lý nhân viên | Giúp thêm, bớt, xóa các nhân viên của cửa hàng | Danh sách nhân viên | US15 | Chủ cửa hàng | Các thông tin về nhân viên bao gồm: Hình ảnh, tên, Vị trí công việc, mức lương |
| Thống kê/Doanh thu | Giúp tính toán các khoản thu chi, từ đó tính toán được danh thu của cửa hàng | Các sản phẩm bán ra nhiều nhất | US11 |Chủ cửa hàng  | Các thông tin bao gồm: <br> - Doanh thu theo tháng <br> - Doanh số bán được|
| Theo dõi đơn | Giúp xem tình trạng của các đơn hàng đã được đặt  | Trạng thái đơn hàng | US16 | Nhân viên, chủ cửa hàng | N/a |
| Quản lý users | Giúp tìm kiếm, thống kê các tài khoản được đăng ký tại cửa hàng | | US12 |Chủ cửa hàng | N/a |



