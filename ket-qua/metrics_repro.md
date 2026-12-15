# Tái lập số liệu — Nhóm NHOM28

## Lệnh đã chạy

```sh
python -m evalkit --metrics all --v1 --json
python -m evalkit --metrics all --json
```

Kết quả được chạy trên gói `student_pack` cục bộ. Giao thức: BEV IoU ≥ 0,3; khớp tham lam theo IoU giảm dần; không xét class khi khớp; cộng tử số và mẫu số của 5 sequence rồi mới chia. Giá trị dưới đây khớp số công bố sau khi làm tròn.

## Gộp 5 sequence

| Chỉ số | Bản | Số công bố | Nhóm đo | Chênh lệch | Tử số / mẫu số hoặc cách đếm |
| --- | --- | ---: | ---: | ---: | --- |
| Recall | v1 | 83,4% | 83,38% | -0,02 điểm % | 5.683 / 6.816 |
| Recall | v2 | 79,8% | 79,78% | -0,02 điểm % | 5.438 / 6.816 |
| Precision | v1 | 96,8% | 96,83% | +0,03 điểm % | 5.683 / 5.869 |
| Precision | v2 | 95,9% | 95,86% | -0,04 điểm % | 5.438 / 5.673 |
| IDSW | v1 | 49 | 49 | 0 | Số lần đổi ID |
| IDSW | v2 | 94 | 94 | 0 | Số lần đổi ID |
| Frag | v1 | 207 | 207 | 0 | Số đoạn khớp liên tiếp trừ 1 |
| Frag | v2 | 225 | 225 | 0 | Số đoạn khớp liên tiếp trừ 1 |

## Theo sequence

| Sequence | GT | TP v1 | Recall v1 | TP v2 | Recall v2 | IDSW v1→v2 | Frag v1→v2 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sequence_01 | 1.662 | 1.431 | 86,10% (1.431/1.662) | 1.350 | 81,23% (1.350/1.662) | 18→25 | 57→62 |
| sequence_02 | 1.079 | 987 | 91,47% (987/1.079) | 931 | 86,28% (931/1.079) | 0→11 | 26→32 |
| sequence_03 | 1.155 | 869 | 75,24% (869/1.155) | 825 | 71,43% (825/1.155) | 12→22 | 33→34 |
| sequence_04 | 1.422 | 1.110 | 78,06% (1.110/1.422) | 1.071 | 75,32% (1.071/1.422) | 10→20 | 50→54 |
| sequence_05 | 1.498 | 1.286 | 85,85% (1.286/1.498) | 1.261 | 84,18% (1.261/1.498) | 9→16 | 41→43 |

## Nhận xét

Recall giảm 3,59 điểm phần trăm (5.683/6.816 xuống 5.438/6.816); IDSW tăng 45 lần và Frag tăng 18. Sequence_01 giảm recall nhiều nhất theo điểm phần trăm (4,87); sequence_05 giảm ít nhất (1,67). Không dùng một chỉ số riêng lẻ để quyết định phát hành.
