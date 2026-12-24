# HƯỚNG DẪN SỬ DỤNG — PS5 NATIVE KFC STORE (TIẾNG VIỆT)

Tài liệu này hướng dẫn cài đặt và chạy cửa hàng PlayStation Store tự host (self-hosted Store) trên PS5, dựa trên repo **ps5-native-kfc-store** (phiên bản v0.2.0 preview).

> **Lưu ý quan trọng:** Đây chỉ là mã nguồn và tài liệu. Không có game, PKG, artwork game, hay firmware console nào được bao gồm hay phân phối. Bạn chỉ được sử dụng nội dung mà mình có quyền sử dụng.

---

## 1. Dự án là gì, chứa gì

Repo gồm hai phần chính:

| Thư mục | Vai trò |
|---------|---------|
| `backend/` | Server tự host chạy trên PC/NAS (Node.js). Quét thư mục chứa PKG, build catalog, cung cấp API cho PS5, có trang quản trị web (`/admin`). |
| `client/` | Mã nguồn ELF (`NativeStore.elf`) chạy trên PS5 (cần jailbreak). Ghi đè giao diện PlayStation Store gốc bằng catalog từ backend của bạn. |

Luồng hoạt động tổng quát:

1. Chạy backend trên PC/NAS trong cùng mạng LAN với PS5.
2. Thiết lập qua trang web: mật khẩu admin, thư mục chứa PKG, địa chỉ LAN cho PS5.
3. Trên PS5 (đã jailbreak), tải `NativeStore.elf`, nhập địa chỉ backend.
4. Mở PlayStation Store gốc → xem catalog tự host, cài đặt game.

---

## 2. Yêu cầu hệ thống

### Backend (PC / NAS)
- Hệ điều hành: Windows hoặc Linux.
- Node.js **22.13 hoặc mới** (trên Windows launcher có thể tự tải Node.js Portable nếu cần).
- Thư mục chứa file `.pkg` của bạn (đã được phép sử dụng).
- PS5 có thể kết nối đến máy chủ qua LAN.

### Client (PS5)
- PS5 đã jailbreak, có công cụ tải ELF payload.
- Firmware đã kiểm thử: **13.20** (các phiên bản khác chưa được xác thực).
- Phải dùng kèm với backend riêng biệt (không build sẵn trong repo, tải từ release).

---

## 3. Cài đặt backend (bước 1)

### Trên Windows
1. Giải nén file archive backend (ZIP) từ bản release.
2. Nhấp đúp vào `start-store.cmd`.
   - Nếu thiếu Node.js hoặc phiên bản cũ, launcher sẽ tải Node.js 24.24.0 vào thư mục `.runtime` bên cạnh (cần mạng lần đầu, không cần quyền admin).
   - Các gói phụ thuộc của server sẽ được cài tự động.
3. Giữ cửa sổ terminal mở trong khi sử dụng Store.

### Trên Linux
1. Cài Node.js 22.13+ (https://nodejs.org/).
2. Giải nén archive tar.gz.
3. Mở terminal trong thư mục đã giải nén, chạy:
   ```bash
   node start.js
   ```
   hoặc
   ```bash
   npm start
   ```
4. Launcher sẽ in ra **một liên kết thiết lập một lần** (one-time setup link). Mở liên kết đó trên trình duyệt trong mạng riêng.

---

## 4. Thiết lập lần đầu (bước 2)

Sau khi backend chạy:

1. Windows sẽ mở trang thiết lập trong trình duyệt; Linux/NAS hãy mở liên kết in ra trong terminal.
2. Chọn:
   - Mật khẩu quản trị (admin password).
   - Một hoặc nhiều thư mục chứa PKG trên máy chủ. Dùng nút **Check** để xác nhận thư mục đọc được.
   - Địa chỉ LAN mà PS5 có thể truy cập (ví dụ `192.168.1.50`). Backend sẽ hiển thị các địa chỉ được phát hiện.
3. Nhấn **Create my Store** để khởi động server.

Trang quản trị sau setup: `http://<địa-chỉ-LAN>:4178/admin` (port mặc định 4178, trừ khi bạn chọn port khác).

### Kiểm tra sau khi cài
Trong trang quản trị → **Overview → Setup check**:
- Thư mục PKG có thể đọc.
- Server phản hồi tại địa chỉ PS5.
- Số lượng gói được quét lớn hơn 0.

Nếu chưa có PKG nào, hãy copy file `.pkg` (được phép sử dụng) vào thư mục đã chọn, rồi chọn **Rescan folders** hoặc đợi quét tự động.

---

## 5. Cài đặt client trên PS5 (bước 3)

1. Khởi động PS5 bằng bản boot mới (fresh boot), chạy jailbreak và ELF loader của bạn.
2. Đảm bảo PlayStation Store gốc **đã đóng**.
3. Tải file `NativeStore.elf` tương ứng với bản release.
4. PS5 sẽ hiện bàn phím trên màn hình hỏi địa chỉ backend. Nhập:
   - Địa chỉ IP LAN và port, ví dụ: `192.168.1.50:4178`
   - Hoặc chỉ IP nếu dùng port mặc định 4178.
   - Nếu backend dùng HTTPS trên host công khai, nhập URL đầy đủ có `https://`.
5. Đợi thông báo **Catalog ready**, sau đó mở PlayStation Store gốc.
6. Thông báo **Store layout script applied** xác nhận giao diện đã nạp layout.

Địa chỉ backend sẽ được lưu trên console; các lần khởi động sau không cần nhập lại bàn phím.

---

## 6. Thay đổi máy chủ backend sau này

1. Đóng PlayStation Store hoàn toàn.
2. Gửi `NativeStore.elf` lần thứ hai trên cùng một lần boot.
3. Bàn phím PS5 sẽ mở để nhập địa chỉ mới.
4. Sau khi thấy **Server connected** và **Server saved**, khởi động lại PS5, tải ELF lần nữa, rồi mở Store sau khi **Catalog ready**.

Hoặc thay thế thủ công file `/data/kfcstore/server-origin.txt` trên PS5 (xem chi tiết trong `backend/README.md` phần *Switching servers*).

---

## 7. Trang quản trị administrator (`/admin`)

Mở trình duyệt, truy cập `http://<địa-chỉ-LAN>:4178/admin`, nhập mật khẩu admin đã thiết lập.

### Các mục chính trong sidebar
- **Overview**: kiểm tra thiết lập, khả năng đọc thư mục, khả năng kết nối server, tiến độ quét, số gói/package. Chọn **Rescan folders** sau khi thêm PKG mới.
- **Catalog**: danh sách game đã phát hiện. Chọn **Edit game** để đổi tiêu đề hiển thị, mô tả, thể loại, hiển thị hay ẩn; chọn **Correct package** để sửa loại, tiêu đề, hoặc nhóm gói.
- **Native Store**: chỉnh layout tab và kệ (shelf) của Store. Kéo thả, xem trước, bấm **Publish layout** khi hoàn tất. Có **draft editor** cho thiết kế linh hoạt và khôi phục bản sửa đổi trước.
- **Consoles**: phê duyệt thiết bị PS5, gán tốc độ tải xuống (mặc định 10 Mb/s), quyền duyệt/tải, quản lý nhóm quyền.

### Giới hạn catalog
- Tối đa 1.000 gói trong catalog đã tạo, tuỳ vào giới hạn 128 KiB của giao diện Store gốc. Số thực tế có thể thấp hơn tùy tên, URL artwork, mô tả và kích thước layout.

---

## 8. API chính (tóm tắt)

Backend cung cấp API cho client PS5 và trang quản trị:

| Phương thức + đường dẫn | Mục đích |
|-------------------------|----------|
| `POST /api/store/console/start` | Tạo ID console và bí mật riêng |
| `POST /api/store/console/poll` | Trả về `pending`, `denied`, hoặc mã báo quyền (bearer) |
| `GET /api/store/preview` | Xem trước catalog công khai |
| `GET /api/store/projection` | Catalog và lựa chọn sản phẩm riêng cho package |
| `GET /api/catalog?page=1&limit=50` | Tra cứu package của broker gốc |
| `POST /api/packages/:id/install-v2` | Vé cài đặt ký và ID công việc |
| `GET/HEAD /api/packages/:id/tickets/:ticket/file.pkg` | Tải package qua URL đã ký, hỗ trợ Range |
| `GET /api/installs` và `GET /api/installs/:id` | Trạng thái chuyển hàng cho hàng đợi Store |
| `POST /api/installs/:id/cancel` | Hủy ticket đang chờ hoặc đang chuyển |

Tất cả yêu cầu `/api/admin/*` cần tiêu đề: `Authorization: Bearer <mã phiên admin hoặc token cũ>`.

---

## 9. Cấu hình nâng cao (tùy chọn)

Sao chép `config.example.json` thành `config.json`, sau đó chỉnh:

```json
{
  "packageDirectories": [{ "id": "main", "path": "/srv/store-packages" }],
  "artworkDirectories": [],
  "metadataDirectory": "/srv/store-metadata",
  "scan": {
    "enabled": true,
    "intervalSeconds": 30,
    "settleSeconds": 60,
    "maxDepth": 10
  }
}
```

- `packageDirectories`: danh sách thư mục chứa PKG. Mỗi mục cần `id` duy nhất để giữ ID package ổn định khi quét lại.
- `metadataDirectory`: thư mục tùy chọn cho tiêu đề, mô tả, thể loại và artwork của riêng bạn. Đặt file tên theo Title ID, ví dụ `PPSA12345.cover.png`, `PPSA12345.json`.
- `scan.intervalSeconds`: khoảng thời gian giữa các quét lặp (mặc định 30 giây).
- `scan.settleSeconds`: thời gian tối thiểu file mới/đã đổi mới được đọc (mặc định 60 giây).
- `publicOrigin`: phải khớp với địa chỉ PS5 có thể đến. Địa chỉ loopback chỉ dùng cho test cục bộ.

### Artwork cục bộ
Trong `metadataDirectory`, đặt file theo Title ID:
- `PPSA12345.cover.png` / `.jpg` / `.jpeg` / `.webp`: ảnh bìa.
- `PPSA12345.hero.jpg`: ảnh hero.
- `PPSA12345.json`: chứa `title`, `description`, `genres`.

File ảnh có thể dùng mà không cần file JSON. Quản trị qua trang `/admin` có ưu tiên cao hơn file cục bộ.

---

## 10. Thông báo trên PS5 (client)

| Thông báo | Ý nghĩa |
|-----------|---------|
| Checking ShellUI and firmware; loading hook into ShellUI | Khởi động đang diễn ra. |
| Enter the backend IP and port | Bàn phím thiết lập lần đầu đã mở. |
| Server connected | `/api/health` đã trả lời. ELF sẽ lưu địa chỉ. |
| Invalid address; server did not answer | Sửa địa chỉ, kiểm tra backend đang chạy và PS5 kết nối được. |
| Cannot save address (step, error) | Lỗi thao tác file trên PS5. Kiểm tra qua FTP `/data/kfcstore`. |
| Hook armed. Waiting for catalog and Store. | Hook đã sẵn sàng, chưa đồng nghĩa layout đã áp dụng. |
| Catalog ready (số packages). Open or reopen Store. | Catalog đã nhận và xác nhận từ backend. Mở Store. |
| Store layout script applied | Store đã chấp nhận layout. Catalog sẽ xuất hiện. |
| Layout not applied. Reopen Store after catalog is ready. | Đóng Store hoàn toàn rồi mở lại. Nếu vẫn trắng, khởi động lại và tải ELF. |

---

## 11. Xử lý sự cố phổ biến

| Vấn đề | Cách xử lý |
|--------|------------|
| Số package bằng 0 | Kiểm tra thư mục đã chọn trong Overview, bấm **Rescan folders**, đợi file ổn định (khoảng một chu kỳ settle + một chu kỳ scan). |
| Store màn hình trắng sau khi mở | Đóng Store hoàn toàn, đợi **Catalog ready**, rồi mở lại. Nếu vẫn lỗi, khởi động lại PS5, tải ELF, mở Store. |
| Không kết nối backend | Kiểm tra địa chỉ IP/port, tường lửa (Windows: cho phép mạng riêng), backend đang chạy, PS5 và máy chủ trong cùng LAN. |
| Muốn đổi backend | Xem mục 6 trên. |

---

## 12. Lưu ý pháp lý và bản quyền

- Mã nguồn dự án được phát hành theo **GPL-3.0** (xem `LICENSE`).
- Backend sử dụng Node.js và `sharp`; trang admin dùng React, Lucide, TypeScript, Vite.
- Client build bằng PS5 Payload SDK, OnionHEN, Jansson, libsodium, cJSON. Xem chi tiết trong `backend/NOTICE.md` và `client/NOTICE.md`.
- **Không bao game, PKG, artwork game, hay firmware console.** Bạn tự cung cấp nội dung mình được phép sử dụng.
- Giữ mật khẩu admin bí mật. Dùng HTTPS hoặc mạng LAN tin cahy nếu quản trị từ xa.

---

## 13. Tài liệu tham khảo thêm

- `README.md` (root): tổng quan dự án và hướng dẫn bắt đầu nhanh.
- `backend/README.md`: hướng dẫn chi tiết backend, cấu hình, API, quản trị.
- `client/README.md`: hướng dẫn client, build từ source, thông báo PS5.
- `RELEASE_NOTES.md`: ghi chú phát hành v0.2.0.

---

*Tài liệu này được viết bằng tiếng Việt để hướng dẫn sử dụng repo ps5-native-kfc-store. Nếu cần hỗ trợ thêm, hãy mở issue trên GitHub của dự án.*