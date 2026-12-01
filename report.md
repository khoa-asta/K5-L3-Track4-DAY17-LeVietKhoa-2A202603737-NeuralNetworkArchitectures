# Báo cáo Day 17 · Neural Network Architectures

MNIST: 55.000 ảnh train/lượt, 2 epoch, CPU, PyTorch `2.15.0+cpu`. Số liệu từ `results.csv`; trung bình ± độ lệch chuẩn mẫu trên seed 0, 1, 2. Accuracy trong bảng dùng %.

## 1. MLP và CNN

| Model/config | Tham số | Val | Test |
|---|---:|---:|---:|
| `raw_mlp/default` | 50.890 | 95.23 ± 0.41 | 95.83 ± 0.34 |
| `cnn/w8-flatten` | 9.098 | 98.09 ± 0.12 | 98.47 ± 0.11 |

CNN dùng ít tham số hơn 5.59 lần, val cao hơn 2.86 điểm %. Kernel 3×3 dùng chung ở mọi vị trí giúp tái sử dụng đặc trưng cục bộ; MLP học trọng số riêng cho từng tọa độ pixel.

## 2. Xáo pixel ở seed 0

Cùng một hoán vị được dùng cho train, val và test. Val của MLP: **94.82 → 95.28%** (+0.46 điểm %); CNN: **98.18 → 94.56%** (−3.62 điểm %). Test tương ứng: 95.52 → 95.86% và 98.48 → 94.92%.

MLP có thể biểu diễn phép đổi thứ tự đầu vào bằng cách đổi hàng của `W1`. CNN mất cấu trúc lân cận mà tích chập và pooling khai thác. Một seed xáo chưa đủ xác định ý nghĩa thống kê của chênh lệch MLP.

## 3. Các thay đổi riêng lẻ ở seed 0

| Model/config | Val | Val dịch 4px | Tham số | p95 (ms) | Train (s) |
|---|---:|---:|---:|---:|---:|
| `cnn/w8-flatten` | 98.18 | 61.40 | 9.098 | 1.567 | 48.3 |
| `cnn/w8-flatten-aug2` | 98.02 | 90.94 | 9.098 | 0.720 | 41.7 |
| `cnn/w8-flatten-bn` | 98.16 | 64.16 | 9.146 | 0.936 | 44.3 |
| `cnn/w8-gap` | 66.14 | 64.86 | 1.418 | 1.012 | 41.0 |
| `lstm/default` | 96.98 | 49.82 | 24.714 | 0.870 | 14.0 |

LSTM đọc 28 hàng, train nhanh hơn CNN khoảng 3.45 lần trong lượt đo này, nhưng nhiều tham số hơn và chịu dịch kém. GAP giảm tham số nhưng mất thông tin bố cục; BatchNorm cải thiện chịu dịch ít hơn augmentation.

## 4. Cấu hình chọn và rủi ro

Chọn **`cnn/w8-flatten-aug2`** bằng val seed 0: ngưỡng 98.18 − 0.50 = **97.68%**. Trong các thay đổi, augmentation và BatchNorm đạt ngưỡng; augmentation có val dịch 4px cao nhất (90.94%). GAP và LSTM bị loại. Test chỉ dùng báo cáo sau khi chọn.

| CNN/config, 3 seed | Val | Val dịch 4px | Test | Test dịch 2px | Test dịch 4px |
|---|---:|---:|---:|---:|---:|
| `w8-flatten` | 98.09 ± 0.12 | 60.33 ± 1.40 | 98.47 ± 0.11 | 95.29 ± 0.66 | 62.82 ± 1.45 |
| `w8-flatten-aug2` | 97.91 ± 0.10 | 90.11 ± 0.74 | 98.50 ± 0.08 | 97.73 ± 0.09 | 91.05 ± 0.60 |

Augmentation tăng test dịch 4px **28.23 điểm %**; train trung bình 45.5s so với 46.0s. Kiến trúc và lượng tính toán suy luận giữ nguyên, nhưng p95 dao động: 0.720–3.902ms (chọn), 0.869–1.567ms (gốc); chưa đủ kết luận cải thiện độ trễ.

**Rủi ro:** Chỉ train với dịch ±2px; ảnh xoay, đổi cỡ hoặc nhiễu nền chưa được đánh giá. Ngay khi dịch 4px, test còn thấp hơn ảnh gốc 7.45 điểm %.
