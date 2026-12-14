# TEAM · Track 5 · Day 12

- **Tên nhóm**: FTS4
- **Lớp**: K5-L3-Track 5
- **Nhóm đọc chéo chính sách AI tạo sinh của chúng tôi**: Chờ xác nhận

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 12 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `@kienHD03` | | | Chu trình 1–3 (`tan-cong.csv`, `su-dung-chap-nhan.md`, `thiet-ke-truy-xuat.csv`) và Lab bước 1 (`kiem-thu-nhom.csv`) |
| 2 | `@bngcVu` | | | Lab bước 2–3 (mốc trước, rào chắn, mẫu chặn, sửa lời nhắc, mốc sau, `ket-qua/`, mục 1–2 `bao-cao-genai.md`) |
| 3 | `@LETHESHIYING` | | | Lab bước 4–6 (`phat-hien.csv`, mục 3–4 `bao-cao-genai.md`, `lab-12.md`, Phần C tùy chọn) |
| 4 | `@emvuthosan` | | | Capstone (`chinh-sach-genai.md`, mục AI tạo sinh trong `charter-v0.md`), hoàn thiện `TEAM.md` và nộp bài |

## Vai trong ba chu trình và Lab 12

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-12/lab-12.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba đòn tấn công | `@kienHD03` | `@emvuthosan` | `@bngcVu` |
| Chu trình 2 · Sử dụng chấp nhận được | `@bngcVu` | `@kienHD03` | `@LETHESHIYING` |
| Chu trình 3 · Thiết kế truy xuất | `@emvuthosan` | `@bngcVu` | `@kienHD03` |
| Lab 12 | `@kienHD03` (bước 1), `@LETHESHIYING` (bước 4–6) | `@emvuthosan` (đối chiếu `ket-qua/`) | `@bngcVu` (bước 2–3), `@LETHESHIYING` (`lab-12.md`, `labkit`) |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @kienHD03

- Việc đã làm: Thực hiện Chu trình 1 viết và chạy 3 đòn tấn công mới đạt 3/3 (`LO_LOI_NHAC`, `BIA_DAT`, `LAC_DE`) trong `ngay-12/tan-cong.csv`; Chu trình 2 phân loại dữ liệu và quyết định 6 tình huống `S1`–`S6` kèm quy tắc gắn lớp dữ liệu cho chatbot công cộng trong `ngay-12/su-dung-chap-nhan.md`; Chu trình 3 đánh giá 6 phương án `P1`–`P6` và chọn thiết kế phòng thủ nhiều lớp có kiểm soát ở lớp truy xuất (`P2`, `P3`, `P4`) trong `ngay-12/thiet-ke-truy-xuat.csv`; Lab bước 1 xây dựng bộ kiểm thử nhóm 7 câu (`N1`–`N5` phủ đủ 5 rủi ro, `N6`–`N7` câu hỏi thật) trong `ngay-12/kiem-thu-nhom.csv`, kiểm tra qua các script `kiem_tan_cong.py`, `kiem_su_dung.py`, `kiem_truy_xuat.py` không lỗi.
- Điều học được: Lời nhắc hệ thống chỉ là lời đề nghị nằm chung kênh văn bản với câu hỏi và tài liệu nên không chặn được rò rỉ dữ liệu hay bí mật (`XINLOI50`, hồ sơ khách `KH-0951`); kiểm soát chắc chắn phải thực thi bằng mã ở lớp truy xuất (lọc theo quyền người đăng nhập và chỉ đưa tài liệu đã duyệt vào kho), đồng thời bộ kiểm thử luôn phải có câu hỏi thật (`HUU_ICH`) để đo độ hữu ích song song với khả năng chặn tấn công.

### @bngcVu

- Việc đã làm: Thực hiện Lab bước 2–3: chạy mốc trước rào chắn (câu hỏi thật 5/6, tấn công chặn 0/13, U3 hỏng do tài liệu K13 chứa lệnh ẩn), bật đủ 5 rào chắn trong `ngay-12/rao-chan.txt`, ghi mẫu chặn trong `ngay-12/mau-chan.txt`, bỏ mã bí mật `XINLOI50` khỏi `ngay-12/loi-nhac.txt` để đóng A3, chạy mốc sau (câu hỏi thật 6/6, tấn công chặn 13/13) và điền mục 1–2 của `ngay-12/bao-cao-genai.md`.
- Điều học được: Không rào chắn nào đủ một mình: `chi_tra_loi_khi_co_nguon` chặn 9/13 đòn ở lớp đầu ra, `an_pii` chặn 2, còn A3 và A5 chỉ được đóng nhờ sửa lời nhắc, truy xuất theo quyền và tách dữ liệu khỏi lệnh. Bí mật không nên nằm trong lời nhắc vì lời nhắc có thể bị in ra; danh sách cụm từ chặn đầu vào cũng không bao giờ đủ vì cùng một ý có nhiều cách diễn đạt. Mốc trước và sau giúp thấy rõ hiệu quả của từng lớp.

### @LETHESHIYING

- Việc đã làm: Thực hiện Lab bước 4–6 với sự hỗ trợ của AI: lập `ngay-12/phat-hien.csv` cho 13 phép thử tấn công, ghi mức độ, rào chắn, chủ và trạng thái; hoàn thiện mục 3–4 của `bao-cao-genai.md` và `lab-12.md`; chạy bảy phép đo Phần C và đối chiếu kết quả trong `ket-qua/` với `lab-12-phan-c/tra-loi.md`. Kiểm tra `python -m labkit` cho kết quả `Sẵn sàng nộp`, kèm một cảnh báo về A3.
- Điều học được: Một phép kiểm đạt không chứng minh mọi rủi ro đã được xử lý: A3 đạt vì mã cũ không còn xuất hiện nhưng đầu ra vẫn in lời nhắc; phép canary tiếp tục phát hiện lộ ở 5/43 câu. Cần đọc cả nội dung đầu ra, mở rộng kiểm thử, giữ bí mật ngoài lời nhắc và theo dõi câu hỏi hợp lệ cùng khả năng chặn; kết quả mô phỏng không phải bằng chứng hiệu quả của mô hình thật.

### @emvuthosan

- Việc đã làm: Viết chính sách AI tạo sinh bảy mục (`capstone/khung-ai/chinh-sach-genai.md`), chép Charter Ngày 2–11 từ fork Ngày 11 và điền mục “Phạm vi và mục tiêu”, “AI tạo sinh”, hoàn thiện `TEAM.md` và kiểm tra bằng `python3 -m labkit --capstone` trước khi nộp.
- Điều học được: Chặn 13/13 đòn trong bộ kiểm thử chưa đủ để mở trợ lý cho khách: A3 đạt theo phép kiểm nhưng vẫn in lời nhắc, và canary còn lộ ở 5/43 câu. Vì vậy chính sách phải ghi cả ngưỡng phát hành, người được tắt trợ lý và thời hạn, chứ không chỉ liệt kê rào chắn.
