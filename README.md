# Phonics Sound Lab — IPA License Manager

**IPA License Manager** là công cụ quản trị bản quyền ngoại tuyến (**offline-first**) dành cho quản trị viên của phần mềm học phát âm tiếng Anh **Phonics Sound Lab**. Ứng dụng hỗ trợ cấp phát khóa bản quyền bảo mật cao, quản lý hệ thống đối tác bán hàng (**KOL / Affiliate**), quản lý mã giảm giá và gửi thông báo đơn hàng/hoa hồng tự động qua **Telegram Bot**.

> **Lưu ý phát hành:** Repository này chỉ phân phối **bộ cài đặt / tệp thực thi chính thức** tại mục **Releases**, không công khai mã nguồn.

---

## ✨ Tính năng chính

### 1. Bảo mật & Quản lý bản quyền ngoại tuyến
* **Chữ ký số Ed25519:** Cấp phát chuỗi kích hoạt `IPA1...` và tệp chứng chỉ `.ipalic` xác thực hoàn toàn ngoại tuyến trên máy tính người dùng.
* **Khóa theo phần cứng (HWID):** Mỗi bản quyền gắn chặt với mã vân tay phần cứng duy nhất của máy tính, có kiểm tra lỗi nhập liệu tự động (**CRC16**).
* **Két dữ liệu mã hóa AES-256-GCM:** Toàn bộ danh sách khách hàng, bản quyền, đối tác KOL, mã giảm giá và cấu hình Telegram được mã hóa cục bộ và bảo vệ bằng **Mật khẩu chính (Master Password / PIN)**.

### 2. Quản trị trực quan với 6 phân hệ
1. **Tổng quan (Dashboard):** Theo dõi doanh thu thực thu, số lượng bản quyền phát hành 7 ngày gần nhất, phân bổ gói PRO (3 Tháng · 1 Năm · Trọn Đời), tổng quan doanh thu kênh KOL và trạng thái sao lưu.
2. **Cấp mã nhanh:**
   * Tự động bóc tách tin nhắn đặt mua từ Telegram, Zalo, WhatsApp (Họ tên khách hàng, Mã máy HWID, Gói chọn, Mã giảm giá, Liên hệ).
   * Kiểm tra tự động hiệu lực mã giảm giá, giới hạn lượt dùng và quy tắc **mỗi máy tính chỉ áp dụng mã giảm giá 1 lần**.
   * Tạo sẵn tin nhắn phản hồi mẫu (Tiếng Việt / Tiếng Anh) và tự động gửi thông báo đơn hàng mới cho KOL qua Telegram.
3. **Danh sách bản quyền:** Tra cứu nhanh theo mã đơn, khách hàng, HWID, mã giảm giá hoặc KOL; hỗ trợ nâng cấp gói, xuất lại tệp `.ipalic`, cập nhật trạng thái hoàn tiền/thu hồi và xuất báo cáo Excel (CSV UTF-8).
4. **Khách hàng & Thiết bị:** Quản lý tập trung hồ sơ khách hàng, danh sách máy tính đã kích hoạt và lịch sử mua hàng.
5. **KOL & Mã giảm giá:**
   * **Đối tác KOL & Thống kê:** Quản lý hồ sơ KOL, tỷ lệ `%` hoa hồng riêng, liên kết Telegram 1 chạm, thống kê doanh thu/hoa hồng theo kỳ, chốt phiếu chi (`PAY-...`) có tự động khấu trừ đơn hoàn tiền và xuất báo cáo CSV đối soát gửi KOL *(ẩn toàn bộ thông tin nhạy cảm của khách hàng)*.
   * **Mã giảm giá:** Tạo mã giảm theo `%` (làm tròn về bội số `1.000đ`) hoặc giảm thẳng `VNĐ`, giới hạn theo gói PRO và thời gian áp dụng.
   * **Telegram Bot & Lịch sử:** Thiết lập Bot thông báo tự động cho 3 sự kiện (*phát hành đơn mới*, *hoàn tiền*, *chốt thanh toán hoa hồng*), xem lịch sử gửi và gửi lại các tin lỗi khi có mạng.
   * **Xuất cấu hình mã giảm giá:** Xuất tệp `promo_config.json` chỉ chứa mã giảm giá công khai để đồng bộ sang ứng dụng khách.
6. **Kiểm định & Kho bảo mật:** Kiểm định tính hợp lệ của mã `IPA1` / tệp `.ipalic`, quản lý cặp khóa ký, đổi mật khẩu chính, sao lưu nóng cơ sở dữ liệu mã hóa và xem nhật ký thao tác hệ thống.

---

## 📐 Quy tắc tính giảm giá & Hoa hồng

* **Giảm giá theo `%`:** Làm tròn về bội số `1.000đ` (ví dụ: gói `399.000đ` giảm `10%` → giảm `40.000đ` → thực thu `359.000đ`).
* **Hoa hồng KOL:** Tính trên **Giá thực thu sau giảm giá**, chính xác tới từng đơn vị đồng (ví dụ: `359.000đ × 20% = 71.800đ`).
* **Bảo toàn sổ sách:** Tỷ lệ hoa hồng và mức giảm giá được chốt cố định tại thời điểm cấp mã; thay đổi cấu hình về sau không làm sai lệch các đơn hàng cũ.
* **Nâng cấp gói:** Đơn cũ bị thay thế vẫn giữ nguyên hoa hồng đã chốt; đơn nâng cấp mới không tự cộng hoa hồng nếu không áp dụng mã giới thiệu mới.

---

## 💻 Yêu cầu hệ thống

* **Hệ điều hành:** Windows 10 / Windows 11 (64-bit).
* **Kết nối Internet:** Không bắt buộc khi cấp/kiểm định bản quyền (chỉ cần Internet khi sử dụng tính năng gửi thông báo tự động qua Telegram Bot).

---

## 📥 Hướng dẫn tải về & Cài đặt

1. Truy cập mục **[Releases](../../releases)** ở cột bên phải để tải về phiên bản mới nhất:
   * `IPA_License_Manager.exe` — Tệp chạy trực tiếp (không cần cài đặt).
   * `IPA_License_Manager.exe.sha256` — Tệp mã băm kiểm tra toàn vẹn.
2. *(Khuyến nghị)* Kiểm tra mã băm SHA-256 bằng PowerShell trước khi chạy:
   ```powershell
   Get-FileHash .\IPA_License_Manager.exe -Algorithm SHA256
   ```
   So sánh chuỗi kết quả với nội dung trong tệp `IPA_License_Manager.exe.sha256`.
3. Nhấn đúp chuột vào **`IPA_License_Manager.exe`** để khởi chạy:
   * **Lần mở đầu tiên:** Thiết lập **Mật khẩu chính (Master Password)** để tạo két dữ liệu mã hóa.
   * **Cấu hình khóa ký:** Vào mục **Kiểm định & Kho → Kho khóa & Bảo mật** để trỏ tới thư mục chứa cặp khóa ký hiện có hoặc tạo cặp khóa mới.
   * **Cấu hình Telegram Bot (tùy chọn):** Vào mục **KOL & Mã giảm giá → Telegram Bot & Lịch sử**, nhập Bot Token từ `@BotFather` và bấm **Kiểm tra kết nối**.

---

## ⚠️ Lưu ý bảo mật & Sao lưu

* **Vị trí dữ liệu:** Cơ sở dữ liệu mã hóa được lưu độc lập tại `%LOCALAPPDATA%\PhonicsSoundLab_Admin\`, không phụ thuộc vào vị trí đặt tệp `IPA_License_Manager.exe`.
* **Sao lưu định kỳ:** Sử dụng nút **Sao lưu ngay** trong ứng dụng để lưu trữ dự phòng cơ sở dữ liệu mã hóa và tệp khóa ký ở nơi an toàn.
* **Phạm vi sử dụng:** Công cụ `IPA_License_Manager.exe` chỉ dành cho quản trị viên nội bộ, không chia sẻ tệp khóa ký (`private.key`) hay cơ sở dữ liệu ra bên ngoài.
