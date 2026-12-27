# HANDOFF.md — Bàn giao trạng thái đa thiết bị (Laptop ↔ Điện thoại / Cloud)

> **Quy tắc cho Agent:** Đọc file này ngay đầu phiên làm việc (sau `git fetch` + `git status`) để nắm tiến độ thiết bị trước. Cập nhật lại file này và `commit` + `push` ngay sau khi hoàn thành mỗi đầu việc hoặc trước khi kết thúc phiên.

## 1. Phiên cập nhật gần nhất
- **Thời gian (VN):** `2026-12-27 12:14 (UTC+7)`
- **Thiết bị thực hiện:** `Mobile / Remote Agents (Cloud VM)`
- **Nhánh chính:** `main`

## 2. Trạng thái Asset hiện tại trên CDN (`renders/`)
- Đã hoàn tất và đồng bộ đủ cả **`male`** (7 bài) & **`female`** (7 bài), mỗi bài đủ `0.webp`, `1.webp`, `anim.webp`:
  1. `3_4_Sit-Up`
  2. `90_90_Hamstring`
  3. `Ab_Crunch_Machine`
  4. `Ab_Roller`
  5. `Adductor`
  6. `Barbell_Bench_Press_-_Medium_Grip`
  7. `Side_Lateral_Raise` *(commit asset gần nhất: `3561c40` ngày `15/12/2026`)*

## 3. Việc vừa hoàn thành gần nhất
- Thiết lập `AGENTS.md` + `HANDOFF.md` để đồng bộ tiến độ tự động và chống ghi đè file giữa Laptop ↔ Điện thoại / Remote Agents.

## 4. Đang làm tới đâu & Bước tiếp theo (Next Steps)
- [ ] Khi mở lại trên Laptop: chạy `git pull --ff-only origin main` trước khi render đợt bài tập tiếp theo.
- [ ] Sau mỗi batch render `.webp` mới cho `male` & `female`, cập nhật số lượng / danh mục vào mục 2 của `HANDOFF.md` rồi push lên `main` để thiết bị kia nắm tiến độ ngay.
