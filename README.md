# DGN sang vùng

Công cụ Windows chuyển bản đồ MicroStation (`.dgn`) và MapInfo (`.TAB`) sang lớp **vùng** để mở trong MapInfo hoặc QGIS:
chọn tỉnh (kinh tuyến trục VN-2000), chọn level ranh thửa, bấm **Chuyển**. Chữ ghi trên bản đồ được tách sẵn thành cột
số thửa, loại đất, diện tích ghi. Công cụ tự báo file khai sai hệ toạ độ làm bản đồ lệch sang tỉnh khác.

## Tải về

Vào mục **Releases** bên phải, bản mới nhất, tải tệp `DGN_sang_vung_<số bản>.zip` (khoảng 80 MB), giải nén, chạy
`DGN_sang_vung.exe`. Không cần cài Python hay thư viện gì thêm.

## Cập nhật

Từ bản 1.3, mỗi lần mở công cụ sẽ tự kiểm bản mới ở đây. Có bản mới thì hiện dải "Có bản mới …" — bấm **Cập nhật**,
xong mở lại công cụ. Bản mới lỗi trên máy nào thì công cụ tự quay về bản có sẵn.

Công cụ chỉ tải tệp `phien_ban.json` và gói cập nhật từ trang này; **không gửi bất kỳ dữ liệu nào** từ máy người dùng lên.

## Mỗi bản phát hành có

| Tệp | Dùng làm gì |
|---|---|
| `phien_ban.json` | Mô tả bản mới (số bản, ngày, thay đổi, mã kiểm) — công cụ đọc tệp này |
| `ma_<số bản>.zip` | Gói mã nhỏ — công cụ tự tải khi bấm Cập nhật |
| `DGN_sang_vung_<số bản>.zip` | Gói đầy đủ — cho máy mới, hoặc khi bản mới đổi thư viện |
