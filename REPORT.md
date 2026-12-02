# Báo cáo Day 18

Mã số: 2A202603316
Link fork GitHub: https://github.com/NKHung151/K5-L2-DAY18-NguyenKhaiHung-2A202603316-DomainGapAugmentation
Nơi train và thiết bị (CPU/GPU): Google Colab, GPU

## 1. Dữ liệu và rà nhãn

Tôi rà từng ảnh bằng hai trang label_test.html (24 ảnh test) và label_train.html (30 ảnh train). Lệnh `labels` báo như sau. Tập test còn 103 car và 21 person, so với nhãn gán sẵn thì giữ nguyên 120 box, chỉnh 3, thêm 1, xóa 20. Tập train còn 134 car và 14 person, giữ nguyên 141, chỉnh 3, thêm 4, xóa 33. Lỗi hay gặp của nhãn gán sẵn là gán thừa box và gán cả người đang đi xe thành person, nên ở test tôi xóa nhiều box person (như ảnh r012, r033), còn ở train xóa nhiều box car nhỏ hoặc thừa (như r047, r067). Ca khó nhất là ảnh r011 ở test: xe đỗ sát nhau, che nhau, box chồng lên nhau, rất khó biết box nào của xe nào. Tôi chỉ giữ mỗi xe một box và vẽ sát phần nhìn thấy, không vẽ ôm cả phần bị xe khác che.

## 2. Baseline và domain gap

Domain gap (điểm AP50): 63.4

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 45.8 | 63.8 | 27.8 | 83.8 |
| synth_only | 32.1 | 40.2 | 24.0 | 95.5 |

Model train chỉ bằng ảnh mô phỏng đạt 95.5 trên ảnh mô phỏng nhưng chỉ 32.1 trên ảnh thật, nên gap là 95.5 trừ 32.1 bằng 63.4 điểm. Recall của synth_only trên ảnh thật chỉ 26.6%, tức là bỏ sót khoảng ba phần tư vật. Trong file synth_only_misses.jpg thì ảnh r028 gần như toàn khung đỏ: chiếc xe bán tải trắng to sát camera cũng bị bỏ sót, chưa kể mấy xe nhỏ đỗ sát nhau ở xa. Tôi nghĩ nguyên nhân là ảnh thật rối hơn nhiều: xe đỗ che nhau, có bóng cây, trời âm u, camera có nhiễu, còn ảnh CARLA thì sạch, ít vật che và kiểu xe với người cũng ít đa dạng hơn.

## 3. Quá trình thử nghiệm

Các lượt đều giữ nguyên cấu hình train (400 bước, imgsz 480, freeze 10, seed 0) và chỉ đổi một thứ mỗi lần. Tôi không lọc ảnh synthetic theo ngày đêm, mưa hay sương, chỉ lấy theo số lượng (synth.count) với seed mặc định.

thu1: thử thêm 200 ảnh mô phỏng vào 30 ảnh thật xem có tăng không. Kết quả AP50 thật là 50.6, hơn real_only 4.8 điểm. Tôi giữ hướng này.

thu2: giảm xuống 100 ảnh mô phỏng. Kết quả 48.9, thấp hơn thu1 1.7 điểm nhưng recall lại cao hơn (58.1 so với 54.8). Chênh lệch nhỏ nên có thể chỉ là nhiễu, tôi giữ 200 ảnh cho các lượt sau.

thu3 (augmentation đơn giản): thêm lật ngang fliplr 0.5 vào thu1. AP50 lên 54.1, tăng 3.5 điểm so với thu1, chủ yếu nhờ person (32.7 lên 41.8), còn car giảm nhẹ (68.4 xuống 66.4). Khi xem thu3_batch.jpg thì 8 ảnh trong batch toàn là ảnh CARLA, box người và xe vẫn đúng chỗ, xe buýt không bị gán nhãn. Vì batch này không có ảnh thật nên tôi không kiểm tra được ảnh lật có đúng không.

thu4 (augmentation nâng cao): từ thu1, dán thêm ô tô và người cắt từ simulator vào ảnh thật (copies 1, paste_car 3, paste_person 2, chỉ áp dụng cho ảnh thật), tạo thêm 30 ảnh. AP50 lên 56.3 (car 69.3, person 43.3), recall 61.3, tốt nhất trong các lượt. Xem thu4_augmented.jpg thì box của vật dán nằm đúng chỗ, nhưng nhìn vật dán khá giả: ánh sáng và độ nét không giống ảnh nền, có xe nằm ở chỗ lạ như trên vỉa hè, có xe nhìn to quá so với đường. Dù vậy model vẫn tốt lên. Tôi chọn thu4. Tôi chưa thử gộp lật ngang của thu3 với dán vật thể của thu4 nên chưa biết hai cái này có cộng dồn được không.

## 4. Kết quả và kết luận

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 45.8 | 63.8 | 27.8 | 54.0 | 69.1 | 83.8 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.1 | 40.2 | 24.0 | 26.6 | 78.6 | 95.5 |
| thu4 | 30+200+30 | 400 | 480 | 10 | 56.3 | 69.3 | 43.3 | 61.3 | 73.1 | 100.0 |
| thu3 | 30+200+0 | 400 | 480 | 10 | 54.1 | 66.4 | 41.8 | 56.5 | 70.7 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 50.6 | 68.4 | 32.7 | 54.8 | 76.4 | 99.7 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 48.9 | 67.9 | 29.8 | 58.1 | 74.2 | 100.0 |

Cấu hình tôi chọn là thu4 (30 ảnh thật, 200 ảnh mô phỏng, 30 ảnh bản sao có vật dán), AP50 thật 56.3, cao hơn real_only 10.5 điểm. Cấu hình nào có trộn ảnh mô phỏng cũng hơn real_only, còn chỉ dùng ảnh mô phỏng thì thấp hơn 13.7 điểm. Có mấy điểm cần lưu ý. Tôi chọn cấu hình bằng chính 24 ảnh test này nên con số 56.3 chắc hơi đẹp hơn so với ảnh mới. Tập test chỉ có 124 vật, trong đó 21 người, nên AP50 của person nhảy khá mạnh chỉ vì tìm thêm được vài người (thu4 tìm đúng 12 trên 21 người, real_only là 9). Mỗi lượt chỉ chạy một seed, nên mấy chênh lệch vài điểm giữa thu1, thu2 và thu3 có thể chỉ là nhiễu. AP50 trên ảnh mô phỏng gần như 100 ở mọi lượt có ảnh mô phỏng nên không dùng nó để so sánh được.
