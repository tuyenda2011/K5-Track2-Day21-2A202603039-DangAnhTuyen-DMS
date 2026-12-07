# Bài nộp Day 21 — DMS — Nhóm g01

Nhóm trưởng: **Đặng Anh Tuyền — 2A202603039**; phân tích kết quả tại [report.md](report.md).

## Thành viên và đóng góp

| Thành viên | Mã sinh viên | Vai trò | Đóng góp |
|---|---|---|---|
| Nguyễn Cao Ngọc Đức | 2A202603178 | A — Gán nhãn chính c1, c2 | Phụ trách state/event của 2 video và landmark của 8 ảnh c1/c2; bàn giao nhãn trước/sau sửa, phối hợp review và phân xử bất đồng c1. |
| Trần Thọ Lâm | 2A202603025 | B — Gán c3 và c1 độc lập | Phụ trách state/event và 4 ảnh c3; gán độc lập video c1 và 3 ảnh tổng hợp c1 để đo đồng thuận; bàn giao bản overlap và phối hợp sửa lỗi theo QC. |
| Đặng Anh Tuyền | 2A202603039 | C — Nhóm trưởng, data engineer, reviewer, QC | Gom export, chuẩn hóa, kiểm tra trước/sau; review và ghi bằng chứng, tổng hợp sửa đổi; đo đồng thuận, phân xử cùng A/B, lập phiếu và quyết định QC; kiểm tra bài trước khi nộp. |
| Lê Trung Tá | 2A202603213 | D — Báo cáo và tổng hợp bài nộp | Tổng hợp ca khó và số liệu do A/B/C cung cấp; viết báo cáo, README; đối chiếu danh sách tệp và phối hợp nhóm trưởng hoàn thiện bài nộp. |

A và B gán c1 độc lập trước khi so sánh. Phần overlap gồm video c1 và 3 ảnh tổng hợp c1;
ảnh LaPa c1 thuộc phần chính của A.

## Môi trường và phiên bản

| Thành phần | Phiên bản / trạng thái |
|---|---|
| CVAT | Chạy local |
| Toolkit | `dms_lab 1.1.0` (theo `pyproject.toml` và `normalized/normalization_report.json`). |
| Guideline | `dms-lab-v1.1`. |
| Schema | 50 point ID, 7 skeleton; theo `config/skeleton50.yaml` và `config/taxonomy.v1.1.yaml`. |

## Dữ liệu và kết quả

Phạm vi chính: 3 clip g01-c1/c2/c3, mỗi clip 480 frame ở 30 fps; tổng 1.440 frame state,
12 ảnh (9 tổng hợp, 3 LaPa), 600 landmark. Không kèm media hoặc gold trong bài nộp.

- Flag tự động: **7 trước sửa → 1 sau sửa**; không có blocker/error tự động. Flag còn lại là
  `EVENT_DURATION` ở cuối c1, được review là sự kiện bị cắt bởi biên clip và giữ `pending`.
- Mẫu QC: 459 frame state, 178 điểm landmark, 3 event dương tính hoàn chỉnh.
- Quyết định theo `qc/qc_summary.json`: **Rework (batch) → Release**, chỉ áp dụng cho phạm vi đã review.
- Đồng thuận c1: 107/480 frame khác nhau ở ít nhất một trường; event F1 = 100%;
  landmark có 110/150 điểm trong dung sai, NME = 0,01574. Đây là đồng thuận giữa hai bản gán,
  không phải accuracy so với gold.

## Cấu trúc bài nộp hiện tại

- `manifest/`: `clips.csv`, `frame_map.csv`.
- `normalized/`: `states.csv`, `landmarks.csv`, `faces.csv`, `events.csv`, `unknown.csv`,
  `normalization_report.json`.
- `qc/before/`, `qc/after/`: `issues.csv`, `summary.json`, `report.html`.
- `qc/`: review log, agreement, phiếu QC, input và summary QC, danh sách sửa đổi và phạm vi review.
- `report.md`: báo cáo ca khó, số liệu trước/sau, phân xử và hạn chế.

Các ZIP nhãn chưa được đưa vào `submission/` ở lần tổng hợp này. Muốn tái lập từ export cần bổ sung
đúng 6 ZIP before, 6 ZIP after và 2 ZIP overlap annotations-only vào `submission/exports/`.
Bản gốc vẫn được giữ riêng trên máy; task/job ID đã được làm trống hoặc bỏ khỏi bản nộp.

## Lệnh chạy lại

Chạy từ gốc repo với Python đã cài các phụ thuộc trong `requirements.txt`. Trên Windows PowerShell,
có thể kích hoạt môi trường bằng `.\.venv\Scripts\Activate.ps1`; nếu không kích hoạt, thay `python`
bằng `.\.venv\Scripts\python.exe`. Dùng `-X utf8` để đọc/ghi tiếng Việt nhất quán trên Windows.
Mọi kết quả chạy lại nằm ở thư mục mới `work/submission_readme_recheck/`, không ghi đè bài nộp.

### Kiểm tra bản normalized và tính lại quyết định QC

```powershell
python -X utf8 -m dms_lab check --input submission/normalized --out work/submission_readme_recheck/after
python -X utf8 -m dms_lab qc --input submission/qc/qc_input_after.yaml --before submission/qc/qc_input_before.yaml --out work/submission_readme_recheck/qc_summary.json
```

Đã chạy lại hai lệnh này ngày 07/12/2026: `check` có 1 flag review `EVENT_DURATION`, 0 blocker/error;
`qc` cho kết quả Rework (batch) → Release, khớp quyết định đã lưu.

Lệnh `check` kiểm tra nhãn bằng luật tự động. Lệnh `qc` tính quyết định từ số lỗi và mẫu số đã được
reviewer xác nhận trong hai YAML; lệnh này không tự xem lại ảnh/video hoặc chứng minh các số liệu review.
Phiếu `qc/qc_form.csv` đã điền được giữ nguyên, không sinh lại bằng `--form-template`.

### Tái lập từ ZIP nhãn sau khi bổ sung đủ export

```powershell
python -X utf8 -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out work/submission_readme_recheck/before_normalized
python -X utf8 -m dms_lab check --input work/submission_readme_recheck/before_normalized --out work/submission_readme_recheck/before
python -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/submission_readme_recheck/after_normalized
python -X utf8 -m dms_lab check --input work/submission_readme_recheck/after_normalized --out work/submission_readme_recheck/after_from_exports
python -X utf8 -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out work/submission_readme_recheck/overlap_normalized
python -X utf8 -m dms_lab compare --ref work/submission_readme_recheck/after_normalized --pred work/submission_readme_recheck/overlap_normalized --intersect --out work/submission_readme_recheck/agreement.json
```

Nhóm dùng luồng `normalize → check → review/sửa nhãn → normalize/check lại → compare --intersect → qc`
theo phần việc C. Kết quả đồng thuận đã lưu dùng bản chính `work/qc_round3_final` và bản độc lập
`work/qc_first_pass/overlap`, theo `qc/agreement.json`. Các lệnh tái lập từ ZIP ở trên cần đúng bộ
export tương ứng; chưa chạy chúng trên `submission/exports/` khi ZIP còn thiếu.
