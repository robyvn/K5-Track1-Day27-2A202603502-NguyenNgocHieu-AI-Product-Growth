# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Công ty khách hàng. Họ ký hợp đồng năm theo số ghế, 120.000đ/ghế/tháng (Khối 1, khách trung bình 40 ghế). Người ký séc là lãnh đạo hoặc phòng mua hàng của công ty đó.
- Ai dùng: Nhân viên của công ty khách, được công ty cấp tài khoản và dùng biên bản họp trong công việc. Người dùng không phải là người ký séc. Vì vậy phải đo cả "người ký có thấy giá trị không" lẫn "nhân viên có dùng thật không".
- Chạm người dùng cuối: Không có bên trung gian. Chúng tôi bán thẳng cho công ty khách hàng, tự triển khai (khoảng 24 giờ kỹ sư mỗi khách) và thấy dữ liệu sử dụng của từng tài khoản trong app. Nhân viên dùng sản phẩm qua tài khoản do công ty họ cấp, nhưng họ không phải người mua.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến từ công ty khách hàng ký hợp đồng năm theo số ghế, nhân viên của họ dùng sản phẩm qua tài khoản do công ty cấp, và chúng tôi bán thẳng cho công ty đó, không qua đối tác trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Bộ chỉ số B2B chép từ slide "Bộ chỉ số B2B" của deck Day 27 (6 chỉ số, trang 37). Ba dòng cuối (⁺) do tôi thêm: một dòng chi phí AI (slide trang 12 yêu cầu 1 chỉ số chi phí AI), một dòng thời gian hoàn vốn (mục tiêu công ty ở Khối 1) và một dòng gia hạn của khách cũ (slide trang 10: B2B đi tới NRR). Khối 2 chưa mở. Trạng thái dưới đây dựa trên Khối 1 và các hệ thống của một công ty bán phần mềm theo hợp đồng năm (CRM, bảng sự kiện của app, hợp đồng, hóa đơn nhà cung cấp mô hình).

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Ký xong bao nhiêu ngày thì khách thấy kết quả đo được (time-to-first-value) ★ đèn bật trước | Đo được hôm nay | Ngày ký trong CRM/hợp đồng, ngày khách đạt mốc dùng thật lấy từ bảng sự kiện của app. Số tháng đầu nằm ở Khối 2. |
| Tổng cơ hội đang có ÷ chỉ tiêu doanh thu quý | Chưa đo được, làm được trong 2 tuần | Phải có chỉ tiêu doanh thu hợp đồng mới của quý và giá trị từng cơ hội ở giai đoạn rõ ràng trong CRM. Slide ghi mức "3 lần chỉ tiêu" là quy ước không có nguồn, nên phải thay bằng 1 ÷ tỷ lệ chốt của chính mình. |
| % hợp đồng chết ở khâu duyệt an toàn, phòng mua hàng | Chưa đo được, làm được trong 2 tuần | CRM cần thêm trường "giai đoạn mất" và "lý do mất". Hợp đồng đã mất trước đó chưa được gắn nhãn. |
| % khách chạy thử rồi ký thật | Đo được hôm nay | CRM: danh sách khách chạy thử và trạng thái ký. Mốc ngành khoảng 50% (ICONIQ 2026, kèm ngày kiểm tra khi dùng ở Trạm 3). |
| % người được cấp tài khoản thật sự dùng | Đo được hôm nay | Bảng sự kiện của app: ghế được cấp so với ghế có tạo biên bản thật. Khối 1 chỉ cho chi phí theo "ghế đang dùng" nên nhà vận hành có số ghế này. |
| Một khách chiếm bao nhiêu % doanh thu | Đo được hôm nay | Hợp đồng và hóa đơn theo từng khách (CRM hoặc sổ doanh thu). |
| ⁺ Chi phí AI của nhóm 10% ghế dùng nặng nhất ÷ giá mỗi ghế (chỉ số chi phí AI) | Chưa đo được, làm được trong 2 tuần | Khối 1 chỉ cho chi phí AI trung bình 30.000đ/ghế đang dùng, tức 25% giá 120.000đ. Muốn thấy nhóm dùng nặng phải ghi chi phí AI theo từng tài khoản trong log của nhà cung cấp mô hình. |
| ⁺ Thời gian hoàn vốn CAC + triển khai | Đo được hôm nay | Khối 1: CAC 35 triệu + triển khai 12 triệu; doanh thu và chi phí AI theo ghế. Số thực lấy từ sổ doanh thu, CRM và hóa đơn nhà cung cấp mô hình. |
| ⁺ Tỷ lệ gia hạn / NRR của khách cũ | Chưa biết cách đo | Hợp đồng năm nên kỳ gia hạn đầu tiên chỉ đến sau 12 tháng. Hiện chưa có khách nào tới kỳ và chưa có chỉ số thay thế đã được kiểm chứng. Đây là điểm mù có thật: chỉ có tín hiệu gián tiếp qua % ghế dùng thật và time-to-first-value. |
