# Báo cáo Day 13 — Nguyễn Việt Quân, 2A202603035


## 1. Kết luận trước
2A202603035, task `D13-2A202603035`,
10 frame của tôi:
  s01f18  sequence_01  ts=1616442599800  camera=7
  s01f43  sequence_01  ts=1616442624799  camera=7
  s02f18  sequence_02  ts=1616618411500  camera=7
  s02f54  sequence_02  ts=1616618449001  camera=7
  s03f19  sequence_03  ts=1616618341499  camera=7
  s03f52  sequence_03  ts=1616618375499  camera=7
  s04f06  sequence_04  ts=1616617916999  camera=7
  s04f30  sequence_04  ts=1616617941999  camera=7
  s05f14  sequence_05  ts=1616451356300  camera=7
  s05f29  sequence_05  ts=1616451384799  camera=7,
Window 10, Google Chrome, Phiên bản CVAT: 2.74.1;
MSSV bạn ngồi cạnh: 2A202603094,
Tổng cuboid là: 61,
Frame: 2 - 10 đều thấp hơn frame 1,
`selfcheck` 16 cờ trên tổng số 61 cuboid
Tự tin: hướng, class, kích thước.
yếu: đáy, vật xa.

Đổi góc nhìn (nhìn từ trên xuống, xoay, dời): Dùng chuột trái; 
Vẽ và chỉnh một cuboid (Shape, nháy đúp, Top/Side/Front): n để vẽ mới, shift+n để sửa, nháy đúp để đặt cuboid; 
Bật mũi tên hướng (Cuboid orientation) và xem cuboid trên ảnh camera (preview): tích bật Cuboid orientation, + để xem thêm ảnh camera.

## 2. Đọc frame (Bước 2)
Hai frame đọc kỹ: s01f18, s01f43. Ảnh: t1-s01f18-3d, t1-s01f18-top, t1-s01f43-3d, t1-s01f43-top.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f18 | Phía trước (−y) hướng về phía trước của xe; +x sang trái xe, +y ra sau xe | Tương đối phẳng, thấp hơn LiDAR khoảng 1,7 m | ~38–40 m | Car, Bus | 2 xe con phía sau | Mặt đường của đường ngược chiều |
| s01f43 | Phía trước (−y) hướng về phía trước của xe; +x sang trái xe, +y ra sau xe | Tương đối phẳng, thấp hơn LiDAR khoảng 1,7 m | ~38-40 m | Car, Cyclist | 1 xe con bên trái, 1 xe con phía sau | Các xe bị khuất sau 2 xe con chắn phía trước |

- 3 điều chỉ camera cho biết: màu sắc xe/áo, loại xe chi tiết (taxi/buýt/bán tải) và phân biệt đầu–đuôi xe rõ ràng, trạng thái đèn tín hiệu/biển báo.
- 3 điều chỉ LiDAR cho biết: khoảng cách chính xác tới tâm LiDAR (m), kích thước 3D thực (dài, rộng, cao theo mét), độ cao tương đối so với mặt đường (`z`).

Tám frame lướt:

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s02f18, s02f54, s03f19, s03f52, s04f06, s04f30, s05f14, s05f29 | cạnh trên của ảnh cam01 và cam03 | có ảnh có point cloud ở dưới mặt đất |

## 3. Ba cuboid có hướng dẫn (Bước 3)
Ảnh: t2-a-car, t2-b-bus-truck, t2-c-ped-cyclist.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f18, idx 1 | Car | Đúng (chỉ đầu xe) | Đúng | Đã kiểm | l=4,359 m; w=1,927 m; h=1,523 m |
| (b) xe buýt hoặc xe tải | s01f18, idx 2 | Bus | Đúng (chỉ đầu xe) | Đúng  | Đã kiểm | l=14,990 m; w=3,200 m; h=3,384 m (l, w hơi lớn hơn xe buýt thường) |
| (c) người đi bộ hoặc xe hai bánh | s01f43, idx 1 | Cyclist | Đúng (theo hướng đi) | Đúng | Đã kiểm | l=1,703 m; w=0,725 m; h=1,786 m |

- Vật bỏ qua vì không đủ cơ sở: Không có.

## 4. Bốn hiện tượng chất lượng (Bước 4)
| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s05f29 / t4-1-bong-che | Giả thuyết: Cây chắn tia LiDAR | Phía sau vật chắn tạo vùng trống không có điểm | Bật occluded, cuboid bao cả phần suy luận được |
| 2. Thưa ở xa | s01f18 / t4-2-thua-o-xa | Giả thuyết: mật độ tia LiDAR phân kỳ theo khoảng cách | Xe ở xa (~30–50 m) chỉ còn vài chục điểm rời rạc | Vẽ nếu thấy ≥15–20% thể tích, không đủ cơ sở thì bỏ qua (`LOW_VISIBILITY`) |
| 3. Phản xạ thấp / ít điểm bất thường | s04f06 / t4-3-phan-xa-thap | Giả thuyết: Đứng quá gần xe LiDAR | Vật ở gần nhưng ít điểm hơn hẳn các xe cùng khoảng cách | Không nới hộp theo cảm tính, đối chiếu camera để giữ kích thước hợp lý |
| 4. Điểm lạ | s01f18 / t4-4-diem-la | Giả thuyết: nhiễu đa phản xạ hoặc phản xạ mặt đường/bụi | Cụm điểm lẻ loi lơ lửng hoặc chìm dưới mặt đường | Không gán thành vật |

## 5. Số từ cuboid của tôi (Bước 5)
Lấy từ `submission/D13-2A202603035-bangA.csv` và `submission/D13-2A202603035-tukiem.csv` (tổng 61 cuboid, 14 cuboid bị cờ).

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy = z − h/2 (m) | dist_m (m) | r = √(x²+y²+z²) (m) | yaw_deg (°) | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| s01f18, 1, Car | −0,998 | 1,523 | −1,759 | 6,51 | 6,58 | 268,6 | Chạm đường |
| s01f18, 2, Bus | −0,185 | 3,384 | −1,877 | 28,65 | 28,66 | 270,8 | Chạm đường |
| s01f43, 1, Cyclist | −0,403 | 1,786 | −1,296 | 9,49 | 9,49 | 271,0 | chạm đường |

- **(a) Gần nhất & xa nhất**: Gần nhất là s04f06, idx 1 (Car) với dist_m = 3,65 m, r = 3,73 m. Xa nhất là s01f18, idx 8 (Car) với dist_m = 37,80 m, r = 37,82 m.
- **(b) Kích thước so với bảng 4.3**:
  - Người đi bộ s02f18, idx 5 (Pedestrian): l = 0,941 m, w = 0,719 m, h = 1,473 m (l hơi vượt ngưỡng 0,9 m và h hơi thấp hơn 1,50 m một chút do tư thế bước đi).
  - Xe con s01f18, idx 1 (Car): l = 4,359 m, w = 1,927 m, h = 1,523 m (đều hợp lý trong khoảng Car; w nhỉnh hơn 1,90 m nhẹ do tính cả gương).
- **(c) `yaw_deg`**: Xe cùng chiều phía trước (s01f18, idx 1) là 268,6° (gần 270°); xe ngược chiều (s01f18, idx 5) là 89,9° (gần 90°).

Mật độ theo khoảng cách (4 cuboid Car ở các dist_m khác nhau):

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (`points_in`) |
|---|---|---|
| s04f06, 1, Car | 3,65 | 6926 |
| s02f54, 1, Car | 10,38 | 1120 |
| s05f14, 2, Car | 15,29 | 883 |
| s01f18, 8, Car | 37,80 | 49 |

- **Quy luật**: Khi khoảng cách tăng gấp ~3,6 lần (từ 10,38 m lên 37,80 m), số điểm giảm còn khoảng 4,4% (từ 1120 xuống 49 điểm), khớp với xu hướng giảm nhanh trên đường cong bài giảng (~1968 điểm ở 0–10 m, ~718 ở 10–20 m, ~214 ở 20–30 m, ~72 ở 30–40 m).
- **Tự kiểm**:
  - Hai cuboid đã sửa sau `preview`/`selfcheck`: s01f18, idx 2, sửa width của Bus. s05f14, idx 1, sửa lại kích thước của cuboid Car
  - Các cảnh báo giữ nguyên: còn lại giữ nguyên vì theo quan sát vẫn khớp với vật thể
- **Đổi kiểm**: 2A202603094. Lấy 3 tọa x, y, z để tìm cuboid để so sánh và có sửa kích thước của một số cuboid.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc
- **(a) Ý nghĩa nhãn 3D**: Nhãn 3D đo bằng mét giúp mô hình tự lái biết chính xác vị trí, kích thước thật và khoảng cách vật cản trong không gian 3D (không bị biến dạng phối cảnh như pixel trên ảnh 2D). Vật thưa điểm cần quy tắc riêng để tránh việc gán nhãn đoán mò làm nhiễu dữ liệu huấn luyện hoặc bỏ sót vật thể có thật.
- **(b) Dùng AI**:
  - Công cụ: Antigravity (Gemini).
  - Câu hỏi chính: Tóm tắt quy trình lab, giải thích hệ tọa độ VF.
  - Cách dùng kết quả: Đối chiếu bước làm việc, tự kiểm tra quy tắc và hoàn thiện cấu trúc báo cáo.
- **(c) Điều còn chưa chắc**: 
