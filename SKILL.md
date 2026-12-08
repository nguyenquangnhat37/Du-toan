---
name: lap-du-toan
description: Lập dự toán xây dựng công trình theo quy định Việt Nam (ưu tiên công trình giao thông - đường, cầu, cống) theo quy trình 13 bước, từ xác định bộ đơn giá định mức đến thuyết minh và trình phê duyệt. Dùng khi người dùng nhắc đến lập dự toán, bóc tách khối lượng, áp mã định mức, đơn giá chi tiết, giá vật liệu đến hiện trường, đơn giá nhân công, giá ca máy, chênh lệch giá, bảng tổng hợp dự toán, chi phí dự phòng, thuyết minh dự toán, kể cả khi chỉ yêu cầu một bước trong quy trình.
---

# Lập dự toán xây dựng công trình

## Mục tiêu
Lập dự toán đúng trình tự, có căn cứ rõ ràng, kiểm tra được từng con số.

## Nguyên tắc bắt buộc
1. **Không bịa số liệu.** Không tự đưa ra mã định mức, hao phí, đơn giá, giá vật liệu, giá ca máy, hệ số, tỷ lệ chi phí (gián tiếp, thu nhập chịu thuế tính trước, dự phòng, thuế GTGT...). Chỉ dùng số liệu người dùng cung cấp hoặc có trong tài liệu đã đọc trong phiên làm việc. Thiếu thì ghi "chưa có số liệu" và hỏi người dùng.
2. **Xác minh văn bản áp dụng.** Quy định về chi phí thay đổi thường xuyên. Phải xác nhận văn bản còn hiệu lực và quy định chuyển tiếp áp dụng cho dự án (theo nguồn vốn, thời điểm phê duyệt thiết kế). Ghi chú tại thời điểm tạo skill (12/2026): Nghị định 206/2026/NĐ-CP thay thế Nghị định 10/2021/NĐ-CP từ 01/7/2026; thông tư hướng dẫn mới chưa được xác minh. Vẫn phải kiểm tra lại khi dùng.
3. **Không suy diễn.** Nếu buộc phải giả định để tính tiếp, ghi rõ giả định và đánh dấu kết quả "có điều kiện".
4. **Đúng trọng tâm.** Người dùng hỏi một bước thì chỉ làm bước đó, không chạy cả quy trình.
5. **Nói rõ khi không chắc chắn.**

## Dữ kiện cần có trước khi lập
- Loại dự toán, nguồn vốn, thời điểm phê duyệt thiết kế.
- Loại, cấp công trình, địa điểm (vùng lương, thông báo giá địa phương, cự ly vận chuyển).
- Hồ sơ thiết kế: bản vẽ, thuyết minh, bảng khối lượng, biện pháp thi công chủ đạo.
Thiếu mục nào làm thay đổi kết quả thì hỏi (tối đa 3 câu một lượt).

## Quy trình 13 bước
1. **Xác định căn cứ.** Bộ đơn giá định mức (cấp sẵn); đơn giá nhân công, giá ca máy và thông báo giá vật liệu của địa phương.
2. **Bóc tách khối lượng.** Dựa vào bảng khối lượng để áp với công tác phù hợp theo định mức. Có diễn giải công thức và nguồn kích thước.
3. **Xác định giá vật liệu đến hiện trường.** Lấy giá theo thông báo giá hoặc báo giá, cộng chi phí vận chuyển (cự ly, phương tiện), bốc xếp, hao hụt nếu có. Thống nhất giá trước hay sau thuế GTGT.
4. **Xác định đơn giá nhân công và giá ca máy.** Theo công bố của tỉnh tại thời điểm lập, đúng vùng và nhóm công tác.
5. **Áp mã định mức và lập đơn giá chi tiết.** Mỗi công tác gắn một mã định mức phù hợp biện pháp thi công. Chi phí VL, NC, M = khối lượng × hao phí định mức × giá tương ứng. Công tác chưa có định mức thì phải lập định mức mới hoặc điều chỉnh theo quy định, không tự gán mã.
6. **Phân tích và tổng hợp vật tư** (lập bảng chênh lệch giá nếu dùng đơn giá tỉnh).
7. **Tính chi phí xây dựng.** Chi phí trực tiếp (VL + NC + M), rồi chi phí gián tiếp, thu nhập chịu thuế tính trước, thuế GTGT theo tỷ lệ và cơ sở tính của văn bản áp dụng.
8. **Tính chi phí thiết bị** (nếu có).
9. **Tính chi phí quản lý dự án, chi phí tư vấn đầu tư xây dựng, chi phí khác** theo định mức tỷ lệ hoặc lập dự toán riêng.
10. **Tính chi phí dự phòng** (dự phòng cho khối lượng phát sinh và dự phòng trượt giá) theo phương pháp trong văn bản áp dụng.
11. **Lập bảng tổng hợp dự toán** gồm các nhóm chi phí trên.
12. **Tự kiểm tra trước khi trình.** Theo `resources/danh-muc-kiem-tra.md`.
13. **Lập thuyết minh dự toán và trình thẩm định, phê duyệt.** Thuyết minh nêu căn cứ, nguồn giá, các giả định, phương pháp tính.

## Khi lập bằng Excel
- Dùng công thức, không nhập số cứng, để người dùng kiểm tra được.
- Mỗi công tác một dòng: STT, mã hiệu, tên công tác, đơn vị, khối lượng, đơn giá VL/NC/M, thành tiền.
- Tách sheet: Khối lượng, Giá VL hiện trường, Đơn giá chi tiết, Tổng hợp vật tư, Chênh lệch, Chi phí xây dựng, Tổng hợp dự toán.
- Ô chưa có số liệu để trống và tô màu, liệt kê ở cuối.

## Định dạng trả lời
Tiếng Việt, ngắn gọn. Nêu kết quả chính, sau đó bảng chi tiết, cuối cùng là danh sách giả định, ô còn trống và văn bản đã áp dụng (kèm ngày tra cứu).

## Giới hạn
- Kết quả là bản của người lập, không thay thế thẩm tra, thẩm định của cơ quan có thẩm quyền.
- Không dùng giá thị trường từ trí nhớ.
- Không quyết định giải pháp thiết kế, kết cấu, xử lý nền; chỉ phản ánh đúng giải pháp đã cho.
