# Amy Fruit

Website giới thiệu và mô phỏng cửa hàng trái cây, nước ép mang thương hiệu **Amy Fruit**. Dự án được xây dựng bằng HTML, CSS và một số tương tác giao diện với jQuery. Đây là website tĩnh: nội dung sản phẩm, giá, giỏ hàng và thông tin đơn hàng hiện được viết sẵn trong trang; chưa có máy chủ, cơ sở dữ liệu hay xử lý đơn hàng thực tế.

## Nội dung website

Website gồm sáu trang HTML, có thanh điều hướng và nhận diện hình ảnh đồng bộ:

| Trang | Tệp | Nội dung và tính năng giao diện |
|---|---|---|
| Trang chủ | `html/trangchu.html` | 
    Banner cửa hàng; phần giới thiệu nguyên liệu, cam kết không chất bảo quản và giao hàng; khu vực sản phẩm bán chạy và sản phẩm mới với slider tự chạy; giới thiệu combo detox nổi bật. |

| Giới thiệu | `html/gioithieu.html` | 
    Câu chuyện thương hiệu, thông điệp về nước ép nguyên chất/ép lạnh và nội dung minh họa cách chọn nho, chuối, xoài. |

| Sản phẩm | `html/sanpham.html` | 
    Thực đơn dạng thẻ sản phẩm, giá và ảnh; lọc theo nhóm; khu vực nêu ưu điểm của cửa hàng; slider sản phẩm bán chạy. |

| Giỏ hàng | `html/giohang.html` | 
    Bảng sản phẩm mẫu, đơn giá, số lượng, thành tiền, tổng tiền và nút đi tới trang thanh toán. |

| Thanh toán | `html/thanhtoan.html` | 
    Tóm tắt đơn mẫu; biểu mẫu thông tin nhận hàng; khu vực mã giảm giá, phí vận chuyển, tổng cộng và lựa chọn phương thức thanh toán COD/chuyển khoản. |
    
| Liên hệ | `html/lienhe.html` | 
    Thông tin điện thoại, Zalo/WhatsApp, email, địa chỉ cửa hàng; bản đồ Google Maps nhúng; biểu mẫu liên hệ. |

### Danh mục sản phẩm

Trang sản phẩm hiện có các nút lọc **All**, **Juice**, **Jam**, **Dried**, **Cream** và **Kombucha**. Danh mục hiển thị các mặt hàng mẫu như nước ép cam, nước ép táo xanh, mứt dâu, mứt đào, nho đen sấy, chuối sấy, kem sorbet việt quất và kombucha vải hoa hồng. Khu vực sản phẩm bán chạy và trang chủ có các thẻ sản phẩm trình chiếu tự động.

### Giao diện và tài nguyên

- Giao diện tiếng Việt, có bố cục dùng cho nhiều kích thước màn hình thông qua thẻ viewport và CSS riêng theo trang.
- Header điều hướng, banner, thẻ sản phẩm, footer và hình ảnh thương hiệu được dùng xuyên suốt website.
- Ảnh được lưu trong `images/`, phân nhóm theo banner, nền, trái cây và sản phẩm.
- Mỗi trang có stylesheet riêng trong `css/`; `css/trangchu.css` cung cấp một phần giao diện dùng chung.
- jQuery 3.6.0 được tải từ CDN cho thao tác lọc, hiệu ứng và slider trên trang chủ/trang sản phẩm. Trang liên hệ dùng Font Awesome 6.4.0 cho biểu tượng.

## Công nghệ

- HTML5
- CSS3
- JavaScript
- jQuery 3.6.0 (CDN)
- Font Awesome 6.4.0 (CDN, trang liên hệ)

## Cấu trúc thư mục

```text
amy_fruit/
├── html/
│   ├── trangchu.html
│   ├── gioithieu.html
│   ├── sanpham.html
│   ├── giohang.html
│   ├── thanhtoan.html
│   └── lienhe.html
├── css/
│   ├── trangchu.css
│   ├── gioithieu.css
│   ├── sanpham.css
│   ├── giohang.css
│   ├── thanhtoan.css
│   └── lienhe.css
├── images/
│   ├── banners/
│   ├── background/
│   └── products/
└── README.md
```

## Chạy website

Không cần cài đặt framework hay chạy máy chủ ứng dụng. Mở `html/trangchu.html` bằng trình duyệt để xem trang chủ. Để các liên kết và ảnh tương đối hoạt động, giữ nguyên cấu trúc thư mục của dự án. Một số nội dung bên ngoài như jQuery, Font Awesome và bản đồ cần kết nối Internet.

## Phạm vi hiện tại

Đây là bản trình diễn giao diện tĩnh. Các nút “Thêm vào giỏ”, tăng/giảm số lượng, xóa sản phẩm, nhập mã giảm giá, gửi biểu mẫu và đặt hàng hiện chưa kết nối với logic lưu trữ hay dịch vụ xử lý. Dữ liệu giỏ hàng và thanh toán trên trang là nội dung mẫu cố định; các lựa chọn trên biểu mẫu chưa tạo đơn hàng hoặc thực hiện giao dịch.
