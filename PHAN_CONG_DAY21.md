# Phân công Day 21 — Nhóm g01 (4 người)

Nhóm thống nhất: **2 người gán nhãn, 1 người QC, 1 người viết báo cáo**.
**Nhóm trưởng:** Đặng Anh Tuyền — `2A202603039` (thành viên C).

| Thành viên | Người nhận | Vai trò | Khối lượng gán nhãn |
|---|---|---|---|
| A | Nguyễn Cao Ngọc Đức — `2A202603178` | Gán nhãn chính c1, c2 | 2 video + 8 ảnh |
| B | Trần Thọ Lâm — `2A202603025` | Gán c3; tự gán thêm c1 để so sánh với A | 2 video (c3 và c1) + 7 ảnh |
| C | Đặng Anh Tuyền — `2A202603039` | Nhóm trưởng; data engineer, reviewer, QC | Kiểm tra toàn bộ bài, phân xử bất đồng |
| D | Lê Trung Tá — `2A202603213` | Viết báo cáo, tổng hợp bài nộp | README, báo cáo và kiểm danh sách nộp |

## 1. Chuẩn bị chung

- Đọc [STUDENT_LAB.md §4](STUDENT_LAB.md#4-guideline-nhãn-schema-lab-v11) để thống nhất guideline trước khi gán.
- Dùng cùng gói `day21-g01-package.zip`, guideline `dms-lab-v1.1`.
- A/B dùng CVAT trên máy mình; C cần môi trường Python/toolkit và gói nhóm để gom, kiểm bài.
- A/B chạy `prepare`, `preflight --cvat on` đạt `0 FAIL` và `[PASS] CVAT auth` trước khi tạo task.
- Tạo task bằng CLI theo [STUDENT_LAB.md](STUDENT_LAB.md): chạy dry-run, đọc đúng danh sách rồi mới thực hiện với `--apply`.
- Các câu lệnh dưới đây chỉ mô tả công việc; file này không tạo task hoặc ghi lên CVAT.

## 2. Thành viên A — Gán c1 và c2

**A phụ trách phần chính của cả c1 và c2. Tổng cộng: 2 video + 8 ảnh (6 ảnh tổng hợp + 2 ảnh thật LaPa).**

Video nằm trong `data/prepared/`; ảnh nằm trong `data/prepared/anchors/`. Mỗi video dài 16 giây, 480 frame ở 30 fps.

### Phần 1 — Gán c1

| Dữ liệu | File cần làm | Cần gán gì? |
|---|---|---|
| 1 video | `g01-c1.mp4` | Box track mặt tài xế, trạng thái mắt/miệng/đầu/hướng nhìn và các sự kiện theo guideline |
| Ảnh tổng hợp 1 | `g01-c1_f00024.png` | 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |
| Ảnh tổng hợp 2 | `g01-c1_f00143.png` | Như trên |
| Ảnh tổng hợp 3 | `g01-c1_f00292.png` | Như trên |
| Ảnh thật LaPa | `g01-c1r_lapa_3955689260_0.jpg` | Gán mặt được chỉ định trong hướng dẫn nhóm: 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |

1. Tạo task cho c1 theo hướng dẫn `create-tasks --clips c1` (dry-run trước). Có **2 task chính**: một task video và một task landmark chứa 4 ảnh. A dùng bản chính, không dùng `--replica 2`.
2. Tự gán đầy đủ video và 4 ảnh; Save nhãn trên CVAT.
3. Export **2 ZIP annotations-only** lần đầu, gửi C để gom vào `exports/before/`.
4. Nhận danh sách lỗi từ C, xem lại bằng chứng, sửa lỗi đã xác nhận trên CVAT và Save.
5. Export lại **2 ZIP mới**, gửi C để gom vào `exports/after/`. Giữ cả bản trước sửa và sau sửa.

**C1 được cả A và B gán riêng để đo đồng thuận.** A không xem hoặc trao đổi đáp án c1 của B, và không cho B xem nhãn c1 của mình trước khi cả hai hoàn thành. B chỉ gán lại video và 3 ảnh tổng hợp c1; **ảnh LaPa c1 do A phụ trách**.

### Phần 2 — Gán c2

| Dữ liệu | File cần làm | Cần gán gì? |
|---|---|---|
| 1 video | `g01-c2.mp4` | Box track mặt tài xế, các state và event đầy đủ như khi gán c1 |
| Ảnh tổng hợp 1 | `g01-c2_f00057.png` | 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |
| Ảnh tổng hợp 2 | `g01-c2_f00179.png` | Như trên |
| Ảnh tổng hợp 3 | `g01-c2_f00274.png` | Như trên |
| Ảnh thật LaPa | `g01-c2r_lapa_9241149237_0.jpg` | Gán mặt được chỉ định trong hướng dẫn nhóm: 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |

1. Tạo task cho c2 theo hướng dẫn `create-tasks --clips c2` (dry-run trước). Có **2 task chính**: một task video và một task landmark chứa 4 ảnh.
2. Gán đầy đủ video và 4 ảnh; Save rồi export **2 ZIP annotations-only** lần đầu, gửi C để gom vào `exports/before/`.
3. Nhận lỗi từ C, xem lại, sửa lỗi đã xác nhận trên CVAT và Save.
4. Export lại **2 ZIP mới**, gửi C để gom vào `exports/after/`. Không ghi đè bản trước sửa.

### Quy tắc A cần áp dụng cho cả c1 và c2

- Mỗi video có một rectangle track `face_state` cho tài xế: `role=driver`, `driver_id=drv-g01`.
- Gán các thuộc tính mắt trái/phải, mắt tổng hợp, miệng, đầu, hướng nhìn và ba event `yawn`, `eyes_closed`, `phone` theo [STUDENT_LAB.md §4](STUDENT_LAB.md#4-guideline-nhãn-schema-lab-v11).
- Ghi `review_reason`, đặt `can_review` đúng guideline; dùng `unknown` khi thiếu bằng chứng.
- Mỗi ảnh có một box `face` và đủ 7 skeleton/50 ID, tất cả cùng group; xử lý visible/occluded/outside và lý do đúng guideline.
- `face_uid` cho ảnh tổng hợp c1/c2 lần lượt là `g01-c1-drv`, `g01-c2-drv`; cho ảnh LaPa là `g01-c1r-drv`, `g01-c2r-drv`. Xem hướng dẫn nhóm để chọn đúng mặt trong ảnh thật.
- Khi C đã đo đồng thuận c1, cùng B và C xem các chỗ khác nhau, giải thích bằng chứng và thống nhất cách xử lý.

### A cần bàn giao những gì?

| Thời điểm | A gửi C | Nơi C gom file |
|---|---|---|
| Gán c1 xong lần đầu | 2 ZIP c1: 1 state + 1 landmark | `exports/before/` |
| Gán c2 xong lần đầu | 2 ZIP c2: 1 state + 1 landmark | `exports/before/` |
| Sửa c1 xong theo QC | 2 ZIP c1 mới: 1 state + 1 landmark | `exports/after/` |
| Sửa c2 xong theo QC | 2 ZIP c2 mới: 1 state + 1 landmark | `exports/after/` |

Tổng cộng A gửi **8 ZIP qua các lượt: 4 before + 4 after**. A không phải xuất bản overlap `-r2`; phần đó do B bàn giao.

Đồng thời gửi D ghi chú ca khó, lỗi đã sửa và bằng chứng clip/frame hoặc tên ảnh để viết báo cáo. Mọi ZIP chỉ chứa nhãn, không kèm ảnh/video, và được kiểm metadata trước khi chia sẻ.

## 3. Thành viên B — Gán c3 và gán độc lập c1

**B có hai phần việc riêng: làm phần chính c3 và tự gán thêm c1 để người QC so sánh với bản c1 của A. Tổng cộng: 2 video + 7 ảnh.**

### Phần 1 — Gán c3 (phần chính do B phụ trách)

| Dữ liệu | File cần làm | Cần gán gì? |
|---|---|---|
| 1 video | `g01-c3.mp4` | Box track mặt tài xế, trạng thái mắt/miệng/đầu/hướng nhìn và các sự kiện theo guideline |
| Ảnh tổng hợp 1 | `g01-c3_f00095.png` | 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |
| Ảnh tổng hợp 2 | `g01-c3_f00170.png` | Như trên |
| Ảnh tổng hợp 3 | `g01-c3_f00217.png` | Như trên |
| Ảnh thật LaPa | `g01-c3r_lapa_3499930831_0.jpg` | Gán mặt được chỉ định trong hướng dẫn nhóm: 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |

Video nằm trong `data/prepared/`; ảnh nằm trong `data/prepared/anchors/`.

1. Tạo task cho c3 theo hướng dẫn `create-tasks --clips c3` (dry-run trước). Có **2 task**: một task video và một task landmark chứa 4 ảnh.
2. Gán xong, Save và export **2 ZIP annotations-only** lần đầu; gửi C để gom vào `exports/before/`.
3. Nhận danh sách lỗi từ C, xem lại bằng chứng và sửa lỗi đã xác nhận trên CVAT.
4. Save và export lại **2 ZIP mới**, gửi C để gom vào `exports/after/`. Giữ cả bản trước sửa và sau sửa.

### Phần 2 — Tự gán c1, độc lập với A

**A đã phụ trách c1, nhưng B vẫn phải tự gán một bản c1 riêng.** Đây là yêu cầu đo đồng thuận: C sẽ so sánh hai bản để xem A/B hiểu và áp dụng guideline giống nhau tới mức nào.

| Dữ liệu | File cần làm | Cần gán gì? |
|---|---|---|
| 1 video | `g01-c1.mp4` | Box track mặt tài xế, các state và event đầy đủ như khi gán c3 |
| Ảnh tổng hợp 1 | `g01-c1_f00024.png` | 1 box mặt + 50 landmark thuộc 7 cụm, cùng group |
| Ảnh tổng hợp 2 | `g01-c1_f00143.png` | Như trên |
| Ảnh tổng hợp 3 | `g01-c1_f00292.png` | Như trên |

**B không cần gán ảnh LaPa của c1.**

1. Tạo task riêng theo hướng dẫn `create-tasks --clips c1 --replica 2` (dry-run trước). Có **2 task đuôi `-r2`**: một task video và một task landmark chứa 3 ảnh tổng hợp.
2. Tự xem dữ liệu và gán từ đầu trên CVAT của B. Không sao chép nhãn, xem ảnh chụp nhãn hoặc trao đổi đáp án c1 của A trước khi cả hai hoàn thành.
3. Gán xong và Save; export **2 ZIP annotations-only đuôi `-r2`**, gửi riêng cho C để gom vào `exports/overlap/`.
4. Giữ nguyên bản độc lập đã gửi để C đo đồng thuận. Không sửa theo bản A trước khi đo.
5. Sau khi C có kết quả, A/B mới cùng C xem các chỗ khác nhau, giải thích bằng chứng và thống nhất cách xử lý.

`replica 2` là tên bản task riêng của B; `overlap` là phần dữ liệu c1 được cả A và B gán để so sánh.

### B cần bàn giao những gì?

| Thời điểm | B gửi C | Nơi C gom file |
|---|---|---|
| Gán c3 xong lần đầu | 2 ZIP c3: 1 state + 1 landmark | `exports/before/` |
| Sửa c3 xong theo QC | 2 ZIP c3 mới: 1 state + 1 landmark | `exports/after/` |
| Hoàn thành c1 độc lập | 2 ZIP c1 đuôi `-r2`: 1 state + 1 landmark | `exports/overlap/` |

Tổng cộng B gửi **6 ZIP qua các lượt**. Đồng thời gửi D ghi chú ca khó, lỗi đã sửa và giải thích bất đồng sau khi đo. Mọi ZIP chỉ chứa nhãn, không kèm ảnh/video, và được kiểm metadata trước khi chia sẻ.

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
- [ ] Nhóm trưởng kiểm fork public, tag đúng commit và nộp LMS
