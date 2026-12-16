# Xe dò line vận chuyển hàng theo màu

[English](README.md) · [Video gốc](https://github.com/daocongtai/STM32-Line-Following-Robot/releases/download/demo-v1/STM32-Robot-Demo.mp4) · [Thuyết minh](https://github.com/daocongtai/STM32-Line-Following-Robot/releases/download/demo-v1/STM32-Robot-Report.pdf) · [Dữ liệu 20 lượt chạy](trials.csv)

Đồ án Thiết kế hệ thống cơ điện tử, Trường Đại học Bách khoa – ĐHQG TP.HCM, tháng 5/2025. Nhóm có bốn thành viên. Đào Công Tài tham gia viết chương trình C để đọc cảm biến, truyền dữ liệu giữa hai bo mạch và điều khiển xe bám đường, rẽ hướng và giữ tốc độ bánh xe.

![Xe xuất phát ở góc phải phía dưới, nhận hàng, qua khúc cua rồi theo nhánh trên với hàng xanh hoặc nhánh giữa với hàng đỏ.](routes.svg)

## Đối chiếu video với chương trình

| Mốc trong video | Hình ảnh quan sát được |
| --- | --- |
| 00:18–00:24 | Người vận hành đặt khối đỏ lên xe tại điểm nhận hàng. |
| 00:36–00:54 | Xe đi qua chỗ rẽ, theo nhánh giữa rồi đến cuối đường. |
| 01:25–01:30 | Người vận hành đặt khối xanh lên xe. |
| 01:40–02:00 | Xe đi qua chỗ rẽ và theo nhánh trên đến điểm giao hàng. |

Video xác nhận xe đã đi hai nhánh khác nhau. Để xác nhận xe tự phân loại màu bằng phần mềm, cần tìm đúng phiên bản chương trình nạp vào xe khi quay hoặc đo lại tín hiệu cảm biến.

## Một chu kỳ điều khiển

1. **Lấy mẫu.** [Bo master](master.c) dùng ADC1 quét lần lượt kênh 4, 3, 2, 1, 0. DMA cập nhật mảng `adc_values`. Hàm `Cal_e2()` hiệu chỉnh riêng từng mắt TCRT5000 để tạo năm giá trị `y`.
2. **Nhận biết vạch.** Khi cả năm giá trị thô dưới 300, `Dung_xe()` đưa PA15 lên mức cao để yêu cầu dừng. Khi ba mắt giữa cùng vượt 1000 và chưa có cờ màu, chương trình yêu cầu dừng, gán cờ xanh và chờ 3 giây.
3. **Chọn nhánh.** Khi đủ điều kiện trong `Cal_e2()`, cờ xanh loại tạm `y[3]` và `y[4]`, còn cờ đỏ loại `y[0]` và `y[1]`. Biến đếm `u` tăng lần lượt 4 hoặc 8 cho tới 400. Thời gian thực tế phụ thuộc chu kỳ vòng lặp.
4. **Gửi sai lệch.** Master truyền chuỗi ASCII qua SPI1. [Bo slave](slave.c) tìm ký tự `#`, nhận đến ký tự xuống dòng và chuyển phần số bằng `atof()`.
5. **Điều khiển hai bánh.** `Cal_target_speed()` dùng điều khiển tỉ lệ P để đánh lái. Hai hàm `Control_loop_L()` và `Control_loop_R()` dùng PI cho tốc độ từng bánh. Trong hai file này không có thành phần đạo hàm D đang hoạt động.

### Công thức trong mã nguồn

```text
S = y[0] + y[1] + y[2] + y[3] + y[4]
x = 17 × (2 × (y[4] − y[0]) + y[3] − y[1]) / S
e2 = 1.08 × x − 0.7913
Δ = giới hạn (1.5 × e2) trong [−18, 18]
Tốc độ đặt trái = 40 + Δ
Tốc độ đặt phải = 40 − Δ
```

| Chuỗi SPI | Hiệu chỉnh | Đặt trái | Đặt phải |
| --- | ---: | ---: | ---: |
| `#0.00\n` | 0 | 40 | 40 |
| `#4.00\n` | 6 | 46 | 34 |
| `#-20.00\n` | −18 | 22 | 58 |

Đây là giá trị tính theo công thức. Tốc độ thực tế cần đo bằng encoder.

## Phần cứng cần đối chiếu trước khi chạy lại

| Khối | Theo thuyết minh trang 50 | Điểm cần kiểm tra |
| --- | --- | --- |
| Dò line | 5 TCRT5000 nối PA0–PA4 của master | Đối chiếu thứ tự mắt từ trái sang phải với thứ tự quét ADC. |
| Cảm biến màu | TCS3200, tín hiệu ra PA7 qua TIM3 CH2, chân điều khiển PB0, PB1, PB10, PB11 | Có cấu hình Input Capture nhưng chưa thấy lệnh bắt đầu đo, chọn bộ lọc, tính tần số hoặc đặt cờ đỏ từ phép đo. |
| Liên lạc | SPI1 dùng PA15, PB3, PB4, PB5 | Code dùng NSS phần mềm và PA15 làm tín hiệu dừng. Master còn cấu hình PB4 là ngõ ra. Cần kiểm tra remap và sơ đồ nối dây thực tế. |
| Phản hồi | Encoder trái TIM1, phải TIM2 trên slave | Kiểm tra chiều đếm và xử lý khi bộ đếm tràn. |
| Truyền động | TB6612FNG, PWM từ TIM3 trên slave | Kênh 2 cho bánh trái, kênh 1 cho bánh phải. Kiểm tra chiều quay trước khi đặt xe xuống đường chạy. |

## Kết quả thực nghiệm của nhóm

Bảng 7.1 trang 68 ghi nhận **18/20 lượt hoàn thành**, mỗi màu đạt 9/10. Lượt 7 và 16 không hoàn thành nên cột thời gian để trống. Tổng 755 giây chia cho 18 lượt thành công cho kết quả **41,94 giây/lượt**. Trang 69 nêu các yếu tố có thể ảnh hưởng như ánh sáng, sai số gia công và nếp gấp trên đường in. Bảng không xác định nguyên nhân cụ thể của từng lượt hỏng.

## Khôi phục dự án và kiểm thử

Hai file C là hai chương trình riêng cho hai STM32F103C8T6. Cần khôi phục hai dự án tương ứng, gồm cấu hình CubeMX hoặc tương đương, `main.h`, HAL/CMSIS, MSP, ngắt và DMA, mã khởi động và linker script. Chưa biên dịch hoặc chạy lại hai file trên phần cứng.

- [ ] Kiểm tra cấu hình SPI và PA15 trên cả hai bo. Thử ba chuỗi mẫu khi chưa cấp nguồn cho động cơ.
- [ ] Xử lý trường hợp tổng `S` gần 0 trước khi chia. Thử mất line và kiểm tra xe có dừng khi mất dữ liệu SPI. Hàm nhận hiện chờ vô hạn nên có thể làm chậm việc đọc PA15.
- [ ] Đo chu kỳ điều khiển thực. Công thức tốc độ giả định 10 ms, trong khi tích phân dùng `Ts = 0.05` giây và vòng lặp còn chờ SPI. Đồng bộ hai giá trị trước khi chỉnh hệ số PI.
- [ ] Đo tín hiệu TCS3200 với khối đỏ, khối xanh và khi không có hàng. Lưu mẫu dưới nhiều điều kiện sáng trước khi thay cờ xanh cố định bằng kết quả phân loại.
- [ ] Thử lại từng tuyến, ghi riêng màu dự đoán, nhánh thực tế, thời gian và kết quả để phân biệt lỗi nhận màu với lỗi bám đường.

Bản PDF gốc chứa họ tên và mã số sinh viên của nhóm. Giữ kho ở chế độ riêng tư. Bạn có thể tải video MP4 và báo cáo PDF ở mục **Assets** của [bản phát hành demo-v1](https://github.com/daocongtai/STM32-Line-Following-Robot/releases/tag/demo-v1). File ZIP mã nguồn của GitHub bao gồm code, hướng dẫn, sơ đồ đường chạy và bảng kết quả.
