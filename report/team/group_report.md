# Báo cáo gửi đội mô hình — Nhóm NHOM28

Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn

Ở giao thức BEV IoU 0,3, recall gộp giảm từ 83,38% (5.683/6.816) xuống 79,78% (5.438/6.816), trong khi IDSW tăng từ 49 lên 94. **Đề xuất Hold v2** cho đến khi nhóm điều tra suy giảm lớn ở class 5 và xác nhận cải thiện lỗi đổi ID bằng một lượt đánh giá lại cùng giao thức.

## Suy giảm recall và phân loại nguyên nhân

| Nguyên nhân | Episode trong mẫu v2 | Đã phân loại |
| --- | ---: | ---: |
| MDL | 13 | 40 |
| LBL | 20 | 40 |
| SNS | 4 | 40 |
| PRC | 3 | 40 |

Đây là phân bố giả thuyết trong mẫu 40, không phải ước lượng tỷ lệ lỗi toàn bộ hay phân rã nhân quả của mức giảm recall. Vì vậy chưa đủ chứng cứ để quy 3,59 điểm phần trăm suy giảm recall cho từng nguyên nhân. P4 đã phản biện chéo 5 mục từ phần P3; có 1 bất đồng cần kiểm lại LiDAR/camera trước khi chốt.

## Căn cứ sửa nhãn

[`fixes.csv`](../../ket-qua/fixes.csv) (tag `fixes-d28`) có 24 thao tác, sửa 44 hộp nhãn. Script quét 6.816 hộp nhãn bằng nhãn, chuyển động xe và điểm LiDAR, không dùng dự đoán v2. Từ 810 nghi vấn, 66 dòng đạt điều kiện chặt; P3 duyệt trên hình điểm LiDAR và giữ 24.

| Dòng | Thao tác | Lý do | Phép đo |
| --- | --- | --- | --- |
| 1–3 | `set_size` | Kích thước nhảy ở một số frame, trong khi đa số frame của track gần như bằng nhau | Lệch tối đa 1,39–2,05 lần so với trung vị của track |
| 4–18 | `set_yaw` | Hướng lật ở đúng một frame, các frame trước và sau thống nhất với nhau | Lệch 170–180° so với ít nhất 3 hộp lân cận, đã bù chuyển động xe |
| 19 | `set_class` | Class đổi giữa track dù là cùng một vật | 12/15 frame mang cùng một class |
| 20–21 | `delete_label` | Hai nhãn chồng lên một vật; giữ track dài hơn | IoU trung vị 0,94–0,96 |
| 22–24 | `merge` | Track bị đứt rồi tiếp tục bằng ID mới | Lệch 0,06–0,26 m so với vị trí ngoại suy; kích thước chênh không quá 1,05 lần |

**Không sửa:** 649 hộp nhãn không có điểm LiDAR. Nhiều hộp nằm sau vật khác, và nhóm chưa có đủ bằng chứng để phân biệt nhãn ma với vật bị che. Khuyến nghị kiểm lại bằng ảnh camera.

Coach chưa trả kết quả chấm, nên chưa thể xác nhận chất lượng nhãn khôi phục.

## Phát hiện và khuyến nghị

| # | Phát hiện | Bằng chứng tổng hợp | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | Suy giảm chất lượng và liên kết ID ở v2 | Recall giảm 3,59 điểm %; IDSW 49→94; Frag 207→225 | Hold; phân tích lỗi ID theo sequence và kiểm lại sau sửa | Cao |
| 2 | Suy giảm tập trung mạnh ở class 5 | Recall 84,48%→44,25% (441/522→231/522), lát giảm lớn nhất | Điều tra class 5 và đặt điều kiện đạt riêng trước phát hành | Cao |
| 3 | Khó khăn ở hộp rất thưa hiện diện ở cả hai bản | Với <8 điểm: v1 8,22% (73/888), v2 8,00% (71/888) | Tách ảnh hưởng cảm biến/che khuất khỏi nhãn và mô hình | Trung bình |
| 4 | Lỗi gần khoảng đứt có suy giảm nhưng chưa đủ quy nguyên nhân | Recall gần đứt 89,16%→85,22% (1.333/1.495→1.274/1.495); mẫu triage có 3/40 PRC | Đếm lỗi quanh đứt so với phần còn lại trước khi gán PRC | Trung bình |

## Recall có trọng số theo class

Dùng trọng số 2 cho class 4–5 và 1 cho class 1–3 theo ví dụ của hướng dẫn; ưu tiên các class lớn hơn, dùng cùng trọng số và phép khớp cho hai bản.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | ---: | ---: | ---: |
| v1 | 7.231 | 8.658 | 83,52% |
| v2 | 6.762 | 8.658 | 78,10% |

Recall có trọng số giảm 5,42 điểm %, lớn hơn mức giảm 3,59 điểm % của recall thường, chủ yếu do lát class 5. IDSW được báo riêng ở trên.

## Quyết định

**Hold v2** cho đến khi điều tra class 5, hoàn tất kiểm tra lỗi đổi ID và tái lập chỉ số trên cùng giao thức. Chi tiết điều kiện và người phụ trách trong `ket-qua/decision.md`.
