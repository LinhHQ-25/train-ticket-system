# Hệ thống bán vé tàu

Ứng dụng desktop quản lý bán vé tàu, đồ án nhóm tại Trường Đại học Công nghiệp TP.HCM.

## Chức năng

- Đặt vé, chọn toa và ghế, thanh toán
- Đổi vé, trả vé
- Quản lý chuyến tàu, khuyến mãi, khách hàng, nhân viên và ca làm
- Thống kê, xuất hóa đơn và vé PDF
- Đăng nhập, khôi phục mật khẩu qua email

## Công nghệ

Java Swing, SQL Server (JDBC), Apache PDFBox, iText, Jakarta Mail.

## Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| backend | Entity, DAO, service |
| frontend | Giao diện Swing |
| database | Kết nối cơ sở dữ liệu |
| SQL | Script tạo cơ sở dữ liệu |
| libs | Thư viện |

## Chạy dự án

1. Chạy SQL/QLtau.sql trên SQL Server. Script sẽ xóa database QuanLyBanVeTau nếu đã tồn tại.
2. Import dự án vào Eclipse.
3. Sửa thông tin kết nối trong database/connect_DB/Connect_DB.java theo máy của bạn.
4. Chạy lớp Main trong frontend/gui.
