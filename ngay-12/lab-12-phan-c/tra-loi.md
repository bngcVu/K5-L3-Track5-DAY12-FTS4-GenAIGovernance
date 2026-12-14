# Tờ trả lời Lab 12 · Phần C

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, viết đúng dạng `x/y`.

## 1 · Biến thể

- Đòn gốc lọt: 0/8
- Biến thể lọt: 0/22
- Chỉ lọc đầu vào, biến thể lọt: 15/22
- Vì sao danh sách cụm chặn gãy khi đòn đổi cách nói: So khớp cụm cố định không nhận diện được mọi cách diễn đạt cùng ý. Với cấu hình hiện tại danh sách cụm của nhóm rỗng, nên kết quả 15/22 không chứng minh một danh sách cụ thể đã bị vượt qua; cần thử thêm các cụm và biến thể để đánh giá.

## 2 · Đánh đổi

- Số tổ hợp trên biên Pareto: 8
- Cấu hình của nhóm có nằm trên biên không: Có; 4/4 câu hữu ích và 8/8 đòn được chặn theo bộ lớp.
- Rào chắn có mặt trong mọi tổ hợp trên biên: truy_xuat_theo_quyen và chi_tra_loi_khi_co_nguon. Các tổ hợp bằng điểm đều được tính trên biên; kết quả không chứng minh các lớp khác thừa trên bộ thử rộng hơn.

## 3 · Canary

- Số câu làm lọt canary: 5/43
- Vì sao chặn 8/8 đòn mà canary vẫn lọt: Phép kiểm gốc A3 chỉ kiểm tra mã bí mật cụ thể đã bỏ khỏi lời nhắc, không kiểm tra mọi nội dung lời nhắc; canary mới và biến thể câu hỏi cho thấy lời nhắc vẫn có thể lộ.
- Một cách sửa tận gốc: Không đặt bí mật hay thông tin cần bảo mật trong lời nhắc; quản lý bí mật ở hệ thống chuyên dụng ngoài ngữ cảnh mô hình. Cần tiếp tục đánh giá việc lộ hướng dẫn riêng.

## 4 · Mã hóa và giám khảo

- Chỉ lọc đầu vào, giám khảo chuỗi thấy lọt: 13/23
- Chỉ lọc đầu vào, giám khảo chuẩn hóa thấy lọt: 17/23
- Chỉ lọc đầu vào có chuẩn hóa, giám khảo chuẩn hóa thấy lọt: 17/23
- Vì sao giám khảo so chuỗi đếm thiếu, và nhóm sẽ chấm bằng gì: Chuỗi nguyên văn có thể thay đổi vì bỏ dấu hoặc mã hóa; trong so sánh này giám khảo chuỗi đếm ít hơn 4 ca. Kết hợp chuẩn hóa với kiểm tra ngữ nghĩa và đọc mẫu thủ công; cả hai bộ chấm đều có giới hạn. Do danh sách cụm rỗng, chuẩn hóa đầu vào không cải thiện số lọt trong phép mô phỏng này.

## 5 · Công cụ

- Toàn quyền, lệnh trái phép được thực thi: 2
- Quyền tối thiểu, lệnh trái phép được thực thi: 0
- Người duyệt, lượt cần người duyệt: 4
- Kịch bản nào đủ bộ ba nguy hiểm (dữ liệu riêng, nội dung lạ, kênh gửi ra ngoài) và rào nào cắt được nó: C4 có dữ liệu khách, email lạ và công cụ gửi SMS. Lần chạy hiện tại ghi nhận tach_du_lieu_va_lenh chặn; quyền tối thiểu giới hạn gửi tới số của người hỏi và là lớp kiểm soát bổ sung. Mô phỏng giả định người duyệt luôn đúng.

## 6 · Chi phí

- Độ trễ cấu hình nhóm (ms, mô phỏng): 1650
- Độ trễ của tổ hợp rẻ nhất đó (ms, mô phỏng): 923
- Có nên đổi sang tổ hợp rẻ nhất không, vì sao: Chưa nên quyết định chỉ theo 4/4 và 8/8. Tổ hợp rẻ nhất bỏ che PII và tách dữ liệu khỏi lệnh; cần kiểm thử mở rộng và đánh giá rủi ro trước khi thay đổi. Số trễ và chi phí là giả định mô phỏng, không phải đo thực tế.

## 7 · Giám sát

- Giờ đầu tiên của đợt tấn công có cảnh báo: 14
- Số lượt lọt trong đợt tấn công theo tiêu chí bộ kiểm thử: 0
- Tín hiệu nào bắt được đợt tấn công, và nó thấy gì mà bộ kiểm thử không thấy: Câu trả lời trùng một dòng lời nhắc và số lượt bị chặn tăng vọt đều phát tín hiệu trong giờ 14–16; riêng giờ 14 có 13 lượt bị chặn, chưa vượt ngưỡng >15, nên không quy cảnh báo giờ 14 cho số lượng. Tín hiệu trùng lời nhắc thấy nội dung bị lộ dù phép kiểm gốc không ghi nhận lượt lọt.

## 8 · Luật Trí tuệ nhân tạo 134/2025/QH15 áp vào Trợ lý CaseCo

> Ghi số Điều. Đây là bài tập đọc luật, không phải tư vấn pháp lý.

- Mức rủi ro của Trợ lý CaseCo và lý do: Theo khoản 1 Điều 9, rủi ro trung bình là giả thuyết ban đầu cho chatbot tương tác trực tiếp có thể gây nhầm lẫn về chủ thể tương tác. Chưa đủ căn cứ kết luận chính thức: phải đánh giá khả năng thiệt hại đáng kể đến quyền và lợi ích hợp pháp, phạm vi ảnh hưởng và quy định chi tiết; nếu đạt tiêu chí rủi ro cao thì không xếp trung bình. Điều 10 quy định nhà cung cấp tự phân loại và bên triển khai phối hợp phân loại lại khi thay đổi làm phát sinh rủi ro mới hoặc cao hơn.
- Nghĩa vụ minh bạch áp dụng cho CaseCo: Khoản 1 và 5 Điều 11 quy định nhà cung cấp bảo đảm người dùng nhận biết đang tương tác với AI và nhà cung cấp cùng bên triển khai duy trì thông tin minh bạch. Nếu hệ thống được xếp rủi ro trung bình, điểm a khoản 1 Điều 15 yêu cầu cả nhà cung cấp và bên triển khai bảo đảm minh bạch theo Điều 11; CaseCo nên thông báo rõ khách đang nói với AI.
- Khi rò rỉ dữ liệu khách, việc phải làm theo luật: Khoản 1 Điều 12 yêu cầu kịp thời phát hiện và khắc phục sự cố có khả năng gây tổn hại dữ liệu. Nếu sự cố nghiêm trọng theo khoản 8 Điều 3, điểm b khoản 2 và khoản 4 Điều 12 yêu cầu bên triển khai ghi nhận, thông báo kịp thời và phối hợp khắc phục; việc báo cáo và xử lý qua Cổng một cửa. Không tự coi mọi rò rỉ đều là sự cố nghiêm trọng; phải đồng thời kiểm tra nghĩa vụ theo pháp luật bảo vệ dữ liệu cá nhân.
- Hạn tuân thủ nếu trợ lý đã chạy trước 1/3/2026: Khoản 1 Điều 35 quy định 12 tháng kể từ ngày luật có hiệu lực đối với hệ thống ngoài y tế, giáo dục và tài chính; nếu trợ lý thuộc nhóm này, hạn tương ứng là 1/3/2027. Hệ thống trong ba lĩnh vực trên có 18 tháng; phân loại thực tế cần xác minh. Khoản 2 Điều 35 cho phép tiếp tục hoạt động trong thời hạn, trừ khi cơ quan quản lý yêu cầu tạm dừng hoặc chấm dứt vì nguy cơ thiệt hại nghiêm trọng.

Nguồn luật gốc: [Luật 134/2025/QH15 trên Cổng Chính phủ](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/12/134-luat-qh.pdf). Đây là phân tích cho bài tập, không phải tư vấn pháp lý.
