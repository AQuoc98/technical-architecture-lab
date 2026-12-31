# Technical Architecture Lab · Quản lý bất động sản cho thuê

**Mục tiêu** — Từ Frontend Developer đến Fullstack Developer, từng bước rèn năng lực Solution Architect.

**Bắt đầu tại 0.1.** Làm từng mục theo thứ tự. Chỉ đánh dấu [x] khi có kết quả kiểm chứng được. Ghi bằng chứng vào nhật ký cuối file. Mốc tháng là ước tính với 8–10 giờ mỗi tuần. Có thể điều chỉnh sau mỗi sprint.

## Sprint 0 · Tuần đầu tiên

### 0.1 · Viết Product Vision

- [ ] Viết 3–5 câu mô tả người dùng, khó khăn, kết quả mong muốn và cách đo.
- [ ] Kể lại một lần chốt tiền phòng cuối tháng từ lúc ghi điện nước đến khi thu đủ tiền. Đánh dấu các giả định cần hỏi chủ nhà.
- [ ] Chọn một tiêu chí thành công có thể kiểm tra trong bản demo.

**Gợi ý để bắt đầu** — Một chủ nhà có 20 phòng muốn biết ngay phòng nào còn nợ sau khi thu tiền. Nếu hóa đơn là 3.200.000 đồng và người thuê đã trả 2.000.000 đồng, chủ nhà phải thấy còn nợ 1.200.000 đồng.

**Bản viết của tôi**

> Người dùng chính là …
> Hiện họ gặp khó khăn khi …
> Sau khi sử dụng sản phẩm, họ có thể …
> Tôi sẽ kiểm chứng bằng …

### 0.2 · Chốt phạm vi MVP

- [ ] Mô tả hành trình nhận phòng, ký hợp đồng, lập hóa đơn, thu tiền và trả phòng.
- [ ] Viết quy tắc cho tháng đầu thuê, thay đổi đơn giá, trả một phần và sửa chỉ số sai.
- [ ] Chốt phạm vi một chủ nhà, 20 phòng, thu tiền thủ công. Để cổng thanh toán, chat và nhiều tổ chức cho giai đoạn sau.
- [ ] Viết kịch bản nghiệm thu cho phòng trống, phòng đang thuê và phòng còn nợ.

### 0.3 · Thiết kế trước khi viết code

- [ ] Lập bảng thuật ngữ Property, Unit, Tenant, Lease, MeterReading, Invoice, Payment. Phân biệt người thuê nhà với tổ chức sử dụng SaaS.
- [ ] Vẽ ERD có khóa, quan hệ và ràng buộc. Thử mô hình với nhà trọ nguyên dãy và một căn hộ cho thuê nguyên căn.
- [ ] Vẽ C4 Context và Container. Vẽ luồng tạo hóa đơn bằng sequence diagram.
- [ ] Viết ADR-001 so sánh hai cách tổ chức ứng dụng, lý do chọn, chi phí và điều kiện xem xét lại.
- [ ] Chia backlog thành từng luồng có thể demo. Luồng đầu tiên là tạo một phòng và xem lại sau khi tải lại trang.

**Hoàn tất Sprint 0 khi** có thể giải thích từ yêu cầu đến dữ liệu cần lưu và cách kiểm tra từng luồng MVP.

## 1 · Tháng 1–2 · Nền tảng backend

- [ ] Học HTTP, REST, SQL và migration. Dựng web, API và PostgreSQL cục bộ. Stack gợi ý gồm Next.js, NestJS và Docker.
- [ ] Tạo và liệt kê phòng từ giao diện qua API. Kiểm thử mã phòng trùng trong cùng một tòa nhà.
- [ ] Thêm đăng nhập và phân quyền theo chủ sở hữu. Kiểm thử truy cập dữ liệu của tài khoản khác.
- [ ] Quản lý người thuê và hợp đồng. Dùng transaction và ràng buộc dữ liệu để ngăn hai hợp đồng độc quyền trùng thời gian cho cùng phòng.
- [ ] Dựng CI, chạy kiểm thử tích hợp và triển khai bản demo với dữ liệu giả.

**Tự kiểm tra** — Gửi đồng thời hai yêu cầu thuê cùng phòng, chứng minh chỉ một yêu cầu thành công và giải thích vì sao.

## 2 · Tháng 3–4 · Hóa đơn và công nợ

- [ ] Học cách lưu tiền, xử lý kỳ tính phí và lưu đơn giá lịch sử. Viết test trước cho các quy tắc đã chốt ở 0.2.
- [ ] Ghi chỉ số, tính phí, tạo hóa đơn và xuất PDF. Chạy lại cùng kỳ để kiểm tra không phát sinh hóa đơn trùng.
- [ ] Ghi nhận thu tiền từng phần, tiền cọc và công nợ. Đối chiếu tổng phải thu, đã thu và còn thiếu.
- [ ] Demo trọn một tháng với 20 phòng, gồm phòng trống và phòng trả thiếu. Ghi kết quả so với tiêu chí ở 0.1.

**Mốc MVP** — Chủ nhà tự hoàn thành luồng chốt tháng và xác định đúng từng khoản còn nợ.

- [ ] Sau MVP, thử job định kỳ và webhook thanh toán trong môi trường giả lập. Gửi cùng sự kiện ba lần, kiểm tra chỉ ghi nhận một giao dịch.

## 3 · Tháng 5–6 · SaaS nhiều tổ chức

- [ ] Học domain boundaries và modular monolith. Xác định module nào chịu trách nhiệm thay đổi hợp đồng và hóa đơn.
- [ ] So sánh phương án tách dữ liệu theo tổ chức. Viết ADR và kế hoạch chuyển dữ liệu từ MVP.
- [ ] Lập ma trận quyền chủ nhà, quản lý, kế toán và người thuê. Xây cổng người thuê và giới hạn theo gói dịch vụ.

**Tự kiểm tra** — Dùng hai tổ chức và thử đổi ID trên API, tìm kiếm và xuất báo cáo. Không được lộ dữ liệu chéo.

## 4 · Tháng 7–8 · Xử lý bất đồng bộ

- [ ] Xây luồng báo hỏng, đính kèm ảnh, phân công và thông báo kết quả.
- [ ] Học queue, outbox, retry và xử lý sự kiện trùng. Vẽ luồng khi dịch vụ gửi thông báo bị gián đoạn.
- [ ] Giả lập worker dừng giữa chừng và khởi động lại. Đối chiếu sự kiện, trạng thái và thông báo nhận được.

**Tự kiểm tra** — Giải thích dữ liệu nào phải nhất quán ngay và dữ liệu nào có thể cập nhật sau.

## 5 · Tháng 9–10 · Hiệu năng và mở rộng

- [ ] Xây báo cáo doanh thu, công nợ và tỷ lệ lấp đầy. Xác định công thức và dữ liệu kiểm chứng.
- [ ] Tạo bộ dữ liệu giả 50, 500 và 10.000 căn. Đặt mục tiêu độ trễ p95, đo tải và đọc EXPLAIN ANALYZE.
- [ ] So sánh trước và sau khi tối ưu truy vấn, index. Chỉ thử cache hoặc read replica khi số liệu cho thấy cần thiết.

**Tự kiểm tra** — Trình bày điểm nghẽn, kết quả đo lại, chi phí và giới hạn của phương án đã chọn.

## 6 · Tháng 11 · Cloud và độ tin cậy

- [ ] Vẽ kiến trúc AWS, ước tính chi phí và lập kế hoạch Terraform. Chốt ngân sách trước khi tạo tài nguyên trả phí.
- [ ] Thiết lập log, metric, trace và cảnh báo cho luồng lập hóa đơn. Định nghĩa SLI và SLO.
- [ ] Diễn tập rollback và khôi phục bản sao lưu trong môi trường thử nghiệm. Đo thời gian phục hồi và lượng dữ liệu mất so với RTO, RPO.

**Tự kiểm tra** — Một người khác có thể làm theo tài liệu để phục hồi hệ thống và đối chiếu số dư.

## 7 · Tháng 12 · Bài tập Solution Architecture

- [ ] Chọn tình huống doanh nghiệp quản lý 10.000 căn cần tích hợp kế toán và chuyển dữ liệu từ hệ thống cũ.
- [ ] Làm rõ ngân sách, bảo mật, tải cao điểm và thời gian gián đoạn cho phép.
- [ ] So sánh ít nhất hai kiến trúc, gồm phương án giữ modular monolith. Đánh giá chi phí, rủi ro, năng lực đội ngũ và lựa chọn tự xây hay mua.
- [ ] Trình bày sơ đồ C4, ADR, dự toán, kế hoạch migration, đối soát và rollback. Ghi lại phản biện và điều chỉnh.

**Tự kiểm tra** — Bảo vệ đề xuất trước hai tình huống thay đổi, ngân sách giảm một nửa hoặc lưu lượng tăng gấp mười.

## Checklist lặp lại cho từng tính năng

- [ ] Viết yêu cầu, ví dụ đúng và tình huống lỗi.
- [ ] Xác định kiến thức cần học và tự phác thảo giải pháp trước khi nhờ review.
- [ ] Thiết kế dữ liệu, API và quyền truy cập. Ghi ADR nếu quyết định có ảnh hưởng dài hạn.
- [ ] Tự triển khai một luồng hoàn chỉnh và chạy kiểm thử.
- [ ] Demo, nhận phản biện và giải thích lại lựa chọn bằng lời của mình.
- [ ] Ghi nhật ký, cập nhật tiến độ và chọn bước kế tiếp.

## Nhật ký học tập

| Ngày | Mục | Bằng chứng hoặc kết quả đo | Điều học được | Câu hỏi còn mở | Bước tiếp theo |
|---|---|---|---|---|---|
| | | | | | 0.1 · Viết Product Vision |
