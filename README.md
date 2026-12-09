# Lời Hay Ý Đúng — bản triển khai Vercel + Supabase

Đây là website tĩnh một trang (`index.html`) giữ cấu trúc và các chức năng hiện có, dùng Supabase Database, Storage và Realtime.

## 1. Thiết lập Supabase (bắt buộc trước khi mở web)

1. Mở đúng dự án Supabase: `https://aexmckdqxtqsnivreldb.supabase.co`.
2. Vào **SQL Editor → New query**.
3. Mở file `SUPABASE_SETUP.sql`, sao chép toàn bộ nội dung, dán vào SQL Editor và nhấn **Run**.
4. Vào **Table Editor** kiểm tra có bảng `public.app_state`.
5. Vào **Storage** kiểm tra có bucket `loihayydung-files` (Public).
6. Vào **Database → Publications** hoặc phần Realtime, kiểm tra bảng `app_state` đã được thêm vào publication `supabase_realtime`.

Mã frontend đã được cấu hình với Project URL và publishable key mà chủ dự án cung cấp. Publishable key được thiết kế để dùng ở frontend; không thay bằng `service_role` key.

## 2. Đưa lên Vercel

Cách nhanh nhất:

1. Giải nén thư mục này.
2. Đưa cả thư mục dự án lên một GitHub repository (các file ở thư mục gốc phải gồm `index.html` và `SUPABASE_SETUP.sql`).
3. Vào Vercel → **Add New → Project** → Import repository.
4. Framework Preset chọn **Other**. Để trống Build Command và Output Directory; Root Directory là thư mục chứa `index.html`.
5. Nhấn **Deploy**. Vercel sẽ phục vụ `index.html` trực tiếp.

Có thể kéo thả thư mục dự án lên Vercel nếu đang dùng chức năng deploy thủ công hỗ trợ thư mục tĩnh.

## 3. Về chuỗi kết nối PostgreSQL

Chuỗi dạng `postgresql://postgres:[YOUR-DATABASE-PASSWORD]@db.aexmckdqxtqsnivreldb.supabase.co:5432/postgres` là chuỗi kết nối máy chủ/CLI, không phải cấu hình cho trình duyệt. `[YOUR-DATABASE-PASSWORD]` vẫn là placeholder, không phải mật khẩu thật. Website tĩnh trên Vercel kết nối qua Supabase HTTPS API bằng Project URL + publishable key; không cần và không được nhúng mật khẩu PostgreSQL vào `index.html`.

Nếu sau này bổ sung API server-side trên Vercel để dùng kết nối PostgreSQL trực tiếp, hãy đặt `DATABASE_URL` trong **Vercel → Settings → Environment Variables** và chỉ đọc nó trong mã `/api` chạy phía máy chủ. Không đưa biến này vào mã frontend, không commit `.env` và không gửi mật khẩu qua chat.

## 4. Lưu ý bảo mật quan trọng

Phiên bản hiện tại giữ cơ chế đăng nhập giao diện cũ (đăng nhập giả lập ở frontend), chưa dùng Supabase Auth. Vì vậy file SQL đang mở quyền đọc/ghi công khai cho `anon` để các chức năng demo hiện tại hoạt động. Điều này phù hợp để thử nghiệm/giới thiệu dự án với dữ liệu không nhạy cảm, **không phù hợp để lưu thông tin cá nhân hoặc vận hành chính thức có người dùng thật**: người truy cập có thể đọc và sửa dữ liệu trong `app_state`, cũng như tải/xóa tệp trong bucket theo các policy đã cấp.

Trước khi vận hành chính thức cần chuyển đăng nhập sang Supabase Auth, tách dữ liệu thành các bảng có chủ sở hữu (`user_id`), viết RLS theo từng người dùng/vai trò và giới hạn thao tác Storage. Không coi trạng thái đăng nhập giao diện hiện tại là cơ chế bảo mật.

## 5. Giới hạn lần bàn giao này

- Đã kiểm tra cú pháp JavaScript trong HTML bằng `node --check`.
- Chưa thể xác nhận kết nối thực tế tới dự án Supabase hoặc chạy migration thay bạn: chưa có mật khẩu database thật / quyền truy cập SQL Editor trong tài khoản Supabase của bạn.
- Dữ liệu cũ từ Firebase không tự động chuyển sang Supabase. Nếu cần giữ dữ liệu cũ, cần xuất dữ liệu Firebase và nhập riêng.

## 6. Supabase Agent Skills (tùy chọn cho môi trường lập trình của bạn)

Lệnh dưới đây cài hướng dẫn cho coding agent trong repository/local project; nó không phải lệnh chạy website và không cần thiết để Vercel phục vụ `index.html`:

```bash
npx skills add supabase/agent-skills
```

Tài liệu chính thức: https://supabase.com/docs/guides/ai-tools/ai-skills
