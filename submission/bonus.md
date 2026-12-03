# Báo cáo Bonus — Lab Day 19

## ⭐ So sánh mô hình C (`D19-v1` + "đêm giả") với A và B trên lát tối

Thí nghiệm bổ sung `RUN_C = True` lấy 27 khung ban ngày từ `TAP_V1["train"]` (bằng đúng số khung pool đã gửi ở `B`), áp dụng hàm `lam_toi()` (gamma 2.2, hệ số 0.45, tăng kênh B × 1.25, thêm nhiễu Gaussian) với nhãn gốc giữ nguyên và nguồn `aug` có khung cha, rồi huấn luyện mô hình **C** cùng cấu hình (`yolo26n.pt`, 15 epoch, `imgsz=640`, `seed=0`).

### Kết quả đo trên cùng tập test niêm phong (`TEST_SHA = f3abfce9...`)

| Mô hình | `mAP50_tat_ca` | `mAP50_toi` | `recall_toi` | `recall_nguoi_toi` |
|---|---:|---:|---:|---:|
| **A · D19-v1** | 0.322 | 0.310 | 0.337 | 0.270 |
| **B · D19-v2** (+27 khung pool thật) | **0.323** | **0.320** | **0.345** | **0.281** |
| **C · v1 + đêm giả** (+27 khung `lam_toi`) | 0.320 | 0.312 | 0.339 | 0.276 |

### Nhận xét: Vì sao "đêm giả" không thay thế hoàn toàn được đêm thật?

1. **Cải thiện hạn chế và thua dữ liệu thật:** So với A, C chỉ tăng nhẹ `recall_nguoi_toi` (+0.006, từ 0.270 lên 0.276) và `mAP50_toi` (+0.002), trong khi `mAP50_tat_ca` giảm nhẹ (-0.002). C thua **B** trên cả 4 chỉ số, đặc biệt `mAP50_toi` (0.312 vs 0.320) và `recall_nguoi_toi` (0.276 vs 0.281).
2. **Khác biệt vật lý ánh sáng:** `lam_toi()` chỉ biến đổi độ sáng toàn cục, ám xanh đều và cộng nhiễu Gaussian đồng nhất, nên vật thể và nền vẫn giữ tương phản ban ngày. Ảnh đêm thật (như các ảnh test lát tối) có vùng tối sâu mất chi tiết xen kẽ nguồn sáng cục bộ mạnh (đèn đường, đèn pha xe, lóa sáng, bóng đổ dài) — những đặc trưng mà phép làm tối nhân tạo không tái tạo được.
3. **Kết luận:** Dữ liệu tổng hợp (`lam_toi`) có thể hỗ trợ phần nào khi thiếu ảnh tối, nhưng không thay thế được việc thu thập và gán nhãn các phiên ban đêm thật từ hiện trường.
