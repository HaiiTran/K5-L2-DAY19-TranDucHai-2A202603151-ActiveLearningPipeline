# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`.
- **Số ảnh test và số box theo từng lớp** 30 ảnh; `car`: 81 box, `truck`: 7 box, `pedestrian`: 10 box.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** N/A (theo mặc định).
- **Quy ước tôi tự thêm khi gán nhãn** N/A (không có).

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.642 | 0.776 | 0.776 | 0.776 | 0.869 | 0.317 | 0.741 |
| round0 | 20 | 0.654 | 0.817 | 0.776 | 0.796 | 0.899 | 0.405 | 0.658 |
| round1 | 35 | 0.681 | 0.818 | 0.827 | 0.822 | 0.915 | 0.343 | 0.785 |
| round2 | 50 | 0.661 | 0.818 | 0.827 | 0.822 | 0.908 | 0.302 | 0.773 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 32 / 23 / 0 / 11 / 10 | `d19_025.jpg` (model nghĩ trailer phía sau thuộc về `car`) |
| round2 | 15 / 15 | 30 / 14 / 0 / 0 / 5 | `d19_153.jpg` (model nghĩ trailer phía sau thuộc về `car`) |

Nếu đã hoàn thành vòng 3, thêm một dòng vào bảng.

## 4. Phân tích

- **So sánh model sau train với baseline COCO**: round2 đạt mAP50 0.661 so với 0.642 ở baseline (+0.019), nhưng thấp hơn round1 (0.681). So với baseline, AP50 `car` tăng 0.869 → 0.908, `truck` giảm 0.317 → 0.302, `pedestrian` tăng 0.741 → 0.773.
- `car` cải thiện nhiều nhất so với baseline (+0.039 AP50); `truck` kém nhất, giảm 0.015 và có AP50 thấp nhất (0.302). So với round1, cả ba lớp đều giảm AP50, nhiều nhất là `truck` (0.343 → 0.302). Bộ test chỉ có 7 box truck nên kết quả lớp này dễ dao động theo một số ít dự đoán.
- **Lỗi theo ID ảnh**: round2 vẫn bỏ sót `car` trong `d19_084.jpg` (FN). Box GT nằm trong vùng xe lớn bên phải ảnh; giả thuyết là xe bị che khuất khiến model bỏ sót. Trong `d19_024.jpg`, model dự đoán thêm một box `truck` chồng lên truck đã phát hiện (FP, confidence 0.3706); giả thuyết là model tạo box trùng cho cùng một vật thể.
- Ảnh round2 được model chọn theo độ bất định sau round1; 20 ảnh round0 là tập khởi đầu. Repo không lưu lý do chọn từng ảnh round0 nên chưa thể đối chiếu sâu hơn về nội dung ảnh.

Tìm dự đoán theo ID trong `results/roundN/test_predictions.csv`. Trong `preview.jpg`, box xanh là nhãn test và box đỏ là dự đoán. CSV và preview chỉ hiện dự đoán có độ tin cậy từ 0,25. AP50 còn tính dự đoán dưới ngưỡng này.

Nếu `fn = 0` (bỏ sót) hoặc `fp = 0` (nhận nhầm) trong `metrics.json`, ghi `N/A` cho loại lỗi tương ứng, ví dụ `N/A (FP = 0)`.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên chỉ đại diện hạn chế cho các cảnh đó; kết quả chưa đủ để khẳng định model hoạt động tốt ở cảnh hoặc địa điểm khác.
- Tôi dừng ở round2 sau khi train xong. Nếu có thêm hai giờ, tôi sẽ kiểm tra các dự đoán và lỗi round2, sau đó cân nhắc có nên làm round3 hay không.
