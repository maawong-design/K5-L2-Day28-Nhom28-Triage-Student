# Báo cáo cá nhân · Day 28

- MSSV: 2A202603256
- Họ và tên: Mai Văn Phong
- Mã nhóm và vai trò: `NHOM28`, P4 · Trưởng báo cáo

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả |
| --- | --- | --- |
| T4 | Kiểm mẫu NHOM28 và rà phần 10 episode cuối của danh sách phân công tuần tự | `ket-qua/sample40.json`, `ket-qua/triage.json`; mẫu và triage khớp 40/40, mọi evidence đều có số |
| T4 | Phản biện chéo 5 mục đầu trong phần P3 đã ghi nhận | 4/5 mã khớp bản triage nhóm; 1 bất đồng về nguyên nhân class được để mở chờ xem bằng chứng LiDAR/camera gốc |
| T6 | Tái lập số gộp v1/v2 và theo sequence ở giao thức IoU 0,3; tính recall trọng số class và 4 lát | `ket-qua/metrics_repro.md`, `ket-qua/slices.md` |
| T6 | Tổng hợp phát hiện và đề xuất quyết định có điều kiện | `report/team/group_report.md`, `ket-qua/decision.md` |
| T6 | Soạn dàn ý nội dung 5 slide | `ket-qua/presentation_outline.md` |

Phân bố trong 10 mục cuối rà theo bản triage hiện có: LBL 7, MDL 2, PRC 1, SNS 0. Đây là rà soát trên phần evidence dạng văn bản đã có trong repo; chưa thay cho việc P4 mở từng mục trên `error_triage.html` và kiểm BEV/đồ thị điểm LiDAR. P2 cần xác nhận phần chia 10 episode của P4 trước khi chốt báo cáo cá nhân này.

## Kiểm chứng và điều đã học

**Kết quả đã kiểm.** Dùng `python -m evalkit --metrics all --v1 --json` và `python -m evalkit --metrics all --json` với BEV IoU 0,3. Recall gộp lần lượt là 5.683/6.816 = 83,38% và 5.438/6.816 = 79,78%; IDSW là 49 và 94. Mẫu 40 mã NHOM28 khớp 40/40 ID trong triage.

**Điều đã học.** Mức giảm recall thường là 3,59 điểm %, nhưng khi đặt trọng số 2 cho class 4–5 và 1 cho class 1–3, recall giảm 5,42 điểm %. Lát class 5 (522 hộp) giảm 40,23 điểm %, nên kết luận phát hành cần xét theo class và IDSW, không chỉ recall gộp.

**Giới hạn.** Một bất đồng triage chưa thể giải quyết từ bản tóm tắt số; cần kiểm LiDAR/camera. Phân bố nguyên nhân 40 episode không đại diện tỷ lệ nguyên nhân của toàn bộ dữ liệu. Các lát và số được tái lập để hỗ trợ P4; P1 nên xác nhận trước khi nộp cuối.
