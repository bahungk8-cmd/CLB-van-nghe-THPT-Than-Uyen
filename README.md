<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CLB Văn Nghệ - THPT Than Uyên</title>
    <style>
        /* --- 1. CẤU TRÚC CƠ BẢN & RESET (Theo chuẩn SGK Tin 12) --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            line-height: 1.6;
            color: #333;
            background-color: #fdfdfd;
        }

        /* --- 2. HEADER & MENU --- */
        header {
            background-color: #b71c1c; /* Màu đỏ truyền thống của cờ/trường học */
            color: white;
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .container {
            width: 90%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 15px;
        }

        .nav-bar {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: bold;
            text-transform: uppercase;
        }

        nav ul {
            list-style: none;
            display: flex;
            gap: 20px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav a:hover {
            color: #ffeb3b; /* Màu vàng nổi bật */
        }

        /* --- 3. PHẦN HERO (ẢNH BÌA) --- */
        .hero {
            /* Sử dụng ảnh sân khấu lớn làm nền */
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), url('585406549_1480933524035492_3823017122711960707_n.jpg');
            background-size: cover;
            background-position: center;
            height: 500px;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
        }

        .hero h1 {
            font-size: 3rem;
            margin-bottom: 15px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 25px;
        }

        .btn-cta {
            background-color: #ffeb3b;
            color: #b71c1c;
            padding: 10px 25px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            transition: 0.3s;
        }

        .btn-cta:hover {
            background-color: #fff;
        }

        /* --- 4. CÁC SECTION NỘI DUNG --- */
        section {
            padding: 60px 0;
        }

        .section-title {
            text-align: center;
            color: #b71c1c;
            margin-bottom: 40px;
            font-size: 2rem;
            text-transform: uppercase;
            border-bottom: 3px solid #ffeb3b;
            display: inline-block;
            padding-bottom: 10px;
            /* Căn giữa tiêu đề */
            position: relative;
            left: 50%;
            transform: translateX(-50%);
        }

        /* GIỚI THIỆU */
        .intro-text {
            max-width: 800px;
            margin: 0 auto;
            text-align: justify;
            font-size: 1.1rem;
        }

        /* HOẠT ĐỘNG (GRID CSS) */
        .activities-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .activity-card {
            background: white;
            padding: 25px;
            border-radius: 8px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            border-left: 5px solid #b71c1c;
            transition: transform 0.3s;
        }

        .activity-card:hover {
            transform: translateY(-5px);
        }

        .activity-card h3 {
            color: #d32f2f;
            margin-bottom: 10px;
        }

        /* SỰ KIỆN SẮP TỚI */
        .event-container {
            background-color: #fff3e0;
            padding: 40px;
            border-radius: 15px;
            border: 2px dashed #ff9800;
            max-width: 800px;
            margin: 0 auto;
            text-align: center;
        }

        .event-container h3 {
            color: #e65100;
            font-size: 1.8rem;
            margin-bottom: 15px;
        }

        .event-details {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .event-item strong {
            display: block;
            color: #bf360c;
            font-size: 1.1rem;
        }

        /* THƯ VIỆN ẢNH */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 15px;
        }

        .gallery-item {
            overflow: hidden;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }

        .gallery-item img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            transition: transform 0.5s;
            display: block;
        }

        .gallery-item img:hover {
            transform: scale(1.1);
        }

        /* FOOTER */
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 30px 0;
            margin-top: 40px;
        }

        footer a {
            color: #ffeb3b;
            text-decoration: none;
        }

        /* RESPONSIVE (Mobile) */
        @media (max-width: 768px) {
            .nav-bar { flex-direction: column; gap: 10px; }
            nav ul { font-size: 0.9rem; gap: 10px; flex-wrap: wrap; justify-content: center;}
            .hero h1 { font-size: 2rem; }
            .event-details { flex-direction: column; gap: 15px; }
        }
    </style>
</head>
<body>

    <header>
        <div class="container nav-bar">
            <div class="logo">CLB Văn Nghệ</div>
            <nav>
                <ul>
                    <li><a href="#gioi-thieu">Giới thiệu</a></li>
                    <li><a href="#hoat-dong">Hoạt động</a></li>
                    <li><a href="#su-kien">Sự kiện</a></li>
                    <li><a href="#thu-vien">Thư viện</a></li>
                    <li><a href="http://laichau.edu.vn/thptthanuyen/" target="_blank">Trang trường</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <section class="hero">
        <div class="container">
            <h1>THPT THAN UYÊN</h1>
            <p>Nơi đam mê nghệ thuật tỏa sáng</p>
            <a href="#su-kien" class="btn-cta">Xem sự kiện sắp tới</a>
        </div>
    </section>

    <section id="gioi-thieu">
        <div class="container">
            <h2 class="section-title">Giới thiệu về CLB</h2>
            <div class="intro-text">
                <p>Câu lạc bộ Văn Nghệ THPT Than Uyên là một trong những câu lạc bộ năng động và sáng tạo nhất của trường, nơi học sinh có cơ hội phát triển khả năng biểu diễn, ca hát, múa, kịch và nhiều hoạt động nghệ thuật khác. Chúng tôi tin rằng nghệ thuật không chỉ là niềm vui mà còn là cầu nối giúp các bạn trẻ tự tin thể hiện bản thân.</p>
                <br>
                <p>Với đội ngũ thành viên đam mê và nhiệt huyết, CLB thường xuyên tổ chức các buổi biểu diễn, tham gia các cuộc thi văn nghệ các cấp. Đây là môi trường lý tưởng để bạn rèn luyện kỹ năng, giao lưu bạn bè và tạo nên những kỷ niệm đẹp trong hành trình học trò.</p>
            </div>
        </div>
    </section>

    <section id="hoat-dong" style="background-color: #f9f9f9;">
        <div class="container">
            <h2 class="section-title">Hoạt động tiêu biểu</h2>
            <div class="activities-grid">
                <div class="activity-card">
                    <h3>🎤 Ngày hội trăng rằm</h3>
                    <p>Tổ chức các tiết mục văn nghệ đặc sắc, mang không khí trung thu ấm áp đến toàn trường.</p>
                </div>
                <div class="activity-card">
                    <h3>🎭 Sân khấu kịch</h3>
                    <p>Dàn dựng các vở kịch ý nghĩa, rèn luyện khả năng diễn xuất và biên kịch cho thành viên.</p>
                </div>
                <div class="activity-card">
                    <h3>💃 Nhảy hiện đại & Truyền thống</h3>
                    <p>Kết hợp giữa sự sôi động của tuổi trẻ và nét đẹp văn hóa truyền thống dân tộc.</p>
                </div>
                <div class="activity-card">
                    <h3>🎊 Hội xuân</h3>
                    <p>Tham gia biểu diễn chào xuân, các lễ hội văn hóa đầu năm và các hoạt động ngoại khóa.</p>
                </div>
                <div class="activity-card">
                    <h3>🏆 Tham gia cuộc thi</h3>
                    <p>Đại diện nhà trường tham gia các hội thi văn nghệ cấp Huyện, Tỉnh và đạt thành tích cao.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="su-kien">
        <div class="container">
            <h2 class="section-title">Sự kiện sắp tới</h2>
            <div class="event-container">
                <h3>🎉 HỘI XUÂN 2025</h3>
                <p>Chương trình văn nghệ đặc biệt chào đón năm mới với nhiều tiết mục ca, múa, nhạc, kịch đặc sắc từ các thành viên CLB và khách mời.</p>
                
                <div class="event-details">
                    <div class="event-item">
                        <strong>📅 Thời gian</strong>
                        <span>8:00 - 11:30<br>Thứ Sáu, 17/01/2025</span>
                    </div>
                    <div class="event-item">
                        <strong>📍 Địa điểm</strong>
                        <span>Trường THPT Than Uyên</span>
                    </div>
                    <div class="event-item">
                        <strong>👥 Đối tượng</strong>
                        <span>Học sinh, GV & PH</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <section id="thu-vien" style="background-color: #fff;">
        <div class="container">
            <h2 class="section-title">Thư viện ảnh</h2>
            <div class="gallery-grid">
                <div class="gallery-item">
                    <img src="557767130_1437867625008749_5480191485041591513_n.jpg" alt="Vui hội trăng rằm">
                </div>
                <div class="gallery-item">
                    <img src="506359535_1329382872523892_8723933365347300922_n.jpg" alt="Hội chợ xuân">
                </div>
                <div class="gallery-item">
                    <img src="585353780_1480933177368860_4484030697408185940_n.jpg" alt="Múa ô đỏ">
                </div>
                <div class="gallery-item">
                    <img src="515224602_1343534647775381_1622747046715663847_n.jpg" alt="Múa dân tộc">
                </div>
                <div class="gallery-item">
                    <img src="509324646_1333469822115197_8666020636257153004_n.jpg" alt="Tốp ca">
                </div>
                 <div class="gallery-item">
                    <img src="585406549_1480933524035492_3823017122711960707_n.jpg" alt="Sân khấu chào mừng 20/11">
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
            <p><strong>CLB Văn Nghệ - THPT Than Uyên</strong></p>
            <p>Địa chỉ: THPT Than Uyên, xã Than Uyên, tỉnh Lai Châu</p>
            <p style="margin-top: 10px;">&copy; 2025 - <a href="http://laichau.edu.vn/thptthanuyen/" target="_blank">Trường THPT Than Uyên</a></p>
        </div>
    </footer>

</body>
</html>
