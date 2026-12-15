# Checklist phiên làm việc của P4 · NHOM28

**Mai Văn Phong · MSSV 2A202603256 · P4 / Trưởng báo cáo**

## Trạng thái chuẩn bị

- [x] Thông tin P4 và mã nhóm `NHOM28` đã có trong `TEAM.md`.
- [x] Đọc README, hướng dẫn lab, SUBMISSION, CHECKPOINTS, RULES, RUBRIC và các mẫu báo cáo.
- [x] Đã rà báo cáo nhóm, sample40, triage nhóm và báo cáo P3.
- [x] Đã lập khung quyết định, dàn ý và PDF 5 slide; chỉ dùng số tổng hợp trên báo cáo/slide.

## T4 · Rà triage và phản biện chéo

`sample40.json` và `triage.json` khớp 40/40 ID; evidence hiện có ở 40/40 mục đều không rỗng và chứa số. Báo cáo P3 ghi phần P3 là mục 21–30; P4 đã rà 10 mục cuối (31–40) như phần dự kiến, cần P2 xác nhận cách chia chính thức.

- [x] Rà trên văn bản 10 mục dự kiến của P4: mã hiện tại trong nhóm gồm LBL 7, MDL 2, PRC 1, SNS 0.
- [ ] Mở từng mục trên `error_triage.html`, xác nhận BEV, frame lân cận và đồ thị điểm LiDAR. Không thay nhãn gốc bằng suy luận từ bản tóm tắt.
- [x] Đối chiếu chéo 5 mục đầu trong phần P3 21–25 với triage nhóm: 4/5 mã khớp; 1 bất đồng còn mở, cần kiểm chứng LiDAR/camera và gửi P2.
- [x] Ghi rõ giả thuyết cạnh tranh và phép đo bổ sung khi chưa đủ căn cứ; chưa sửa triage nhóm.

## T6 · Báo cáo, quyết định, slide

- [x] Tái lập metrics v1/v2 IoU 0,3 và lưu `ket-qua/metrics_repro.md`.
- [x] Tính 4 lát và lưu `ket-qua/slices.md`; chuyển số tổng hợp vào báo cáo nhóm.
- [x] Tổng hợp mẫu triage: MDL 13, LBL 20, SNS 4, PRC 3 trên 40; nêu rõ không đại diện toàn tập và không phân rã nhân quả mức giảm recall.
- [ ] Nhận và kiểm `ket-qua/fixes.csv`: chưa có trong checkout. Báo cáo P3 ghi 24 thao tác/44 hộp; cần tệp để xác nhận từng dòng và coach chưa trả kết quả.
- [x] Cập nhật `report/team/group_report.md` với kết luận, phát hiện, weighted recall, khuyến nghị và giới hạn.
- [x] Hoàn thiện `ket-qua/decision.md` với quyết định Hold có điều kiện.
- [x] Tạo báo cáo cá nhân `report/team/2A202603256_MaiVanPhong.md`.
- [x] Tạo `ket-qua/present.pdf` gồm 5 slide; P1/P2/P3 cần xác nhận phần nói.
- [ ] Hoàn tất đủ 4 báo cáo cá nhân và bàn giao P3 commit/tag `nop-d28`; hiện mới thấy báo cáo P3 và P4.

## T7–T8 · Còn làm khi vào buổi

- [ ] Chốt phân vai nói 6 phút với nhóm; trả lời câu hỏi dựa trên số liệu đã nộp.
- [ ] Tự điền và gửi exit ticket trong phút 175–180.

## Cần nhóm xác nhận / cung cấp

| Đầu vào | Người phụ trách | Trạng thái |
| --- | --- | --- |
| Xác nhận P4 được chia mục 31–40 | P2 | Chờ xác nhận |
| Kiểm trực quan các mục triage và bất đồng 1/5 | P2 + P4 | Chờ xem trên `error_triage.html` |
| `ket-qua/fixes.csv` và tag `fixes-d28` | P3 | Thiếu trong checkout hiện tại |
| Báo cáo cá nhân P1/P2 và tên/MSSV đầy đủ | P1, P2 | Chưa có trong checkout |
| Xác nhận metrics/lát cắt trước nộp | P1 | P4 đã tái lập; chờ kiểm chéo |
