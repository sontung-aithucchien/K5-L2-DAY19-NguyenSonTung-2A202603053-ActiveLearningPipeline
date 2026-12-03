# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (ghi trong metrics của các vòng).
- **Test:** 30 ảnh; 67 box `car`, 8 box `truck`, 9 box `pedestrian`. Các ảnh thuộc ba đoạn ghi R04, R05, R06.
- **Chọn 20 ảnh vòng 0:** `selections/round0.txt` có 20 ảnh, phân bố trên 7 đoạn ghi trong pool (mỗi đoạn 2–3 ảnh). Repo không lưu seed hay lịch sử thay đổi danh sách, nên lý do lựa chọn cá nhân: **N/A (không được ghi lại)**.
- **Quy ước tự thêm khi gán nhãn:** **N/A (repo không ghi nhận quy ước bổ sung hoặc ID ảnh liên quan)**.

## 2. Kết quả từng phase

Các số liệu được tạo lại từ `metrics.json` hiện có bằng `python tools/al.py summary`:

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.650 | 0.714 | 0.833 | 0.769 | 0.840 | 0.407 | 0.702 |
| round0 | 20 | 0.710 | 0.835 | 0.845 | 0.840 | 0.866 | 0.644 | 0.620 |
| round1 | 35 | 0.729 | 0.802 | 0.821 | 0.812 | 0.887 | 0.673 | 0.626 |
| round2 | 50 | 0.766 | 0.796 | 0.881 | 0.836 | 0.890 | 0.760 | 0.648 |

## 3. Từng vòng active learning

Số ảnh đã duyệt được đếm từ XML; số box sửa lấy từ các tệp `.edits.json`.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 43 / 6 / 0 / 3 / 7 | `d19_086.jpg` được chọn với uncertainty 0.8457 và 6 box dự đoán trên ngưỡng 0.05; đây là điểm uncertainty cao nhất trong danh sách được chọn vòng này. |
| round2 | 15/15 | 25 / 14 / 1 / 2 / 3 | `d19_207.jpg` được chọn với uncertainty 0.7971 và 4 box dự đoán trên ngưỡng 0.05; đây là điểm uncertainty cao nhất trong danh sách được chọn vòng này. |

## 4. Phân tích

- **So sánh với baseline COCO:** mAP50 tăng từ 0.650 lên 0.766 ở round2 (+0.116). AP50 `car` tăng 0.840 → 0.890; `truck` tăng 0.407 → 0.760; `pedestrian` giảm 0.702 → 0.648.
- **Cải thiện/kém nhất:** `truck` cải thiện nhiều nhất về AP50 (+0.353). `pedestrian` là lớp kém nhất ở round2 và giảm so với baseline; test chỉ có 9 box pedestrian, nên kết quả theo lớp còn nhạy với một số ít dự đoán.
- **Ví dụ lỗi theo ID:** ở `d19_024.jpg`, box truck phía phải ảnh (ground truth x=410–480) bị dự đoán thành `car` (x=408–480). Đây là một trường hợp bỏ sót lớp `truck` và nhận nhầm `car` do nhầm lẫn giữa hai lớp xe; tọa độ box dự đoán gần khớp vùng ground truth.
- **Ảnh model chọn so với vòng 0:** vòng 0 có 20 ảnh chọn từ pool; các vòng sau chọn ảnh theo uncertainty của model. Ví dụ ảnh uncertainty cao ở trên không nằm trong lựa chọn vòng 0. Quy trình/lý do cá nhân khi chọn hoặc thay đổi ảnh vòng 0 không được lưu trong repo.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ R04, R05, R06; kết quả không thể hiện đầy đủ biến thiên giữa các đoạn ghi khác. Số box `truck` (8) và `pedestrian` (9) ít, nên AP50 các lớp này có thể thay đổi đáng kể theo vài dự đoán.
- Báo cáo dừng ở round2: đã train và có kết quả cho 50 ảnh; `selections/round3.txt` có danh sách vòng tiếp theo nhưng repo không có nhãn hoặc kết quả train round3. Lý do khách quan dừng ở vòng 2: **tại thời điểm chốt báo cáo, vòng 3 mới có danh sách ảnh được chọn, chưa có nhãn và kết quả train để tổng hợp**. Nếu có thêm hai giờ, ưu tiên duyệt ảnh round3, kiểm tra các lỗi nhầm `truck`/`car` và các box `pedestrian`, rồi train và so sánh kết quả round3.
