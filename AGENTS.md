# AGENTS.md — Hoàng Như Gym 3D Anatomy Assets (`bradleung/hoangnhu-gym-3d-assets`)

## 1. Quy tắc làm việc & Giao tiếp
- Trả lời ngắn gọn, trực diện bằng **tiếng Việt**.
- **Bảo toàn đường dẫn CDN:** kho này là Public CDN phục vụ trực tiếp qua **jsDelivr** (`renders/<gender>/<Exercise_Name>/{0,1,anim}.webp`). Tuyệt đối không tự ý đổi tên hoặc xóa các thư mục bài tập đã publish để tránh gãy ảnh trên ứng dụng chính.
- Không commit file nặng ngoài chuẩn (`.blend`, cache tạm, `.env`, key/token).

## 2. Cấu trúc chuẩn của kho Asset
- Đường dẫn bài tập: `renders/male/<Exercise_Name>/` và `renders/female/<Exercise_Name>/`.
- Mỗi bài tập gồm 3 file `.webp` phong cách ecorche anatomy:
  - `0.webp`: tư thế bắt đầu.
  - `1.webp`: tư thế đỉnh co cơ.
  - `anim.webp`: ảnh động chuyển động lặp mượt.

## 3. Đồng bộ đa thiết bị & Bàn giao tiến độ (Laptop ↔ Điện thoại / Cloud)
- **Mục tiêu:** mở máy nào (Laptop hay Điện thoại) Agent cũng **tự hiểu đã render/cập nhật tới đâu** và **tuyệt đối không ghi đè mất file** của thiết bị kia.
- **Đầu mỗi phiên làm việc (Bắt buộc chạy tự động trước khi sửa/thêm file):**
  1. Chạy `git status` và `git fetch origin`.
  2. **Chống đè file & code:**
     - **Cấm tuyệt đối** `git push --force`, `git reset --hard`, `git checkout -- .` khi chưa được người dùng yêu cầu rõ.
     - Nếu working tree sạch và chậm hơn `origin/main` → chạy `git pull --ff-only origin main`.
     - Nếu có file đang làm dở (`dirty`) mà `origin/main` đã có commit mới từ thiết bị kia → chạy `git stash push -u -m "auto-sync-handoff"`, kéo mới bằng `git pull --rebase origin main`, rồi `git stash pop`. Nếu xảy ra conflict thì **dừng lại hỏi người dùng**, không tự ghi đè.
  3. Đọc `HANDOFF.md` và `git log -n 5 --oneline` để nắm ngay đợt trước làm tới bài tập nào, còn đang dở gì — tiếp tục mạch việc không cần nhắc lại.
- **Cuối mỗi đợt render / đầu việc (Bắt buộc):**
  - Cập nhật `HANDOFF.md` (thời gian VN, thiết bị `Laptop` hay `Mobile/Cloud`, việc/bài tập vừa xong, bước tiếp theo), rồi `git commit` + `git push` lên GitHub ngay (`main` nếu có quyền, hoặc nhánh riêng + merge PR về `main`).
