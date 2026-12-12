# Nhật ký phát hành (changelog)

Quy ước: GitHub chỉ giữ **file cài đặt của 3 bản gần nhất**. Các bản cũ hơn được
xoá file `.exe`/`.zip` để tiết kiệm dung lượng, nhưng **nội dung thay đổi vẫn được
ghi lại ở đây** để còn đối chiếu khi cần.

| Bản | Ngày (UTC) | File cài đặt | Ghi chú |
|---|---|---|---|
| 0.0.43 | 2026-12-12 | còn | Sửa báo nhầm khoá tài khoản; ổn định captcha HĐĐT; nút không mất chữ khi cửa sổ nhỏ |
| 0.0.42 | 2026-12-10 | còn |
| 0.0.41 | 2026-12-09 | còn | Chuẩn hoá bộ xuất Bravo 8 theo cấu trúc bravo.db (01_BKCT_HoaDon_MuaBan, 02_DM_DoiTuong_KH_NCC, 03_DM_VatTu_HangHoa) |
| 0.0.40 | 2026-12-09 | còn | Ghép cặp HĐ gốc/thay thế/điều chỉnh, đối soát 01/GTGT, XMLDSig/5tr, định khoản & Bravo/Fast, master password backup |
| 0.0.39 | 2026-12-09 | còn | Giao diện 6 tab, đối soát kho tệp, xuất MISA, OCR captcha, GNT C1-02/NS, đồng bộ hướng dẫn |
| 0.0.38 | 2026-11-20 | còn | Quy hoạch module vào core/ auth/ gdt/ dvc/ services/ |
| 0.0.37 | 2026-11-20 | còn | Quy hoạch mã nguồn (tests/ scripts/ docs/), dọn 528 MB bản cũ |
| 0.0.36 | 2026-11-20 | còn | Chống zip-slip (backup + PDF từ ZIP), validate MST, ngày sai báo lỗi, chỉ tin khoá Ed25519 nhúng trong code |
| 0.0.35 | 2026-11-19 | đã xoá (chỉ giữ log) | Hướng dẫn sử dụng viết lại đầy đủ, trình bày HTML |
| 0.0.34 | 2026-11-19 | đã xoá (chỉ giữ log) | Lưu kết quả tra cứu tờ khai vào DB; bỏ tooltip vô nghĩa |
| 0.0.33 | 2026-11-19 | đã xoá (chỉ giữ log) | 401 ở nhánh máy tính tiền = mã captcha sai; tự đăng nhập lại giữa lượt |
| 0.0.32 | 2026-11-19 | đã xoá (chỉ giữ log) | PDF không báo thành công khi thiếu chữ; bỏ font Helvetica |
| 0.0.31 | 2026-11-19 | đã xoá (chỉ giữ log) | Schema v2: khoá chống trùng thêm người mua, tự nâng cấp có sao lưu |

## Chi tiết

### 0.0.43 (2026-12-12)
- **Không báo nhầm khoá tài khoản**: chỉ kết luận khoá khi cổng nói đích danh tài khoản; 429/HTML/5xx là lỗi mạng; trạng thái khoá/sai tài khoản tự hết hạn sau 24 giờ; thêm nút **Xoá bộ đếm đăng nhập** ở tab Cài đặt.
- **Ổn định captcha HĐĐT**: lấy captcha 3 lần với timeout tăng dần, thêm cache-buster, thử lại khi cổng trả HTML/rỗng, báo rõ khi cổng treo và không gửi thông tin đăng nhập.
- **Nút không mất chữ khi cửa sổ không full**: lưới 3x2 cho nút đăng nhập ở Hồ sơ Công ty, thanh thao tác Tờ khai tự xuống dòng, nhãn sidebar ngắn lại (tooltip đầy đủ), thanh trạng thái giữ đủ chỗ cho nút Cập nhật/Hướng dẫn.

### 0.0.42 (2026-12-10)
- **Tải PDF VNPT nền**: bổ sung worker nền và hộp thoại tải PDF hóa đơn từ portal VNPT.
- **Nhãn hóa đơn theo kỳ (>2.000 HĐ)** & **thao tác nhanh**: hiển thị rõ số hóa đơn trong kỳ/tổng, phím tắt `Ctrl+D`/ghi chú hàng loạt có kiểm tra khóa sổ, `F5` làm mới và nút hiện mật khẩu.
- **Quét email hóa đơn IMAP**: đọc hộp thư hóa đơn với mật khẩu bảo vệ DPAPI và chống Zip-Slip.
- **Ổn định đăng nhập HDDT & UI**: lazy-load OCR/session khỏi luồng UI, fail-fast khi cổng timeout hoặc trả HTTP 200 rỗng ở `/api/captcha`, mở rộng lấy JWT từ cookie/`localStorage`/`sessionStorage` khi đăng nhập qua trình duyệt, và tách dòng nút `Đăng nhập (nhập captcha)` để không bị mất chữ ở cửa sổ thu nhỏ.

### 0.0.41 — 09/12/2026
- Chuẩn hoá bộ xuất **Bravo 8** theo đúng cấu trúc `bravo.db`: sheet `01_BKCT_HoaDon_MuaBan` (30 cột, dòng 1 tên trường DB, dòng 2 tiêu đề tiếng Việt, `DocCode` = `PN`/`HD`, `TaxRate` dạng số), cùng `02_DM_DoiTuong_KH_NCC` và `03_DM_VatTu_HangHoa`.

### 0.0.40 — 09/12/2026
- Ghép cặp hoá đơn gốc ↔ điều chỉnh/thay thế/huỷ (`TTHDLQuan`), tự loại hoá đơn huỷ và gốc bị thay thế khi lên báo cáo/xuất Excel/MISA/HTKK.
- Nút **Đối soát 01/GTGT** so sánh tổng hoá đơn thuần trong kỳ với XML tờ khai `01/GTGT` và liệt kê hoá đơn gây lệch.
- Bổ sung 3 bộ lọc rủi ro trong `invoice_check.py`: xác thực chữ ký số XMLDSig, cảnh báo ngưỡng thanh toán `>= 5 triệu` (đơn lẻ & cộng gộp cùng NCC trong ngày), tiền kiểm chiết khấu thương mại & nhiều thuế suất.
- Lưu quy tắc định khoản theo MST NCC / từ khoá mặt hàng (`accounting_rules`) và hỗ trợ xuất mẫu **Bravo**, **Fast** ngoài MISA SME/AMIS.
- Tuỳ chọn *master password* khi sao lưu/phục hồi (kèm cảnh báo DPAPI khi chuyển máy) và bổ sung cột **Đồng bộ HĐ gần nhất**, **Tờ khai kỳ gần nhất** ở danh sách công ty.

### 0.0.39 — 09/12/2026
- Tinh gọn giao diện còn 6 tab, đồng bộ phiên liên tab và hướng dẫn sử dụng (`HUONG_DAN.html`, `HUONG_DAN-NHANH.txt`).
- Độ tin cậy & lưu trữ: sao lưu nguyên tử (`backup_journal.py`), DPAPI fail-closed, đối soát kho tệp DB ↔ ổ đĩa và xác thực artifact hóa đơn.
- Xuất dữ liệu hóa đơn sang mẫu nhập khẩu MISA SME/AMIS (`.xlsx`).
- Tích hợp OCR `ddddocr` cho hộp thoại captcha và đo độ chuẩn xác.
- Lập/sửa/in PDF Giấy nộp tiền `C1-02/NS`, lập GNT từ tờ khai và bổ sung fallback tải hồ sơ DVC.

### 0.0.38 — 20/11/2026
- Quy hoạch mã nguồn theo miền: 36 module vào `core/`, `auth/`, `gdt/`, `dvc/`,
  `services/`; điểm vào `app.py`, `build.py`, `updater.py` giữ ở gốc.
- Sửa toàn bộ import (~280 dòng) và 6 test dùng tên module cũ; `captcha.py` tính
  lại đường dẫn `fixtures/` theo gốc repo.
- Không thay đổi chức năng. Đã kiểm: 312 test, ruff, security scan strict,
  và chạy thử bản đóng gói 10 giây (app khởi động bình thường).

### 0.0.37 — 20/11/2026
- Quy hoạch lại mã nguồn để tiếp tục phát triển: `tests/` (52 file test),
  `scripts/` (publish_release, prune_releases, check_account, backfill_items),
  `docs/` (SPEC, hướng dẫn sử dụng, báo cáo); log build và bản phát hành cũ
  (~528 MB) được xoá khỏi thư mục dự án.
- Không thay đổi chức năng người dùng; hướng dẫn sử dụng vẫn được đóng gói kèm.
- Bao gồm các sửa lỗi bảo mật của 0.0.36 (zip-slip, validate MST, ngày lập, chữ ký manifest).

### 0.0.36 — 20/11/2026
- Chặn zip-slip khi phục hồi sao lưu và khi dựng PDF từ gói ZIP của nhà cung cấp:
  từ chối entry chứa `..`, đường dẫn tuyệt đối, tên ổ đĩa Windows, và mọi đường dẫn
  ghi ra ngoài thư mục đích (`safe_paths.py`, dùng realpath + commonpath).
- Mã số thuế được kiểm tra (10/13 chữ số, hậu tố `-ql`) trước khi dùng làm tên thư mục.
- Ngày lập không hợp lệ báo lỗi rõ ràng thay vì lặng lẽ lưu vào tháng hiện tại.
- Kiểm tra "tệp nằm trong thư mục" thay `startswith` bằng realpath + commonpath.
- Updater chỉ dùng khoá công khai Ed25519 nhúng trong code để xác thực manifest;
  không đọc khoá từ `update_config.json`. Chưa nhúng khoá thì chỉ kiểm SHA-256 và
  ghi cảnh báo (xem `EMBEDDED_PUBLIC_KEY` trong `updater.py`).

### 0.0.35 — 19/11/2026
Viết lại toàn bộ tài liệu Hướng dẫn sử dụng:
- Màn hình Hướng dẫn hiển thị HTML: mục lục bấm được, bảng, khung ghi chú màu.
- 14 mục: bắt đầu 5 bước, khái niệm, hồ sơ công ty, hoá đơn mua/bán (8 mục nhỏ),
  báo cáo, gợi ý tờ khai, tờ khai & GNT, kiểm tra NNT, tự động tải, sao lưu,
  cài đặt & cập nhật, xử lý sự cố (8 tình huống), câu hỏi thường gặp, nơi lưu dữ liệu.
- Có tìm kiếm trong hướng dẫn, nút Về đầu / Tải lại; hộp thoại Trợ giúp dùng cùng tài liệu.

### 0.0.34 — 19/11/2026
- Tờ khai: kết quả tra cứu được lưu ngay vào cơ sở dữ liệu (trước đây chỉ hiện trên bảng,
  mở lại app phải tra cứu lại); cột "Mã hồ sơ" hiển thị đúng; bấm Tải lần hai bỏ qua
  tờ khai đã có tệp.
- Tooltip: chặn tooltip rỗng/trùng nội dung đang hiển thị trên bảng và thanh menu dọc;
  giữ tooltip có thông tin thật (lý do cổng từ chối, mã CQT, cảnh báo).

### 0.0.33 — 19/11/2026
- Nhánh máy tính tiền: cổng trả HTTP 401 khi mã xác nhận sai, trước đây bị hiểu là
  "phiên hết hạn" nên bỏ cả khúc → mỗi lần đồng bộ rơi vài khúc, số hoá đơn nhảy loạn.
  Nay 401 được coi là mã sai: hiện lại hộp captcha để nhập tay, không bỏ khúc.
- Phiên hết hạn giữa lượt: tự yêu cầu đăng nhập lại (nhập captcha) rồi tải tiếp một lần.
- Giới hạn 2 mã/trang ở nhánh máy tính tiền khi bị 429 để không đốt thêm mã.
- Khoá chung: đồng bộ tay và hẹn giờ không chạy chồng nhau.

### 0.0.32 — 19/11/2026 (file cài đặt đã xoá)
- PDF: nếu một dòng chữ không vẽ được thì trả thất bại thay vì báo "đã in xong"
  với bản PDF thiếu nội dung; bỏ font dự phòng Helvetica (thiếu dấu tiếng Việt);
  đóng file đúng cách khi lỗi; gộp PDF thiếu tệp có cảnh báo trong log.
- Nhập XML: hoá đơn bán ra thiếu MST người mua không còn bị gán người mua là chính công ty.
- Đóng app: quét worker theo tên thuộc tính, không dùng danh sách cố định.

### 0.0.31 — 19/11/2026 (file cài đặt đã xoá)
- Cơ sở dữ liệu schema v2: khoá chống trùng hoá đơn thêm `mst_mua`, nên hai hồ sơ công ty
  cùng mua của một người bán với cùng ký hiệu/số hoá đơn không còn ghi đè nhau.
- Tự nâng cấp khi mở app, có sao lưu `.bak-schema2` (kèm `-wal`/`-shm`) trước khi đổi
  cấu trúc; hỏng giữa chừng thì rollback và tự khôi phục lần mở sau.
- Đồng bộ: khoá gộp trùng nhận tên trường thay thế của API, đệm 0 số hoá đơn,
  tính cả người mua (trước đây có thể gộp nhầm nhiều hoá đơn thành một).
