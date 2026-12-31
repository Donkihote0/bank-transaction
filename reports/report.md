# Báo cáo tổng kết: Phân loại rủi ro tín dụng

## 1. Tóm tắt

Bài toán là phân loại khách hàng theo rủi ro tín dụng trên bộ dữ liệu German Credit. Ba mô hình được thử gồm Hồi quy Logistic, Cây quyết định và Rừng ngẫu nhiên.

Ko mô hình nào hơn hẳn ở mọi chỉ số. Rừng ngẫu nhiên có độ chính xác cao nhất (0,785), nhưng Hồi quy Logistic lại có ROC-AUC (0,804) và Recall nhóm Xấu (0,533) cao hơn. Chọn mô hình nào còn tùy vào việc cảnh báo nhầm hay bỏ sót khách hàng rủi ro gây thiệt hại lớn hơn.

## 2. Cấu trúc dự án

Được chia thành bảy notebook:

1. [Khám phá dữ liệu ban đầu](../notebooks/01_Data_Exploration.ipynb): đọc dữ liệu gốc, đổi tên cột cho dễ hiểu và lưu lại.
2. [Tiền xử lý](../notebooks/02_data_preprocessing.ipynb): tách đặc trưng và nhãn, chia tập, xây dựng bộ biến đổi.
3. [Phân tích khám phá](../notebooks/03_exploratory_data_analysis.ipynb): xem phân bố các biến, so sánh giữa hai nhóm rủi ro và tương quan.
4. [Hồi quy Logistic](../notebooks/04_logistic_regression.ipynb): mô hình cơ sở, hệ số và phần điều chỉnh.
5. [Cây quyết định](../notebooks/05_decision_tree.ipynb): so sánh các cấu hình cây.
6. [Rừng ngẫu nhiên](../notebooks/06_random_forest.ipynb): tìm tham số bằng GridSearchCV và lưu mô hình.
7. [Đánh giá tổng hợp](../notebooks/07_model_evaluation.ipynb): so sánh các mô hình, ROC-AUC và ảnh hưởng của ngưỡng.

Dữ liệu gốc nằm ở [`german_credit_data.csv`](../data/raw/german_credit_data.csv), bản đã đổi tên cột ở [`german_credit_named.csv`](../data/processed/german_credit_named.csv). Mô hình sau huấn luyện được lưu trong [`models/`](../models/).

## 3. Dữ liệu và tiền xử lý

Bộ dữ liệu có 1.000 bản ghi, 20 đặc trưng và nhãn `Risk`, được mã hóa thành `0` (Tốt) và `1` (Xấu). Tập huấn luyện chiếm 80% (800 bản ghi), tập kiểm tra 20% (200 bản ghi), chia phân tầng để giữ tỷ lệ hai lớp.

Biến số và biến phân loại được xử lý riêng, trong đó biến phân loại dùng one-hot encoding, nên số đặc trưng tăng lên 61. Bộ tiền xử lý chỉ fit trên tập huấn luyện rồi mới áp dụng cho tập kiểm tra để tránh rò rỉ dữ liệu.

## 4. So sánh mô hình

Số liệu lấy từ output đã lưu của notebook 07. Precision, Recall và F1 tính cho nhóm Xấu.

| Mô hình          | Độ chính xác | ROC-AUC | Precision | Recall |    F1 |
| ---------------- | -----------: | ------: | --------: | -----: | ----: |
| Hồi quy Logistic |        0,780 |   0,804 |     0,667 |  0,533 | 0,593 |
| Cây quyết định   |        0,745 |   0,640 |     0,596 |  0,467 | 0,523 |
| Rừng ngẫu nhiên  |        0,785 |   0,785 |     0,774 |  0,400 | 0,528 |

Rừng ngẫu nhiên khá "chắc tay" khi đã cảnh báo một khách hàng là Xấu (Precision 0,774), nhưng chỉ phát hiện được 40% số khách hàng Xấu ở ngưỡng mặc định. Độ chính xác hơn Hồi quy Logistic cũng chỉ 0,005, tương đương một mẫu trên 200.

Hồi quy Logistic phân biệt hai lớp tốt hơn theo ROC-AUC và bắt được nhiều trường hợp Xấu hơn. Cây quyết định thua cả hai ở độ chính xác và ROC-AUC.

Vì vậy, nếu để lọt một khách hàng rủi ro tốn kém hơn việc rà soát thêm một khách hàng Tốt thì không nên chọn mô hình chỉ theo độ chính xác. Cần thống nhất trước mức Recall, Precision mong muốn dựa trên chi phí thực tế.

## 5. Thử thay đổi ngưỡng

Với Hồi quy Logistic, notebook 07 thử thêm nhiều ngưỡng dự đoán. Kết quả tại ngưỡng 0,4:

| Ngưỡng | Độ chính xác | Precision nhóm Xấu | Recall nhóm Xấu | F1 nhóm Xấu |
| -----: | -----------: | -----------------: | --------------: | ----------: |
|    0,4 |        0,790 |              0,632 |           0,717 |       0,672 |

Trong các ngưỡng cho Recall từ 0,7 trở lên, 0,4 là ngưỡng có Precision cao nhất. Tuy vậy đây mới là thử nghiệm ban đầu, chưa nói lên được mô hình sẽ hoạt động thế nào trên dữ liệu mới.
