# Giao Thông VN Live — Tài liệu pháp lý và hỗ trợ

Tài liệu công khai chỉ dành cho **Giao Thông VN Live**, do **PuniSoft** cung cấp và vận hành.

Email hỗ trợ, quyền riêng tư và yêu cầu xóa tài khoản: **support@punisoft.com**.

## Trang công khai

- [Trang chủ / Điều khoản sử dụng](https://longkunz.github.io/giao-thong-vn-pages/)
- [Điều khoản sử dụng](https://longkunz.github.io/giao-thong-vn-pages/terms.html)
- [Chính sách quyền riêng tư](https://longkunz.github.io/giao-thong-vn-pages/privacy.html)
- [Liên hệ, hỗ trợ và yêu cầu xóa tài khoản](https://longkunz.github.io/giao-thong-vn-pages/contact.html)

## Phiên bản hiện tại

Phiên bản **3.0**, ngày cập nhật và hiệu lực **27/11/2026**. Thay thế phiên bản 2.0 đang công bố trước đó trong repository này.

| Tài liệu | Mã định danh nội dung |
|---|---|
| Điều khoản sử dụng | `giao-thong-vn-terms-v3-official` |
| Chính sách quyền riêng tư | `giao-thong-vn-privacy-v3-official` |
| Liên hệ và hỗ trợ | `giao-thong-vn-contact-v3-official` |

`index.html` phải trùng hoàn toàn với `terms.html`. Các trang sử dụng HTTPS, giao diện thích ứng với thiết bị di động, chế độ sáng/tối và không phụ thuộc script hay tài nguyên bên ngoài.

## Quy trình cập nhật

1. Chỉ công bố nội dung đã được duyệt. Đối chiếu chính sách với hành vi thực tế của ứng dụng và máy chủ.
2. Khi thay đổi nội dung quan trọng, cập nhật mã định danh nội dung và ngày hiệu lực trong HTML, phần hiển thị và README.
3. Đồng bộ `index.html` với `terms.html`; kiểm tra liên kết, email, mục lục và bố cục di động.
4. Commit lên `main` để kích hoạt GitHub Pages; kiểm tra kết quả triển khai và nội dung công khai.

## Đồng bộ với repository ứng dụng

Repository ứng dụng có các bản tài liệu tại `docs/legal/*.md` và `docs/legal/pages/*.html`. Lần phát hành này cập nhật repository trang công khai; cần đối chiếu và đồng bộ riêng các bản trong repository ứng dụng trước lần xuất bản tự động tiếp theo để tránh ghi đè nội dung đã duyệt.

Nếu ứng dụng dùng mã định danh tài liệu để yêu cầu chấp thuận lại, cấu hình và luồng chấp thuận trong ứng dụng cũng cần được đồng bộ với phiên bản công bố.
