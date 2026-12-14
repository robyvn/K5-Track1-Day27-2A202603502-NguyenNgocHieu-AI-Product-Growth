# Nhật ký hỗ trợ AI

Học viên yêu cầu kiểm tra tiến độ, push commit ngưỡng và hỗ trợ Trạm 4–5. AI soạn các phần dưới đây từ bài B, mô hình, thẻ chỉ số và ngưỡng đã có trong repo. Các kiểm tra trong bảng do AI thực hiện khi soạn; học viên chưa xác nhận các giả định và quyết định vận hành.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Viết 5 luật, guardrail và cột red_action | AI soạn theo ngưỡng Trạm 3. | Đối chiếu từng phép so sánh với bảng ngưỡng, giữ nguyên các cột CSV khác và chạy trình kiểm tra. Hai chỉ số chưa có mốc ghi cách thu dữ liệu. |
| Tính và tô màu dashboard tháng đầu | AI tính từ Khối 1–2 theo định nghĩa đã chốt. | AI loại phương án dùng trung vị 41 ngày để tô vàng L1 vì Khối 2 đo lần dùng trong họp giao ban và thiếu mốc 25% ghế. Đối chiếu 2 ÷ 7 ≈ 28,6% với ngưỡng L3 và (120 + 40) × 120.000 × 12 = 230.400.000đ với giá niêm yết Khối 1. |
| Đối chiếu Luật 2 và soạn các cổng | AI đề xuất cổng và đọc điều kiện kích hoạt. | AI loại phương án chạy Luật 2 ngay vì số hồ sơ có kết quả chưa rõ. Kiểm mỗi cổng có một thước đo, một ngưỡng số và một báo cáo kiểm chứng. Ngày 30 đo khả năng xác định mốc L1. |
