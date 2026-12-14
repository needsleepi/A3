# CHƯƠNG 2. PHÂN TÍCH VÀ THIẾT KẾ

*Chủ đề 18: Ví điện tử và giao dịch (mô phỏng) – Nhóm 2*
*Người thực hiện: Đỗ Hoàng Việt*

## 2.1. Phân tích yêu cầu

**Chức năng (theo menu):**

| Mục | Chức năng | Mô tả ngắn |
|---|---|---|
| 1 | Tạo ví | Chọn loại ví (cá nhân, doanh nghiệp, doanh nghiệp lớn) |
| 2 | Nạp | Cộng tiền vào ví |
| 3 | Rút | Trừ tiền khỏi ví |
| 4 | Chuyển | Trừ ví nguồn, cộng ví đích |
| 5 | Hoàn tác | Hủy giao dịch gần nhất |
| 6 | Xem lịch sử | Liệt kê các giao dịch đã thực hiện |
| 7 | Sao kê | Xem số dư và giao dịch của một ví |
| 0 | Thoát | Kết thúc chương trình |

**Quy tắc nghiệp vụ:**
- Số tiền giao dịch phải lớn hơn 0 và số dư không được âm.
- Tổng tiền giao dịch trong ngày không vượt hạn mức của loại ví.
- Chuyển tiền phải thành công cả hai bên hoặc không bên nào (nếu lỗi thì khôi phục).
- Chỉ hoàn tác được giao dịch gần nhất.
- Sau mỗi giao dịch, đối chiếu tổng số dư toàn hệ thống để phát hiện sai lệch.
- Không dùng số thẻ thật, chỉ dùng dữ liệu giả lập.

## 2.2. Thiết kế lớp

**Sơ đồ kế thừa:**

```
GiaoDich (trừu tượng)              Vi (trừu tượng)
 ├── Nap                            └── ViCaNhan
 │    └── NapTuThe                        └── ViDoanhNghiep
 ├── Rut                                       └── ViDoanhNghiepLon
 └── Chuyen
```

**Các lớp độc lập:** `LichSu`, `NguoiDung`, `HeThongVi`, `GiaoDichFactory`

**Mô tả các lớp chính:**

| Lớp | Thuộc tính chính | Phương thức chính |
|---|---|---|
| `GiaoDich` | mã GD, số tiền, thời gian | `thucHien()`, `hoanTac()` (ảo thuần túy) |
| `Nap` / `NapTuThe` | ví đích (`NapTuThe` thêm mã thẻ giả lập) | ghi đè `thucHien()`, `hoanTac()` |
| `Rut` | ví nguồn | ghi đè `thucHien()`, `hoanTac()` |
| `Chuyen` | ví nguồn, ví đích | ghi đè `thucHien()`, `hoanTac()` |
| `Vi` | mã ví, số dư, tổng đã giao dịch trong ngày | `hanMucNgay()` (ảo), `congTien()`, `truTien()` |
| `ViCaNhan` / `ViDoanhNghiep` / `ViDoanhNghiepLon` | không có thêm | ghi đè `hanMucNgay()` |
| `LichSu` | ngăn xếp các lệnh đã thực hiện | `them()`, `layGanNhat()`, `xemTatCa()` |
| `NguoiDung` | tên, danh sách ví | `themVi()`, `timVi()` |
| `HeThongVi` | danh sách người dùng, ví, `LichSu` | `taoVi()`, `nap()`, `rut()`, `chuyen()`, `hoanTac()`, `doiChieuTongSoDu()` |
| `GiaoDichFactory` | không có | `taoGiaoDich(loai, ...)` |

## 2.3. Kế thừa và đa hình

- **`thucHien()` và `hoanTac()`** là hàm ảo thuần túy trong `GiaoDich`. Mỗi lớp con tự cài đặt cách riêng:

| Giao dịch | `thucHien()` | `hoanTac()` |
|---|---|---|
| Nap | Cộng tiền vào ví | Trừ lại số tiền đã nạp |
| Rut | Trừ tiền khỏi ví | Cộng lại số tiền đã rút |
| Chuyen | Trừ nguồn, cộng đích | Trừ đích, cộng lại nguồn |

- **`hanMucNgay()`** là hàm ảo trong `Vi`. Mỗi loại ví trả về hạn mức riêng, nên khi kiểm tra chỉ cần gọi `vi->hanMucNgay()` mà không cần biết loại ví cụ thể. Hạn mức tăng dần: cá nhân < doanh nghiệp < doanh nghiệp lớn.
- Chương trình dùng con trỏ lớp cha (`GiaoDich*`, `Vi*`) để thao tác chung với mọi loại giao dịch và ví.

## 2.4. Cơ chế hoàn tác và chuyển tiền an toàn

**Hoàn tác bằng ngăn xếp (Command Pattern):**
1. Mỗi giao dịch là một đối tượng lệnh. Khi `thucHien()` thành công, lệnh được đẩy vào `LichSu`.
2. Khi hoàn tác, lấy lệnh trên đỉnh ngăn xếp, gọi `hoanTac()`, rồi bỏ lệnh đó khỏi ngăn xếp.
3. Vào sau ra trước (LIFO) nên chỉ hoàn tác được giao dịch gần nhất.

**Chuyển tiền "được cả hai hoặc không bên nào":**

```
Bắt đầu chuyển
 ├─ Kiểm tra: số tiền > 0, hai ví tồn tại, đủ số dư, chưa vượt hạn mức
 ├─ Lưu số dư cũ của hai ví
 ├─ Trừ ví nguồn
 ├─ Cộng ví đích
 ├─ Có lỗi giữa chừng? → Khôi phục số dư cũ, báo lỗi
 └─ Thành công → Đẩy lệnh vào LichSu
```

**Đối chiếu tổng số dư:** tổng số dư của tất cả ví trước và sau giao dịch phải khớp:
- Chuyển tiền: tổng không đổi.
- Nạp: tổng tăng đúng bằng số tiền nạp.
- Rút: tổng giảm đúng bằng số tiền rút.

Nếu lệch, hệ thống báo sai lệch.

## 2.5. Mẫu thiết kế sử dụng

| Mẫu | Áp dụng | Lợi ích |
|---|---|---|
| Command | Các lớp `GiaoDich` | Thực hiện và hoàn tác như một lệnh, lưu được vào ngăn xếp |
| Factory | `GiaoDichFactory` | Tạo đúng loại giao dịch theo lựa chọn mà không cần `if-else` rải rác |

## 2.6. Thiết kế menu và kiểm tra dữ liệu nhập

- Menu lặp bằng `do...while` cho đến khi chọn `0`.
- Mỗi mục là một hàm riêng (`taoVi()`, `nap()`, `rut()`, `chuyen()`, `hoanTac()`, `xemLichSu()`, `saoKe()`). `main` chỉ gọi các hàm này.
- Đọc dữ liệu bằng `getline` rồi chuyển đổi, hoặc dùng `cin.fail()`, `cin.clear()`, `cin.ignore()`. Nhập chữ, nhập rỗng hoặc nhập ngoài phạm vi đều báo lỗi và yêu cầu nhập lại.
- Lỗi nghiệp vụ (thiếu số dư, vượt hạn mức, ví không tồn tại...) được báo bằng thông điệp rõ ràng, rồi chương trình quay lại menu.
