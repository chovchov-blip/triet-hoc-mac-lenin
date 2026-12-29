# Website ôn thi Triết học Mác – Lênin

Website tĩnh chạy bằng HTML/CSS/JavaScript, phù hợp triển khai miễn phí trên GitHub Pages.

## Chạy thử
Mở `index.html` bằng trình duyệt. Nếu trình duyệt chặn `fetch()` khi mở file trực tiếp, chạy local server:
```bash
python -m http.server 8000
```
Sau đó mở http://localhost:8000

## Deploy GitHub Pages
1. Tạo repository mới trên GitHub.
2. Upload toàn bộ nội dung thư mục này (giữ nguyên `data/questions.json`).
3. Vào Settings → Pages.
4. Chọn Deploy from a branch → `main` → `/ (root)` → Save.
5. Đợi GitHub build, website sẽ có địa chỉ `https://TEN-USERNAME.github.io/TEN-REPOSITORY/`.

## Dữ liệu
Ngân hàng câu hỏi được trích xuất từ DOCX người dùng cung cấp. File nguồn có một số chỗ xuống dòng/định dạng đáp án không nhất quán. Vì vậy website giữ lại câu hỏi trích xuất được, đánh dấu các đáp án chưa xác minh và không tự chấm chúng. Cần rà soát thủ công trước khi dùng làm ngân hàng thi chính thức.

Tiến độ, câu đánh dấu và câu sai được lưu trong localStorage của trình duyệt hiện tại; không đồng bộ giữa các thiết bị.
