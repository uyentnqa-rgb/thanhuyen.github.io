# Hướng dẫn triển khai Portfolio lên GitHub Pages

Bộ file này là một website tĩnh (HTML/CSS/JS nhúng sẵn, không cần build). Nội dung, bố cục, màu sắc, font và hiệu ứng giữ nguyên bản đã duyệt. Phần duy nhất được thêm là metadata SEO (title, mô tả, favicon, Open Graph cho LinkedIn, dữ liệu có cấu trúc).

## 0. Nội dung bộ file

```
website/
├── index.html            Trang chính (toàn bộ portfolio, ảnh đã nhúng sẵn)
├── assets/
│   └── portrait-tall.jpg Ảnh chân dung, dùng làm ảnh xem trước khi chia sẻ
├── robots.txt            Cho phép công cụ tìm kiếm lập chỉ mục
├── sitemap.xml           Sơ đồ trang cho Google
└── .nojekyll             Tắt bước xử lý Jekyll của GitHub (giữ nguyên file, bắt buộc có)
```

## 1. Tạo repository trên GitHub

1. Đăng nhập GitHub, bấm **New repository**.
2. Đặt tên: `uyen-portfolio` (tên khác cũng được, nhưng URL sẽ thay đổi theo).
3. Chọn **Public** (GitHub Pages miễn phí chỉ với repo public).
4. Không tick thêm README, .gitignore hay license. Bấm **Create repository**.

URL website sẽ là:

```
https://<TEN-TAI-KHOAN-GITHUB>.github.io/uyen-portfolio/
```

## 2. Thay địa chỉ website trong 3 file

Trước khi upload, mở 3 file sau bằng Notepad, VS Code hoặc bất kỳ trình soạn thảo nào:

- `website/index.html`
- `website/sitemap.xml`
- `website/robots.txt`

Trong cả 3 file, thay toàn bộ chuỗi:

```
YOUR-USERNAME
```

bằng **tên tài khoản GitHub của chị** (ví dụ `uyen-nguyen`). Trong VS Code dùng **Ctrl+H** (Mac: Cmd+Option+F) để thay hàng loạt.

Kiểm tra: tìm `YOUR-USERNAME` trong 3 file, phải không còn kết quả nào.

Nếu tên repo khác `uyen-portfolio`, thay luôn phần `/uyen-portfolio` trong cùng các file đó.

## 3. Upload lên GitHub

**Cách 1: qua giao diện web (không cần cài gì)**

1. Mở repo vừa tạo, bấm **Add file → Upload files**.
2. Mở thư mục `website`, chọn **tất cả** file và thư mục bên trong (`index.html`, `assets`, `robots.txt`, `sitemap.xml`, `.nojekyll`) rồi kéo thả vào trang.
   - Lưu ý: kéo nội dung của `website`, **không** kéo chính thư mục `website` vào. Các file phải nằm ở gốc repo.
   - File `.nojekyll` là file ẩn. Nếu không thấy, trên Windows bật "Hidden items" trong Explorer, trên Mac bấm Cmd+Shift+. trong Finder.
3. Kéo xong, bấm **Commit changes**.

**Cách 2: qua Git (nếu đã quen)**

```bash
cd website
git init -b main
git add .
git commit -m "Publish portfolio"
git remote add origin https://github.com/<TEN-TAI-KHOAN>/uyen-portfolio.git
git push -u origin main
```

## 4. Bật GitHub Pages

1. Trong repo, vào **Settings → Pages**.
2. Mục **Build and deployment → Source**: chọn **Deploy from a branch**.
3. Mục **Branch**: chọn **main**, thư mục **/ (root)**, rồi bấm **Save**.
4. Chờ 1–3 phút. Trang Pages sẽ hiện dòng "Your site is live at ...".

## 5. Kiểm tra sau khi đưa lên

Mở URL bằng cửa sổ ẩn danh (Ctrl+Shift+N) và kiểm tra:

- [ ] Trang tải được, ảnh chân dung hiện đúng.
- [ ] Nút **EN / VI** đổi ngôn ngữ được.
- [ ] Bấm **View case studies** và mở từng case study. Bấm "Back" để quay lại.
- [ ] Mở trên điện thoại (hoặc F12 → chế độ thiết bị): menu, bố cục, không bị tràn ngang.
- [ ] Tab trình duyệt hiện đúng tiêu đề và có biểu tượng vàng.
- [ ] Đường dẫn liên hệ email và LinkedIn hoạt động.

Nếu trang ra lỗi 404: kiểm tra `index.html` nằm ở **gốc** repo, không nằm trong thư mục con.

Nếu chữ hiển thị bằng font dự phòng: thường là do mạng chặn Google Fonts tạm thời, tải lại trang là được.

## 6. Thiết lập để LinkedIn hiển thị đúng thẻ xem trước

LinkedIn lưu bộ nhớ đệm thẻ xem trước, nên sau khi đưa lên cần làm mới:

1. Mở **https://www.linkedin.com/post-inspector/**.
2. Dán URL website, bấm **Inspect**.
3. Kiểm tra tiêu đề, mô tả và ảnh hiển thị đúng. Nếu chưa đúng, bấm **Inspect** lại sau vài phút.

Khi đăng bài hoặc gắn link vào mục Featured của LinkedIn, dán đúng URL này.

## 7. (Tùy chọn) Google Search Console

Giúp Google lập chỉ mục nhanh hơn và theo dõi lượt xuất hiện trên tìm kiếm.

1. Vào **search.google.com/search-console**, thêm property dạng **URL prefix** với URL website.
2. Chọn phương thức xác minh **HTML tag** hoặc **URL prefix**. Nếu chọn HTML tag, cho em biết mã xác minh để em thêm vào `index.html`.
3. Sau khi xác minh, mục **Sitemaps** → nhập `sitemap.xml` → **Submit**.

## 8. Cập nhật sau này

Khi có thêm case study hoặc sửa nội dung:

1. Sửa file `index.html` (hoặc để em tạo bản mới cho chị).
2. Vào repo → **Add file → Upload files** → kéo file mới vào, trùng tên sẽ ghi đè → **Commit changes**.
3. Chờ 1–3 phút rồi kiểm tra lại. Nhớ chạy lại bước 6 để LinkedIn cập nhật thẻ xem trước nếu có đổi tiêu đề hoặc ảnh.

## 9. Trước khi công khai: cần chị xác nhận

Website công khai sẽ được Google và bất kỳ ai có link đọc được. Trước khi bật Pages, chị kiểm tra các điểm sau:

1. **Tên công ty và sản phẩm.** Trang đang nêu tên **Silkwires** (nơi làm việc) và **HelloYta** (tên sản phẩm của một khách hàng, mô tả là nền tảng đặt lịch xét nghiệm). Các case của khách hàng F&B đã được ẩn danh. Chị cần xác nhận công ty/khách hàng cho phép nêu tên các mục này khi công khai.
2. **Số liệu từ dự án thực tế.** Các con số như 28 nghiệp vụ, 50 quy tắc, 25 sai lệch, 45 yêu cầu khách hàng, 66 test case, 9 bug đều lấy từ dự án có thể thuộc phạm vi bảo mật. Chị xác nhận đã được phép chia sẻ.
3. **Thông tin liên hệ.** Trang đang hiển thị email `uyentn.qa@gmail.com` và link LinkedIn. Đây là thông tin chị chủ động chọn công khai. Trang không có số điện thoại hay địa chỉ cụ thể (chỉ ghi "Ho Chi Minh City").
4. **Gắn nhãn "Internal".** Hai mục có nhãn "Internal" là vai trò nội bộ của chị, không phải thông tin bí mật. Chị xem lại nếu công ty có quy định riêng.
5. **Nhãn trạng thái.** Trang dùng các nhãn như "Approved design", "In development", "Executed" và "NEED MORE VERIFICATION". Trước khi công khai, chị kiểm tra mỗi nhãn "Executed" có bằng chứng tương ứng, và các mục còn "NEED MORE VERIFICATION" được trình bày đúng mức độ chắc chắn.

Nếu muốn gỡ trang, vào **Settings → Danger Zone** của repo để đổi repo sang Private hoặc xóa repo. Lưu ý: nội dung đã được Google hoặc người khác lưu trữ có thể còn lưu một thời gian ngắn.
