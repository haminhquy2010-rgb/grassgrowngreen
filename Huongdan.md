Hướng dẫn chi tiết: Website 4 trang bằng Bootstrap 5
Tài liệu này đi qua đúng 4 file trong dự án của bạn:

File
Trang
Nội dung riêng
index.html
Trang chủ
Hero + Tính năng + Bảng giá + Liên hệ (gộp chung)
features.html
Tính năng
6 ô tính năng
pricing.html
Bảng giá
3 thẻ giá (Card)
contact.html
Liên hệ
Form liên hệ


Trang Bootstrap chính thức để tra cứu: https://getbootstrap.com/docs/5.3/


PHẦN A — KIẾN THỨC DÙNG CHUNG CHO CẢ 4 FILE
A1. Bộ khung mà file nào cũng có
Mở bất kỳ file nào trong 4 file, bạn sẽ thấy chúng có cùng một bộ khung, chỉ khác phần ruột ở giữa:

<!doctype html>

<html lang="vi">

<head>

  <meta charset="utf-8">

  <meta name="viewport" content="width=device-width, initial-scale=1">

  <title>...</title>

  <!-- (1) CSS Bootstrap + CSS Icon -->

</head>

<body>

  <!-- (2) NAVBAR  -- giống nhau ở cả 4 file -->

  <!-- (3) NỘI DUNG RIÊNG của từng trang -->

  <!-- (4) FOOTER  -- giống nhau ở cả 4 file -->

  <!-- (5) JS Bootstrap -->

</body>

</html>

Vậy trong 5 khối: (1), (2), (4), (5) giống hệt nhau ở cả 4 file. Chỉ khối (3) là khác. Nắm điều này rồi thì làm trang mới chỉ là copy file cũ và thay khối (3).

LẤY Ở ĐÂU: Bộ 2 dòng Bootstrap (khối 1 và 5) lấy tại https://getbootstrap.com/docs/5.3/getting-started/introduction/ (mục Quick start).

Khối (1) — dán trong <head>:

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet"

  integrity="sha384-sRIl4kxILFvY47J16cr9ZwB07vP4J8+LH7qKQnuqkuIAvNWLzeN8tE5YBujZqJLB" crossorigin="anonymous">

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.3/font/bootstrap-icons.min.css">

Khối (5) — dán ngay trước </body>:

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"

  integrity="sha384-FKyoEForCGlyvwx9Hj09JcYn3nv7wiPVlz7YYwJrWVcXK/BmnVDxM+D2scQbITxI"

  crossorigin="anonymous"></script>
A2. NAVBAR — khối lặp lại ở cả 4 file
LẤY Ở ĐÂU: Components → Navbar — https://getbootstrap.com/docs/5.3/components/navbar/

Đây là navbar dùng chung. Bạn dán y hệt vào cả 4 file:

<nav class="navbar navbar-expand-lg navbar-dark bg-dark">

  <div class="container">

    <a class="navbar-brand fw-bold" href="index.html">MyApp</a>

    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">

      <span class="navbar-toggler-icon"></span>

    </button>

    <div class="collapse navbar-collapse" id="menu">

      <ul class="navbar-nav ms-auto">

        <li class="nav-item"><a class="nav-link active" href="index.html">Trang chủ</a></li>

        <li class="nav-item"><a class="nav-link" href="features.html">Tính năng</a></li>

        <li class="nav-item"><a class="nav-link" href="pricing.html">Bảng giá</a></li>

        <li class="nav-item"><a class="nav-link" href="contact.html">Liên hệ</a></li>

      </ul>

    </div>

  </div>

</nav>

CHỖ DUY NHẤT KHÁC NHAU GIỮA 4 FILE: chữ active. Trên mỗi trang, đặt active vào đúng link của trang đó để Bootstrap tô sáng:

File
Link có active
index.html
Trang chủ
features.html
Tính năng
pricing.html
Bảng giá
contact.html
Liên hệ

A3. FOOTER — khối lặp lại ở cả 4 file
Dán y hệt vào cả 4 file (không có gì khác nhau):

<footer class="bg-dark text-white py-4 text-center">

  <div class="container">

    <a href="#" class="text-white fs-4 mx-2"><i class="bi bi-twitter-x"></i></a>

    <a href="#" class="text-white fs-4 mx-2"><i class="bi bi-facebook"></i></a>

    <a href="#" class="text-white fs-4 mx-2"><i class="bi bi-instagram"></i></a>

    <a href="#" class="text-white fs-4 mx-2"><i class="bi bi-envelope-fill"></i></a>

    <p class="mt-3 mb-0 text-secondary">© 2026 MyApp. Trang mẫu học Bootstrap.</p>

  </div>

</footer>
A4. Hệ thống lưới (Grid) — dùng ở mọi trang
LẤY Ở ĐÂU: Layout → Grid — https://getbootstrap.com/docs/5.3/layout/grid/

Bootstrap chia ngang màn hình thành 12 cột. Cách dùng luôn là 3 lớp lồng nhau:

<div class="container">    <!-- khung canh giữa -->

  <div class="row">        <!-- một hàng -->

    <div class="col-md-4">...</div>   <!-- chiếm 4/12 cột -->

  </div>

</div>

Quy tắc: tổng các số col-md-? trong một row nên bằng 12. Ba cột đều nhau → mỗi cột col-md-4. Hai cột chia đôi → mỗi cột col-md-6. Bạn sẽ thấy đúng quy tắc này lặp lại trong cả 4 file bên dưới.


PHẦN B — CHI TIẾT TỪNG FILE
FILE 1 — index.html (Trang chủ)
Đây là file dài nhất vì nó gộp nhiều phần. Khối (3) nội dung gồm 5 mục nối tiếp nhau: Hero → Features → Pricing → CTA → Contact.
1a. Hero (đầu trang)
LẤY Ở ĐÂU: bố cục từ Grid; nút từ Components → Buttons.

<section id="hero" class="hero py-5">

  <div class="container">

    <div class="row align-items-center">

      <div class="col-lg-6">                         <!-- nửa trái: chữ -->

        <h1 class="display-4 fw-bold">Tiêu đề lớn.</h1>

        <p class="lead my-4">Câu mô tả ngắn.</p>

        <button class="btn btn-light btn-lg">App Store</button>

      </div>

      <div class="col-lg-6">                          <!-- nửa phải: ảnh -->

        <img src="anh.png" class="img-fluid rounded shadow" alt="ảnh">

      </div>

    </div>

  </div>

</section>

CHỈNH: sửa chữ trong <h1> và <p>; đổi anh.png thành ảnh của bạn. Màu nền xanh của hero đến từ class .hero mà bạn tự định nghĩa trong <style> ở <head>:

<style>

  .hero { background-color:#0d6efd; color:#fff; }

</style>
1b. Features (tính năng)
Grid 3 cột, mỗi cột là icon + tiêu đề + mô tả:

<section id="features" class="py-5">

  <div class="container text-center">

    <div class="row g-4">

      <div class="col-md-4">

        <i class="bi bi-check-circle-fill text-primary fs-1"></i>

        <h3 class="h5 mt-3">Dễ sử dụng</h3>

        <p class="text-secondary">Mô tả ngắn.</p>

      </div>

      <!-- lặp lại 2 cột nữa -->

    </div>

  </div>

</section>

CHỈNH icon: đổi tên bi-.... Tra icon tại https://icons.getbootstrap.com/
1c. Pricing (bảng giá) — xem chi tiết ở FILE 3, cấu trúc giống hệt.
1d. CTA (kêu gọi hành động)
Một dải màu + tiêu đề + 2 nút, canh giữa:

<section class="hero py-5 text-center">

  <div class="container">

    <h2 class="fw-bold mb-4">Tải ứng dụng ngay hôm nay</h2>

    <button class="btn btn-light btn-lg">App Store</button>

  </div>

</section>
1e. Contact — xem chi tiết ở FILE 4, cấu trúc giống hệt.
Vì index.html nhúng cả Pricing và Contact, bạn có thể cập nhật song song: sửa ở file riêng thì nhớ sửa cả ở index.html.


FILE 2 — features.html (Tính năng)
Khối (3) chỉ gồm 2 phần: một dải tiêu đề trang + lưới 6 tính năng.
2a. Dải tiêu đề trang (Page header)
Các trang con dùng dải nhỏ này thay cho hero lớn:

<header class="bg-primary text-white text-center py-5">

  <div class="container">

    <h1 class="fw-bold">Tính năng</h1>

    <p class="lead mb-0">Mọi thứ bạn cần, gói gọn trong một ứng dụng.</p>

  </div>

</header>

CHỈNH: đổi <h1> và <p>. Dải này dùng class có sẵn bg-primary (nền xanh) nên không cần CSS riêng.
2b. Lưới 6 tính năng
Giống mục 1b nhưng có 6 ô. Vì mỗi ô là col-md-4 (3 ô/hàng), 6 ô sẽ tự xếp thành 2 hàng 3 cột:

<section class="py-5">

  <div class="container text-center">

    <div class="row g-4">

      <div class="col-md-4"> ...ô 1... </div>

      <div class="col-md-4"> ...ô 2... </div>

      <div class="col-md-4"> ...ô 3... </div>

      <div class="col-md-4"> ...ô 4... </div>

      <div class="col-md-4"> ...ô 5... </div>

      <div class="col-md-4"> ...ô 6... </div>

    </div>

  </div>

</section>

Muốn thêm ô thứ 7: chỉ cần copy thêm một khối <div class="col-md-4">...</div>. Bootstrap tự xuống hàng, bạn không phải tính toán gì.


FILE 3 — pricing.html (Bảng giá)
Khối (3) gồm: dải tiêu đề (giống 2a, chỉ đổi chữ thành "Bảng giá") + 3 thẻ Card trong lưới.

LẤY Ở ĐÂU: Components → Card — https://getbootstrap.com/docs/5.3/components/card/

Một thẻ giá có cấu trúc:

<div class="col-lg-4 col-md-6">

  <div class="card shadow-sm h-100">

    <div class="card-header text-center"><h4 class="my-2">Tiêu chuẩn</h4></div>

    <div class="card-body text-center">

      <h2 class="card-title">99k / tháng</h2>

      <p>Không giới hạn lượt</p>

      <p>Không giới hạn tin nhắn</p>

      <a href="contact.html" class="btn btn-primary w-100 mt-3">Đăng ký</a>

    </div>

  </div>

</div>

Giải thích các điểm quan trọng:

col-lg-4 col-md-6: trên laptop hiện 3 thẻ/hàng (mỗi thẻ 4/12); trên tablet hiện 2 thẻ/hàng (mỗi thẻ 6/12); trên điện thoại tự xuống 1 thẻ/hàng.
h-100: ép 3 thẻ cao bằng nhau dù nội dung ít/nhiều khác nhau.
shadow-sm: bóng đổ nhẹ cho thẻ.
Nút "Đăng ký" là thẻ <a> trỏ sang contact.html — đây là cách nối trang bảng giá với trang liên hệ.

CHỈNH: đổi tên gói trong card-header, đổi giá trong card-title, đổi danh sách quyền lợi (các thẻ <p>). Muốn làm nổi bật gói giữa → đổi nút của nó thành btn-primary (đặc) còn các gói khác để btn-outline-primary (viền).


FILE 4 — contact.html (Liên hệ)
Khối (3) gồm: dải tiêu đề (giống 2a) + một form.

LẤY Ở ĐÂU: mục Forms (Overview, Form control, Select, Checks & radios — đúng các mục trong ảnh bạn gửi). https://getbootstrap.com/docs/5.3/forms/overview/

<section class="py-5">

  <div class="container">

    <div class="row justify-content-center">

      <div class="col-lg-7">                              <!-- form rộng 7/12, canh giữa -->

        <form action="/submit_form" method="post">

          <div class="row g-3">

            <div class="col-md-6">

              <label for="name" class="form-label">Họ và tên</label>

              <input type="text" class="form-control" id="name" name="name">

            </div>

            <div class="col-md-6">

              <label for="email" class="form-label">Email</label>

              <input type="email" class="form-control" id="email" name="email">

            </div>

            <div class="col-md-6">

              <label for="plan" class="form-label">Gói quan tâm</label>

              <select class="form-select" id="plan" name="plan">

                <option selected>-- Chọn gói --</option>

                <option value="standard">Tiêu chuẩn</option>

              </select>

            </div>

            <div class="col-12">

              <label for="message" class="form-label">Lời nhắn</label>

              <textarea class="form-control" id="message" name="message" rows="4"></textarea>

            </div>

            <div class="col-12">

              <div class="form-check">

                <input class="form-check-input" type="checkbox" id="agree" name="agree">

                <label class="form-check-label" for="agree">Tôi đồng ý nhận báo giá qua email.</label>

              </div>

            </div>

            <div class="col-12 text-center">

              <button type="submit" class="btn btn-primary btn-lg px-5">Gửi yêu cầu</button>

            </div>

          </div>

        </form>
