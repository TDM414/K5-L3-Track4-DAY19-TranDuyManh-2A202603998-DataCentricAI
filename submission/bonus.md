# Báo cáo Bonus — Day 19

## 1. Mô hình C (D19-v1 + đêm giả) so với A và B

| Mô hình | mAP50_tat_ca | mAP50_toi | recall_toi | recall_nguoi_toi |
|---|---:|---:|---:|---:|
| A · D19-v1 | 0.297 | 0.296 | 0.334 | 0.294 |
| B · D19-v2 | 0.304 | 0.313 | 0.347 | 0.299 |
| C · v1 + đêm giả | 0.293 | 0.300 | 0.343 | 0.303 |

**Nhận xét:** `lam_toi` chỉ giảm sáng đồng đều bằng gamma, ám xanh và thêm nhiễu Gaussian, giúp mô hình thích nghi phần nào với mức sáng thấp nhưng **không thay thế được đêm thật**: ảnh đêm thực tế có nguồn sáng cục bộ (đèn đường, đèn pha xe), vùng chói loá, bóng đổ gắt và mất chi tiết cảm biến ở vùng tối sâu mà phép biến đổi tổng hợp không tái tạo được.

## 2. Bài tập về nhà #2 — Hàng chờ không phụ thuộc hộp dự đoán

Thay tín hiệu `bat_dinh` bằng độ sáng khung (`SANG_KHUNG` tăng dần, trần 4 khung/phiên) ở cùng ngân sách `27` suất:

| Chính sách | Số khung | Số phiên | Khung thuộc phiên tối | Phiên tối | Không đề xuất người | Max khung/phiên |
|---|---:|---:|---:|---:|---:|---:|
| H (chỉ bất định) | 27 | 11 | 6 | 3 | 0 | 4 |
| K (kết hợp) | 27 | 13 | 8 | 4 | 1 | 4 |
| Độ sáng (không dự đoán) | 27 | 8 | 27 | 8 | 13 | 4 |

**Nhận xét:** Hàng chờ theo độ sáng tối đa hoá được độ phủ phiên tối và khung tối mà không cần chạy suy luận M0 trước, nhưng đánh đổi bằng việc bỏ qua các khung có độ bất định cao ở lát sáng và không phân biệt được khung tối rỗng với khung tối có nhiều người.