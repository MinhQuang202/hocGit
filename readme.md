# Học Git và GitHub

Kho lưu trữ các ghi chú và ví dụ thực hành Git/GitHub.

## GitHub là gì?

GitHub là nền tảng trực tuyến dùng để lưu trữ, chia sẻ và quản lý mã nguồn. Mỗi dự án trên GitHub thường được lưu trong một **repository** (kho mã nguồn).

## Git là gì?

Git là hệ thống quản lý phiên bản chạy trên máy tính. Git giúp theo dõi thay đổi của tệp, tạo các phiên bản và đồng bộ mã nguồn với repository trên GitHub.

## Quy trình Git cơ bản

### 1. Khởi tạo Git cho thư mục

```bash
git init
```

Lệnh này tạo một repository Git cục bộ trong thư mục hiện tại.

### 2. Kết nối với repository trên GitHub

```bash
git remote add origin https://github.com/<ten-nguoi-dung>/<ten-repository>.git
```

Thay `<ten-nguoi-dung>` và `<ten-repository>` bằng thông tin repository của bạn.

### 3. Đưa tệp vào vùng chuẩn bị (staging)

```bash
git add .
```

Dấu `.` có nghĩa là chọn tất cả tệp đã thay đổi trong thư mục hiện tại.

### 4. Tạo phiên bản (commit)

```bash
git commit -m "Mô tả thay đổi"
```

Nội dung trong dấu ngoặc kép nên mô tả ngắn gọn thay đổi vừa thực hiện.

### 5. Đổi tên nhánh chính thành `main`

```bash
git branch -M main
```

### 6. Đẩy mã nguồn lên GitHub

```bash
git push -u origin main
```

Sau lần đầu, có thể dùng:

```bash
git push
```

## Một số trạng thái tệp trong VS Code

- **U** màu xanh: tệp mới, chưa được Git theo dõi (untracked).
- **A** màu xanh: tệp đã được thêm vào staging (added).
- **M** màu vàng: tệp đã bị thay đổi (modified).

## Tài liệu tham khảo trong kho

- [`note.txt`](note.txt): ghi chú các lệnh Git cơ bản.
- [`22.xml`](22.xml): tệp XML dùng để thực hành theo dõi thay đổi.

## Mục tiêu học tập

- Hiểu sự khác nhau giữa Git và GitHub.
- Biết cách tạo repository Git cục bộ.
- Biết cách kết nối repository cục bộ với GitHub.
- Thực hành quy trình `add` → `commit` → `push`.
