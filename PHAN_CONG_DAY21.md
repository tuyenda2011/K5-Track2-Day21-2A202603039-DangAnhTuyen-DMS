# Phân công Day 21 — Nhóm g01 (4 người)

Nhóm thống nhất: **2 người gán nhãn, 1 người QC, 1 người viết báo cáo**.
Điền tên thật hoặc mã thành viên vào bảng nội bộ; dùng mã thành viên trong bài nộp public.

| Thành viên | Người nhận | Vai trò | Khối lượng gán nhãn |
|---|---|---|---|
| A | … | Gán nhãn chính c1, c2 | 2 video + 8 ảnh |
| B | … | Gán c3 và gán độc lập c1 | 2 lượt video + 7 ảnh |
| C | … | Data engineer, reviewer, QC | Kiểm tra toàn bộ bài, phân xử bất đồng |
| D | … | Viết báo cáo, tổng hợp bài nộp | README, báo cáo và kiểm danh sách nộp |

## 1. Chuẩn bị chung

- Đọc [STUDENT_LAB.md §4](STUDENT_LAB.md#4-guideline-nhãn-schema-lab-v11) để thống nhất guideline trước khi gán.
- Dùng cùng gói `day21-g01-package.zip`, guideline `dms-lab-v1.1`.
- A/B dùng CVAT trên máy mình; C cần môi trường Python/toolkit và gói nhóm để gom, kiểm bài.
- A/B chạy `prepare`, `preflight --cvat on` đạt `0 FAIL` và `[PASS] CVAT auth` trước khi tạo task.
- Tạo task bằng CLI theo [STUDENT_LAB.md](STUDENT_LAB.md): chạy dry-run, đọc đúng danh sách rồi mới thực hiện với `--apply`.
- Các câu lệnh dưới đây chỉ mô tả công việc; file này không tạo task hoặc ghi lên CVAT.

## 2. Thành viên A — Gán c1 và c2

### Phạm vi

- Video `g01-c1.mp4`, `g01-c2.mp4`: mỗi clip 16 giây, 480 frame ở 30 fps.
- Ảnh tổng hợp: toàn bộ 3 ảnh `g01-c1_f*.png` và 3 ảnh `g01-c2_f*.png`.
- Ảnh thật: `g01-c1r_lapa_3955689260_0.jpg`, `g01-c2r_lapa_9241149237_0.jpg`.
- Dùng `create-tasks --clips c1` và `create-tasks --clips c2` cho task chính.

### Việc cần làm

1. Mỗi video có một rectangle track `face_state` cho tài xế; đặt `role=driver`, `driver_id=drv-g01`.
2. Gán đầy đủ state, event, `review_reason` và `can_review` theo guideline; dùng `unknown` khi không đủ bằng chứng.
3. Mỗi ảnh có một box `face` và 7 skeleton, đủ 50 ID, tất cả cùng group. Dùng đúng `face_uid` theo clip; ảnh LaPa dùng clip ID có đuôi `r`.
4. Xuất annotations-only lần đầu; tự kiểm phần mình rồi bàn giao cho C.
5. Nhận flag từ C, xem lại trên CVAT; sửa lỗi đã xác nhận, Save và xuất lượt mới vào `exports/after/`.
6. Gửi D ghi chú về ca khó và cách xử lý thực tế.

### Bàn giao

- **4 ZIP before + 4 ZIP after**: state và landmark của c1, c2.
- Ghi chú ca khó, lỗi đã sửa và bằng chứng clip/frame hoặc tên ảnh.
- Không cho B xem nhãn c1 trước khi cả hai hoàn thành bản gán độc lập.

## 3. Thành viên B — Gán c3 và gán độc lập c1

### Phạm vi

- Phần chính: video `g01-c3.mp4`, 3 ảnh `g01-c3_f*.png`, ảnh thật `g01-c3r_lapa_3499930831_0.jpg`.
- Phần độc lập: video c1 và **3 ảnh tổng hợp c1**; không gán lặp ảnh LaPa của c1.
- Dùng `create-tasks --clips c3` cho phần chính; `create-tasks --clips c1 --replica 2` cho phần độc lập.

### Việc cần làm

1. Gán c3 theo cùng quy tắc state/event/landmark như A.
2. Hoàn thành bản c1 độc lập, không xem hoặc trao đổi đáp án c1 của A trước khi xong.
3. Xuất c3 lần đầu, gửi C; nhận flag, sửa c3 trên CVAT và xuất lại.
4. Xuất riêng 2 task c1 có đuôi `-r2` làm overlap; giữ bản độc lập này để đo đồng thuận trước khi phân xử.
5. Sau khi C đo đồng thuận, giải thích các điểm bất đồng bằng bằng chứng; gửi D ghi chú ca khó.

### Bàn giao

- **2 ZIP before + 2 ZIP after** của c3.
- **2 ZIP overlap** của c1, tên task có đuôi `-r2`.
- Ghi chú ca khó và giải thích bất đồng sau khi hoàn tất độc lập.

## 4. Thành viên C — Gom dữ liệu, review và QC

### Gom và chạy kiểm tra

1. Nhận 4 ZIP từ A và 2 ZIP chính từ B, gom thành **6 ZIP** trong `exports/before/`.
2. Kiểm ZIP chỉ chứa nhãn. Nếu có tên thật/email trong metadata, làm sạch trên bản sao dùng để làm bài; giữ nguyên bản export gốc và nhãn. Dùng đúng bản đã làm sạch để sinh kết quả.
3. Chạy từ gốc repo:

```bash
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

4. Kiểm đủ 3 clip và 12 ảnh, không còn thông báo thiếu export trong bản gộp.

### Review và sửa

1. Xem từng flag cần xử lý; ghi **ít nhất 3 flag khác nhau** vào `qc/review_log.csv`.
2. Mỗi dòng có `status`, `decision`, `evidence_ref`; status dùng `confirmed`, `fixed`, `false_positive` hoặc `unresolved`.
3. Chuyển flag theo `clip_id` và frame/tên ảnh cho A/B mở trên CVAT máy mình. Link task của máy khác có thể không mở đúng trong báo cáo gộp.
4. A/B sửa trên CVAT; C nhận đủ **6 ZIP after**, rồi chạy:

```bash
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
```

5. Không sửa CSV chuẩn hóa để thay cho việc sửa nhãn trên CVAT. Giữ riêng các lượt export và kết quả.

### Đồng thuận và quyết định QC

```bash
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

- Đo trên phần chung: c1 và 3 ảnh tổng hợp c1. Ghi rõ đang so bản chính sau sửa với bản độc lập.
- Phân xử bất đồng cùng A/B; ghi quyết định và bằng chứng, giữ kết quả đo trước phân xử để báo cáo trung thực.
- Lập `qc/qc_input_before.yaml`, `qc/qc_input_after.yaml` từ số liệu đã xác nhận; dùng mẫu số riêng cho state frame, landmark point và event.

```bash
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
python -m dms_lab qc --form-template qc/qc_form.csv
```

- Điền đầy đủ phiếu QC: kết quả, bằng chứng, reviewer và thời điểm review; ghi `issue_id` khi có.
- Kết luận theo guideline: Hold khi thiếu điều kiện hoặc còn lỗi nghiêm trọng chưa phân xử; Rework khi vượt ngưỡng; Release khi mọi tầng ≤ 5% và đã review xong.
- Bàn giao D báo cáo before/after, review log, agreement, phiếu và kết luận QC; nêu rõ các vấn đề còn tồn tại.

## 5. Thành viên D — Báo cáo và tổng hợp bài nộp

D phụ trách viết và tổng hợp, không có phần gán nhãn bắt buộc trong cách chia này.

### Viết tài liệu

- `submission/README.md`: lệnh chạy lại thực tế; phiên bản CVAT, toolkit, guideline; bảng đóng góp đủ A/B/C/D.
- `submission/report.md` dài **1–2 trang**, gồm:
  - Phạm vi dữ liệu, cách chia việc và cách bảo đảm c1 được gán độc lập.
  - Các ca khó cụ thể và cách áp dụng guideline.
  - Số liệu trước/sau, có mẫu số theo từng tầng.
  - Kết quả đồng thuận, bất đồng và cách phân xử.
  - Quyết định Release/Hold/Rework, lý do và hạn chế còn lại.
- Chỉ ghi kết quả thực tế do A/B/C cung cấp; để rõ mục chưa làm, không tự điền số liệu giả định.

### Kiểm danh sách bàn giao

```text
submission/
├── README.md
├── report.md
├── manifest/
│   ├── clips.csv
│   └── frame_map.csv
├── exports/
│   ├── before/       # 6 ZIP
│   ├── after/        # 6 ZIP
│   └── overlap/      # 2 ZIP -r2
├── normalized/       # Toàn bộ đầu ra normalize của exports/after
└── qc/
    ├── before/       # issues.csv, summary.json, report.html
    ├── after/        # issues.csv, summary.json, report.html
    ├── review_log.csv
    ├── agreement.json
    ├── qc_form.csv
    └── qc_summary.json
```

- C cung cấp các đầu ra kỹ thuật; D đối chiếu [SUBMISSION.md](SUBMISSION.md) để gom đúng file.
- Không đưa ảnh/video, gói đề, `.env`, thông tin đăng nhập hoặc task ID lên repo public.
- Nhóm trưởng kiểm nội dung rồi commit/push, gắn tag `day21-submission` và nộp link fork public qua LMS.
- Hạn theo đề: **23:59 ngày làm lab, giờ Việt Nam**.

## 6. Thứ tự phối hợp

| Giai đoạn | A | B | C | D |
|---|---|---|---|---|
| Chuẩn bị | Setup, đọc guideline | Setup, đọc guideline | Setup toolkit, đọc quy tắc QC | Đọc yêu cầu nộp, lập dàn ý |
| Gán lần đầu | c1, c2 và 8 ảnh | c3 và 4 ảnh; c1 độc lập và 3 ảnh | Chuẩn bị quy trình nhận ZIP/review | Chuẩn bị README, thu phiên bản và đóng góp |
| Kiểm lần đầu | Gửi 4 ZIP | Gửi 2 ZIP chính và 2 ZIP overlap riêng | Gom 6 ZIP, normalize/check, review | Thu ghi chú ca khó |
| Sửa | Sửa c1/c2, xuất 4 ZIP mới | Sửa c3, xuất 2 ZIP mới | Theo dõi review, kiểm lại | Viết phần phương pháp và ca khó |
| QC cuối | Giải thích bất đồng | Giải thích bất đồng | Compare, phân xử, phiếu và kết luận QC | Hoàn thiện số liệu, hạn chế và gom bài |
| Nộp | Kiểm phần của mình | Kiểm phần của mình | Xác nhận số liệu kỹ thuật | Kiểm danh sách; phối hợp nhóm trưởng nộp |

Hai người gán có khối lượng lớn hơn phương án chia 4 người cùng gán; nhóm cần dành đủ thời gian cho cả vòng sửa và QC.

## 7. Điều kiện hoàn tất

- [ ] A/B hoàn thành 3 clip chính, 12 ảnh và bản c1 độc lập gồm video + 3 ảnh tổng hợp.
- [ ] Có đủ 6 ZIP before, 6 ZIP after, 2 ZIP overlap; ZIP annotations-only đã kiểm metadata.
- [ ] C chạy lại kết quả từ đúng ZIP bàn giao, kiểm coverage và ghi rõ blocker còn lại.
- [ ] Review log có ít nhất 3 flag khác nhau với quyết định và bằng chứng.
- [ ] Có agreement, phân xử bất đồng, phiếu QC và kết luận trước/sau.
- [ ] README, báo cáo 1–2 trang và bảng đóng góp đã hoàn thiện.
- [ ] Nhóm trưởng kiểm fork public, tag đúng commit và nộp LMS.
