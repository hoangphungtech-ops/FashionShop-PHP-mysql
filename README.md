# FashionShop — E-commerce Website

Đồ án nhóm môn Lập trình Web: website bán hàng thời trang, hỗ trợ danh mục, tìm kiếm và lọc sản phẩm, giỏ hàng, đặt hàng, tài khoản và quản trị sản phẩm.

## Công nghệ
PHP 8.x, MySQL 8.x, mysqli, HTML, CSS, JavaScript.

## Đóng góp cá nhân
- Phụ trách chính tích hợp hệ thống, cơ sở dữ liệu, cấu hình và triển khai website.
- Hoàn thiện, sửa lỗi tích hợp chức năng giỏ hàng và đặt hàng; phối hợp với thành viên phụ trách từng chức năng.
- Hợp nhất các nhánh nhóm, xử lý xung đột và chuẩn bị bản bàn giao.

Minh chứng: [tích hợp giỏ hàng/đặt hàng](https://github.com/hoangphungtech-ops/FashionShop-PHP-mysql/commit/158ca3ff29c27f828c8ab43bee75950856459d7c), [bàn giao bản cuối](https://github.com/hoangphungtech-ops/FashionShop-PHP-mysql/commit/920b7e5dcf0c957de5a501541b2d541eee045708).

## Chạy local
1. Cài PHP 8.x có extension `mysqli` và MySQL 8.x.
2. Clone repository.
3. Import [database/fashion_shop.sql](database/fashion_shop.sql) vào MySQL local. Kiểm tra quyền tạo database `fashion_shop`.
4. Sao chép [config/database.example.php](config/database.example.php) sang `config/database.php`, cấu hình `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD` theo môi trường riêng.
5. Từ thư mục gốc, chạy `php -S 127.0.0.1:8000` và mở `http://127.0.0.1:8000/` hoặc triển khai qua Apache/XAMPP.

Không commit mật khẩu, cấu hình mail local, dữ liệu đơn hàng thật hoặc bản sao lưu.

## Checklist kiểm thử
- Trang danh mục, tìm kiếm và lọc sản phẩm.
- Thêm, cập nhật, xóa giỏ hàng; đặt hàng với dữ liệu thử nghiệm.
- Đăng nhập, đăng xuất, phân quyền.
- Quản trị CRUD sản phẩm/danh mục; kiểm tra lỗi nhập liệu.
- Kiểm tra tiếng Việt, responsive, luồng tích hợp.

Checklist mô tả các ca cần tự chạy, không phải kết quả mới được xác nhận trong lần bảo trì README.

## Demo
[Website demo](https://fashionr7.infinityfreeapp.com/?i=1) — trạng thái hosting cần được xác minh trước khi gửi CV.
