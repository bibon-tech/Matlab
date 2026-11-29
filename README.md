# NGHIÊN CỨU VÀ MÔ PHỎNG HỆ THỐNG PHÁT HIỆN, CẢNH BÁO TƯ THẾ GÙ LƯNG BẰNG MATLAB ỨNG DỤNG CHO THẮT LƯNG THÔNG MINH

> **Học viện Công nghệ Bưu chính Viễn thông – Cơ sở TP. Hồ Chí Minh (PTIT HCM)**
> **Khoa Kỹ thuật Điện tử 2** · **Lớp:** D26CQDT01-N · **Nhóm thực hiện:** Nhóm 4
> **Thành viên:** Mai Tấn Phát (NT), Võ Kiến Văn, Đoàn Gia Bảo, Phạm Ngô Gia Hạo, Huỳnh Tuấn Khoa, Trần Thanh Thiên An

---

## 📌 1. Giới thiệu đề tài

Thắt lưng chống gù dùng cảm biến quán tính 6 trục **MPU-6050** đặt ở lưng trên (đốt sống T1–T4) để đo góc cúi của thân trên. Vi điều khiển **STM32L031K6** đặt trong hộp ở thắt lưng chạy bộ lọc bù và logic cảnh báo. Khi người dùng gù lưng liên tục quá 3 giây, **mô-tơ rung** sẽ rung nhẹ để nhắc ngồi thẳng lại.

Kho mã này chứa phần **mô phỏng thuật toán trên MATLAB**: sinh dữ liệu cảm biến, lọc góc, phát hiện gù, đánh giá chỉ số và mô hình hoạt hình trực quan.

### Thông số kỹ thuật cốt lõi (đồng bộ giữa code và báo cáo)

| Thông số | Giá trị | Ghi chú |
|---|---|---|
| Tần số lấy mẫu | $F_s = 50$ Hz ($dt = 0.02$ s) | 60 s/kịch bản, $N = 3001$ mẫu |
| Bộ lọc bù | $\alpha = 0.95$ | Hằng số thời gian $\tau = \alpha\,dt/(1-\alpha) = 0.38$ s |
| Trục con quay dùng để tính góc | $g_y$ (Pitch, cúi gập thân trên) | |
| Hiệu chuẩn offset gia tốc kế | 25 mẫu đầu (0.5 s) khi ngồi thẳng 5° | Trừ sai lệch Zero-g (+50 mg trục X, +80 mg trục Z) |
| Ngưỡng gù | $\theta \ge 15^\circ$ (góc tuyệt đối) | Tương đương lệch 10° so với tư thế chuẩn 5° |
| Thời gian xác nhận | $t_{confirm} = 3.0$ s | Bỏ qua cử động cúi nhanh như nhặt đồ |
| Vùng trễ (Hysteresis) | 2.0° | Chỉ tắt rung khi góc giảm xuống dưới 13° |
| Khóa khi vận động | $\lvert \lVert\mathbf{a}\rVert - 1g \rvert > 0.25g$ | Không đếm thời gian gù khi đang đi lại hoặc rung lắc |

---

## 🧪 2. Bốn kịch bản mô phỏng

| Kịch bản | Quỹ đạo góc thật $\theta_{true}$ | Kết quả mong muốn |
|---|---|---|
| **K1** – Ngồi thẳng | $5 + 0.2\sin(2\pi\cdot0.1\,t)$ | Không rung |
| **K2** – Gù tiến triển | $5 + 15\,(1 - e^{-t/12})$, tăng từ 5° lên 20° | Góc thật chạm 15° ở giây **13.18**, rung đúng ở giây **≈ 16.2** |
| **K3** – Cúi nhặt đồ | 5° → 25° → 5° trong giây 10 → 13 | Vượt 15° chỉ **2.0 s** (giây 10.5 → 12.5), nhỏ hơn 3 s nên không rung |
| **K4** – Đi lại | $5 + 10\sin(2\pi t/8)$ cộng gia tốc bước chân $0.15\sin(4\pi t)$ | Không rung |

### Kết quả tham chiếu khi chạy `main_posture_corrector` với bộ CSV có sẵn (seed = 42)

| Kịch bản | RMSE (°) | MAE (°) | Độ nhạy (%) | FAR (%) | Rung lần đầu (s) |
|---|---|---|---|---|---|
| K1 | 0.053 | 0.042 | 100 | 0 | Không rung |
| K2 | 1.208 | 1.165 | 93.34 | 0 | 19.10 (đúng: 16.18) |
| K3 | 0.244 | 0.192 | 100 | 0 | Không rung |
| K4 | 2.084 | 1.752 | 100 | 0 | Không rung |

> Ở K2, hệ thống rung **trễ khoảng 2.9 s** so với thời điểm lý tưởng. Lý do là sau khi hiệu chuẩn, góc ước lượng vẫn thấp hơn góc thật khoảng 1° quanh 15°, vì offset của gia tốc kế làm sai lệch góc không đều theo từng góc nghiêng. Nhờ vậy hệ thống **không bao giờ rung sớm** (FAR = 0%).

---

## 📂 3. Cấu trúc thư mục

```text
├── 01_DeCuong/                 # Đề cương và các tài liệu DC02–DC08
├── 02_BaoCao/                  # Thuyết minh linh kiện, cảm biến, bộ nguồn (PDF + HTML)
├── 07_MATLAB/
│   ├── Code_MatLab/            # ⭐ MÃ NGUỒN CHÍNH – chạy trong thư mục này
│   │   ├── main_posture_corrector.m     # Chương trình chính: đánh giá 4 kịch bản và vẽ đồ thị 3 tầng
│   │   ├── gen_imu_data.m               # Hàm sinh dữ liệu MPU-6050 (nhiễu, offset, độ trôi theo datasheet)
│   │   ├── run_all_data_generation.m    # Script sinh lại 4 file CSV/MAT
│   │   ├── complementary_filter.m       # Bộ lọc bù và hiệu chuẩn offset gia tốc kế
│   │   ├── posture_alert_logic.m        # Logic cảnh báo: ngưỡng, xác nhận 3 s, hysteresis, khóa vận động
│   │   ├── evaluate_posture_system.m    # Tính RMSE, MAE, độ nhạy, FAR, thời điểm rung
│   │   ├── visualize_posture_3d.m       # Hoạt hình người và đai đeo theo thời gian thực cho từng kịch bản
│   │   ├── visualize_all_4_scenarios.m  # Hoạt hình 4 kịch bản cùng lúc trên lưới 2x2
│   │   └── IMU_K1_thap.csv … IMU_K4_thap.csv   # Dữ liệu 4 kịch bản (50 Hz, 60 s)
│   ├── MAT02_MophongdulieuIMU_DoanGiaBao_20261122/   # Bài nộp MAT02: code sinh dữ liệu, CSV/MAT/FIG, mô tả
│   ├── README_HuongDanChayCode.md       # Hướng dẫn chạy chi tiết
│   └── *.pdf                            # Sơ đồ khối và thuyết minh linh kiện
├── 08_Wokwi/                   # Mô phỏng phần cứng trên trình duyệt (diagram.json, sketch.ino)
└── README.md
```

---

## 🚀 4. Hướng dẫn chạy trên MATLAB

**Yêu cầu:** MATLAB R2019b trở lên (dùng `yline`, `detectImportOptions`) hoặc MATLAB Online. Không cần toolbox bổ sung.

1. Mở thư mục `07_MATLAB/Code_MatLab` làm **Current Folder** (hoặc upload toàn bộ file trong thư mục này lên [MATLAB Online](https://matlab.mathworks.com)).
2. *(Tùy chọn)* Sinh lại dữ liệu. Bộ CSV đã có sẵn nên có thể bỏ qua bước này:
   ```matlab
   run_all_data_generation
   ```
3. Chạy đánh giá thuật toán và vẽ đồ thị cho 4 kịch bản:
   ```matlab
   main_posture_corrector
   ```
4. Xem hoạt hình từng kịch bản (1 giây mô phỏng = 1 giây thực):
   ```matlab
   visualize_posture_3d('K1')   % Ngồi thẳng
   visualize_posture_3d('K2')   % Gù tiến triển → rung ở giây 16.2
   visualize_posture_3d('K3')   % Cúi nhặt đồ 3 s → không rung
   visualize_posture_3d('K4')   % Đi lại → khóa rung
   ```
5. Xem cả 4 kịch bản cùng lúc:
   ```matlab
   visualize_all_4_scenarios      % mặc định 20 s
   visualize_all_4_scenarios(30)  % chạy 30 s
   ```

> [!NOTE]
> Hai file `visualize_*` dùng **góc lý tưởng** $\theta_{true}$ (không có nhiễu cảm biến) để minh họa trực quan. Kịch bản K3 trong hoạt hình được dời sang giây 5 → 8 để không phải chờ lâu. Các chỉ số định lượng chỉ lấy từ `main_posture_corrector`, nơi dữ liệu đi qua đủ các bước: cảm biến có nhiễu → bộ lọc bù → logic cảnh báo.
