# Báo cáo cá nhân · Day 28

- MSSV: 2A202603310
- Họ và tên: Nguyễn Nhân Thành Long
- Mã nhóm và vai trò: `NHOM28`, P3 · Trưởng sửa nhãn, kiêm điều phối

## Việc đã thực hiện

| Chặng | Phần việc | Kết quả |
| --- | --- | --- |
| T1 | Chốt mã nhóm, kiểm gói dữ liệu bằng `check_setup.py`, chặn các tệp có số liệu theo track khỏi repo public | [TEAM.md](../../TEAM.md), [.gitignore](../../.gitignore) |
| T4 | Phân loại 10 episode (phần #21–30): LBL 5, MDL 2, PRC 2, SNS 1 | `triage.json`, gửi qua kênh nội bộ |
| T4 | Đối chiếu 10 episode #21–30 với bản do P2 gán: cùng mã 6, khác mã 4. Xem lại 4 ca và giữ mã ban đầu | Danh sách 4 ca gửi P2 để chốt |
| T4 | Phản biện 5 episode trong phần #31–40 của P4: đồng ý với mã của nhóm ở cả 5. Script đo độc lập nghiêng về mã khác ở 5 ca này, nên tôi đề nghị ghi thêm giả thuyết còn lại vào bằng chứng | Ghi chú gửi P2 và P4 qua kênh nội bộ |
| T5 | Dẫn việc sửa nhãn: duyệt 30 dòng đề xuất, giữ 24 thao tác, sửa 44 hộp | [`fixes.csv`](../../ket-qua/fixes.csv), tag `fixes-d28` |

**Cách chọn nhãn để sửa.** Script quét 6.816 hộp nhãn của 1.763 track, chỉ dùng nhãn, chuyển động xe và điểm LiDAR, không dùng dự đoán v2. Script nêu 810 nghi vấn; sau khi siết điều kiện còn 66 dòng, trong đó 30 dòng được đề xuất. Tôi duyệt trên hình điểm LiDAR và giữ 24: 15 `set_yaw`, 3 `set_size`, 3 `merge`, 2 `delete_label`, 1 `set_class`.

## Kiểm chứng và điều đã học

**Một kết quả đã kiểm.** Phiếu đầu tiên đề xuất xóa nhiều hộp nhãn không có điểm LiDAR, vì nghi là nhãn ma.

- Cách kiểm: với từng track không có điểm nào, xem có hộp khác che phía trước không, và tia LiDAR có đi tới phía sau hộp không.
- Kết quả: trong 649 hộp 0 điểm, không track nào đủ bằng chứng là nhãn ma. Nhiều hộp nằm sau vật khác. Vì vậy `fixes.csv` không xóa hộp nào chỉ vì thiếu điểm.

**Điều đã học.** Một hộp nhãn không có điểm LiDAR chưa chứng minh được nhãn sai, vì vật có thể bị che. Muốn kết luận phải có thêm phép đo tách hai khả năng: có gì chắn phía trước không, và tia LiDAR có đi qua vị trí đó không. Nếu chưa tách được thì nên ghi "chưa đủ chứng cứ" thay vì sửa nhãn.

**Dùng AI.** Coach cho phép dùng AI trên số liệu tổng hợp. AI viết script quét nghi vấn lỗi nhãn, script soạn nháp mã và bằng chứng cho episode #21–30, và khung báo cáo này. Các script chạy trên máy tôi; AI không được xem gói dữ liệu, ảnh hay số liệu từng hộp. Với 10 episode, tôi xem lại trên hình điểm LiDAR và giữ cả 10 mã nháp. Script tự đánh giá 4 mã có độ chắc cao và 6 mã có độ chắc thấp, nên 6 mã này cần được phản biện trước. Script được thử trên dữ liệu giả có 7 lỗi cấy sẵn: bắt đủ 7, không báo nhầm track sạch. Từng thao tác sửa nhãn do tôi duyệt trên hình điểm LiDAR. Khi kiểm lại, một dòng `merge` mâu thuẫn với một dòng `delete_label` phía trên nên đã bị bỏ.
