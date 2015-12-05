# TÀI LIỆU KIỂM THỬ
##### Đối tượng kiểm thử:  
TA3SBT – App Sách mềm
##### Nhóm 42: 
* Ngô Quốc Thắng
* Phan Bá Mỹ 
* Phạm Văn Bộ 
* Hoàng Văn Quân

##I.Kế hoạch kiểm thử
###1.Giới thiệu về ứng dụng Sách mềm
Sách mềm (http://sachmem.saokhuee.com/) là một ứng dụng web hỗ trợ học tập. Ứng dụng cung cấp những quyển sách giáo khoa/sách bài tập/…ở dạng mềm, có thể sử dụng ngay trên máy tính thông qua trình duyệt web và có bổ sung/tích hợp nhiều tính năng và nội dung hơn so với sách cứng thông thường.Ứng dụng đang trong quá trình hoàn thiện, nên vẫn còn rất nhiều lỗi cần được phát hiện và xử lí.
###2.Kế hoạch chung
Đối tượng kiểm thử là quyển Tiếng Anh 3 Sách bài tập. Nhóm sẽ kiểm thử sách bằng cách thực hiện các bài tập của sách, sử dụng checklist kiểm tra tính dễ dùng của giao diện cũng như cảm nhận bằng kiến thức và kinh nghiệm bản thân để phát hiện ra các lỗi hoặc điểm cần cải tiến. Các lỗi này sẽ được báo cáo cho bên phát triển để họ cải tiến ứng dụng.
###3.Phân công
Yêu cầu là mỗi bài được test bởi ít nhất 2 người. Nhóm có 4 người, nên sẽ phân chia công việc như sau:
* Thắng, Mỹ: thực hiện unit 1 đến unit 10
* Quân, Bộ: thực hiện unit 11 đến unit 20
* Tuy nhiên nếu test nhiều hơn phần được giao thì càng tốt.
##II.Thiết kế kiểm thử
###1.Cơ sở để kiểm thử
* Kiến thức về kiểm thử phần mềm Đặc biệt là kiểm thử hộp đen
* Cảm nhận cá nhân
* Quan điểm cá nhân về: thẩm mĩ, tính đúng đắn, tính hợp lí…
* Checklist về kiểm thử giao diện (tính dễ dùng) của ứng dụng
Ví dụ 1 checklist:
###2. Tạo test case bằng cách nào?
* Nhập vào các câu trả lời đặc biệt 
* Sai kiểu, kích thước lớn, trống,…
* Kiểm tra tính đúng đắn/hợp lí của các tính năng
* Sử dụng checklist kiểm tra giao diện. Mỗi câu hỏi trong checklist là 1 test case.
VD: 
* Kiểm tra xem hyperlink có nổi bật lên không?– Có (Pass)
* Kiểm tra xem hyperlink có làm con trỏ chuột thay đổi khi rê tới không? – Không (Fail).  
####3. Các tính năng, nội dung cần kiểm thử  
