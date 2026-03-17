# PHÂN TÍCH DỮ LIỆU KINH DOANH CỬA HÀNG ÂM NHẠC SỐ

### Tổng quan dự án
Dự án tập trung vào việc xây dựng hệ thống Business Intelligence (BI) hoàn chỉnh để phân tích hoạt động kinh doanh của cửa hàng âm nhạc kỹ thuật số dựa trên bộ dữ liệu **CHINOOK Music Database**
* **Quy mô dữ liệu:** Gồm có 11 bảng, 64 cột và 7.763 dòng dữ liệu
* **Mục tiêu:** Cung cấp dữ liệu mô phỏng về hoạt động bán hàng, thông tin khách hàng, nhân viên và quản lý kho nhạc kỹ thuật số

### Công cụ và Công nghệ
Dự án sử dụng hệ sinh thái công cụ chuyên sâu về xử lý dữ liệu
* **Hệ quản trị CSDL:** SQL Server (SSMS)
* **Xử lý dữ liệu (ETL):** SQL Server Integration Services (SSIS)[cite: 20].
* **Xây dựng kho dữ liệu (OLAP):** SQL Server Analysis Services (SSAS) với mô hình Cube
* **Ngôn ngữ truy vấn:** MDX Project
* **Trực quan hóa:** Dashboard phân tích doanh thu và thị trường

### Kiến trúc hệ thống (Star Schema)
Dự án thiết kế theo mô hình **Star Schema** tối ưu cho việc truy vấn báo cáo, bao gồm 1 bảng Fact và 5 bảng Dimension:
* **Fact_Sales:** Lưu trữ các giao dịch bán hàng, thông tin bài hát, số lượng và đơn giá
* **DIM_DATE:** Cung cấp thông tin chi tiết về thời gian cho mỗi giao dịch
* **DIM_TRACK:** Lưu thông tin mô tả về sản phẩm âm nhạc, thể loại và nghệ sĩ
* **DIM_CUSTOMER:** Lưu trữ thông tin khách hàng
* **DIM_EMPLOYEE:** Lưu thông tin nhân viên bán hàng
* **DIM_LOCATION:** Lưu thông tin địa lý nơi phát sinh giao dịch

### Kết quả và Thông tin chuyên sâu (Insights)
Thông qua phân tích Dashboard, dự án rút ra các chỉ số kinh doanh then chốt:
* **Thị trường chủ lực:** USA, Canada và France chi phối phần lớn doanh thu
* **Thành phố tiềm năng:** **Salt Lake City** dẫn đầu tuyệt đối về doanh thu (4.667)
* **Thị hiếu khách hàng:** Thể loại **Rock** đóng vai trò là xương sống, chi phối hoàn toàn doanh thu và thị hiếu.
* **Quản trị nhân sự:** Hiệu suất làm việc giữa các nhân viên khá đồng đều (chênh lệch ~12,6%)

### Thành viên thực hiện (Nhóm 4)
* **Nguyễn Thị Thảo** (ETL Project)
* **Lê Thị Thanh Thảo** (OLAP Project)
* **Nguyễn Minh Hoàng** (ETL Project - Schema) 
* **Hoàng Thị Kim Dung** (MDX) 
* **Đinh Trương Đan Thuy** (Dashboard) 
