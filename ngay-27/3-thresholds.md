# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Số đầu vào lấy từ Khối 1 của bài B · Harbor Docs: giá 120.000đ/ghế/tháng, 40 ghế/khách, chi phí AI 30.000đ/ghế đang dùng/tháng, triển khai 12 triệu, CAC 35 triệu, chu kỳ bán 14 tuần, mục tiêu hoàn vốn ≤ 12 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Time-to-first-value | < 30 ngày | 30–60 ngày | > 60 ngày | NGÀNH: mức đèn bộ chỉ số B2B, deck Day 27 (slide "Bộ chỉ số B2B") · kiểm tra 14/12/2026 | Deck nói quá 60 ngày chưa thấy kết quả thì gần như chắc chắn không gia hạn mà ta chỉ biết sau 11 tháng, nên 30 ngày (một nửa mốc đó) là hạn cuối còn kịp sửa. |
| L2 | Độ phủ cơ hội so với chỉ tiêu quý | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/06/2027 | Deck ghi mức "3 lần" là quy ước không có nguồn và bảo thay bằng 1 ÷ tỷ lệ chốt, mà Khối 1 chưa có tỷ lệ chốt, nên phải đo 2 chu kỳ bán (2 × 14 tuần = 196 ngày). |
| L3 | % hợp đồng chết ở khâu duyệt an toàn / mua hàng | < 10% | 10–20% | > 20% | NGÀNH: mức đèn bộ chỉ số B2B, deck Day 27 (không có nguồn công bố riêng, chỉ là mức đèn của deck) · kiểm tra 14/12/2026 | Trên 20% là mức deck dùng để kích hoạt luật dừng bán 2 tuần và viết bộ bằng chứng; sau 2 quý sẽ thay bằng mốc tự đo. |
| O1 | % khách chạy thử rồi ký thật | > 50% | 35–50% | < 35% | NGÀNH: ICONIQ 2026 (chạy thử → ký thật khoảng 50%, năm 2025 là 36%), deck Day 27 · kiểm tra 14/12/2026 | Mỗi khách đã tốn 35 triệu CAC và 12 triệu triển khai trước khi ký, nên dưới 35% (thấp hơn cả mức năm 2025) là đỏ. |
| O2 | % ghế được cấp thật sự dùng | > 60% | 30–60% | < 30% | NGÀNH: mức đèn bộ chỉ số B2B, deck Day 27 · kiểm tra 14/12/2026; TỰ TÍNH: xem phép tính O2 | Dưới 30% là phần lớn ghế đã trả tiền mà không dùng nên người ký không thấy giá trị; trên 73,6% thì chi phí AI làm hoàn vốn vượt 12 tháng (xem phép tính O2). |
| O3 | Chi phí AI nhóm dùng nặng so với giá ghế | ≤ 30,7% | 30,7–60% | > 60% | TỰ TÍNH: xem phép tính O3 (xanh); NGÀNH: mức đèn "tiền AI nhóm dùng nặng ÷ doanh thu mỗi người" của bộ chỉ số B2C, deck Day 27 (đỏ) · kiểm tra 14/12/2026 | 30,7% là mức chi phí AI mỗi ghế tối đa để hoàn vốn ≤ 12 tháng khi 60% ghế dùng; bộ B2B không có chỉ số này nên mượn mức đỏ 60% của bộ B2C vì cùng cấu trúc "nhóm dùng nặng". |
| G1 | Thời gian hoàn vốn CAC + triển khai | ≤ 12 tháng | 12–13,1 tháng | > 13,1 tháng | TỰ TÍNH: xem phép tính G1 | 12 tháng là mục tiêu công ty ở Khối 1; 13,1 tháng là mức tệ nhất khi cả 40 ghế đều dùng, nên vượt mức đó nghĩa là CAC, triển khai hoặc giá đã lệch khỏi Khối 1. |
| G2 | Giá trị hợp đồng năm mới ký trong quý | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 15/06/2027 | Khối 1 không có chỉ tiêu doanh thu hay mức đốt tiền hằng tháng nên chưa suy được ngưỡng; đo 2 quý rồi lấy làm mốc. |

## Phép tính TỰ TÍNH

### G1

Hoàn vốn ≤ 12 tháng (Khối 1) thì khách thực tế rơi vào khoảng nào?

- Doanh thu tháng mỗi khách = 40 ghế × 120.000đ = 4.800.000đ
- Chi phí AI tháng nếu cả 40 ghế đều dùng = 40 × 30.000đ = 1.200.000đ
- Lãi gộp tháng mỗi khách = 4.800.000 − 1.200.000 = 3.600.000đ
- Vốn cần bù mỗi khách = CAC 35.000.000 + triển khai 12.000.000 = 47.000.000đ
- Hoàn vốn khi 40/40 ghế dùng = 47.000.000 ÷ 3.600.000 ≈ 13,06 tháng
- Hoàn vốn khi không ghế nào dùng (chi phí AI = 0) = 47.000.000 ÷ 4.800.000 ≈ 9,79 tháng
- Kết luận: xanh ≤ 12 tháng là mục tiêu công ty. Đỏ > 13,1 tháng vì vượt cả trường hợp xấu nhất theo Khối 1 (13,06 ≈ 13,1), tức là một trong các số đầu vào đã lệch.
- Giả định: doanh thu ghi đều theo tháng, chưa tính khách rời bỏ.

### O2

Muốn hoàn vốn ≤ 12 tháng thì tối đa bao nhiêu % ghế được dùng?

- Lãi gộp tháng tối thiểu để hoàn vốn trong 12 tháng = 47.000.000 ÷ 12 ≈ 3.916.667đ
- Chi phí AI tháng tối đa = 4.800.000 − 3.916.667 = 883.333đ
- Số ghế dùng tối đa = 883.333 ÷ 30.000đ ≈ 29,4 ghế
- Tỷ lệ ghế dùng tối đa = 29,4 ÷ 40 ≈ 73,6%
- Kiểm tra ở 60% ghế dùng: 24 ghế × 30.000 = 720.000đ; lãi gộp = 4.800.000 − 720.000 = 4.080.000đ; hoàn vốn = 47.000.000 ÷ 4.080.000 ≈ 11,5 tháng, đạt.
- Kết luận: vùng 60–73,6% vừa đủ để người ký thấy giá trị vừa giữ hoàn vốn ≤ 12 tháng. Trên 73,6% là mâu thuẫn cần xử lý bằng giá hoặc chi phí AI chứ không phải ăn mừng.

### O3

Muốn hoàn vốn ≤ 12 tháng khi 60% ghế dùng thì chi phí AI mỗi ghế đang dùng tối đa bao nhiêu?

- Chi phí AI tháng tối đa mỗi khách = 883.333đ (từ phép tính O2)
- Số ghế dùng khi 60% = 40 × 0,6 = 24 ghế
- Chi phí AI tối đa mỗi ghế đang dùng = 883.333 ÷ 24 ≈ 36.806đ
- Tỷ lệ so với giá ghế = 36.806 ÷ 120.000 ≈ 30,7%
- Kết luận: chi phí AI của nhóm 10% ghế dùng nặng nhất mà vượt 30,7% giá ghế (36.806đ) thì đã ăn hết ngân sách chi phí AI trung bình mà kế hoạch hoàn vốn cho phép. Mức trung bình hiện tại ở Khối 1 là 30.000đ = 25% giá ghế, nên còn dư 5,7 điểm phần trăm.
