# MHTK-BTL: AS3179 Mô hình thống kê, Bài 11 + Bài 12

Kiểm chứng lý thuyết chuỗi thời gian (ARMA, ARIMA, dự báo) bằng Python trên 6 bộ dữ liệu.

## Cấu trúc
- `data/raw/`: dữ liệu gốc (LakeHuron, lynx, EuStockMarkets, Nile, AirPassengers)
- `data/processed/`: dữ liệu đã xử lý cho từng bài
- `notebooks/`: notebook kiểm chứng theo mục (11.1–11.8, 12.1–12.7)

## Nguồn dữ liệu
Các bộ dữ liệu mẫu của R (gói `datasets`).

## Cách chạy lại
1. Cài thư viện: `pip install -r requirements.txt`
2. Mở thư mục `notebooks/`, chạy lần lượt (Run All):
   - `00_tien_xu_ly.ipynb`: tạo `data/processed/` từ `data/raw/`
   - `11.1-11.4.ipynb`, `11.5-11.8.ipynb`: Bài 11
   - `12.1-12.4.ipynb`, `12.5-12.7.ipynb`: Bài 12
3. Mọi mô phỏng đặt seed 3179. Hình và kết quả của từng phần được lưu trong thư mục con của `notebooks/` và trong `results/`.
