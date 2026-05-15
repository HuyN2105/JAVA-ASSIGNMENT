**BÁO CÁO DỰ ÁN MÔN HỌC LẬP TRÌNH JAVA**

**Đề tài: HỆ THỐNG QUẢN LÝ CHO THUÊ XE MÁY DU LỊCH**

# **1\. Thông tin chung về dự án**

| Tên dự án | QuanLyChoThueXeMay (Nexus Project) |
| :---- | :---- |
| **Ngôn ngữ lập trình** | Java SE (Version 24+) |
| **Giao diện người dùng** | Java Swing (Built-in Library) |
| **Cơ sở dữ liệu** | MySQL 8.x |
| **Thư viện kết nối** | JDBC (mysql-connector-j-8.4.0.jar) |

# **2\. Thành viên nhóm thực hiện**

| STT | Họ tên | MSSV | Nhiệm vụ |
| :---- | :---- | :---- | :---- |
| 1 | Nguyễn Thành Luân | 102240319 | Thiết kế CSDL, Xử lý Logic JDBC, Form Xe Máy |
| 2 | Nguyễn Đăng Lê Hoàng | 102240308 | Xây dựng GUI Khách hàng, Đăng nhập |
| 3 | Nguyễn Thanh Huy | 102240311 | Xây dựng GUI Hợp đồng, Thống kê, Báo cáo |

# **3\. Kiến trúc Cơ sở dữ liệu**

Hệ thống sử dụng cơ sở dữ liệu MySQL với các bảng chính sau:

  **nhanvien:** Lưu thông tin tài khoản nhân viên, vai trò (Admin/Staff) và mật khẩu đã hash.  
 **khachhang:** Thông tin định danh khách hàng (CMND, SĐT, Ngày sinh).  
 **loaixe:** Phân loại các dòng xe (Tay ga, Xe số, Côn tay, Xe điện).  
 **xemay:** Danh sách chi tiết xe, biển số, giá thuê và trạng thái hiện tại.  
 **hopdong:** Lưu vết giao dịch thuê xe, ngày thuê, ngày trả, tổng tiền và nhân viên thực hiện.

# **4\. Danh sách chức năng**

·         **Quản lý hệ thống:** Đăng nhập bảo mật, phân quyền giữa Quản lý và Nhân viên.  
·         **Quản lý danh mục:** Thực hiện các thao tác CRUD (Thêm, Sửa, Xoá, Tìm kiếm) cho Xe máy và Khách hàng.  
·         **Nghiệp vụ cho thuê:** Lập hợp đồng thuê xe, tự động sinh mã hợp đồng theo định dạng HD-YYYY-XXXX, tự động cập nhật trạng thái xe.  
·         **Nghiệp vụ trả xe:** Xử lý ngày trả thực tế, tính toán phụ phí nếu trễ hạn và chốt doanh thu.  
·         **Báo cáo thống kê:** Truy xuất doanh thu theo khoảng thời gian tùy chỉnh dựa trên các View dữ liệu tối ưu.

# **5\. Hướng dẫn cài đặt và chạy dự án**

1\.       Import file SQL vào MySQL Workbench hoặc phpMyAdmin để khởi tạo cấu trúc bảng và dữ liệu mẫu.  
2\.       Mở dự án bằng IntelliJ IDEA.  
3\.       Cấu hình thư viện: Chuột phải vào thư mục /lib, chọn "Add as Library" cho file mysql-connector-j-8.4.0.jar.  
4\.       Chỉnh sửa thông tin kết nối Database (URL, Username, Password) trong lớp DatabaseConnection/Config.  
5\.       Chạy tệp Main.java để khởi động ứng dụng.

\--- HẾT \---

