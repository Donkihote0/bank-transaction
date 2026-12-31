# Phân loại rủi ro tín dụng

Dự án phân loại khách hàng theo rủi ro tín dụng trên bộ dữ liệu German Credit, làm hoàn toàn bằng Jupyter Notebook. Chi tiết về phương pháp, kết quả và hạn chế có trong [báo cáo tổng kết](reports/bao_cao_tong_ket.md).

## Thư mục

- `data/raw/german_credit_data.csv`: dữ liệu gốc
- `data/processed/german_credit_named.csv`: dữ liệu đã đổi tên cột
- `notebooks/`: phân tích và huấn luyện mô hình
- `models/`: mô hình đã lưu (`.pkl`)

## Cài đặt và chạy

`requirements.txt` hiện chưa khai báo thư viện, bạn có thể cài trực tiếp:

```bash
python -m pip install jupyter pandas numpy scikit-learn matplotlib seaborn joblib
```

Sau đó mở Jupyter và chạy lần lượt (notebook 07 cần mô hình tạo ra từ các bước trước):

1. [Khám phá dữ liệu](notebooks/01_Data_Exploration.ipynb)
2. [Tiền xử lý dữ liệu](notebooks/02_data_preprocessing.ipynb)
3. [Phân tích khám phá](notebooks/03_exploratory_data_analysis.ipynb)
4. [Hồi quy Logistic](notebooks/04_logistic_regression.ipynb)
5. [Cây quyết định](notebooks/05_decision_tree.ipynb)
6. [Rừng ngẫu nhiên](notebooks/06_random_forest.ipynb)
7. [Đánh giá mô hình](notebooks/07_model_evaluation.ipynb)

Nhãn được mã hóa `0` là Tốt, `1` là Xấu. Dữ liệu chia 80/20 có phân tầng, sau mã hóa có 61 đặc trưng.

## Kết quả

| Mô hình          | Độ chính xác | ROC-AUC | Precision nhóm Xấu | Recall nhóm Xấu | F1 nhóm Xấu |
| ---------------- | -----------: | ------: | -----------------: | --------------: | ----------: |
| Hồi quy Logistic |        0,780 |   0,804 |              0,667 |           0,533 |       0,593 |
| Cây quyết định   |        0,745 |   0,640 |              0,596 |           0,467 |       0,523 |
| Rừng ngẫu nhiên  |        0,785 |   0,785 |              0,774 |           0,400 |       0,528 |

Rừng ngẫu nhiên nhỉnh hơn về độ chính xác, còn Hồi quy Logistic tốt hơn về ROC-AUC và Recall nhóm Xấu. Khi hạ ngưỡng của Hồi quy Logistic xuống 0,4, Recall nhóm Xấu tăng lên khoảng 0,717.

## Lưu ý khi đọc kết quả

- Số liệu lấy từ output đã lưu trong notebook 07, chưa được chạy lại.
- Ngưỡng 0,4 được chọn ngay trên tập kiểm tra nên kết quả có thể lạc quan. Muốn đánh giá khách quan cần chọn ngưỡng bằng tập validation hoặc cross-validation.
- Hai lớp không cân bằng, vì thế đừng chỉ nhìn vào độ chính xác.
- Chỉ nạp tệp `.pkl` từ nguồn bạn tin tưởng.
