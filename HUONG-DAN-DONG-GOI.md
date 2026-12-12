# Biên tập truyện — Đóng gói cho Máy tính và iPhone

Ứng dụng gồm một thư mục nhỏ (khoảng 1,2 MB, trong đó từ điển chiếm 1 MB), chạy hoàn toàn trên máy, không cần mạng sau lần mở đầu:

```
bien-tap-truyen-app/
├── index.html              ← toàn bộ ứng dụng (một tệp)
├── manifest.webmanifest    ← tên, biểu tượng, cho phép "cài" như phần mềm
├── sw.js                   ← lưu sẵn ứng dụng để chạy offline
├── tu-dien.js              ← từ điển tiếng Việt cho Soát chính tả (~1 MB, nạp khi cần)
├── tu-dien-LICENSE.txt     ← giấy phép của từ điển (GNU GPL v2)
└── icons/                  ← biểu tượng cho màn hình chính / thanh tác vụ
```

Đây là kiểu **ứng dụng web cài đặt được (PWA)**: một bộ mã chạy được trên Windows, macOS, iPhone, iPad và Android, không qua App Store.

---

## 1. Dùng ngay trên máy tính (không cần cài)

Nhấp đúp `index.html` để mở bằng Chrome hoặc Edge. Mọi tính năng đều chạy, nút **Lưu** ghi đè thẳng vào tệp gốc.
(Mở theo cách này thì chưa "cài" thành phần mềm được. Muốn cài, làm bước 2.)

## 2. Đưa lên mạng một lần (bắt buộc để cài lên iPhone)

iPhone và chức năng "Cài ứng dụng" chỉ hoạt động khi trang được mở qua địa chỉ `https://`. Chọn một trong hai:

**Cách A: hosting bạn đang có**
Tải cả thư mục lên, ví dụ `public_html/bien-tap/`. Địa chỉ sẽ là `https://tên-miền-của-bạn/bien-tap/`.

**Cách B: GitHub Pages (miễn phí)**
1. Tạo kho (repository) mới trên GitHub, tải toàn bộ các tệp trên lên.
2. Vào **Settings → Pages**, chọn nhánh `main`, thư mục `/ (root)`, bấm Save.
3. Sau 1–2 phút có địa chỉ dạng `https://tên-bạn.github.io/tên-kho/`.

Dữ liệu truyện **không** gửi lên mạng: tệp bạn mở và bản nháp tự lưu chỉ nằm trong trình duyệt trên máy bạn.

## 3. Cài lên máy tính (Windows / macOS)

1. Mở địa chỉ ở bước 2 bằng **Edge** hoặc **Chrome**.
2. Bấm biểu tượng **Cài đặt** ở cuối thanh địa chỉ (hoặc trong ứng dụng: nút **Cài thành ứng dụng**).
3. Biên tập truyện có cửa sổ riêng, biểu tượng riêng trên thanh tác vụ / Start / Dock, mở được khi không có mạng.

Sau khi cài trên Windows, bấm chuột phải một tệp `.txt` → **Mở bằng → Biên tập truyện** để mở thẳng tệp đó. Nút **Lưu** ghi đè vào tệp gốc.

## 4. Cài lên iPhone / iPad

1. Mở địa chỉ ở bước 2 bằng **Safari**.
2. Bấm nút **Chia sẻ** (ô vuông có mũi tên lên) → **Thêm vào MH chính** → **Thêm**.
3. Biểu tượng Biên tập truyện hiện trên màn hình chính, mở ra toàn màn hình, chạy offline.

Dùng trên iPhone:
- **Mở**: chọn tệp `.txt` từ ứng dụng Tệp (iCloud Drive, Trên iPhone, Google Drive…).
- **Lưu**: hiện bảng Chia sẻ, chọn **Lưu vào Tệp** để ghi ra thư mục bạn muốn (iPhone không cho trang web ghi đè thẳng vào tệp gốc).
- **☰** (góc trên trái): mở bảng Mục lục, Chèn "Chương", Dấu vết AI, Tên riêng, Tìm & Thay, Kho truyện, trượt lên từ cạnh dưới.
- **Soạn thảo / Tập trung**: chế độ Tập trung ẩn hết, chỉ còn trang viết.
- **⋯** (góc trên phải): Mở tệp, Văn bản mới, Lưu thành, cỡ chữ, phông, giao diện sáng/tối. Nút xanh bên cạnh là **Lưu**.
- Thanh dưới: hoàn tác, làm lại, tìm, **‹ ›** sang chương trước / sau, **Xong** để ẩn bàn phím. Nhảy chương chỉ cuộn tới, không bật bàn phím.
- Bản nháp tự lưu trong máy. Lần mở sau hiện thanh **Mở lại** để làm tiếp.

## Kho truyện (lưu từng chương vào máy)

- Kho truyện giống một thư mục: mỗi truyện là một thư mục, mỗi chương là một tệp bên trong, hiện dạng cây.
- Bấm **Lưu chương** (dấu trang) để lưu chương đang có con trỏ vào thư mục ở ô **Lưu vào** (mặc định trùng tên tệp đang mở). **+ Truyện mới** tạo thư mục trống.
- Dòng thư mục: mở cả truyện, xuất .txt, đổi tên, xoá. Dòng tệp: chèn (+), xuất, xoá.
- Không giới hạn số truyện, số chương, chỉ phụ thuộc dung lượng trống của máy. Kho nằm riêng trên từng máy, không tự đồng bộ.

## 5. Cập nhật phiên bản mới

Khi thay `index.html`, mở `sw.js` và tăng số phiên bản ở dòng `const VERSION = 'btt-v1';` (ví dụ thành `btt-v2`), rồi tải cả hai tệp lên lại. Lần mở sau, máy người dùng tự nhận bản mới.

## 6. Muốn có tệp cài đặt riêng (.exe / .dmg)?

PWA ở bước 3 đã chạy như phần mềm và nhẹ nhất (không tốn thêm dung lượng). Nếu cần một tệp `.exe` / `.dmg` để gửi cho người khác cài mà không qua trình duyệt, có thể bọc thư mục này bằng **Tauri** (tệp cài khoảng 3–10 MB, dùng sẵn trình duyệt có trong Windows / macOS). Việc này cần thêm phần lưu tệp riêng cho Tauri và một máy (hoặc GitHub Actions) để biên dịch.

iPhone thì muốn lên App Store phải có tài khoản Apple Developer (99 USD/năm) và máy Mac để biên dịch. Cách "Thêm vào MH chính" ở bước 4 không cần những thứ này.

## Từ điển chính tả

`tu-dien.js` lấy từ danh sách Viet74K của Hồ Ngọc Đức (https://github.com/duyet/vietnamese-wordlist), giấy phép **GNU GPL v2**. Nếu bạn phát hành ứng dụng cho người khác, hãy giữ tệp `tu-dien-LICENSE.txt` và ghi nguồn như trên. Không có tệp `tu-dien.js` thì Soát chính tả vẫn chạy phần kiểm tra quy tắc âm tiết, chỉ thiếu phần từ ghép.
