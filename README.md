# 🇻🇳 Bộ SQL Đơn Vị Hành Chính Việt Nam 2025 (2 Cấp)
Cập nhật mới theo thay đổi hành chính từ **tháng 07/2025**.  
Bao gồm đầy đủ **Tỉnh/Thành phố** và **Xã/Phường**, dạng SQL import trực tiếp vào MySQL/MariaDB.

---

## 📌 Giới thiệu
Trong quá trình xây dựng website cho khách hàng, mình (BDKweb) cần bộ dữ liệu hành chính mới nhất của Việt Nam để dùng cho form địa chỉ và các hệ thống quản lý.

Do dữ liệu công khai trên mạng chưa được cập nhật theo đợt sáp nhập – điều chỉnh 2025, nên mình đã tự tổng hợp lại thành **một file SQL chuẩn hóa**, đầy đủ và sạch sẽ.

Nay mình chia sẻ free cho anh em dev nào cần dùng.

---

## 📦 Nội dung trong SQL
Bộ dữ liệu gồm **2 bảng**:

### **1. provinces**
- Danh sách Tỉnh/Thành phố (đã cập nhật 2025)
- Các cột:
  - `id`
  - `name`
  - `name_slug`
  - `full_name`
  - `type`

### **2. wards**
- Danh sách Xã/Phường/Thị trấn
- Các cột:
  - `id`
  - `province_id`
  - `name`
  - `slug`
  - `type`
  - `name_with_type`
  - `path`
  - `path_with_type`

Dữ liệu đã được chuẩn hoá và có thể dùng ngay cho mọi hệ thống.

---

## 🛠️ Hướng dẫn sử dụng
### **Import vào MySQL/MariaDB**
```sql
SOURCE dvhc_2025.sql;
```

Hoặc import qua phpMyAdmin → *Import* → chọn file → Done.

### **Dùng trong form địa chỉ**
- Tải danh sách tỉnh từ bảng `provinces`
- Lọc xã/phường theo `province_id` từ bảng `wards`

---

## 📥 Tải về
File SQL nằm ở thư mục gốc của repo:

👉 `dvhc_2025.sql`

---

## 🔧 Ứng dụng thực tế
- Form đặt hàng / eCommerce  
- Booking / vận chuyển  
- CRM – ERP  
- Website dịch vụ, hành chính, bất động sản  
- Hệ thống quản lý thông tin khách hàng  

Bất kỳ hệ thống nào cần dữ liệu địa chỉ đều dùng được.

---

## 🔗 Nguồn & Credit
- Tác giả: **BDKweb**
- Website cá nhân: https://dkhuong.com  
*(Vui lòng giữ lại credit khi sử dụng hoặc fork repo)*

---

## ❤️ Đóng góp
Anh em phát hiện thiếu sót, thay đổi hành chính mới hoặc cần thêm version JSON/CSV thì cứ mở issue hoặc PR giúp mình nhé.

---

## 📜 Giấy phép
**MIT License** – tự do sử dụng cho thương mại, cá nhân hoặc dự án nội bộ.

---

## ⭐ Nếu repo hữu ích  
Hãy để lại một ⭐ để ủng hộ mình cập nhật dữ liệu mới mỗi năm.
