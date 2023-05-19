### 1 User stories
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
### 2.1 Môi trường hoạt động
Hệ thống bán hàng online cơ bản được chia làm hai phần chính: website của cửa hàng, Hệ thống quản lý website cửa hàng. Website của cửa hàng sẽ là một trang web để users tiếp cận thông qua internet, về hệ thống quản lý website cửa hàng, đây sẽ là một ứng dụng trên máy tính để quản lý website.
## 2. Các tính năng của hệ thống và yêu cầu tính năng<br>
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

