# Trạm 4 · Luật xử lý

## Luật 1 · L1
- NẾU: L1, trung vị thời gian đạt giá trị đầu tiên, > 60 ngày.
- TRONG: 2 nhóm khách ký theo tháng liên tiếp, với ít nhất 5 khách mỗi nhóm đã qua ngày 60 kể từ khi ký.
- VÀ: Giữ cả khách chưa đạt mốc 25% ghế dùng thật. Chỉ kích hoạt khi số khách quá 60 ngày mới đạt hoặc vẫn chưa đạt vượt một nửa số khách ở từng nhóm.
- THÌ: Gọi quản trị viên của các khách đang quá ngày 60 mà chưa đạt mốc. Hẹn một buổi tuần tới để nhân viên dùng ghế đã cấp xuất hoặc chia sẻ biên bản từ cuộc họp thật.
- KHÔNG THÌ: Không cấp thêm ghế miễn phí hoặc giảm giá gia hạn khi nhóm ghế đã cấp còn vướng ở bước dùng thật.

## Luật 2 · L3 ⏹
- NẾU: L3, tỷ lệ hợp đồng mất ở khâu duyệt an toàn hoặc mua hàng, > 20%.
- TRONG: 1 kỳ đọc số cuối tháng, tính trên các hồ sơ đã có kết quả từ đầu quý đến ngày chốt số.
- VÀ: Có ít nhất 5 hồ sơ đã vào khâu duyệt và có kết quả. CRM ghi rõ yêu cầu duyệt chưa đáp ứng ở các hồ sơ tính vào tử số.
- THÌ: Dừng 2 tuần việc mở pilot mới với khách có cùng yêu cầu duyệt chưa đáp ứng. Giao trưởng nhóm bán hàng và kỹ thuật hoàn thiện phần bằng chứng còn thiếu, rồi xác nhận với bên duyệt của khách trước khi mở lại các pilot đó.
- KHÔNG THÌ: Không giảm giá để bù cho thiếu bằng chứng hoặc hứa đáp ứng yêu cầu khi chưa có tài liệu kiểm chứng.

## Luật 3 · O1
- NẾU: O1, tỷ lệ khách chạy thử rồi ký hợp đồng năm, < 35%.
- TRONG: 1 nhóm khách kết thúc pilot trong cùng tháng, sau khi mọi khách trong nhóm đã qua đủ 60 ngày kể từ ngày kết thúc pilot.
- VÀ: Nhóm có ít nhất 8 khách đủ điều kiện tính.
- THÌ: Gọi 3 khách không ký để xác định vướng mắc. Với pilot mới tuần tới, chốt bằng văn bản với người quyết định mua về tiêu chí nghiệm thu và ngày quyết định ký.
- KHÔNG THÌ: Không gia hạn pilot miễn phí hàng loạt để trì hoãn quyết định mua hoặc cải thiện tỷ lệ trên báo cáo.

## Luật 4 · O2
- NẾU: O2, tỷ lệ ghế đã cấp thật sự dùng, < 30%.
- TRONG: 2 lần chốt tuần liên tiếp, mỗi lần tính hành vi trong 30 ngày gần nhất theo định nghĩa O2.
- VÀ: Mỗi lần có ít nhất 40 ghế đủ điều kiện từ ít nhất 3 khách doanh nghiệp.
- THÌ: Chọn 3 khách có tỷ lệ dùng ghế thấp nhất, hẹn người phụ trách từng khách và hướng dẫn một nhóm ít dùng tạo biên bản trên một cuộc họp thật trong tuần tới.
- KHÔNG THÌ: Không thu hồi ghế ít dùng để thu nhỏ mẫu số hoặc ghi nhận đăng nhập là dùng thật.

## Luật 5 · O3 ⏹
- NẾU: O3, chi phí AI trung bình của 10% ghế đang dùng tốn nhất so với giá ghế, > 60%.
- TRONG: 2 lần chốt tuần liên tiếp trong cùng tháng, tính chi phí AI lũy kế từ đầu tháng.
- VÀ: Mỗi lần có ít nhất 20 ghế đang dùng. Log của các ghế đã gắn với tài khoản và được đối chiếu với số liệu nhà cung cấp.
- THÌ: Tắt cơ chế tự động gửi lại yêu cầu AI cho cùng một biên bản đã xử lý thành công. Giao kỹ thuật tách chi phí theo ghế và luồng xử lý để xác định nguồn chi cao ở nhóm dùng nặng.
- KHÔNG THÌ: Không cắt tính năng lập biên bản hoặc áp hạn mức chung cho mọi khách chỉ vì chi phí của nhóm dùng nặng tăng.

## Guardrail

- Khi đẩy O2 bằng hướng dẫn kích hoạt ghế, giữ thời gian hoàn vốn G1 ≤ 12 tháng trên nhóm khách triển khai. Tài chính tính G1 theo từng khách với chi phí AI thực tế sau một tháng. Nếu có khách vượt 12 tháng hoặc chưa đủ số để tính, tạm hoãn mở rộng đợt kích hoạt sang khách mới và xử lý chi phí AI hoặc công triển khai trước.
