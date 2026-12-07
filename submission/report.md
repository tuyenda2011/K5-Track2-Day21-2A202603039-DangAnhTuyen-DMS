# BÁO CÁO DAY 21 – DRIVER MONITORING SYSTEM (DMS)

**Nhóm:** g01  
**Guideline:** `dms-lab-v1.1`

## 1. Mục tiêu và quy trình thực hiện

Bài lab xây dựng và kiểm soát chất lượng dữ liệu gán nhãn cho hệ thống giám sát tài xế (DMS). Nhóm thực hiện trên 3 clip `g01-c1`, `g01-c2`, `g01-c3` (16 giây/clip, 30 fps), tương ứng 1.440 frame state, cùng 12 ảnh khuôn mặt (9 ảnh tổng hợp và 3 ảnh thật LaPa), tổng cộng 600 landmark thuộc 7 cụm.

Nhóm gán trạng thái mắt, miệng, đầu, hướng nhìn và các sự kiện `eyes_closed`, `yawn`, `phone` trên CVAT; đồng thời gán 50 landmark cho mỗi khuôn mặt. Sau khi xuất bản before, nhóm chuẩn hóa dữ liệu, chạy kiểm tra tự động, review các flag và đối chiếu trực tiếp với ảnh/video. Các lỗi được xác nhận được sửa trên CVAT và kiểm tra lại qua bản export after. Clip c1 và 3 ảnh tổng hợp tương ứng được gán độc lập để đo đồng thuận. Nhóm áp dụng guideline v1.1, không sử dụng gold để đánh giá.

## 2. Các trường hợp khó và cách phân xử

| Trường hợp | Quyết định và lý do |
|---|---|
| c1, frame 468–479: nhắm mắt ở cuối clip | Chỉ quan sát được 12 frame, thấp hơn ngưỡng 16 frame của `eyes_closed` ở 30 fps. Do clip kết thúc giữa sự kiện, giữ `pending` với `review_reason=partial_event`, không tính là sự kiện dương tính đã xác nhận. Flag `EVENT_DURATION` được review và phân loại `false_positive` (không phải lỗi nhãn). |
| Ảnh LaPa `g01-c2r_lapa_9241149237_0.jpg` | Kính râm che kín mắt và lông mày. Hai cụm lông mày thiếu `visibility_reason` được bổ sung lý do `sunglasses`. Hai cụm mắt không đủ căn cứ ước lượng vị trí được chuyển sang `outside` kèm lý do. Không cố đặt tọa độ khi không có bằng chứng. Bốn flag `VISIBILITY_MIN` được xác định không phải lỗi nhãn khi tình trạng che khuất là hợp lệ. |
| c3, frame 14–29: mắt chuyển trạng thái | Frame 14 mắt hé, frame 15–29 mắt nhắm (15 frame = 0,5 giây). Sửa nhãn state theo từng frame, không xác nhận sự kiện nhắm mắt kéo dài vì guideline yêu cầu > 0,5 giây. |
| c3, frame 70–99 và 349–380: khẩu trang | Miệng bị che nên gán `mouth=occluded`, `yawn_event=unknown` khi không đủ bằng chứng; từ frame 100 ở đoạn đầu có thể quan sát miệng trở lại. Tại ảnh frame 95, sửa trạng thái và lý do che khuất cho landmark mũi ID 12–13. |
| c3, frame 164–177 và 217–246: tay/kính râm che mắt | Sửa trạng thái mắt và các trường liên quan theo bằng chứng từng frame; không suy đoán hướng nhìn hoặc xác nhận sự kiện khi không quan sát được. Từ frame 247 có thể nhìn thấy mắt trở lại. |

`review_log.csv` ghi 15 mục review (10 `fixed`, 5 `false_positive`), bao gồm cả flag tự động và lỗi phát hiện thủ công. `corrections.csv` ghi 674 dòng thay đổi thuộc tính/điểm của c3 đã được xác minh bằng export CVAT vòng 3; đây không phải 674 frame lỗi riêng biệt.

## 3. Kết quả kiểm tra trước và sau khi sửa

| Chỉ số kiểm tra tự động | Before | After |
|---|---:|---:|
| Frame state được kiểm tra | 1.440 | 1.440 |
| Ảnh / điểm landmark | 12 / 600 | 12 / 600 |
| Tổng sự kiện (confirmed / pending) | 4 (3 / 1) | 4 (3 / 1) |
| Tổng flag | 7 | 1 |
| `EVENT_DURATION` | 1 | 1 |
| `OUTSIDE_REASON` | 2 | 0 |
| `VISIBILITY_MIN` | 4 | 0 |
| Blocker / error tự động | 0 / 0 | 0 / 0 |
| Frame có ít nhất một trường state unknown | 111 | 128 |

Số flag giảm 85,71% (6/7). Việc số frame có `unknown` tăng phản ánh việc sửa các trường thiếu bằng chứng; không mặc định coi `unknown` là lỗi. Flag còn lại thuộc đoạn sự kiện bị cắt ở cuối c1, đã được phân xử. Kiểm tra tự động không thay thế review thủ công.

## 4. Độ đồng thuận giữa hai bản gán nhãn

Kết quả `compare --intersect` trên c1, so sánh bản đã review với bản overlap độc lập:

| Trường state | Agreement | Macro-F1 |
|---|---:|---:|
| eye_left | 95,63% | 84,51% |
| eye_right | 96,67% | 87,37% |
| eye | 96,82% | 89,05% |
| mouth | 91,88% | 65,16% |
| head | 100% | 100% |
| gaze | 100% | 100% |

Có 107/480 frame khác nhau ở ít nhất một trường (22,29%). Bất đồng đáng chú ý là 39 frame `mouth=talk` ở bản tham chiếu được gán `closed` ở bản overlap; F1 của lớp talk bằng 0. Cần thống nhất cách nhận diện chuyển động miệng khi nói qua cả đoạn video. Agreement của gaze chỉ tính trên 433 frame hợp lệ, loại 47 frame reference unknown.

Về event, hai bản khớp 2 sự kiện `eyes_closed` (TP=2, FP=0, FN=0; F1=100%); temporal IoU mỗi sự kiện là 88,24%, biên đầu/cuối lệch 1 frame, trong dung sai 3 frame. Một event pending ở mỗi bản được loại khỏi phép đo. Landmark có 110/150 điểm trong dung sai (73,33%), 40 điểm sai lệch tọa độ (26,67%), không thiếu điểm hoặc sai trạng thái; NME = 0,01574 (1,57%). Các điểm cần đối chiếu kỹ hơn về vị trí và quy tắc chia điểm. Đây là độ đồng thuận, không phải accuracy so với gold.

## 5. Quyết định QC và hạn chế

| Tầng QC | Mẫu số | Lỗi before | Tỷ lệ before | Lỗi after | Tỷ lệ after |
|---|---:|---:|---:|---:|---:|
| A – Frame state được review | 459 | 137 | 29,85% | 0 | 0% |
| A – Điểm landmark chọn review | 178 | 28 | 15,73% | 0 | 0% |
| B – Event dương tính hoàn chỉnh được review | 3 | 0 | 0% | 0 | 0% |

**Before: Rework (batch)** vì hai tầng có tỷ lệ lỗi vượt 10%. **After: Release** vì cả ba tầng có tỷ lệ lỗi xác nhận không vượt 5%, review đã hoàn thành và không còn vấn đề nghiêm trọng/hệ thống chưa xử lý theo `qc_summary.json`. Phiếu QC có 53 mục pass và 1 mục n/a. Đoạn pending cuối c1 không được tính vào mẫu event dương tính hoàn chỉnh.

Hạn chế: review thủ công dựa trên mẫu 459/1.440 frame và 178/600 điểm, không đại diện chắc chắn cho toàn bộ dữ liệu; overlap chỉ gồm c1 và 3 ảnh tổng hợp. Số event ít, video ngắn và chủ yếu là dữ liệu tổng hợp. Một số lớp hiếm hoặc bị che khuất vẫn khó phân biệt. Không có gold để đo accuracy, vì vậy Release chỉ áp dụng cho phạm vi QC đã kiểm tra, không phải chứng nhận chất lượng sản phẩm hoặc Euro NCAP.

**Tài liệu đối chiếu:** `STUDENT_LAB.md` (mục 4, 5, 7), `SUBMISSION.md`; `qc/before/summary.json`, `qc/after/summary.json`, `qc/agreement.json`, `qc/review_log.csv`, `qc/corrections.csv`, `qc/review_scope.json`, `qc/qc_form.csv`, `qc/qc_summary.json`.
