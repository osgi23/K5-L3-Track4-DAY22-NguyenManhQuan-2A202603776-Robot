# Báo cáo Day 22 · Nhánh Robot · Nhận thức 3D

Họ tên: Nguyễn Mạnh Quân  ·  MSSV: 2A202603776  ·  Ngày: 08/12/2026

Số liệu lấy từ `results.json`, `results/*.csv` và `results/ground_choice.json`. Ghi số với 3–4 chữ số thập phân.

## 1. Depth và median scaling

| predictor `noisy` | AbsRel | RMSE (m) | δ1 | scale |
|---|---|---|---|---|
| none | 0.2000 | 1.1610 | 0.4993 | 1.0000 |
| median | 0.0419 | 0.2994 | 1.0000 | 1.2671 |

Sai số 3D sau căn chỉnh: `xyz_median_m` = 0.1503, `xyz_p95_m` = 0.6909 (predictor `noisy`). Robot sai tối đa bao nhiêu mét với 95 % điểm? Vì sao phải nhân median khi chấm, và vì sao số sau median scaling không phải là độ chính xác khi chạy thật?

Với 95 % điểm, robot sai tối đa **0.6909 m** (`xyz_p95_m`). Phải nhân median khi chấm vì ảnh đơn thiếu thông tin thang đo tuyệt đối nên dự đoán có thể lệch một hệ số tỉ lệ toàn cục (ở đây `noisy` bị lệch khoảng ×0.8, nên `scale ≈ 1.2671` đưa dự đoán về đúng mét để đo chất lượng hình học tương đối). Tuy nhiên, số sau median scaling **không phải là độ chính xác khi chạy thật** vì lúc chạy thực tế trên robot không có ground-truth dày để tính `median(gt) / median(pred)`; nếu dùng trực tiếp không có cảm biến đo khoảng cách phụ trợ, sai số thực tế vẫn là hàng `none` (AbsRel `0.2000`, `δ1 = 0.4993`).

## 2. Mô hình tương đối và điểm thưa

| predictor `relative` | AbsRel | δ1 |
|---|---|---|
| none | 0.7454 | 0.0000 |
| median | 0.1222 | 0.9434 |
| lsq_depth | 0.0786 | 0.9241 |
| lsq_disparity | 0.0397 | 1.0000 |

Vì sao `lsq_disparity` tốt hơn? Mô hình metric cần căn chỉnh thế nào?

Mô hình tương đối được huấn luyện với hàm mất mát bất biến tỉ lệ và độ dời trên **inverse depth (disparity)**, nên đầu ra chỉ đúng tới một phép biến đổi affine `s·pred + t ≈ 1/gt`. Phép nghịch đảo `1/(s·pred + t)` không thể biểu diễn bằng một phép affine tuyến tính trên depth (`α·depth + β`), nên cả `median` (chỉ nhân tỉ lệ) và `lsq_depth` (khớp tuyến tính trên depth) đều để lại sai số hệ thống, còn `lsq_disparity` đưa về đúng mô hình sinh dữ liệu nên đạt AbsRel `0.0397` và `δ1 = 1.0000`. Đối với **mô hình metric**, đầu ra đã có đơn vị mét nên cần báo cáo cả hàng `none` (dùng trực tiếp khi không có GT); nếu mô hình chỉ lệch hệ số tỉ lệ toàn cục thì `median scaling` là đủ, không cần khớp affine trên disparity.

**2b.** Căn chỉnh chỉ bằng điểm LiDAR thưa (`sparse_align`, predictor `relative`):

| căn bằng | % pixel | AbsRel | xyz_p95 (m) |
|---|---|---|---|
| gt_dense | 90.98 | 0.0397 | 0.6929 |
| sparse, mỗi 6 hàng | 7.54 | 0.0397 | 0.6933 |
| sparse, mỗi 12 hàng | 3.76 | 0.0398 | 0.6946 |
| sparse, mỗi 24 hàng | 1.88 | 0.0399 | 0.6944 |

Mật độ thấp nhất chấp nhận được? Vì sao kết luận có thể không giữ trên dữ liệu thật?

Trên dữ liệu giả lập này, ngay cả ở mật độ thấp nhất **1.88 %** (mỗi 24 hàng), AbsRel (`0.0399`) và `xyz_p95_m` (`0.6944 m`) vẫn gần như tương đương `gt_dense` (`0.0397` và `0.6929 m`), nên 1.88 % hoàn toàn chấp nhận được. Tuy nhiên, kết luận này **có thể không giữ trên dữ liệu thật** vì trong mô phỏng, nhiễu độc lập từng pixel và phân bố đều nên rất ít điểm cũng đủ ước lượng ổn định 2 tham số `s, t`; trên robot/LiDAR thật, điểm LiDAR tập trung ở vài đường quét ngang, có nhiễu tương quan theo bề mặt, sai số đồng bộ thời gian hoặc lệch ngoại tham số camera–LiDAR, và mô hình depth thật cũng có sai số phi tuyến theo vùng chứ không chỉ lệch một phép affine toàn cục.

## 3. Ngưỡng mặt đường

| threshold | ground_recall | object_points_lost | low_obstacle_points_lost |
|---|---|---|---|
| 0.1 | 0.9665 | 0.0270 | 0.2286 |
| 0.15 | 0.9883 | 0.0505 | 0.4390 |
| 0.2 | 0.9957 | 0.0759 | 0.5866 |
| 0.3 | 0.9999 | 0.1291 | 0.9798 |

Nhận xét đánh đổi. Ngưỡng nào chấp nhận được cho robot phải tránh vật thấp?

Khi tăng `threshold` từ `0.1` lên `0.3` m, `ground_recall` tăng từ `0.9665` lên `0.9999` (tách sạch mặt đường hơi cong/dốc hơn, giảm box giả trên mặt đường), nhưng đổi lại `object_points_lost` tăng từ `2.70%` lên `12.91%` và đặc biệt **`low_obstacle_points_lost` tăng vọt từ `22.86%` lên `97.98%`** (vì các chướng ngại thấp chỉ cao `0.2–0.35 m` bị nuốt vào mặt phẳng đường). Với robot cần tránh vật thấp, ngưỡng `0.3` là không an toàn; mức **`threshold = 0.15` m** (hoặc `0.10` m nếu ưu tiên an toàn tuyệt đối cho vật rất thấp) là chấp nhận được vì vẫn giữ `ground_recall = 0.9883`, mất ít điểm xe/người (`5.05%`) và giữ lại hơn một nửa số điểm của chướng ngại thấp (`low_obstacle_points_lost = 0.4390`).

## 4. DBSCAN và box

Số box mỗi khung so với số box nhãn. Khi nào DBSCAN gộp hoặc tách vật? `eps` nên đổi theo khoảng cách thế nào?

Ở cấu hình mặc định (`threshold = 0.15, eps = 0.6`), trung bình có **38.2 box/khung** so với **9.2 box nhãn/khung** (trên seed 5–9). Nguyên nhân là khung LiDAR chứa cột, tường và chướng ngại thấp không có trong nhãn (tất cả đều bị tính là false positive), đồng thời các vật lớn như bức tường bị tách thành nhiều cụm nhỏ khi điểm thưa.

* **DBSCAN gộp vật** khi `eps` quá lớn hoặc hai vật đứng gần nhau hơn `eps` (làm hai xe/người nối thành một box lớn).
* **DBSCAN tách vật** khi `eps` nhỏ hơn khoảng cách giữa các tia/điểm trên cùng một vật (ví dụ ở xa hoặc bị che khuất một phần, khiến một xe bị vỡ thành nhiều cụm nhỏ).
* **Đổi `eps` theo khoảng cách:** Mật độ điểm LiDAR giảm tỉ lệ nghịch với khoảng cách (khoảng cách giữa các tia tăng tuyến tính theo bán kính `r`). Do đó `eps` không nên cố định mà cần **tăng theo khoảng cách `r`** (ví dụ tỉ lệ với `r · Δθ`) để không làm vỡ vật ở xa trong khi vẫn tách được các vật đứng gần nhau ở cự ly gần.

## 5. Stereo và ảnh thật

| SGBM (chọn trên seed 0–4) | numDisparities | blockSize | độ phủ | AbsRel | xyz_p95 (m) |
|---|---|---|---|---|---|
| seed 5–9, có kết cấu | 32 | 7 | 0.8935 | 0.0428 | 0.6708 |
| seed 5–9, không kết cấu | 32 | 7 | 0.7721 | 0.2884 | 4.7306 |

| TUM | 1 % | 5 % | 10 % |
|---|---|---|---|
| nearest: RMSE / xyz_p95 | 0.1455 / 0.1416 | 0.0917 / 0.0537 | 0.0718 / 0.0329 |
| linear: RMSE / xyz_p95 | 0.1268 / 0.2621 | 0.0811 / 0.1179 | 0.0639 / 0.0718 |

Vì sao ảnh không kết cấu hỏng? Vì sao RMSE và p95 xếp hạng `nearest`/`linear` ngược nhau, và robot nên tin chỉ số nào?

* **Ảnh không kết cấu hỏng:** Stereo block matching (SGBM) tìm điểm tương ứng dọc theo hàng ngang dựa vào sự biến thiên cường độ sáng cục bộ trong cửa sổ `blockSize`. Trên bề mặt màu phẳng đồng nhất, mọi block trông giống hệt nhau nên thuật toán ghép sai hoặc loại bỏ điểm (làm độ phủ tụt từ `0.8935` xuống `0.7721` và `xyz_p95` vọt từ `0.6708 m` lên `4.7306 m`).
* **RMSE và `xyz_p95` xếp hạng ngược nhau trên TUM:** Nội suy `linear` làm mượt bề mặt liên tục nên giảm sai số trung bình bình phương (**RMSE thấp hơn** ở cả 3 mức `0.1268`, `0.0811`, `0.0639 m`). Tuy nhiên, tại **biên vật thể** (chỗ nhảy bậc giữa tiền cảnh và hậu cảnh), `linear` nội suy bắc cầu tạo ra các điểm "lơ lửng" ở khoảng không giữa hai vật, kéo đuôi sai số **`xyz_p95` tăng gấp đôi** so với `nearest` (`0.2621` vs `0.1416 m` ở 1 %; `0.0718` vs `0.0329 m` ở 10 %).
* **Robot nên tin `xyz_p95`:** Vì va chạm và lập kế hoạch tránh vật cản nhạy cảm với các điểm sai số lớn ở mép vật thể (đuôi phân phối), không thể dùng RMSE trung bình để che lấp các điểm ảo nằm giữa đường đi.

## 6. Đề xuất và rủi ro

| Thiết lập | threshold | eps | P | R | F1 | low lost |
|---|---|---|---|---|---|---|
| mặc định, seed 5–9 | 0.15 | 0.6 | 0.1937 | 0.8043 | 0.3122 | 0.4547 |
| chọn trên seed 0–4, báo trên seed 5–9 | 0.15 | 0.8 | 0.2164 | 0.8043 | 0.3410 | 0.4547 |

Lý do chọn, và một rủi ro khi chuyển sang dữ liệu thật.

* **Lý do chọn (`threshold = 0.15, eps = 0.8`):** Trên tập tuning (seed 0–4), cấu hình có F1 cao nhất là `threshold = 0.3, eps = 0.8` (`F1 = 0.5045`), nhưng lại làm mất tới `97.98%` điểm chướng ngại thấp (`low_obstacle_points_lost = 0.9798`) và `12.91%` điểm xe/người. Giữ `threshold = 0.15` bảo toàn được phần lớn điểm vật cản thấp (`low_obstacle_points_lost = 0.4390` trên tuning, `0.4547` trên held-out), đồng thời tăng `eps` lên `0.8` giúp giảm hiện tượng tách cụm ở xa, nâng F1 trên held-out từ `0.3122` lên `0.3410` và `mean_iou` từ `0.4851` lên `0.4955` mà không làm giảm recall (`0.8043`).
* **Rủi ro khi chuyển sang dữ liệu thật (KITTI / VinFast):** Đường thật có dốc, gồ ghề hoặc nhiều mặt phẳng cục bộ (lề đường, ngã tư) khiến một mặt phẳng RANSAC toàn cục dễ cắt nhầm phần dưới vật thể hoặc bỏ sót mặt đường cong; ngoài ra box thẳng trục (`yaw = 0`) của DBSCAN cho IoU thấp với xe xoay góc và không tách được các xe/người đi sát nhau.

## Dùng AI

Dùng AI hỗ trợ kiểm tra môi trường máy tính, triển khai các hàm TODO 1–9 theo đặc tả docstring, chạy kiểm thử và tổng hợp số liệu từ `results.json` vào báo cáo.
