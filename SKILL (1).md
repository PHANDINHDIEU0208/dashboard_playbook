---
name: practical-playbook-designer
description: Thiết kế playbook thực chiến dễ hiểu theo quy trình 7 bước, có sơ đồ, highlight, chuẩn màu VPBank. Mặc định viết thành Claude Doc, người dùng tự xuất Word hoặc PDF. Dùng khi nói "làm playbook", "viết hướng dẫn công việc", "SOP cho vị trí", "playbook BDM".
---

# Thiết kế playbook thực chiến

Mục tiêu: người đọc là người làm việc trực tiếp. Đọc xong họ biết làm gì, làm theo thứ tự nào, và biết mình đã làm đúng chưa. Viết bằng ngôn ngữ đời thường, không đưa tên cột, câu SQL hay công thức kỹ thuật vào thân bài.

## Định dạng đầu ra (quan trọng)
- Mặc định: viết thành Claude Doc như một tài liệu bình thường. Người dùng tự xuất sang Word hoặc PDF từ Doc khi cần. File nhẹ, chỉnh sửa được ngay.
- Không dựng PDF bằng HTML hay Chrome, trừ khi người dùng yêu cầu rõ một file PDF thiết kế riêng (vì file nặng).
- Chỉ làm file Word hoặc PPT khi người dùng nêu đích danh định dạng đó.
- Playbook dài: tạo Doc với tiêu đề và dàn ý trước, rồi điền từng phần, báo tiến độ sau mỗi phần.

## Quy trình thực hiện

### Bước 1: Thu thập bối cảnh (chỉ hỏi điều chưa có)
1. Vị trí hoặc nhiệm vụ nào? Người đọc là ai?
2. Có JD, KPI, quy trình, dữ liệu mẫu nào? Nhờ người dùng đính kèm.
3. Nhiệm vụ nào ưu tiên? Có số liệu mẫu để làm ví dụ không?

### Bước 2: Chốt phạm vi
Liệt kê 3 đến 8 nhiệm vụ. Mỗi nhiệm vụ ghi kết quả đầu ra và KPI (ý nghĩa, cách tính, nguồn, tần suất). Cho người dùng duyệt trước khi viết chi tiết.

### Bước 3: Dựng khung theo quy trình 7 bước
1. Hiểu bối cảnh: ai cần số, để quyết định gì, ba câu hỏi kinh doanh xuyên suốt.
2. Kế hoạch đo lường: bảng chỉ số gồm Ý nghĩa, Cách tính, Lưu ý.
3. Chuẩn bị dữ liệu: cần những gì, lọc đúng phạm vi, dữ liệu cá nhân không được đưa vào.
4. Kiểm tra và tính: sáu việc kiểm tra, mỗi việc có hướng xử lý, cuối có dòng "Xong khi".
5. Phân tích và trực quan: so sánh, đánh nhãn, mẫu bảng báo cáo.
6. Kết luận và đề xuất: mỗi điều bất thường trả lời ba câu (điều gì, vì sao, việc cần làm).
7. Đo lường và tối ưu: làm lại đúng bộ chỉ số cũ ở kỳ sau.

Phần đầu: ví dụ mở bài (số bề mặt dễ gây hiểu lầm), bảng bài toán thường gặp, bảng 7 bước. Phần cuối: bảng ai làm gì, khi nào dừng và hỏi ai, ví dụ tự kiểm tra có số đáp án, checklist trước khi gửi, từ điển ngắn.

### Bước 4: Viết dễ hiểu
- Câu ngắn, động từ đứng đầu, ý quan trọng nhất đặt trước.
- Mỗi bước có việc cụ thể và tiêu chí kiểm chứng được. Không viết "kiểm tra kỹ", thay bằng việc đếm, so, tìm cụ thể.
- Định nghĩa chỉ số bằng lời thường. Thuật ngữ bắt buộc thì giải thích ở từ điển cuối.
- Phân biệt khái niệm dễ nhầm (ví dụ mở khóa khác đang hoạt động) bằng khối lưu ý.
- Không kết luận quá mức từ mẫu nhỏ, ghi rõ giới hạn của mẫu.
- Ghi nguồn. Đề xuất của người viết đánh dấu "(Suy luận)" để người có thẩm quyền xác nhận. Nội dung ngoài thẩm quyền thì để trống có chủ đích và ghi người chốt.
- Không chép lại JD. Playbook trả lời "làm việc đó thế nào".

### Bước 5: Thêm sơ đồ và highlight (nhẹ, vừa đủ)
- 3 đến 5 sơ đồ đơn giản vẽ trực tiếp trong Doc bằng công cụ sơ đồ và biểu đồ của Doc: phễu số liệu, quy trình 7 bước, sơ đồ kết hợp (đầu vào, xử lý, đầu ra, người nhận), bộ lọc, bố cục trang báo cáo. Không nhúng ảnh nặng.
- Highlight con số quan trọng bằng đậm và màu nền nhạt. Nhãn trạng thái: Tăng trưởng (xanh lá), Duy trì (xanh dương), Sụt giảm (đỏ cam).
- Mỗi hình có chú thích đánh số. Sơ đồ tổng thể đặt sau bảng 7 bước.

### Bước 6: Kiểm tra trước khi giao
- Mỗi bước có đầu ra cụ thể; mỗi KPI có ý nghĩa, cách tính, nguồn, tần suất.
- Mỗi bước chỉ có một người chịu trách nhiệm.
- Các số trong ví dụ tự kiểm tra khớp nguồn.
- Không có tên khách hàng, mã khách hàng, số thẻ hay dữ liệu cá nhân.
- Đọc lại Doc sau khi điền, sửa chỗ thừa thuật ngữ kỹ thuật.
- Báo cho người dùng mục nào chưa đạt hoặc còn là giả định. Nhắc người dùng có thể xuất Word hoặc PDF từ Doc.

## Chuẩn màu VPBank
Áp dụng cho mọi đầu ra thiết kế.

Màu: xanh lá #00B353 (đầu gradient), xanh lá thương hiệu #00A651 (tiêu đề), xanh lá đậm #007A3B (tiêu đề phụ, badge), teal #018581, xanh dương #015DAA, xanh da trời #0F9ED5, navy #0E2841. Chữ chính #1C2B36, chữ phụ #3C5468. Nền mint #F0F9F4, tag #E6F5EC, ice #EAF6FB.

Gradient: 135deg và 90deg là #00B353, #018581, #015DAA. 180deg là #00B353 đến #015DAA. Gradient dùng cho HTML, slide, sơ đồ thiết kế; Doc không hỗ trợ gradient.

Khối trạng thái: cảnh báo quản trị nền #FFFBF2, viền #F3D8A8, tiêu đề #B96C09. Nội dung cấm nền #FFF5F5, viền #F5C6CB, tiêu đề #C43E1C.

Trong Doc: màu nền ô chỉ chọn được bảy màu có sẵn của trình soạn thảo (xám, đỏ, cam, vàng, xanh lá, xanh dương, tím). Dùng xanh lá nhạt cho phần tốt, xanh dương nhạt cho phần trung tính, cam nhạt cho cảnh báo, đỏ nhạt cho nội dung cấm. Không ép mã màu ngoài danh sách đó. Ghi chú cho người dùng khi cần đúng chuẩn màu đầy đủ thì xin dùng bản slide hoặc HTML.

Tương phản: không dùng #00B353 làm chữ nhỏ trên nền trắng, dùng #007A3B hoặc #00A651. Chữ trên gradient màu trắng. Khi in: nền trắng, chữ #0E2841.

## Phần AI (khi playbook có use case AI)
Prompt theo công thức: vai trò, ngữ cảnh, nhiệm vụ, định dạng đầu ra, ràng buộc. Liệt kê dữ liệu cấm đưa vào AI. Kiểm chứng kết quả AI theo 4 bước trước khi dùng cho khách hàng hoặc báo cáo.

## Lỗi thường gặp
- Quá nhiều thuật ngữ kỹ thuật: chuyển sang lời thường, đưa chi tiết vào từ điển.
- Playbook quá dài: đẩy chi tiết sang phụ lục.
- Thiếu nguồn: đánh dấu rõ đâu là đề xuất chưa xác nhận.
- File quá nặng: không nhúng ảnh, vẽ sơ đồ trực tiếp trong Doc.
