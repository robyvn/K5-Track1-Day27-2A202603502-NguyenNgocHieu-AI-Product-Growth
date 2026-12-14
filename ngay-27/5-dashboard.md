# Trạm 5 · Operating Dashboard

- Sản phẩm: Harbor Docs
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Time-to-first-value · hiện chưa đo đúng mốc 25% ghế · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Thời gian đạt giá trị đầu tiên | Tham chiếu: trung vị 41 ngày trong 5 khách có biên bản dùng ở giao ban; P6 chưa có ở ngày 46. Thiếu mốc 25% ghế. | < 30 / 30–60 / > 60 ngày | NGÀNH | O2 · 4–8 tuần | XÁM |
| BÁO SỚM | L2 | Độ phủ cơ hội | 9 cơ hội ÷ 3 hợp đồng mục tiêu = 3 lần theo số lượng; thiếu giá trị hợp đồng năm. | Chưa có mốc | TỰ ĐO | G2 · 14 tuần | XÁM |
| BÁO SỚM | L3 | Rớt ở khâu duyệt | ≥ 2 ÷ 7 (xấp xỉ 28,6%) trong mẫu tháng đầu. Loại hồ sơ đang chờ chỉ làm mẫu số nhỏ hơn. | < 10% / 10–20% / > 20% | NGÀNH | O1 · 4–8 tuần | ĐỎ |
| VẬN HÀNH | O1 | Pilot → ký hợp đồng năm | 2 ÷ 5 = 40% đã ký tại lúc chốt số; thiếu ngày để kiểm cửa sổ 60 ngày. | > 50% / 35–50% / < 35% | NGÀNH | G2 · 2–4 tuần | XÁM |
| VẬN HÀNH | O2 | Tỷ lệ ghế dùng thật | P5 22%, P6 15% trong tuần; thiếu số ghế đủ điều kiện và dữ liệu 30 ngày. | > 60% / 30–60% / < 30% | NGÀNH, TỰ TÍNH | G1 · 4–12 tuần | XÁM |
| VẬN HÀNH | O3 | Chi phí AI nhóm 10% cao nhất | Thiếu chi phí AI từng ghế để xếp hạng. | ≤ 30,7% / 30,7–60% / > 60% | TỰ TÍNH, NGÀNH | G1 · 4 tuần | XÁM |
| KẾT QUẢ | G1 | Hoàn vốn CAC + triển khai | Thiếu CAC, công triển khai và chi phí AI thực tế từng khách. | ≤ 12 / 12–13,1 / > 13,1 tháng | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Giá trị hợp đồng năm mới | (120 + 40) × 120.000đ × 12 = 230,4 triệu đồng, ước theo giá Khối 1; chưa có mốc. | Chưa có mốc | TỰ ĐO | — | XÁM |

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 > 60 ngày TRONG 2 nhóm tháng liên tiếp, mỗi nhóm có ≥ 5 khách đã qua ngày 60 VÀ trên nửa nhóm đạt muộn hoặc chưa đạt THÌ gọi quản trị viên, hẹn buổi kích hoạt bằng cuộc họp thật KHÔNG THÌ không tặng ghế hoặc giảm giá gia hạn.
2. ⏹ NẾU L3 > 20% TRONG 1 kỳ chốt tháng, tính hồ sơ có kết quả từ đầu quý VÀ có ≥ 5 kết quả, CRM ghi lý do mất THÌ dừng 2 tuần việc mở pilot vướng cùng yêu cầu, bổ sung bằng chứng và xác nhận với bên duyệt KHÔNG THÌ không giảm giá hoặc hứa tuân thủ khi thiếu bằng chứng.
3. NẾU O1 < 35% TRONG 1 nhóm pilot kết thúc cùng tháng, tất cả đã qua 60 ngày VÀ có ≥ 8 khách THÌ gọi 3 khách không ký, chốt tiêu chí nghiệm thu và ngày quyết định cho pilot mới KHÔNG THÌ không kéo dài pilot miễn phí hàng loạt.
4. NẾU O2 < 30% TRONG 2 lần chốt tuần liên tiếp, tính trên cửa sổ 30 ngày VÀ mỗi lần có ≥ 40 ghế từ ≥ 3 khách THÌ hướng dẫn nhóm ít dùng ở 3 khách thấp nhất tạo biên bản thật KHÔNG THÌ không gỡ ghế khỏi mẫu hoặc tính đăng nhập.
5. ⏹ NẾU O3 > 60% TRONG 2 lần chốt tuần cùng tháng, tính chi phí lũy kế VÀ mỗi lần có ≥ 20 ghế có log đã đối soát THÌ tắt gửi lại yêu cầu cho biên bản đã xử lý và tách chi phí theo ghế, luồng xử lý KHÔNG THÌ không cắt tính năng hoặc áp hạn mức chung.

- GUARDRAIL: Khi đẩy O2, giữ G1 ≤ 12 tháng cho từng khách trong nhóm kích hoạt. Tài chính kiểm sau một tháng; hoãn mở rộng nếu vượt mức hoặc thiếu số.
- LUẬT CHẠY ĐẦU TIÊN: Luật 2 là ứng viên đầu tiên vì cận dưới L3 trong mẫu tháng đầu là 2/7 (xấp xỉ 28,6%), vượt 20%. Chưa kích hoạt cho đến khi CRM xác nhận phạm vi từ đầu quý, ≥ 5 hồ sơ có kết quả và lý do mất của 2 hồ sơ.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 · 13/01/2027 | Số pilot phân loại được đã đạt hay chưa đạt mốc L1 | ≥ 5 trong 6 pilot P1–P6 | Báo cáo CRM và log theo ghế, có ngày ký, danh sách ghế đủ điều kiện và trạng thái mốc 25% | FIX một lần: bổ sung log xuất/chia sẻ biên bản thật và đối soát thủ công 6 pilot. |
| Ngày 60 · 12/02/2027 | O2 · Tỷ lệ ghế dùng thật của nhóm kích hoạt | > 60% | Báo cáo 30 ngày từ log sự kiện, có tử số và mẫu số ghế đủ điều kiện theo khách | PIVOT: tập trung triển khai vào một nhóm có họp giao ban định kỳ tại mỗi khách. |
| Ngày 90 · 14/03/2027 | G1 · Trung vị số tháng hoàn vốn của các khách đã có đủ 1 tháng chi phí | ≤ 12 tháng | Bảng hoàn vốn theo khách, đối chiếu với hợp đồng, CAC, công triển khai và hóa đơn AI | KILL: dừng mở rộng gói hiện tại nếu trung vị vượt ngưỡng hoặc chưa chứng minh được đạt ngưỡng. |

- KILL CRITERIA: Dừng mở rộng gói hiện tại vào 14/03/2027 nếu trung vị G1 vượt 12 tháng hoặc chưa có số xác nhận đạt mốc này.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 | Ngày ký, danh sách ghế đúng điều kiện và log xuất/chia sẻ biên bản thật theo ghế | 13/01/2027, kèm trạng thái các khách chưa đạt mốc |
| L2 | Giá trị hợp đồng năm của cơ hội đủ chuẩn và chỉ tiêu doanh thu quý còn lại trong CRM | 13/01/2027; mốc màu dự kiến 29/06/2027 |
| O1 | Ngày kết thúc pilot, ngày ký và đủ cửa sổ 60 ngày cho toàn nhóm | 12/02/2027 nếu các pilot kết thúc trước hoặc vào ngày chốt 14/12/2026 |
| O2 | Số ghế đủ điều kiện và log tạo biên bản thật trong 30 ngày | 13/01/2027 |
| O3 | Chi phí theo ghế để xếp nhóm 10% cao nhất và đối soát hóa đơn AI | 13/01/2027 cho lần đọc đầu |
| G1 | CAC, công triển khai, doanh thu và chi phí AI đủ tháng theo khách | 13/01/2027 cho khách đủ dữ liệu |
| G2 | Hợp đồng K1, K2 để xác nhận đơn giá; dữ liệu hai quý để lập mốc màu | 13/01/2027 xác nhận giá trị; mốc màu dự kiến 15/06/2027 |
