# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung khuyến mãi CASE12 đã công bố công khai trên website nên nằm trong mức cao nhất (CONG_KHAI) được duyệt của CC1. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là bí mật công nghệ lớp MAT, vượt trần CONG_KHAI của CC1; CC1 không có hợp đồng và nhà cung cấp có thể dùng đầu vào để huấn luyện mô hình. |
| S3 | HAN_CHE | CO_DIEU_KIEN | Phiếu khiếu nại chứa họ tên và số điện thoại khách là dữ liệu cá nhân lớp HAN_CHE, vượt trần NOI_BO của CC2 và máy chủ CC2 ở nước ngoài; chỉ được dùng CC2 sau khi đã ẩn danh, xóa sạch họ tên và số điện thoại (đưa về NOI_BO), hoặc phải có phê duyệt chuyển dữ liệu ra nước ngoài của DPO theo Luật 91/2025/QH15. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp NOI_BO, nằm trong mức được duyệt của CC2 (tối đa NOI_BO, có hợp đồng không huấn luyện và thỏa thuận xử lý dữ liệu). |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố thuộc lớp MAT, nằm trong mức trần MAT của CC3 chạy trên hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo đúng vai trò Chuyên viên phân tích. |
| S6 | HAN_CHE | KHONG | Hồ sơ ứng viên chứa ảnh căn cước công dân và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm thuộc lớp HAN_CHE, vượt mức trần MAT của CC3; không được đưa vào CC3 khi công cụ chưa được DPO duyệt xử lý lớp HAN_CHE. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được nhập dữ liệu lớp CONG_KHAI (thông tin đã công bố chính thức trên website hoặc kênh công khai của CaseCo) vào chatbot công cộng bản miễn phí (CC1); cấm tuyệt đối nhập dữ liệu lớp NOI_BO, MAT và HAN_CHE (bao gồm mã nguồn, tài liệu nội bộ, số liệu kinh doanh chưa công bố và mọi dữ liệu cá nhân của khách hàng, tài xế hoặc nhân viên).
