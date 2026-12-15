# Cắt lát — Nhóm NHOM28

Dùng BEV IoU 0,3, phép ghép tham lam không xét class và cùng một tập hộp nhãn cho v1/v2. Tử số là hộp nhãn có `lab_match >= 0`; mẫu số là tổng hộp nhãn thỏa định nghĩa lát. Không lát nào dưới 30 mẫu.

| Lát | Định nghĩa | Recall v1 (a/b) | Recall v2 (a/b) | Nhận xét |
| --- | --- | --- | --- | --- |
| Khoảng cách 0–10 m | Tâm hộp nhãn cách xe ego dưới 10 m theo `support.csv` | 92,31% (492/533) | 91,18% (486/533) | Giảm 1,13 điểm %; gần xe, recall vẫn cao ở cả hai bản. |
| Class 5 | `cls == 5` trong nhãn | 84,48% (441/522) | 44,25% (231/522) | Giảm 40,23 điểm %; suy giảm lớn nhất, cần ưu tiên điều tra. |
| < 8 điểm LiDAR | `n_points < 8`, `src=label` trong `support.csv` | 8,22% (73/888) | 8,00% (71/888) | Recall rất thấp ở cả hai bản; dữ liệu thưa/che khuất hoặc vấn đề nhãn cần được tách bằng kiểm tra bổ sung. |
| Gần khoảng đứt | Nhãn ở cách ≤2 frame về mỗi phía của chuyển tiếp `null` trong `ego.json` | 89,16% (1.333/1.495) | 85,22% (1.274/1.495) | Giảm 3,94 điểm %; thấp hơn lát gần xe nhưng chưa chứng minh khoảng đứt là nguyên nhân. |

## Lát làm thay đổi kết luận nhiều nhất

Class 5: recall v2 thấp hơn v1 40,23 điểm phần trăm (231/522 so với 441/522). Cần kiểm riêng class 5 trước khi quyết định phát hành v2; đây là quan sát theo lát, chưa chứng minh nguyên nhân gốc.

## Recall thấp ở cả hai bản

Lát dưới 8 điểm có recall 8,22% và 8,00% (mỗi bản 888 hộp). Khó khăn đã hiện diện ở cả hai bản; cần kiểm điều kiện cảm biến, che khuất và chất lượng nhãn trước khi quy cho thay đổi mô hình.
