# Báo cáo gửi đội mô hình — Nhóm <tên>

Một trang. Chỉ ghi số tổng hợp; không dán ảnh, nhãn hay số liệu từng hộp của dữ liệu VinFast.

## Kết luận ngắn (2 câu)

…

## Suy giảm recall và phân loại nguyên nhân

Recall gộp v1 = … (TP / số hộp nhãn), v2 = … (TP / số hộp nhãn). Chênh lệch = … điểm phần trăm.

| Nguyên nhân | Số episode trong mẫu v2 | Số đã phân loại dùng làm mẫu số |
| --- | --- | --- |
| MDL | | |
| LBL | | |
| SNS | | |
| PRC | | |

Nếu ước lượng phần chênh lệch recall theo nguyên nhân, ghi cách so cùng hộp và frame giữa hai bản, cách xử lý mẫu ưu tiên loại lỗi và giả định còn lại. Ghi “chưa đủ chứng cứ để quy phần chênh lệch” khi dữ liệu chỉ hỗ trợ mô tả mẫu v2.

## Căn cứ sửa nhãn

`fixes.csv` có 24 thao tác, sửa 44 hộp nhãn. Script quét 6.816 hộp nhãn bằng nhãn, chuyển động xe và điểm LiDAR, không dùng dự đoán v2. Từ 810 nghi vấn, 66 dòng đạt điều kiện chặt; P3 duyệt trên hình điểm LiDAR và giữ 24.

| Dòng | Thao tác | Lý do | Phép đo |
| --- | --- | --- | --- |
| 1–3 | `set_size` | Kích thước nhảy ở một số frame, trong khi đa số frame của track gần như bằng nhau | Lệch tối đa 1,39–2,05 lần so với trung vị của track |
| 4–18 | `set_yaw` | Hướng lật ở đúng một frame, các frame trước và sau thống nhất với nhau | Lệch 170–180° so với ít nhất 3 hộp lân cận, đã bù chuyển động xe |
| 19 | `set_class` | Class đổi giữa track dù là cùng một vật | 12/15 frame mang cùng một class |
| 20–21 | `delete_label` | Hai nhãn chồng lên một vật; giữ track dài hơn | IoU trung vị 0,94–0,96 |
| 22–24 | `merge` | Track bị đứt rồi tiếp tục bằng ID mới | Lệch 0,06–0,26 m so với vị trí ngoại suy; kích thước chênh không quá 1,05 lần |

**Không sửa:** 649 hộp nhãn không có điểm LiDAR. Nhiều hộp nằm sau vật khác, và nhóm chưa có đủ bằng chứng để phân biệt nhãn ma với vật bị che. Khuyến nghị kiểm lại bằng ảnh camera.

Phần chất lượng nhãn khôi phục: chờ coach trả kết quả.

## Phát hiện

| # | Nguyên nhân gốc | Bằng chứng (số) | Khuyến nghị | Ưu tiên |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Recall có trọng số theo class

Ghi trọng số dương của từng class nhãn và lý do chọn. Dùng cùng bộ trọng số cho v1 và v2.

| Phiên bản | Tổng trọng số hộp nhãn đã khớp | Tổng trọng số mọi hộp nhãn | Recall có trọng số |
| --- | --- | --- | --- |
| v1 | | | |
| v2 | | | |

So với recall thường, mức chênh lệch v1 → v2 thay đổi thế nào? Báo IDSW riêng theo số lần đổi ID.

## Quyết định: Release / Hold / Rework — điều kiện: …

Chi tiết trong `ket-qua/decision.md`.
