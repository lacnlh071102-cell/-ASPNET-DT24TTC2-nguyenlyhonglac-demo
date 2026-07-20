☕ Website Bán Sản Phẩm Cafe Giải Khát
ASPNET-DT24TTC2-nguyenlyhonglac
Giảng viên hướng dẫn: Nguyễn Nhứt Lam

Sinh viên thực hiện: Nguyễn Lý Hồng Lạc

📖 Giới thiệu
Đây là hệ thống website thương mại điện tử dành cho một quán cafe, cho phép khách hàng xem menu đồ uống (cà phê, trà trái cây, sinh tố...), tùy chọn chi tiết món (kích cỡ, lượng đá, đường, topping) và tiến hành đặt hàng trực tuyến. Hệ thống cũng cung cấp một phân hệ quản trị (Admin) giúp nhân viên và chủ quán dễ dàng quản lý sản phẩm, danh mục và xử lý đơn hàng.

🚀 Tính năng chính
Dành cho Khách hàng (Customer)
Xem \& Tìm kiếm: Hiển thị menu đồ uống, slider món mới, các món "Best Seller". Tìm kiếm và lọc theo danh mục.

Chi tiết món: Tùy chọn kích cỡ (S, M, L), ghi chú thêm (ít đá, không đường, thêm topping...).

Giỏ hàng: Thêm, sửa, xóa sản phẩm trong giỏ hàng, tính toán tổng tiền chính xác.

Thanh toán: Cung cấp thông tin giao hàng và xác nhận đặt hàng.

UX/UI Tối ưu: Giao diện Responsive (tương thích trên điện thoại, máy tính), thông báo pop-up trực quan khi thao tác.

Dành cho Quản trị viên (Admin)
Quản lý Sản phẩm \& Danh mục: Thêm, sửa, xóa các loại đồ uống và phân loại danh mục.

Quản lý Đơn hàng: Theo dõi và cập nhật trạng thái đơn hàng (Đang xử lý, Đã giao, Đã hủy).

Bảo mật: Phân quyền truy cập, chỉ Admin có tài khoản hợp lệ mới được vào trang quản trị.

🛠 Công nghệ \& Kiến trúc
Backend: ASP.NET MVC (C#).

Cơ sở dữ liệu: SQL Server.

ORM: Entity Framework (Code-First / Database-First).

Frontend: HTML5, CSS3, Bootstrap (Tông màu chủ đạo: Nâu, Đen, Trắng).

Mô hình hóa: Use Case, ERD, Class Diagram.

⚙️ Hướng dẫn cài đặt và chạy dự án (Setup Guide)
Để chạy được dự án này trên máy cá nhân, vui lòng làm theo các bước sau:

Bước 1: Tải mã nguồn
Clone repository này về máy hoặc tải file .zip và giải nén.

Bash
git clone https://github.com/\[username]/\[tên-repo].git
Bước 2: Cấu hình Cơ sở dữ liệu (Database)

Mở SQL Server Management Studio (SSMS).

Tạo database mới hoặc sử dụng file script có sẵn.

Chạy file Database.sql (hoặc Restore file Database.bak) được đính kèm trong thư mục Database/ để tạo các bảng (Products, Categories, Orders, OrderDetails, Users) và dữ liệu mẫu.

Bước 3: Cấu hình chuỗi kết nối (Connection String)

Mở solution (.sln) bằng Visual Studio.

Mở file Web.config ở thư mục gốc của dự án.

Tìm thẻ <connectionStrings> và cập nhật thông tin Data Source (tên server của bạn) và Initial Catalog (tên database).

XML
<connectionStrings>
<add name="CoffeeShopDbContext" connectionString="Data Source=YOUR\_SERVER\_NAME;Initial Catalog=CoffeeShopDB;Integrated Security=True" providerName="System.Data.SqlClient" />
</connectionStrings>
Bước 4: Khởi chạy dự án

Build lại Solution (nhấn Ctrl + Shift + B).

Nhấn F5 hoặc nút Run trên Visual Studio để chạy ứng dụng trên trình duyệt.

