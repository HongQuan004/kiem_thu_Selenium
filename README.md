# KẾT QUẢ THỰC HIỆN KIỂM THỬ TỰ ĐỘNG BẰNG SELENIUM
# Website được kiểm thử
Website: https://www.saucedemo.com/
# Giao diện màn hình đăng nhập mã nguồn công cụ Swag Labs
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/09fd0c26-5207-4c96-b53e-69cde255d0c0" />

Công cụ sử dụng <br>
Selenium WebDriver <br>
TestNG <br>
Java <br>
IntelliJ IDEA <br>
Chrome Browser <br>
Chi tiết các Test Case <br>
Test Case 1: Đăng nhập thành công <br>
Mục tiêu: Kiểm tra khả năng đăng nhập của người dùng với tài khoản hợp lệ. <br>
Dữ liệu kiểm thử: <br>
Username: standard_user <br>
Password: secret_sauce <br>
Kết quả: Hệ thống chuyển hướng thành công tới trang danh sách sản phẩm sau khi đăng nhập. <br>
Kết luận: Chức năng đăng nhập hoạt động chính xác. Người dùng có thể truy cập hệ thống bằng tài khoản hợp lệ mà không phát sinh lỗi. <br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/57378a97-9e45-4e12-a319-12bd7e497902" />


Test Case 2: Thêm sản phẩm vào giỏ hàng <br>
Mục tiêu: Kiểm tra chức năng thêm sản phẩm vào giỏ hàng. <br>
Thao tác thực hiện: <br>
Đăng nhập hệ thống. <br>
Chọn sản phẩm Sauce Labs Backpack. <br>
Nhấn nút Add to Cart. <br>
Kết quả: Sản phẩm được thêm thành công vào giỏ hàng và biểu tượng giỏ hàng hiển thị số lượng sản phẩm là 1. <br>
Kết luận: Chức năng thêm sản phẩm vào giỏ hàng hoạt động ổn định và đáp ứng đúng yêu cầu nghiệp vụ. <br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6274d8d1-6c30-4c09-9910-a3a5f01cb579" />


Test Case 3: Đăng xuất <br>
Mục tiêu: Kiểm tra chức năng đăng xuất khỏi hệ thống. <br>
Thao tác thực hiện: <br> 
Đăng nhập hệ thống. <br>
Mở menu điều hướng. <br>
Chọn Logout. <br>
Kết quả: Người dùng được chuyển về màn hình đăng nhập ban đầu. <br>
Kết luận: Chức năng đăng xuất hoạt động chính xác, đảm bảo người dùng có thể kết thúc phiên làm việc an toàn. <br>
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3da56483-c6af-4bbb-b16a-28f6dd2ac4d1" />

Tổng hợp kết quả <br>
| Test Case | Chức năng | Kết quả mong đợi | Kết quả thực tế | Trạng thái |
| :--- | :--- | :--- | :--- | :---: |
| TC01 | Đăng nhập | Chuyển tới trang sản phẩm | Thành công | PASS |
| TC02 | Thêm vào giỏ hàng | Hiển thị số lượng sản phẩm trong giỏ | Thành công | PASS |
| TC03 | Đăng xuất | Quay về màn hình đăng nhập | Thành công | PASS | <br>


Đánh giá chung <br>
Qua quá trình kiểm thử tự động bằng Selenium WebDriver, cả 3 test case đều thực thi thành công với tỷ lệ đạt 100%. <br>
Kết quả cho thấy các chức năng cơ bản của website gồm đăng nhập, thêm sản phẩm vào giỏ hàng và đăng xuất hoạt động ổn định, không phát sinh lỗi trong quá trình kiểm thử. <br>
Việc sử dụng Selenium giúp tự động hóa quá trình kiểm thử, giảm thời gian thao tác thủ công, tăng độ chính xác và hỗ trợ kiểm thử lặp lại một cách hiệu quả. <br>
