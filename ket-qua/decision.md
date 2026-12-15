# Quyết định — Nhóm NHOM28

**Quyết định tổng thể: HOLD v2.** Recall gộp giảm 3,59 điểm phần trăm, recall class 5 giảm 40,23 điểm phần trăm, IDSW tăng từ 49 lên 94. Mẫu triage 40 episode chỉ hỗ trợ mô tả các giả thuyết trong mẫu; chưa đủ để quy toàn bộ suy giảm cho một nguyên nhân.

| Đối tượng | Quyết định | Lý do (kèm số liệu và nguồn) | Điều kiện / việc cần làm |
| --- | --- | --- | --- |
| Mô hình v2, toàn bộ 5 sequence | Hold | Recall 79,78% (5.438/6.816) so với v1 83,38% (5.683/6.816); class 5 là 44,25% (231/522) so với 84,48%; IDSW 94 so với 49. Xem `metrics_repro.md` và `slices.md`. | P1/P4: điều tra class 5 và lỗi đổi ID theo sequence; tái chạy cùng IoU/matching. Chỉ xem xét Release khi có tiêu chí chấp nhận được nhóm/coach thống nhất và kết quả đạt. |
| Bộ nhãn đã đề xuất sửa (24 thao tác / 44 hộp) | Hold xác nhận cuối | Có căn cứ LiDAR/track theo báo cáo P3; coach chưa trả kết quả chấm, 649 hộp không điểm được giữ nguyên vì chưa xác định che khuất hay nhãn ma. Xem `report/team/group_report.md`. | P3: giữ nguyên các hộp chưa đủ chứng cứ; gửi bộ sửa để coach đánh giá và kiểm tra camera cho các trường hợp cần phân biệt trước khi áp dụng. |

## Điều kiện mở lại quyết định

1. Có phân tích class 5 và IDSW theo sequence, kèm tử số/mẫu số hoặc số đếm sự kiện.
2. Tái lập v1/v2 cùng giao thức, giải thích được mọi khác biệt với baseline và ghi lại đúng đầu ra.
3. Kiểm tra chéo các bất đồng triage trên bằng chứng LiDAR/camera; không coi phân bố 40 episode là tỷ lệ lỗi toàn tập.
4. Nhóm/coach thống nhất ngưỡng chấp nhận trước khi đổi Hold thành Release.
