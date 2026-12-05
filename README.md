# MHTK-BTL: AS3179 Mô hình thống kê, Bài 11 + Bài 12

Kiểm chứng lý thuyết chuỗi thời gian (ARMA, ARIMA, dự báo) bằng Python trên 6 bộ dữ liệu.

## Cấu trúc
- `data/raw/`: dữ liệu gốc từ gói `datasets` của R (LakeHuron, lynx, EuStockMarkets, Nile, AirPassengers)
- `data/processed/`: dữ liệu sau tiền xử lý, dùng cho mọi notebook
- `notebooks/`:
  - `00_tien_xu_ly.ipynb`: tạo `data/processed/` từ `data/raw/`; thống kê mô tả (mục 3.3) và Hình 1 của báo cáo
  - `11.1-11.4.ipynb`, `11.5-11.8.ipynb`: Bài 11 (Huron, Lynx, suất sinh lợi DAX)
  - `12.1-12.4.ipynb`, `12.5-12.7.ipynb`: Bài 12 (Nile, AirPassengers, log giá DAX)

## Cách chạy lại
1. Python 3.13 (đã kiểm tra), cài thư viện: `pip install -r requirements.txt jupyter`
2. Mở thư mục `notebooks/` và chạy lần lượt (Run All) theo thứ tự trên. Các notebook độc lập với nhau, chỉ cần `data/processed/` (đã có sẵn trong repo; `00_tien_xu_ly.ipynb` tạo lại được).
3. Mọi mô phỏng đặt seed 3179. Toàn bộ 5 notebook chạy trong khoảng 2 phút.

## Nơi lưu hình và kết quả (tạo ra khi chạy)
- `results/00_tien_xu_ly/`: Hình 1
- `notebooks/hinh_TuanAnh/`: 11.1–11.4
- `notebooks/hinh_Ngan/`: 11.5–11.8
- `notebooks/ket_qua_Nhu/`: 12.1–12.4
- `results/12.5-12.7/`: 12.5–12.7

Ước lượng ở 12.5–12.7 dùng BFGS và có thể phát `ConvergenceWarning`; số lần cảnh báo có thể khác nhau giữa các máy, các ước lượng đã được đối chiếu với Nelder–Mead và Powell.
