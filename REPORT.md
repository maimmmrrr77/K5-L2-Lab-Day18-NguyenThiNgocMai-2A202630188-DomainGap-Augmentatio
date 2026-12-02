# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603188
Link fork GitHub: https://github.com/maimmmrrr77/K5-L2-Lab-Day18-NguyenThiNgocMai-2A202630188-DomainGap-Augmentatio
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU Tesla T4 (14913 MiB), YOLO26n

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

test: 111 car, 33 person · so với gán sẵn: giữ nguyên 141, chỉnh 1, thêm 2, xóa 1
train: 141 car, 16 person · so với gán sẵn: giữ nguyên 146, chỉnh 0, thêm 11, xóa 31

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): …

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 49.3 | 60.7 | 37.9 | 76.0 |
| synth_only | 33.0 | 37.3 | 28.7 | 95.5 |

…

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

| Lượt | Giả thuyết và thay đổi | Kết quả | Quyết định tiếp theo |
|---|---|---:|---|
| thu1 | Trộn 30 ảnh thật với 200 ảnh synthetic để cải thiện AP50. | 57.0 | Tăng 7.7 điểm so với baseline; thử giảm số ảnh synthetic. |
| thu2 | Giảm synthetic từ 200 xuống 100, giữ 30 ảnh thật. | 61.6 | Tăng 4.6 điểm so với thu1; dùng làm cấu hình tham chiếu. |
| thu3 | Thêm lật ngang `fliplr: 0.5` vào thu2 để tăng đa dạng hướng vật thể. | 54.4 | Giảm 7.2 điểm so với thu2; không giữ phép lật ngang trong lượt tiếp theo. |
| thu4 | Tạo 100 bản sao synthetic bằng histogram style transfer từ cấu hình thu2. | 55.7 | Giảm 5.9 điểm so với thu2; thử thay đổi tỷ trọng ảnh thật. |
| thu5 | Lặp 30 ảnh thật hai lần, giữ 100 ảnh synthetic. | 54.3 | Giảm 7.3 điểm so với thu2; quay lại real = 1. |
| thu6 | Giảm synthetic xuống 50 để kiểm tra tỷ lệ trộn. | 60.9 | Thấp hơn thu2 0.7 điểm, nhưng AP50 person đạt 63.2; thử lọc ảnh theo person. |
| thu7 | Giữ 100 ảnh synthetic và thêm điều kiện min_person = 1. | 61.6 | Các chỉ số trùng thu2; cần đối chiếu danh sách ảnh để xác định tác động của bộ lọc. |
| thu8 | Trộn 75 ảnh synthetic để thử cân bằng car và person. | 51.9 | Không cải thiện so với thu2 hoặc thu6; dừng thử nghiệm và chọn thu2. |

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 49.3 | 60.7 | 37.9 | 50.7 | 77.7 | 76.0 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 33.0 | 37.3 | 28.7 | 24.3 | 83.3 | 95.5 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 61.6 | 66.0 | 57.3 | 55.6 | 80.8 | 100.0 |
| thu7 | 30+100+0 | 400 | 480 | 10 | 61.6 | 66.0 | 57.3 | 55.6 | 80.8 | 100.0 |
| thu6 | 30+50+0 | 400 | 480 | 10 | 60.9 | 58.6 | 63.2 | 52.8 | 81.7 | 98.1 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 57.0 | 67.3 | 46.7 | 52.1 | 77.3 | 99.8 |
| thu4 | 30+100+100 | 400 | 480 | 10 | 55.7 | 65.6 | 45.8 | 52.8 | 78.4 | 99.1 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 54.4 | 59.8 | 49.0 | 50.7 | 76.8 | 99.5 |
| thu5 | 60+100+0 | 400 | 480 | 10 | 54.3 | 60.5 | 48.1 | 51.4 | 74.0 | 99.8 |
| thu8 | 30+75+0 | 400 | 480 | 10 | 51.9 | 61.0 | 42.8 | 50.7 | 72.3 | 97.5 |

- Cấu hình đã chọn: thu2. Thu2 được chọn thay vì thu7 vì đạt cùng kết quả nhưng có cấu hình đơn giản hơn. AP50 thật đạt 61.6, tăng 12.3 điểm so với real_only (49.3). AP50 car tăng 5.3 điểm và AP50 person tăng 19.4 điểm. Recall tăng 4.9 điểm và Precision tăng 3.1 điểm.

- Hạn chế là cả mười lượt đều được so sánh trên cùng 24 ảnh thật và tập này cũng được dùng để chọn cấu hình. Vì vậy, kết quả có thể bị thiên lệch do lựa chọn nhiều lần trên tập nhỏ và chưa chứng minh được khả năng tổng quát hóa trên ảnh mới.