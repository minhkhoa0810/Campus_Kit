# CampusKit — Đủ Đồ Dùng, Vào Học Là Chiến!

Website thương mại điện tử tối giản dành cho sinh viên (trọng tâm Ký túc xá ĐHQG TP.HCM & ĐH Khoa học Tự nhiên), xây dựng trên **Hugo Extended**, **Tailwind CSS v3**, **Vanilla JavaScript**, **GSAP 3** và triển khai tự động qua **GitHub Actions → GitHub Pages**.

---

## 1. Hệ thống thiết kế & Kiến trúc kỹ thuật

- **Data-Driven Static Site (Hugo + YAML):** Toàn bộ dữ liệu 40 sản phẩm, 14 loại học cụ, mã giảm giá và đơn mẫu được lưu tập trung trong `data/*.yaml` và biên dịch thành HTML tĩnh siêu nhẹ.
- **Cầu nối Hugo → JavaScript:** Dữ liệu YAML được nhúng qua `<script id="campuskit-global-data" type="application/json">` trong `layouts/_default/baseof.html`, kết hợp `localStorage` (`campuskit_state_v1`) để duy trì giỏ hàng, voucher, tài khoản `.edu.vn`, đơn hàng vừa đặt và danh sách học tập xuyên suốt mọi trang.
- **Ngôn ngữ thiết kế tối giản chuẩn CampusKit Minimalist:**
  - Nền tổng thể `#F5F5F7`, bề mặt thẻ `#FFFFFF`, chữ mực `#1D1D1F`, chữ phụ `#6E6E73`, màu nhấn Navy `#0F1E36` & Primary Blue `#0071E3`.
  - Đồng bộ 100% ảnh sản phẩm packshot nền trắng tinh khiết `#FFFFFF`.
  - Thẻ sản phẩm **3D Flashcard** (`.ck-flashcard`) lật mặt sau bằng GSAP 3 xem nhanh thông số, điểm nổi bật và chính sách bảo hành.
  - Thanh điều hướng kính mờ `64px` kèm Search Curtain và Menu Mobile responsive.

---

## 2. Các trang trong hệ thống (7 mục điều hướng chính)

1. **Cửa Hàng (`/`):** Hero Flagship nền tối Navy (đếm ngược Flash Sale kính mờ + lưới `2×2` 4 danh mục), 14 loại học cụ (2 hàng × 7 cột), **4 Block Chiến Dịch Theo Danh Mục** (mỗi nhóm gồm 1 Spotlight Banner sản phẩm chủ lực xen kẽ trái/phải với bảng màu đồng bộ + 4 thẻ 3D Flashcard bên dưới, tự động thành dải vuốt ngang mượt trên mobile), Bento *Hệ sinh thái* (Study Hub / Combo / `.edu.vn`), dải 4 cam kết dịch vụ và giới thiệu ngắn.
2. **Sản Phẩm (`/san-pham/`):** Toàn bộ 40 sản phẩm với sidebar lọc Accordion danh mục con, bộ lọc giá (Checkbox + ô nhập tay + thanh kéo 2 đầu Pointer Events), sắp xếp, chuyển đổi 2/3 cột bằng `GSAP Flip` và Quick View.
3. **Mã Giảm Giá (`/ma-giam-gia/`):** Chương trình Trợ giá Giáo dục xác thực email `.edu.vn` (mặc định ĐH Khoa Học Tự Nhiên `mssv@student.hcmus.edu.vn`) mở khóa mã `EDU15VIP` (-15%), kho ưu đãi áp dụng 1 chạm vào giỏ hàng và FAQ.
4. **Công Cụ Học Tập — Study Hub (`/cong-cu/`):** 4 công cụ phối màu nhận diện dịu mắt: Đồng hồ Pomodoro (4 chế độ + checklist), Bộ tổng hợp 4 kênh âm thanh nền bằng **Web Audio API** (không cần file mp3), Đếm ngược Lịch thi & Checklist phòng thi, Quản lý Deadline & To-Do.
5. **Combo (`/combo/`):** Các bộ combo ghép sẵn từ sản phẩm thật, tự động tính giá tiết kiệm và thêm trọn bộ vào giỏ hàng bằng 1 chạm.
6. **Tra Cứu Đơn (`/tra-cuu/`):** Theo dõi tiến độ giao nhanh KTX 2H (hỗ trợ cả đơn mẫu lẫn đơn khách vừa đặt), tra cứu bảo hành 1 đổi 1 30 ngày và 3 điểm nhận hàng.
7. **Giới Thiệu & Liên Hệ (`/gioi-thieu/`):** Câu chuyện dự án sinh viên lớp 26TNT1 – Trường ĐH Khoa học Tự nhiên (ĐHQG-HCM) và kênh liên hệ hỗ trợ.

---

## 3. Cách chạy dự án cục bộ

```bash
cd campuskit-hugo-complete
hugo server -D
```

Truy cập `http://localhost:1313/Campus_Kit/` trên trình duyệt.

## 4. Triển khai tự động (CI/CD)

Mỗi khi push code lên nhánh `main`, workflow [.github/workflows/hugo.yml](.github/workflows/hugo.yml) sẽ tự động build bản nén (`hugo --minify`) và xuất bản lên GitHub Pages.
