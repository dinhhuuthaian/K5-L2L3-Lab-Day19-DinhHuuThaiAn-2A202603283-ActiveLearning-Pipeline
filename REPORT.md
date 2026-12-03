# Báo cáo Day 19 · Active learning

Báo cáo sử dụng số liệu thực tế từ các phase đã chạy. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt`, cố định cho baseline và cả ba vòng train.
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): 30 ảnh; car 66, truck 9, pedestrian 5.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do**: dùng seed 42, trải đều các đoạn ghi và tránh các ảnh quá gần nhau để tập khởi đầu đa dạng.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có): dùng đúng ba lớp, box sát vật thể, không tạo box trùng; không có ngoại lệ theo ID.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.716 | 0.735 | 0.900 | 0.809 | 0.927 | 0.866 | 0.356 |
| round0 | 20 | 0.597 | 0.766 | 0.738 | 0.752 | 0.912 | 0.498 | 0.380 |
| round1 | 35 | 0.602 | 0.727 | 0.800 | 0.762 | 0.918 | 0.566 | 0.322 |
| round2 | 50 | 0.569 | 0.717 | 0.825 | 0.767 | 0.895 | 0.503 | 0.307 |

AP50 được đo trên cùng một bộ test 30 ảnh và cùng mã băm test ở mọi phase.

## 3. Từng vòng active learning

Dùng số ảnh trong selections/roundN.txt làm mẫu số. Lấy số box từ labels/roundN.edits.json. Tất cả ảnh của round1 và round2 đều đã được duyệt.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 52 / 0 / 1 / 10 / 2 | d19_090.jpg: model có box chồng lấn trên phương tiện lớn ở mép phải, nên độ tin cậy giữa car và truck không ổn định; tôi giữ một box truck và xóa box trùng. |
| round2 | 15 / 15 | 35 / 0 / 1 / 4 / 5 | d19_243.jpg: ảnh có nhiều xe nhỏ và gần nhau, nên các box dễ chồng lấn hoặc bị bỏ sót; đây là kiểu ảnh có nhiều vùng biên khó phân biệt. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO**: baseline đạt mAP50 0.716. Round0 đạt 0.597, round1 tăng nhẹ lên 0.602, còn round2 giảm xuống 0.569. Theo lớp, car vẫn tốt nhất nhưng giảm từ AP50 0.927 xuống 0.895 ở round2; truck giảm từ 0.866 xuống 0.503; pedestrian giảm từ 0.356 xuống 0.307.
- Lớp car cải thiện ổn định nhất trong tập train vì có nhiều box và nhiều ví dụ. Pedestrian kém nhất ở round2 về AP50, còn truck giảm mạnh so với baseline; hai lớp này có ít box train hơn và dễ bị nhầm khi vật thể nhỏ, bị che khuất hoặc nằm sát mép ảnh.
- **Lỗi theo ID ảnh**: d19_037.jpg là ví dụ bỏ sót có thể xảy ra với truck lớn: test XML có box truck lớn, trong khi dự đoán round2 chủ yếu là car, cho thấy model có thể nhầm lớp khi hình dạng xe tải tương tự car. d19_024.jpg là ví dụ nhận nhầm lớp: một vùng truck được dự đoán thành car với confidence cao; giả thuyết là vật thể bị cắt ở mép ảnh và có ngoại hình gần car.
- Ảnh model chọn ở round1 và round2 được lấy theo độ bất định, khác với round0 vốn được chọn bằng seed 42 và trải đều các đoạn ghi. Các vòng sau tập trung hơn vào ảnh có confidence thấp hoặc nhiều box khó phân biệt.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi, nên các con số có độ bất định cao và có thể không đại diện cho các đoạn đường hoặc điều kiện ánh sáng khác. So sánh chỉ có ý nghĩa vì mọi phase dùng cùng bộ test và mã băm test.
- Tôi dừng ở round2 vì đây là vòng cuối của rubric và đã đủ 50 ảnh train. Nếu có thêm hai giờ, tôi sẽ rà lại các lỗi truck/pedestrian, kiểm tra các ảnh có false positive/false negative cao, thử thêm một vòng có kiểm soát hoặc tăng dữ liệu đại diện trước khi kết luận model tốt hơn baseline.
