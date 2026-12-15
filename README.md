<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>CÔNG TY TNHH HÀ PHƯỚC TRAVEL | Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng - haphuoctravel.com</title>
    <meta name="description" content="CÔNG TY TNHH HÀ PHƯỚC TRAVEL - Dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng, Hội An, Bà Nà, Huế. Hotline: 0935.492.452.">

    <!-- Meta Thumbnail khi chia sẻ link trang web (sử dụng ảnh logo chính thức) -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://haphuoctravel.com/">
    <meta property="og:title" content="CÔNG TY TNHH HÀ PHƯỚC TRAVEL - Thuê Xe Tự Lái &amp; Du Lịch Đà Nẵng">
    <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế, đưa đón sân bay Đà Nẵng - Hội An - Bà Nà - Huế. Địa chỉ: K577/H30/8 Tôn Đản, An Khê, Đà Nẵng. Hotline: 0935.492.452.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu">
    <meta property="og:image:alt" content="Logo Công ty TNHH Hà Phước Travel">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="CÔNG TY TNHH HÀ PHƯỚC TRAVEL - haphuoctravel.com">
    <meta name="twitter:description" content="Dịch vụ cho thuê xe tự lái &amp; du lịch uy tín hàng đầu tại Đà Nẵng. Hotline: 0935.492.452">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu">

    <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình màu sắc theo nhận diện thương hiệu Hà Phước Travel & Flatsome -->
    <style>
        :root {
            --brand-primary: #0B4D8C;      /* Xanh dương đậm nhận diện thương hiệu du lịch biển Đà Nẵng */
            --brand-primary-dark: #073563; /* Xanh đậm khi hover */
            --brand-accent: #E86F1F;       /* Cam vàng năng động điểm nhấn giá/nút */
            --brand-accent-dark: #C95B12;
            --brand-bg: #F8FAFC;
            --text-main: #1E293B;
            --text-muted: #64748B;
            --border-light: #E2E8F0;
        }

        /* Đảm bảo toàn bộ trang không tràn viền ngang, không lệch phải */
        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: #FFFFFF;
            color: var(--text-main);
            scroll-behavior: smooth;
            -webkit-font-smoothing: antialiased;
        }

        /* Chiều ngang giao diện trên máy tính đúng 98% màn hình, căn giữa chuẩn xác */
        .site-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .site-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* Menu danh mục trên máy tính: chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng */
        .desktop-nav-list {
            display: flex;
            flex-wrap: nowrap;
            align-items: center;
            justify-content: center;
            gap: 2px;
            margin: 0;
            padding: 0;
            list-style: none;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 4px;
            white-space: nowrap;
            font-size: 12.5px;
            font-weight: 600;
            letter-spacing: 0.01em;
            text-transform: uppercase;
            padding: 10px 10px;
            color: #FFFFFF;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 6px;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 13px;
                padding: 11px 14px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-link.active {
            background-color: rgba(255, 255, 255, 0.16);
            color: #FDE047;
        }

        /* Dropdown menu chuẩn Flatsome */
        .desktop-dropdown {
            position: absolute;
            top: 100%;
            left: 0;
            min-width: 245px;
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-top: 3px solid var(--brand-accent);
            border-radius: 0 0 8px 8px;
            box-shadow: 0 12px 28px rgba(15, 23, 42, 0.14);
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
            z-index: 60;
            padding: 6px 0;
        }

        .desktop-nav-item:hover .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }

        .desktop-dropdown a {
            display: block;
            padding: 8px 14px;
            font-size: 13px;
            font-weight: 500;
            color: #334155;
            white-space: nowrap;
            transition: background-color 0.15s ease, color 0.15s ease;
        }

        .desktop-dropdown a:hover {
            background-color: #F1F5F9;
            color: var(--brand-primary);
        }

        /* ==============================================================
           HERO BANNER SLIDER:
           - Điện thoại: Tỷ lệ chuẩn 300 x 250 px (width/height = 300/250)
           - Máy tính: Tỷ lệ chuẩn 1920 x 1000 px (width/height = 1920/1000)
           - 2 slide kích thước bằng nhau, chữ luôn cách xa viền, không mất chữ
        ============================================================== */
        .banner-wrapper {
            position: relative;
            width: 100%;
            max-width: 300px;
            height: 250px;
            margin: 0 auto;
            overflow: hidden;
            border-radius: 10px;
            background-color: var(--brand-primary-dark);
            box-shadow: 0 6px 20px rgba(11, 77, 140, 0.15);
        }

        /* Trên điện thoại màn hình rộng hơn 320px vẫn giữ chuẩn tỷ lệ 300x250 nhưng mở rộng gọn đẹp hoặc đúng khung 300x250 */
        @media (min-width: 360px) and (max-width: 767px) {
            .banner-wrapper {
                width: 100%;
                max-width: 100%;
                height: auto;
                aspect-ratio: 300 / 250;
            }
        }

        @media (min-width: 768px) {
            .banner-wrapper {
                width: 100%;
                max-width: 1920px;
                height: auto;
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .banner-track {
            display: flex;
            width: 200%;
            height: 100%;
            transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
        }

        .banner-slide {
            position: relative;
            width: 50%;
            height: 100%;
            flex-shrink: 0;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        /* Vùng an toàn chứa nội dung banner: luôn cách xa viền ở cả điện thoại và máy tính */
        .banner-safe-zone {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            padding: 20px 26px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: flex-start;
        }

        @media (min-width: 768px) {
            .banner-safe-zone {
                padding: 40px 64px;
                flex-direction: row;
                align-items: center;
                justify-content: space-between;
                gap: 32px;
            }
        }

        @media (min-width: 1280px) {
            .banner-safe-zone {
                padding: 64px 110px;
                gap: 56px;
            }
        }

        /* Tiêu đề Section chuẩn Flatsome UX Builder (Đường kẻ hai bên) */
        .flatsome-section-title {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            border-bottom: 2px solid #E2E8F0;
            padding-bottom: 8px;
            margin-bottom: 16px;
        }

        .flatsome-section-title h2 {
            position: relative;
            font-size: 15px;
            font-weight: 700;
            text-transform: uppercase;
            color: var(--brand-primary);
            margin: 0;
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title h2 {
                font-size: 17px;
            }
        }

        .flatsome-section-title h2::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 100%;
            height: 2px;
            background-color: var(--brand-accent);
        }

        /* Card sản phẩm chuẩn Flatsome: Tên nhỏ gọn, giá + giảm giá chuẩn, % ở góc trái trên */
        .flatsome-card {
            background: #FFFFFF;
            border: 1px solid #E2E8F0;
            border-radius: 8px;
            overflow: hidden;
            display: flex;
            flex-direction: column;
            height: 100%;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
        }

        .flatsome-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(15, 23, 42, 0.08);
            border-color: #CBD5E1;
        }

        .flatsome-img-box {
            position: relative;
            width: 100%;
            aspect-ratio: 4 / 3;
            background-color: #F1F5F9;
            overflow: hidden;
            cursor: pointer;
        }

        .flatsome-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.35s ease;
        }

        .flatsome-card:hover .flatsome-img-box img {
            transform: scale(1.04);
        }

        /* Huy hiệu % giảm giá chuẩn Flatsome góc trái bên trên */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 5;
            background-color: var(--brand-accent);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn ra ngoài, không cắt thiếu chữ */
        .flatsome-product-title {
            font-size: 12.5px;
            font-weight: 600;
            color: #1E293B;
            line-height: 1.4;
            margin: 4px 0 6px 0;
            word-wrap: break-word;
            overflow-wrap: break-word;
            white-space: normal;
        }

        @media (min-width: 640px) {
            .flatsome-product-title {
                font-size: 13.5px;
            }
        }

        .flatsome-product-title:hover {
            color: var(--brand-primary);
        }

        /* Thanh cuộn ngang danh mục gọn trên mobile */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Nút liên hệ nổi Zalo, Facebook, Hotline */
        .floating-contact {
            position: fixed;
            right: 12px;
            bottom: 18px;
            z-index: 90;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        @media (min-width: 768px) {
            .floating-contact {
                right: 18px;
                bottom: 26px;
                gap: 12px;
            }
        }

        .float-btn {
            position: relative;
            width: 44px;
            height: 44px;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #FFFFFF;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.22);
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            text-decoration: none;
        }

        @media (min-width: 768px) {
            .float-btn {
                width: 48px;
                height: 48px;
            }
        }

        .float-btn:hover {
            transform: scale(1.08);
            box-shadow: 0 6px 18px rgba(0, 0, 0, 0.28);
        }

        .float-btn-tooltip {
            display: none;
        }

        @media (min-width: 768px) {
            .float-btn-tooltip {
                display: block;
                position: absolute;
                right: 56px;
                background: #0F172A;
                color: #FFFFFF;
                font-size: 12px;
                font-weight: 600;
                padding: 5px 10px;
                border-radius: 6px;
                white-space: nowrap;
                opacity: 0;
                pointer-events: none;
                transition: opacity 0.2s ease;
            }
            .float-btn:hover .float-btn-tooltip {
                opacity: 1;
            }
        }

        @keyframes pulseRing {
            0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
            70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
            100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
        }
        .pulse-hotline {
            animation: pulseRing 2s infinite;
        }
    </style>
</head>
<body class="bg-white text-slate-800">

    <!-- ==================== HEADER CHUẨN FLATSOME ====================
         Hàng trên: Logo (gọn nhỏ) + Nút/Ô tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
         Hàng dưới: Danh mục chính 1 hàng ngang chuẩn máy tính & Menu mobile
    ================================================================== -->
    <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: Logo, Tìm kiếm, Giỏ hàng -->
        <div class="site-container py-2 sm:py-2.5">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục"
                    class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 active:bg-slate-200 flex-shrink-0">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                </button>

                <!-- Logo thu gọn nhỏ lại + Tên thương hiệu -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 group">
                    <img
                        src="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                        data-drive-id="1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                        data-fallback-text="HA PHUOC TRAVEL"
                        alt="Logo Công ty TNHH Hà Phước Travel"
                        onerror="handleDriveImgError(this)"
                        class="h-9 sm:h-11 w-auto max-w-[110px] object-contain rounded"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs lg:text-sm font-extrabold tracking-tight text-[#0B4D8C]">HÀ PHƯỚC TRAVEL</span>
                        <span class="text-[10px] font-medium text-slate-500">haphuoctravel.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm trung tâm (máy tính & điện thoại gọn gàng) -->
                <div class="relative flex-1 max-w-xl mx-1 sm:mx-4">
                    <form id="headerSearchForm" class="flex items-center w-full bg-slate-100 border border-slate-200 rounded-full overflow-hidden focus-within:border-[#0B4D8C] focus-within:bg-white transition">
                        <input
                            id="searchInput"
                            type="text"
                            placeholder="Tìm xe Vios, Cerato, CX5, VF5, 16 chỗ..."
                            autocomplete="off"
                            class="w-full bg-transparent px-3 sm:px-4 py-1.5 sm:py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
                        >
                        <button type="submit" aria-label="Tìm kiếm"
                            class="px-3 sm:px-4 py-1.5 sm:py-2 bg-[#0B4D8C] hover:bg-[#073563] text-white flex items-center justify-center transition flex-shrink-0">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M10.5 18a7.5 7.5 0 100-15 7.5 7.5 0 000 15z"/>
                            </svg>
                        </button>
                    </form>
                    <!-- Kết quả tìm kiếm nhanh -->
                    <div id="searchDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-lg shadow-xl z-50 max-h-80 overflow-y-auto"></div>
                </div>

                <!-- Nút Giỏ hàng / Đơn đặt xe -->
                <button id="cartOpenBtn" type="button"
                    class="relative flex items-center gap-1.5 px-2.5 sm:px-3.5 py-1.5 sm:py-2 rounded-lg border border-slate-200 bg-slate-50 hover:bg-blue-50 hover:border-[#0B4D8C] text-slate-800 transition flex-shrink-0">
                    <svg class="w-5 h-5 text-[#0B4D8C]" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-1.5 6h12M9 21a1 1 0 100-2 1 1 0 000 2zm9 0a1 1 0 100-2 1 1 0 000 2z"/>
                    </svg>
                    <span class="hidden md:inline text-xs font-semibold text-slate-700">Giỏ đặt xe</span>
                    <span id="cartCountBadge"
                        class="min-w-[20px] h-5 px-1 rounded-full bg-[#E86F1F] text-white text-[11px] font-bold flex items-center justify-center">
                        0
                    </span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: Thanh danh mục chính (Desktop 1 hàng liền mạch không xuống dòng) -->
        <nav class="hidden lg:block bg-[#0B4D8C] w-full" aria-label="Danh mục chính">
            <div class="site-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link">Trang chủ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">Giới thiệu</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#thue-xe-tu-lai" class="desktop-nav-link">
                            <span>Thuê xe tự lái</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#xe-4-cho-tu-lai">Thuê xe 4 chỗ tự lái</a>
                            <a href="#xe-5-cho-tu-lai">Thuê xe 5 chỗ tự lái</a>
                            <a href="#xe-7-cho-tu-lai">Thuê xe 7 chỗ tự lái</a>
                            <a href="#xe-dien-vinfast">Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</a>
                            <a href="#so-san-so-tu-dong" onclick="selectTransmissionTab('all')">Thuê xe số sàn / Số tự động</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#thue-xe-co-tai-xe" class="desktop-nav-link">
                            <span>Thuê xe có tài xế</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-4')">Thuê xe 4 chỗ có tài</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-7')">Thuê xe 7 chỗ có tài</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-16')">Thuê xe 16 chỗ</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-29')">Thuê xe 29 chỗ</a>
                            <a href="#thue-xe-co-tai-xe" onclick="highlightProduct('drv-limo')">Thuê xe Limousine cao cấp</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#dich-vu-tuyen-diem" class="desktop-nav-link">
                            <span>Dịch vụ &amp; Tuyến điểm</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                        </a>
                        <div class="desktop-dropdown">
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-airport')">Đưa đón sân bay Đà Nẵng</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-hoian')">Thuê xe đi Hội An – Cù Lao Chàm</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-bana')">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-hue')">Thuê xe đi Huế – Lăng Cô</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-wedding')">Thuê xe cưới hỏi / Sự kiện</a>
                            <a href="#dich-vu-tuyen-diem" onclick="highlightProduct('svc-monthly')">Thuê xe theo tháng</a>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">Bảng giá</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn nhanh trên điện thoại & máy tính bảng -->
        <div class="lg:hidden bg-[#0B4D8C] w-full">
            <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-2.5 py-2">
                <a href="#trang-chu" class="whitespace-nowrap text-[11.5px] font-semibold text-white px-2.5 py-1 rounded-full bg-white/15">Trang chủ</a>
                <a href="#xe-4-cho-tu-lai" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Xe 4 chỗ</a>
                <a href="#xe-5-cho-tu-lai" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Xe 5 chỗ</a>
                <a href="#xe-7-cho-tu-lai" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Xe 7 chỗ</a>
                <a href="#xe-dien-vinfast" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Xe điện VinFast</a>
                <a href="#thue-xe-co-tai-xe" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Xe có tài</a>
                <a href="#dich-vu-tuyen-diem" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Tuyến điểm</a>
                <a href="#bang-gia" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Bảng giá</a>
                <a href="#tin-tuc" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Tin tức</a>
                <a href="#lien-he" class="whitespace-nowrap text-[11.5px] font-semibold text-white/95 px-2.5 py-1 rounded-full hover:bg-white/15">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- ==================== MENU TRƯỢT MOBILE (FLATSOME OFF-CANVAS) ==================== -->
    <div id="mobileDrawerOverlay" class="fixed inset-0 bg-slate-900/50 z-[80] hidden transition-opacity"></div>
    <aside id="mobileDrawer" class="fixed top-0 left-0 bottom-0 w-[82%] max-w-[320px] bg-white z-[85] transform -translate-x-full transition-transform duration-300 shadow-2xl flex flex-col overflow-y-auto">
        <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-[#0B4D8C] text-white">
            <div class="flex items-center gap-2">
                <img src="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                     data-drive-id="1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                     data-fallback-text="HP"
                     onerror="handleDriveImgError(this)"
                     alt="Logo Hà Phước Travel"
                     class="h-8 w-auto object-contain bg-white rounded p-0.5">
                <span class="font-bold text-sm">HÀ PHƯỚC TRAVEL</span>
            </div>
            <button id="mobileDrawerClose" type="button" aria-label="Đóng menu" class="p-1.5 rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                </svg>
            </button>
        </div>

        <nav class="flex-1 divide-y divide-slate-100 text-sm">
            <a href="#trang-chu" class="mobile-nav-close block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Trang chủ</a>
            <a href="#gioi-thieu" class="mobile-nav-close block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Giới thiệu</a>

            <!-- Submenu Thuê xe tự lái -->
            <div>
                <button type="button" onclick="toggleMobileSub('subTuLai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Thuê xe tự lái</span>
                    <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="subTuLai" class="bg-slate-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#xe-4-cho-tu-lai" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 4 chỗ tự lái</a>
                    <a href="#xe-5-cho-tu-lai" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 5 chỗ tự lái</a>
                    <a href="#xe-7-cho-tu-lai" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 7 chỗ tự lái</a>
                    <a href="#xe-dien-vinfast" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe điện (VinFast VF5, VF6, VF7...)</a>
                    <a href="#so-san-so-tu-dong" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe số sàn / Số tự động</a>
                </div>
            </div>

            <!-- Submenu Thuê xe có tài xế -->
            <div>
                <button type="button" onclick="toggleMobileSub('subCoTai')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Thuê xe có tài xế</span>
                    <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="subCoTai" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#thue-xe-co-tai-xe" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 4 chỗ có tài</a>
                    <a href="#thue-xe-co-tai-xe" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 7 chỗ có tài</a>
                    <a href="#thue-xe-co-tai-xe" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 16 chỗ</a>
                    <a href="#thue-xe-co-tai-xe" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe 29 chỗ</a>
                    <a href="#thue-xe-co-tai-xe" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe Limousine cao cấp</a>
                </div>
            </div>

            <!-- Submenu Dịch vụ & Tuyến điểm -->
            <div>
                <button type="button" onclick="toggleMobileSub('subDichVu')" class="w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
                    <span>Dịch vụ &amp; Tuyến điểm</span>
                    <svg class="w-4 h-4 text-slate-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/></svg>
                </button>
                <div id="subDichVu" class="hidden bg-slate-50 pl-6 pr-4 py-1 space-y-1">
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Đưa đón sân bay Đà Nẵng</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe đi Hội An – Cù Lao Chàm</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe đi Huế – Lăng Cô</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe cưới hỏi / Sự kiện</a>
                    <a href="#dich-vu-tuyen-diem" class="mobile-nav-close block py-2 text-xs font-medium text-slate-700 hover:text-[#0B4D8C]">+ Thuê xe theo tháng</a>
                </div>
            </div>

            <a href="#bang-gia" class="mobile-nav-close block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Bảng giá</a>
            <a href="#tin-tuc" class="mobile-nav-close block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Tin tức</a>
            <a href="#lien-he" class="mobile-nav-close block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">Liên hệ</a>
        </nav>

        <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1">
            <p class="font-bold text-[#0B4D8C]">CÔNG TY TNHH HÀ PHƯỚC TRAVEL</p>
            <p>K577/H30/8 Tôn Đản, P. An Khê, TP. Đà Nẵng</p>
            <p>Hotline / Zalo: <strong class="text-[#E86F1F]">0935.492.452</strong></p>
        </div>
    </aside>

    <!-- ==================== NỘI DUNG CHÍNH TRANG CHỦ ==================== -->
    <main id="trang-chu" class="w-full">

        <!-- SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 Desktop / 300x250 Mobile) -->
        <section class="site-container pt-3 pb-4 sm:pt-4 sm:pb-6">
            <div class="banner-wrapper" id="heroSlider">
                <div class="banner-track" id="bannerTrack">

                    <!-- BANNER 1: THUÊ XE TỰ LÁI & CÓ TÀI XẾ ĐÀ NẴNG -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #062A4D 0%, #0B4D8C 58%, #1565A8 100%);">
                        <!-- Nền họa tiết hình học nhẹ giúp chữ nổi bật tuyệt đối -->
                        <div class="absolute inset-0 opacity-15 pointer-events-none"
                             style="background-image: radial-gradient(circle at 82% 35%, #F59E0B 0%, transparent 45%), radial-gradient(circle at 12% 85%, #38BDF8 0%, transparent 40%);">
                        </div>

                        <div class="banner-safe-zone">
                            <!-- Khối chữ cách xa viền ảnh, không bị mất chữ ở cả 300x250 và 1920x1000 -->
                            <div class="w-full md:w-[56%] text-white space-y-1.5 md:space-y-4">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-wider uppercase text-amber-300">
                                    CÔNG TY TNHH HÀ PHƯỚC TRAVEL
                                </p>
                                <h1 class="text-[16px] sm:text-[20px] md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight">
                                    THUÊ XE TỰ LÁI &amp; DU LỊCH ĐÀ NẴNG
                                </h1>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-blue-100 leading-relaxed max-w-xl">
                                    Đầy đủ xe 4 – 5 – 7 chỗ, xe điện VinFast đời mới. Giao xe tận nơi sân bay &amp; nội thành Đà Nẵng.
                                </p>
                                <div class="pt-1.5 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#thue-xe-tu-lai"
                                       class="inline-flex items-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-[11px] md:text-sm font-bold transition shadow">
                                        Xem bảng xe ngay
                                    </a>
                                    <a href="#form-bao-gia"
                                       class="inline-flex items-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] md:text-sm font-semibold transition">
                                        Nhận báo giá
                                    </a>
                                </div>
                            </div>

                            <!-- Khối hình ảnh xe thực tế nằm trọn gọn bên phải trên máy tính -->
                            <div class="hidden md:flex md:w-[42%] justify-center items-center">
                                <div class="w-full max-w-[480px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/30">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                                        data-drive-id="1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
                                        data-fallback-text="HA PHUOC TRAVEL CAR"
                                        onerror="handleDriveImgError(this)"
                                        alt="Xe du lịch đời mới Hà Phước Travel"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- BANNER 2: ĐƯA ĐÓN SÂN BAY & TOUR TUYẾN ĐIỂM MIỀN TRUNG -->
                    <div class="banner-slide" style="background: linear-gradient(125deg, #083358 0%, #0E5A8A 55%, #0D7490 100%);">
                        <div class="absolute inset-0 opacity-15 pointer-events-none"
                             style="background-image: radial-gradient(circle at 20% 20%, #FDE047 0%, transparent 40%), radial-gradient(circle at 85% 80%, #FB923C 0%, transparent 45%);">
                        </div>

                        <div class="banner-safe-zone">
                            <div class="w-full md:w-[56%] text-white space-y-1.5 md:space-y-4">
                                <p class="text-[10px] sm:text-xs md:text-sm font-bold tracking-wider uppercase text-amber-300">
                                    DỊCH VỤ XE CÓ TÀI &amp; TUYẾN ĐIỂM 24/7
                                </p>
                                <h2 class="text-[16px] sm:text-[20px] md:text-3xl lg:text-5xl font-extrabold leading-snug md:leading-tight">
                                    ĐÀ NẴNG – HỘI AN – BÀ NÀ – HUẾ
                                </h2>
                                <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-cyan-50 leading-relaxed max-w-xl">
                                    Xe 4 – 7 – 16 – 29 chỗ &amp; Limousine cao cấp. Đưa đón sân bay đúng giờ, giá trọn gói minh bạch.
                                </p>
                                <div class="pt-1.5 md:pt-3 flex flex-wrap items-center gap-2 md:gap-3">
                                    <a href="#dich-vu-tuyen-diem"
                                       class="inline-flex items-center px-3 py-1.5 md:px-6 md:py-3 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-[11px] md:text-sm font-bold transition shadow">
                                        Xem tuyến điểm
                                    </a>
                                    <a href="tel:0935492452"
                                       class="inline-flex items-center px-3 py-1.5 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 text-[11px] md:text-sm font-semibold transition">
                                        0935.492.452
                                    </a>
                                </div>
                            </div>

                            <!-- Khối ảnh xe Limousine/Du lịch nằm trọn trong banner trên máy tính -->
                            <div class="hidden md:flex md:w-[42%] justify-center items-center">
                                <div class="w-full max-w-[480px] aspect-[16/10] rounded-xl overflow-hidden border-2 border-white/25 shadow-2xl bg-slate-900/30">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                                        data-drive-id="1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
                                        data-fallback-text="LIMOUSINE DA NANG"
                                        onerror="handleDriveImgError(this)"
                                        alt="Xe Limousine & Du lịch Đà Nẵng Hà Phước Travel"
                                        class="w-full h-full object-cover"
                                    >
                                </div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Nút điều hướng banner trái/phải gọn ở sát mép (không đè chữ) -->
                <button id="bannerPrev" type="button" aria-label="Banner trước"
                    class="absolute left-1.5 md:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/25 hover:bg-black/50 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
                </button>
                <button id="bannerNext" type="button" aria-label="Banner tiếp theo"
                    class="absolute right-1.5 md:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/25 hover:bg-black/50 text-white flex items-center justify-center transition">
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
                </button>

                <!-- Dấu chấm chỉ thị slide -->
                <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToBanner(0)" id="dot0" aria-label="Slide 1"
                        class="w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-amber-400 transition-all"></button>
                    <button type="button" onclick="goToBanner(1)" id="dot1" aria-label="Slide 2"
                        class="w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/50 transition-all"></button>
                </div>
            </div>
        </section>

        <!-- SECTION 2: DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, ĐẸP TRÊN PC & MOBILE) -->
        <section class="site-container pb-5">
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-2 sm:gap-3">
                <a href="#xe-4-cho-tu-lai" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Thuê xe 4 chỗ tự lái
                </a>
                <a href="#xe-5-cho-tu-lai" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Thuê xe 5 chỗ tự lái
                </a>
                <a href="#xe-7-cho-tu-lai" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Thuê xe 7 chỗ tự lái
                </a>
                <a href="#xe-dien-vinfast" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Thuê xe điện VinFast
                </a>
                <a href="#thue-xe-co-tai-xe" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Thuê xe có tài xế
                </a>
                <a href="#dich-vu-tuyen-diem" class="flex items-center justify-center text-center px-2.5 py-2.5 rounded-lg border border-slate-200 bg-slate-50 hover:bg-[#0B4D8C] hover:text-white hover:border-[#0B4D8C] text-[12px] font-semibold text-slate-700 transition">
                    Dịch vụ &amp; Tuyến điểm
                </a>
            </div>
        </section>

        <!-- SECTION 3: THUÊ XE TỰ LÁI (4 CHỖ, 5 CHỖ, 7 CHỖ, XE ĐIỆN VINFAST, SỐ SÀN / SỐ TỰ ĐỘNG) -->
        <div id="thue-xe-tu-lai" class="space-y-8 py-2">

            <!-- 3.1 THUÊ XE 4 CHỖ TỰ LÁI -->
            <section id="xe-4-cho-tu-lai" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Thuê xe 4 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Đặt xe nhanh &rarr;</a>
                </div>
                <div id="grid-4-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 3.2 THUÊ XE 5 CHỖ TỰ LÁI -->
            <section id="xe-5-cho-tu-lai" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Thuê xe 5 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Đặt xe nhanh &rarr;</a>
                </div>
                <div id="grid-5-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 3.3 THUÊ XE 7 CHỖ TỰ LÁI -->
            <section id="xe-7-cho-tu-lai" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Thuê xe 7 chỗ tự lái</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Đặt xe nhanh &rarr;</a>
                </div>
                <div id="grid-7-cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 3.4 THUÊ XE ĐIỆN VINFAST -->
            <section id="xe-dien-vinfast" class="site-container scroll-mt-28">
                <div class="flatsome-section-title">
                    <h2>Thuê xe điện (VinFast VF5, VF6, VF7, VF8...)</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Tư vấn VF8 &rarr;</a>
                </div>
                <div id="grid-xe-dien" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- 3.5 BỘ LỌC THUÊ XE SỐ SÀN / SỐ TỰ ĐỘNG (ĐƠN GIẢN CHUẨN UX BUILDER TAB) -->
            <section id="so-san-so-tu-dong" class="site-container scroll-mt-28">
                <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 sm:p-5">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
                        <div>
                            <h2 class="text-sm sm:text-base font-bold uppercase text-[#0B4D8C]">Thuê xe số sàn / Số tự động</h2>
                            <p class="text-xs text-slate-500 mt-0.5">Chọn nhanh dòng xe theo loại hộp số phù hợp nhu cầu di chuyển của bạn</p>
                        </div>
                        <div class="flex flex-wrap items-center gap-1.5">
                            <button type="button" onclick="selectTransmissionTab('all')" id="tab-trans-all"
                                class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-[#0B4D8C] text-white transition">Tất cả</button>
                            <button type="button" onclick="selectTransmissionTab('AT')" id="tab-trans-AT"
                                class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B4D8C] transition">Số tự động (AT)</button>
                            <button type="button" onclick="selectTransmissionTab('EV')" id="tab-trans-EV"
                                class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B4D8C] transition">Xe điện tự động</button>
                            <button type="button" onclick="selectTransmissionTab('MT')" id="tab-trans-MT"
                                class="px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B4D8C] transition">Số sàn (MT)</button>
                        </div>
                    </div>
                    <div id="grid-transmission" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
                </div>
            </section>
        </div>

        <!-- SECTION 4: THUÊ XE CÓ TÀI XẾ -->
        <section id="thue-xe-co-tai-xe" class="site-container pt-8 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Thuê xe có tài xế</h2>
                <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Báo giá đoàn &rarr;</a>
            </div>
            <div id="grid-co-tai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- SECTION 5: DỊCH VỤ & TUYẾN ĐIỂM -->
        <section id="dich-vu-tuyen-diem" class="site-container pt-8 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Dịch vụ &amp; Tuyến điểm</h2>
                <a href="#form-bao-gia" class="text-xs font-semibold text-[#0B4D8C] hover:underline whitespace-nowrap">Đặt lịch trình &rarr;</a>
            </div>
            <div id="grid-dich-vu" class="grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- SECTION 6: GIỚI THIỆU CÔNG TY TNHH HÀ PHƯỚC TRAVEL -->
        <section id="gioi-thieu" class="site-container pt-10 scroll-mt-28">
            <div class="bg-slate-50 border border-slate-200 rounded-xl p-4 sm:p-6 lg:p-8">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-7 space-y-3">
                        <h2 class="text-base sm:text-xl font-extrabold uppercase text-[#0B4D8C]">
                            Giới thiệu CÔNG TY TNHH HÀ PHƯỚC TRAVEL
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            <strong>CÔNG TY TNHH HÀ PHƯỚC TRAVEL</strong> (Website: <strong>haphuoctravel.com</strong>) là đơn vị chuyên cung cấp dịch vụ cho thuê xe tự lái 4 chỗ, 5 chỗ, 7 chỗ, xe điện VinFast và cho thuê xe du lịch có tài xế 4 – 7 – 16 – 29 chỗ, xe Limousine cao cấp tại Thành phố Đà Nẵng và các tỉnh miền Trung.
                        </p>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                            Với phương châm đặt sự an toàn, đúng giờ và hài lòng của khách hàng lên hàng đầu, toàn bộ đội xe tại Hà Phước Travel luôn được bảo dưỡng định kỳ, vệ sinh sạch sẽ trước mỗi chuyến đi, thủ tục nhận xe nhanh gọn và hỗ trợ giao nhận xe tận nơi 24/7 tại Sân bay Quốc tế Đà Nẵng, nhà ga và khách sạn.
                        </p>
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#0B4D8C]">100%</div>
                                <div class="text-[11px] text-slate-500 mt-0.5">Xe đời mới sạch đẹp</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#E86F1F]">24/7</div>
                                <div class="text-[11px] text-slate-500 mt-0.5">Giao xe tận sân bay</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#0B4D8C]">Minh bạch</div>
                                <div class="text-[11px] text-slate-500 mt-0.5">Giá trọn gói rõ ràng</div>
                            </div>
                            <div class="bg-white border border-slate-200 rounded-lg p-3 text-center">
                                <div class="text-base sm:text-lg font-extrabold text-[#E86F1F]">Nhanh gọn</div>
                                <div class="text-[11px] text-slate-500 mt-0.5">Thủ tục trong 5 phút</div>
                            </div>
                        </div>
                    </div>
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-slate-200 bg-white shadow-sm">
                            <img
                                src="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                                data-drive-id="1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                                data-fallback-text="HA PHUOC TRAVEL DA NANG"
                                onerror="handleDriveImgError(this)"
                                alt="Đội xe dịch vụ Công ty TNHH Hà Phước Travel Đà Nẵng"
                                class="w-full aspect-[16/10] object-cover"
                            >
                            <div class="p-3 bg-white text-xs text-slate-600 flex items-center justify-between">
                                <span class="font-semibold text-[#0B4D8C]">MST: 0402266105</span>
                                <span>K577/H30/8 Tôn Đản, An Khê, Đà Nẵng</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 7: BẢNG GIÁ THAM KHẢO CHUẨN FLATSOME -->
        <section id="bang-gia" class="site-container pt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Bảng giá dịch vụ thuê xe Đà Nẵng</h2>
                <span class="text-xs text-slate-500">Cập nhật mới nhất</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
                <!-- Bảng giá thuê xe tự lái -->
                <div class="border border-slate-200 rounded-xl overflow-hidden bg-white">
                    <div class="bg-[#0B4D8C] text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
                        Bảng giá thuê xe tự lái (Theo ngày)
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-slate-50 border-b border-slate-200 text-slate-700">
                                    <th class="py-2.5 px-3 font-semibold">Dòng xe</th>
                                    <th class="py-2.5 px-3 font-semibold">Số chỗ</th>
                                    <th class="py-2.5 px-3 font-semibold text-right">Giá ưu đãi</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-100">
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Toyota Vios 2021 AT</td><td class="py-2 px-3 text-slate-500">4 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">700.000₫/ngày</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Kia Cerato 2020 / Mazda 3 / Elantra</td><td class="py-2 px-3 text-slate-500">4 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">800.000₫/ngày</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Kia Sonet 2023 / Mazda CX-3 2023</td><td class="py-2 px-3 text-slate-500">5 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">850.000₫ - 900.000₫</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Mazda CX-5 2021 / Peugeot 3008</td><td class="py-2 px-3 text-slate-500">5 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">1.100.000₫ - 1.150.000₫</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Xpander 2022 / Sorento / Sedona / Carnival</td><td class="py-2 px-3 text-slate-500">7 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">900.000₫ - 1.900.000₫</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">VinFast VF5 / VF6 / VF7 (Xe điện)</td><td class="py-2 px-3 text-slate-500">5 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#E86F1F]">700.000₫ - 1.100.000₫</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>

                <!-- Bảng giá tuyến điểm & xe có tài -->
                <div class="border border-slate-200 rounded-xl overflow-hidden bg-white">
                    <div class="bg-[#E86F1F] text-white px-4 py-2.5 text-xs sm:text-sm font-bold uppercase">
                        Bảng giá tuyến điểm &amp; Xe có tài xế
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left border-collapse text-xs sm:text-sm">
                            <thead>
                                <tr class="bg-slate-50 border-b border-slate-200 text-slate-700">
                                    <th class="py-2.5 px-3 font-semibold">Tuyến đường / Dịch vụ</th>
                                    <th class="py-2.5 px-3 font-semibold">Loại xe</th>
                                    <th class="py-2.5 px-3 font-semibold text-right">Giá trọn gói</th>
                                </tr>
                            </thead>
                            <tbody class="divide-y divide-slate-100">
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Đưa đón sân bay Đà Nẵng</td><td class="py-2 px-3 text-slate-500">4 - 7 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">280.000₫/lượt</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Đà Nẵng – Hội An – Cù Lao Chàm</td><td class="py-2 px-3 text-slate-500">4 - 7 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">950.000₫/chuyến</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Đà Nẵng – Bà Nà Hills – Núi Thần Tài</td><td class="py-2 px-3 text-slate-500">4 - 7 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">1.050.000₫/chuyến</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Đà Nẵng – Huế – Lăng Cô (2 chiều)</td><td class="py-2 px-3 text-slate-500">4 - 7 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">1.650.000₫/ngày</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Thuê xe 16 chỗ / 29 chỗ có tài</td><td class="py-2 px-3 text-slate-500">16 - 29 chỗ</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">1.500.000₫ - 2.200.000₫</td></tr>
                                <tr class="hover:bg-slate-50"><td class="py-2 px-3 font-medium">Xe Limousine / Cưới hỏi / Thuê tháng</td><td class="py-2 px-3 text-slate-500">VIP</td><td class="py-2 px-3 text-right font-bold text-[#0B4D8C]">Từ 1.500.000₫</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 8: DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC & CẨM NANG) -->
        <section id="tin-tuc" class="site-container pt-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Tin tức &amp; Cẩm nang thuê xe</h2>
                <span class="text-xs text-slate-500">Kinh nghiệm du lịch Đà Nẵng</span>
            </div>
            <div id="grid-articles" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- SECTION 9: FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ -->
        <section id="form-bao-gia" class="site-container pt-10 scroll-mt-28">
            <div class="bg-[#0B4D8C] rounded-xl p-4 sm:p-6 lg:p-8 text-white">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
                    <div class="lg:col-span-5 space-y-3">
                        <h2 class="text-lg sm:text-2xl font-extrabold uppercase leading-snug">
                            Gửi yêu cầu &amp; nhận báo giá nhanh
                        </h2>
                        <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
                            Quý khách cần thuê xe tự lái, xe có tài xế đi Hội An, Bà Nà, Huế hoặc hợp đồng xe theo tháng? Vui lòng để lại thông tin, đội ngũ <strong>Hà Phước Travel</strong> sẽ liên hệ báo giá tốt nhất trong vòng 5 phút.
                        </p>
                        <div class="pt-2 space-y-2 text-xs sm:text-sm">
                            <div class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                                <span>Hotline / Zalo 24/7: <strong>0935.492.452</strong></span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                                <span>Địa chỉ: K577/H30/8 Tôn Đản, P. An Khê, TP. Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-amber-400"></span>
                                <span>Website: haphuoctravel.com</span>
                            </div>
                        </div>
                    </div>

                    <div class="lg:col-span-7 bg-white text-slate-800 rounded-xl p-4 sm:p-5 shadow-lg">
                        <form id="quoteForm" class="space-y-3">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                    <input type="text" id="qName" required placeholder="Nhập họ tên của bạn"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]">
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input type="tel" id="qPhone" required placeholder="VD: 0935.xxx.xxx"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]">
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ / Loại xe</label>
                                    <select id="qService"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-[#0B4D8C]">
                                        <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                                        <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                                        <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                                        <option value="Thuê xe điện VinFast (VF5/VF6/VF7)">Thuê xe điện VinFast</option>
                                        <option value="Thuê xe có tài xế (4-7-16-29-Limousine)">Thuê xe có tài xế</option>
                                        <option value="Đưa đón sân bay / Tuyến điểm du lịch">Đưa đón sân bay / Tuyến điểm</option>
                                        <option value="Thuê xe cưới hỏi / Thuê theo tháng">Thuê xe cưới hỏi / Thuê tháng</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Ngày nhận xe</label>
                                    <input type="date" id="qStartDate"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]">
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-slate-700 mb-1">Ngày trả xe</label>
                                    <input type="date" id="qEndDate"
                                        class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]">
                                </div>
                            </div>

                            <div>
                                <label class="block text-xs font-semibold text-slate-700 mb-1">Lịch trình / Yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="2" placeholder="VD: Cần giao xe Vios 2021 tại sân bay Đà Nẵng lúc 9h sáng..."
                                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]"></textarea>
                            </div>

                            <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-2.5 pt-1">
                                <button type="submit"
                                    class="flex-1 py-2.5 px-5 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-xs sm:text-sm font-bold transition shadow">
                                    Gửi yêu cầu báo giá ngay
                                </button>
                                <a href="https://zalo.me/0935492452" target="_blank" rel="noopener"
                                    class="py-2.5 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white text-xs sm:text-sm font-semibold text-center transition">
                                    Nhắn Zalo 0935.492.452
                                </a>
                            </div>

                            <!-- Thông báo gửi form thành công (không dùng alert) -->
                            <div id="quoteSuccessMsg" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- SECTION 10: GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ -->
        <section id="lien-he" class="site-container pt-10 pb-10 scroll-mt-28">
            <div class="flatsome-section-title">
                <h2>Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
                <span class="text-xs text-slate-500">Kết nối với Hà Phước Travel</span>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- Cột trái: Google Map thực tế tại K577/H30/8 Tôn Đản, An Khê, Đà Nẵng -->
                <div class="lg:col-span-7 border border-slate-200 rounded-xl overflow-hidden bg-white flex flex-col">
                    <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h3 class="text-xs sm:text-sm font-bold text-[#0B4D8C]">Bản đồ Google Maps - Hà Phước Travel</h3>
                            <p class="text-[11px] sm:text-xs text-slate-500">K577/H30/8 Tôn Đản, Phường An Khê, Thành phố Đà Nẵng</p>
                        </div>
                        <a href="https://www.google.com/maps/search/?api=1&query=K577%2FH30%2F8+T%C3%B4n+%C4%90%E1%BA%A3n%2C+Ph%C6%B0%E1%BB%9Dng+An+Kh%C3%AA%2C+%C4%90%C3%A0+N%E1%BA%B5ng"
                           target="_blank" rel="noopener"
                           class="px-3 py-1.5 rounded-lg bg-[#0B4D8C] hover:bg-[#073563] text-white text-xs font-semibold transition">
                            Mở Google Maps
                        </a>
                    </div>
                    <div class="w-full h-[320px] sm:h-[360px] bg-slate-100">
                        <iframe
                            title="Bản đồ Công ty TNHH Hà Phước Travel - K577/H30/8 Tôn Đản, An Khê, Đà Nẵng"
                            src="https://maps.google.com/maps?q=Haphuoc%20travel%20577%2F30%20T%C3%B4n%20%C4%90%E1%BA%A3n%2C%20An%20Kh%C3%AA%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            width="100%"
                            height="100%"
                            style="border:0;"
                            allowfullscreen=""
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade">
                        </iframe>
                    </div>
                </div>

                <!-- Cột phải: Fanpage Facebook ra ngoài trang chủ -->
                <div class="lg:col-span-5 border border-slate-200 rounded-xl overflow-hidden bg-white flex flex-col">
                    <div class="px-4 py-3 bg-[#1877F2] text-white flex items-center justify-between gap-2">
                        <div class="flex items-center gap-2">
                            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24"><path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/></svg>
                            <h3 class="text-xs sm:text-sm font-bold">Fanpage Facebook Chính Thức</h3>
                        </div>
                        <a href="https://www.facebook.com/profile.php?id=100093028934920" target="_blank" rel="noopener"
                           class="px-2.5 py-1 rounded bg-white text-[#1877F2] text-[11px] font-bold hover:bg-blue-50 transition">
                            Theo dõi
                        </a>
                    </div>

                    <!-- Khối hiển thị Fanpage + Iframe nhúng Facebook Plugin -->
                    <div class="p-4 flex-1 flex flex-col justify-between gap-3 bg-slate-50">
                        <div class="bg-white border border-slate-200 rounded-lg p-3.5 flex items-center gap-3 shadow-sm">
                            <img src="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                                 data-drive-id="1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                                 data-fallback-text="HP"
                                 onerror="handleDriveImgError(this)"
                                 alt="Fanpage Hà Phước Travel"
                                 class="w-14 h-14 rounded-full object-contain border border-slate-200 p-1 bg-white flex-shrink-0">
                            <div class="min-w-0 flex-1">
                                <h4 class="text-sm font-bold text-slate-800 truncate">CÔNG TY TNHH HÀ PHƯỚC TRAVEL</h4>
                                <p class="text-xs text-slate-500 mt-0.5">Cho thuê xe tự lái &amp; du lịch Đà Nẵng</p>
                                <p class="text-[11px] text-[#0B4D8C] font-semibold mt-1">Hotline: 0935.492.452</p>
                            </div>
                        </div>

                        <!-- Nhúng Facebook Page Plugin chuẩn -->
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-white flex justify-center min-h-[195px]">
                            <iframe
                                title="Fanpage Công ty TNHH Hà Phước Travel"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100093028934920&tabs=timeline&width=380&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                width="380"
                                height="210"
                                style="border:none;overflow:hidden;max-width:100%;"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share">
                            </iframe>
                        </div>

                        <a href="https://www.facebook.com/profile.php?id=100093028934920" target="_blank" rel="noopener"
                           class="w-full py-2.5 px-4 rounded-lg bg-[#1877F2] hover:bg-[#1465D0] text-white text-xs sm:text-sm font-bold text-center transition">
                            Truy cập Fanpage Hà Phước Travel trên Facebook
                        </a>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
    <footer class="bg-[#072A4D] text-slate-200 w-full">
        <div class="site-container py-8 sm:py-10">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="flex items-center gap-2.5">
                        <img src="https://lh3.googleusercontent.com/d/1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                             data-drive-id="1mYQIC5lIfieyXdy4ajVngkWazyKh8OOu"
                             data-fallback-text="HP"
                             onerror="handleDriveImgError(this)"
                             alt="Logo Hà Phước Travel"
                             class="h-10 w-auto bg-white rounded p-1 object-contain">
                        <div>
                            <div class="font-extrabold text-white text-sm">HÀ PHƯỚC TRAVEL</div>
                            <div class="text-[11px] text-amber-300">haphuoctravel.com</div>
                        </div>
                    </div>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        <strong>CÔNG TY TNHH HÀ PHƯỚC TRAVEL</strong><br>
                        Mã số thuế: 0402266105<br>
                        Địa chỉ: K577/H30/8 Tôn Đản, Phường An Khê, Thành phố Đà Nẵng<br>
                        Điện thoại / Zalo: <a href="tel:0935492452" class="text-amber-300 font-bold">0935.492.452</a>
                    </p>
                </div>

                <!-- Cột 2: Thuê xe tự lái -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Thuê xe tự lái</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#xe-4-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 4 chỗ tự lái</a></li>
                        <li><a href="#xe-5-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 5 chỗ tự lái</a></li>
                        <li><a href="#xe-7-cho-tu-lai" class="hover:text-amber-300 transition">Thuê xe 7 chỗ tự lái</a></li>
                        <li><a href="#xe-dien-vinfast" class="hover:text-amber-300 transition">Thuê xe điện VinFast</a></li>
                        <li><a href="#so-san-so-tu-dong" class="hover:text-amber-300 transition">Thuê xe số sàn / Số tự động</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Xe có tài & Tuyến điểm -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Xe có tài &amp; Dịch vụ</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#thue-xe-co-tai-xe" class="hover:text-amber-300 transition">Thuê xe 4 - 7 - 16 - 29 chỗ</a></li>
                        <li><a href="#thue-xe-co-tai-xe" class="hover:text-amber-300 transition">Thuê xe Limousine cao cấp</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Đưa đón sân bay Đà Nẵng</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Tour Hội An, Bà Nà, Huế</a></li>
                        <li><a href="#dich-vu-tuyen-diem" class="hover:text-amber-300 transition">Thuê xe cưới hỏi &amp; Thuê tháng</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Hỗ trợ khách hàng -->
                <div>
                    <h4 class="font-bold text-white uppercase text-xs tracking-wider mb-3 pb-1.5 border-b border-white/15">Hỗ trợ &amp; Liên hệ</h4>
                    <ul class="space-y-2 text-xs text-slate-300">
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thuê xe 2026</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Cẩm nang</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Form yêu cầu báo giá</a></li>
                        <li><a href="https://www.facebook.com/profile.php?id=100093028934920" target="_blank" rel="noopener" class="hover:text-amber-300 transition">Fanpage Facebook</a></li>
                        <li><a href="https://zalo.me/0935492452" target="_blank" rel="noopener" class="hover:text-amber-300 transition">Zalo hỗ trợ: 0935.492.452</a></li>
                    </ul>
                </div>
            </div>
        </div>
        <div class="bg-[#041D36] py-3.5 text-center text-[11px] sm:text-xs text-slate-400 px-3">
            &copy; 2026 <strong>CÔNG TY TNHH HÀ PHƯỚC TRAVEL</strong> (haphuoctravel.com). Tất cả các quyền được bảo lưu.
        </div>
    </footer>

    <!-- ==================== CÁC NÚT LIÊN HỆ NỔI: ZALO, FACEBOOK, HOTLINE ==================== -->
    <div class="floating-contact" aria-label="Liên hệ nhanh">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0935492452" target="_blank" rel="noopener" aria-label="Chat Zalo 0935.492.452"
           class="float-btn bg-[#0068FF]">
            <span class="font-extrabold text-[11px] tracking-tight">Zalo</span>
            <span class="float-btn-tooltip">Zalo: 0935.492.452</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100093028934920" target="_blank" rel="noopener" aria-label="Fanpage Facebook Hà Phước Travel"
           class="float-btn bg-[#1877F2]">
            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                <path d="M22.675 0h-21.35C.597 0 0 .597 0 1.326v21.348C0 23.403.597 24 1.326 24h11.495v-9.294H9.691v-3.622h3.13V8.413c0-3.1 1.893-4.788 4.659-4.788 1.325 0 2.463.099 2.795.143v3.24l-1.918.001c-1.504 0-1.795.715-1.795 1.763v2.313h3.587l-.467 3.622h-3.12V24h6.116C23.403 24 24 23.403 24 22.674V1.326C24 .597 23.403 0 22.675 0z"/>
            </svg>
            <span class="float-btn-tooltip">Fanpage Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0935492452" aria-label="Gọi Hotline 0935.492.452"
           class="float-btn bg-[#DC2626] pulse-hotline">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/>
            </svg>
            <span class="float-btn-tooltip">Hotline: 0935.492.452</span>
        </a>
    </div>

    <!-- ==================== MODAL CHI TIẾT XE / DỊCH VỤ (QUICK VIEW FLATSOME) ==================== -->
    <div id="productModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-slate-900/60 p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeProductModal()" aria-label="Đóng"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="productModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== MODAL ĐỌC BÀI VIẾT TIN TỨC ==================== -->
    <div id="articleModal" class="fixed inset-0 z-[100] hidden items-center justify-center bg-slate-900/60 p-3 sm:p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
            <button type="button" onclick="closeArticleModal()" aria-label="Đóng bài viết"
                class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div id="articleModalContent" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- ==================== DRAWER GIỎ HÀNG / ĐƠN ĐẶT XE ==================== -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/50 z-[95] hidden"></div>
    <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[100] transform translate-x-full transition-transform duration-300 shadow-2xl flex flex-col">
        <div class="px-4 py-3.5 bg-[#0B4D8C] text-white flex items-center justify-between">
            <h3 class="font-bold text-sm uppercase">Giỏ đặt xe của bạn</h3>
            <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1 rounded hover:bg-white/15">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
        </div>

        <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

        <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
            <div class="flex items-center justify-between text-sm font-bold">
                <span>Tạm tính:</span>
                <span id="cartTotalAmount" class="text-[#E86F1F] text-base">0₫</span>
            </div>
            <div class="space-y-2">
                <input id="cartPhoneInput" type="tel" placeholder="Nhập SĐT để xác nhận giữ xe..."
                    class="w-full px-3 py-2 text-xs sm:text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-[#0B4D8C]">
                <button type="button" onclick="submitCartOrder()"
                    class="w-full py-2.5 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-xs sm:text-sm font-bold transition">
                    Xác nhận đặt xe ngay
                </button>
            </div>
            <div id="cartStatusMsg" class="hidden text-xs p-2.5 rounded-lg"></div>
        </div>
    </aside>

    <!-- THÔNG BÁO TOAST GỌN GÀNG -->
    <div id="toastNotice" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-[110] hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl"></div>

    <!-- ==================== JAVASCRIPT XỬ LÝ TOÀN BỘ DỮ LIỆU & TƯƠNG TÁC ==================== -->
    <script>
        /**
         * Hàm tạo URL ảnh trực tiếp từ Google Drive ID + chuỗi dự phòng an toàn
         * Đảm bảo không bao giờ lỗi ảnh trên mọi trình duyệt
         */
        function getDriveImgUrl(id) {
            return 'https://lh3.googleusercontent.com/d/' + id;
        }

        function handleDriveImgError(imgEl) {
            const id = imgEl.getAttribute('data-drive-id');
            const step = parseInt(imgEl.getAttribute('data-err-step') || '0', 10);
            const fallbackText = encodeURIComponent(imgEl.getAttribute('data-fallback-text') || 'HA PHUOC TRAVEL');

            if (step === 0 && id) {
                imgEl.setAttribute('data-err-step', '1');
                imgEl.src = 'https://drive.google.com/thumbnail?id=' + id + '&sz=w1000';
            } else if (step === 1 && id) {
                imgEl.setAttribute('data-err-step', '2');
                imgEl.src = 'https://drive.google.com/uc?export=view&id=' + id;
            } else {
                imgEl.onerror = null;
                imgEl.src = 'https://placehold.co/800x600/0B4D8C/FFFFFF?text=' + fallbackText;
            }
        }

        /**
         * Định dạng tiền tệ VNĐ chuẩn Flatsome
         */
        function formatVND(amount) {
            return amount.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
        }

        /**
         * Tính phần trăm giảm giá hiển thị ở góc trái bên trên
         */
        function calcDiscount(oldPrice, newPrice) {
            return Math.round(((oldPrice - newPrice) / oldPrice) * 100);
        }

        /**
         * DỮ LIỆU ĐẦY ĐỦ 26 SẢN PHẨM XE & DỊCH VỤ (ĐÚNG TÊN & ĐÚNG LINK ẢNH GOOGLE DRIVE)
         */
        const PRODUCTS = [
            // --- 1. Thuê xe 4 chỗ tự lái ---
            {
                id: 'car-vios',
                name: 'XE VIOS 2021 AT',
                category: '4-cho',
                catLabel: 'Xe 4 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 800000,
                price: 700000,
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                specs: ['Số tự động (AT)', '4 - 5 chỗ ngồi', 'Xăng tiết kiệm nhiên liệu', 'Giao xe tận nơi Đà Nẵng']
            },
            {
                id: 'car-cerato',
                name: 'XE KIA CERATO 2020 AT',
                category: '4-cho',
                catLabel: 'Xe 4 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 900000,
                price: 800000,
                driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
                specs: ['Số tự động (AT)', '4 - 5 chỗ ngồi', 'Nội thất rộng rãi, thể thao', 'Hỗ trợ giao sân bay 24/7']
            },
            {
                id: 'car-mazda3',
                name: 'XE MAZDA 3 2019',
                category: '4-cho',
                catLabel: 'Xe 4 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 900000,
                price: 800000,
                driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
                specs: ['Số tự động (AT)', '4 - 5 chỗ ngồi', 'Thiết kế sang trọng, vận hành êm', 'Đầy đủ camera lùi & cảm biến']
            },
            {
                id: 'car-elantra',
                name: 'XE ELANTRA 2020 AT',
                category: '4-cho',
                catLabel: 'Xe 4 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 900000,
                price: 800000,
                driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
                specs: ['Số tự động (AT)', '4 - 5 chỗ ngồi', 'Điều hòa mát sâu, cách âm tốt', 'Thủ tục nhận xe nhanh 5 phút']
            },

            // --- 2. Thuê xe 5 chỗ tự lái ---
            {
                id: 'car-peugeot3008',
                name: 'XE PEUGEOT 3008 2020',
                category: '5-cho',
                catLabel: 'Xe 5 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1300000,
                price: 1150000,
                driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
                specs: ['Số tự động (AT)', 'SUV 5 chỗ gầm cao châu Âu', 'Khoang lái hiện đại, cốp rộng', 'Phù hợp đi Hội An, Bà Nà, Huế']
            },
            {
                id: 'car-cx5',
                name: 'XE CX5 2021',
                category: '5-cho',
                catLabel: 'Xe 5 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1250000,
                price: 1100000,
                driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
                specs: ['Số tự động (AT)', 'SUV 5 chỗ gầm cao', 'Cảm giác lái đầm chắc, an toàn', 'Bảo dưỡng định kỳ chính hãng']
            },
            {
                id: 'car-cx3',
                name: 'XE MAZDA CX-3 2023',
                category: '5-cho',
                catLabel: 'Xe 5 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1000000,
                price: 900000,
                driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
                specs: ['Số tự động (AT)', 'Crossover 5 chỗ đời mới 2023', 'Linh hoạt trong phố & đường trường', 'Màn hình giải trí Apple CarPlay']
            },
            {
                id: 'car-sonet',
                name: 'XE KIA SONET 2023',
                category: '5-cho',
                catLabel: 'Xe 5 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 950000,
                price: 850000,
                driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
                specs: ['Số tự động (AT)', 'SUV đô thị 5 chỗ đời 2023', 'Gầm cao thoáng, dễ lái', 'Tiết kiệm nhiên liệu tối ưu']
            },

            // --- 3. Thuê xe 7 chỗ tự lái ---
            {
                id: 'car-sedona',
                name: 'XE SEDONA 2019',
                category: '7-cho',
                catLabel: 'Xe 7 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1600000,
                price: 1400000,
                driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
                specs: ['Số tự động (AT)', 'MPV 7 chỗ cao cấp cửa lùa điện', 'Khoang hành khách & hành lý cực rộng', 'Lý tưởng cho gia đình du lịch']
            },
            {
                id: 'car-xpander',
                name: 'XE XPANDER 2022 AT',
                category: '7-cho',
                catLabel: 'Xe 7 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1000000,
                price: 900000,
                driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
                specs: ['Số tự động (AT)', '7 chỗ gia đình phổ biến nhất', 'Vận hành bền bỉ, cực tiết kiệm xăng', 'Có hỗ trợ phiên bản số sàn theo yêu cầu']
            },
            {
                id: 'car-carnival',
                name: 'XE CARNIVAL 2022',
                category: '7-cho',
                catLabel: 'Xe 7 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 2200000,
                price: 1900000,
                driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
                specs: ['Số tự động (AT)', 'SUV đô thị 7 chỗ hạng sang', 'Ghế thương gia êm ái, cửa lùa điện', 'Đẳng cấp công tác & du lịch gia đình']
            },
            {
                id: 'car-sorento',
                name: 'XE KIA SORENTO 2021',
                category: '7-cho',
                catLabel: 'Xe 7 chỗ tự lái',
                transmission: 'AT',
                unit: '/ngày',
                oldPrice: 1500000,
                price: 1300000,
                driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
                specs: ['Số tự động (AT)', 'SUV 7 chỗ gầm cao mạnh mẽ', 'Trang bị an toàn hiện đại', 'Chinh phục đèo Hải Vân, Bà Nà dễ dàng']
            },

            // --- 4. Thuê xe điện VinFast ---
            {
                id: 'ev-vf5',
                name: 'Vinfast VF5',
                category: 'xe-dien',
                catLabel: 'Xe điện VinFast',
                transmission: 'EV',
                unit: '/ngày',
                oldPrice: 800000,
                price: 700000,
                driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
                specs: ['Xe điện tự động hoàn toàn', '5 chỗ nhỏ gọn, linh hoạt', 'Vận hành êm ái, không mùi xăng', 'Trạm sạc phủ khắp Đà Nẵng - Hội An']
            },
            {
                id: 'ev-vf6',
                name: 'Vinfast VF6',
                category: 'xe-dien',
                catLabel: 'Xe điện VinFast',
                transmission: 'EV',
                unit: '/ngày',
                oldPrice: 1000000,
                price: 900000,
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                specs: ['Xe điện tự động', 'SUV 5 chỗ rộng rãi hiện đại', 'Quãng đường di chuyển dài, tiết kiệm', 'Hỗ trợ hướng dẫn sạc nhanh tận tình']
            },
            {
                id: 'ev-vf7',
                name: 'Vinfast VF7',
                category: 'xe-dien',
                catLabel: 'Xe điện VinFast',
                transmission: 'EV',
                unit: '/ngày',
                oldPrice: 1250000,
                price: 1100000,
                driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
                specs: ['Xe điện tự động', 'SUV 5 chỗ thiết kế thể thao sang trọng', 'Tăng tốc mạnh mẽ, công nghệ thông minh', 'Liên hệ để đặt thêm dòng VF8']
            },

            // --- 5. Thuê xe có tài xế ---
            {
                id: 'drv-4',
                name: 'Thuê xe 4 chỗ có tài',
                category: 'co-tai',
                catLabel: 'Thuê xe có tài xế',
                transmission: 'DRIVER',
                unit: '/ngày',
                oldPrice: 1100000,
                price: 950000,
                driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
                specs: ['Xe 4 chỗ đời mới sạch đẹp', 'Tài xế bản địa am hiểu tuyến điểm', 'Đón trả đúng giờ tận khách sạn', 'Bao gồm xăng xe, cầu đường nội tỉnh']
            },
            {
                id: 'drv-7',
                name: 'Thuê xe 7 chỗ có tài',
                category: 'co-tai',
                catLabel: 'Thuê xe có tài xế',
                transmission: 'DRIVER',
                unit: '/ngày',
                oldPrice: 1300000,
                price: 1150000,
                driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
                specs: ['Xe 7 chỗ Xpander / Innova / Carnival', 'Tài xế nhiệt tình, lái xe an toàn', 'Phù hợp gia đình 4 - 6 khách', 'Phục vụ du lịch & công tác 24/7']
            },
            {
                id: 'drv-16',
                name: 'Thuê xe 16 chỗ',
                category: 'co-tai',
                catLabel: 'Thuê xe có tài xế',
                transmission: 'DRIVER',
                unit: '/ngày',
                oldPrice: 1700000,
                price: 1500000,
                driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
                specs: ['Ford Transit / Hyundai Solati 16 chỗ', 'Điều hòa mát sâu, ghế ngả êm ái', 'Phù hợp đoàn du lịch, công ty', 'Hợp đồng rõ ràng, xuất hóa đơn VAT']
            },
            {
                id: 'drv-29',
                name: 'Thuê xe 29 chỗ',
                category: 'co-tai',
                catLabel: 'Thuê xe có tài xế',
                transmission: 'DRIVER',
                unit: '/ngày',
                oldPrice: 2500000,
                price: 2200000,
                driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
                specs: ['Thaco / Hyundai County 29 chỗ đời mới', 'Khoang hành lý lớn, micro & âm thanh', 'Tài xế kinh nghiệm chạy tour miền Trung', 'Giá cạnh tranh cho đoàn lữ hành']
            },
            {
                id: 'drv-limo',
                name: 'Thuê xe Limousine cao cấp',
                category: 'co-tai',
                catLabel: 'Thuê xe có tài xế',
                transmission: 'DRIVER',
                unit: '/ngày',
                oldPrice: 2800000,
                price: 2400000,
                driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
                specs: ['Limousine 9 - 11 - 16 chỗ hạng thương gia', 'Ghế da massage, wifi, cổng sạc USB', 'Phục vụ khách VIP, doanh nhân, sân golf', 'Tài xế chuyên nghiệp, lịch sự']
            },

            // --- 6. Dịch vụ & Tuyến điểm ---
            {
                id: 'svc-airport',
                name: 'Đưa đón sân bay Đà Nẵng',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/lượt',
                oldPrice: 350000,
                price: 280000,
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                specs: ['Đón tận sảnh ga đến Sân bay Đà Nẵng', 'Theo dõi giờ bay, chờ miễn phí nếu trễ chuyến', 'Xe riêng 4 - 7 - 16 chỗ không ghép khách', 'Giá trọn gói đã gồm phí sân bay']
            },
            {
                id: 'svc-hoian',
                name: 'Thuê xe đi Hội An – Cù Lao Chàm',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/chuyến',
                oldPrice: 1100000,
                price: 950000,
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                specs: ['Đưa đón tận nơi Đà Nẵng – Hội An – Cảng Cửa Đại', 'Linh hoạt thời gian tham quan Phố Cổ', 'Tài xế gợi ý quán ăn ngon, điểm check-in', 'Giá trọn gói không phát sinh chi phí ẩn']
            },
            {
                id: 'svc-bana',
                name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/chuyến',
                oldPrice: 1200000,
                price: 1050000,
                driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
                specs: ['Khứ hồi 2 chiều đón trả tận khách sạn', 'Hỗ trợ tư vấn đặt vé cáp treo & suối khoáng', 'Chủ động thời gian vui chơi cả ngày', 'Xe đời mới máy lạnh mát mẻ']
            },
            {
                id: 'svc-hue',
                name: 'Thuê xe đi Huế – Lăng Cô',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/chuyến',
                oldPrice: 1900000,
                price: 1650000,
                driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
                specs: ['Tham quan Đèo Hải Vân – Vịnh Lăng Cô – Đại Nội Huế', 'Tài xế kinh nghiệm đường đèo an toàn', 'Phục vụ 1 chiều hoặc đi về trong ngày', 'Xe 4 - 7 - 16 - 29 chỗ sẵn sàng phục vụ']
            },
            {
                id: 'svc-wedding',
                name: 'Thuê xe cưới hỏi / Sự kiện',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/gói',
                oldPrice: 1800000,
                price: 1500000,
                driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
                specs: ['Xe hoa sang trọng, màu sắc theo yêu cầu', 'Hỗ trợ trang trí hoa cưới đẹp tinh tế', 'Cung cấp đoàn xe rước dâu 4 - 7 - 16 - 29 chỗ', 'Đúng giờ đẹp, tài xế ăn mặc lịch sự']
            },
            {
                id: 'svc-monthly',
                name: 'Thuê xe theo tháng',
                category: 'dich-vu',
                catLabel: 'Dịch vụ & Tuyến điểm',
                transmission: 'SERVICE',
                unit: '/tháng',
                oldPrice: 15000000,
                price: 13500000,
                driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
                specs: ['Thuê dài hạn tự lái hoặc có tài xế', 'Phục vụ chuyên gia, doanh nghiệp, dự án', 'Bảo trì bảo dưỡng, thay xe tương đương nếu cần', 'Hợp đồng pháp nhân & xuất hóa đơn VAT đầy đủ']
            }
        ];

        /**
         * DỮ LIỆU DANH MỤC CÁC BÀI VIẾT TRANG CHỦ
         */
        const ARTICLES = [
            {
                id: 'art-1',
                title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng: Thủ tục & lưu ý quan trọng 2026',
                date: '12/12/2026',
                driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
                excerpt: 'Tổng hợp giấy tờ cần chuẩn bị, cách kiểm tra xe khi nhận và mẹo tiết kiệm chi phí khi thuê xe tự lái tại Đà Nẵng.',
                content: 'Để thuê xe tự lái tại CÔNG TY TNHH HÀ PHƯỚC TRAVEL nhanh chóng, quý khách chỉ cần chuẩn bị CCCD gắn chip và Giấy phép lái xe hạng B1/B2 hợp lệ. Khi nhận xe, nhân viên sẽ cùng quý khách kiểm tra ngoại thất, nội thất, mức nhiên liệu và ký biên bản bàn giao rõ ràng. Đặc biệt, đặt xe trước từ 3–5 ngày vào dịp cuối tuần sẽ giúp bạn dễ dàng chọn được đúng mẫu xe yêu thích như Vios, Cerato, CX-5 hay Xpander với mức giá ưu đãi nhất.'
            },
            {
                id: 'art-2',
                title: 'Nên thuê xe điện VinFast VF5, VF6 hay xe xăng đi Đà Nẵng – Hội An?',
                date: '08/12/2026',
                driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
                excerpt: 'So sánh ưu điểm vận hành, chi phí nhiên liệu và hệ thống trạm sạc VinFast trên cung đường du lịch Đà Nẵng – Hội An.',
                content: 'Xe điện VinFast VF5, VF6, VF7 đang là lựa chọn cực kỳ được yêu thích tại Đà Nẵng nhờ vận hành êm ái, không mùi xăng và chi phí sạc rất tiết kiệm. Hệ thống trạm sạc phủ rộng từ trung tâm Đà Nẵng đến Phố Cổ Hội An và Bà Nà Hills giúp bạn hoàn toàn yên tâm di chuyển. Nếu đi xa liên tỉnh trên 300km/ngày, các dòng xe xăng/dầu như Kia Carnival, Sorento hay Xpander cũng luôn sẵn sàng tại Hà Phước Travel.'
            },
            {
                id: 'art-3',
                title: 'Lịch trình du lịch tự lái 3 ngày 2 đêm: Đà Nẵng – Bà Nà – Hội An – Huế',
                date: '03/12/2026',
                driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
                excerpt: 'Gợi ý cung đường đẹp, thời điểm xuất phát hợp lý và các điểm dừng chân check-in nổi tiếng nhất miền Trung.',
                content: 'Ngày 1: Nhận xe tại Sân bay Đà Nẵng, tham quan bán đảo Sơn Trà, biển Mỹ Khê và di chuyển vào Phố Cổ Hội An buổi chiều tối. Ngày 2: Khám phá Bà Nà Hills hoặc Công viên suối khoáng nóng Núi Thần Tài. Ngày 3: Chinh phục Đèo Hải Vân, ngắm vịnh Lăng Cô và tham quan cố đô Huế trước khi trả xe. Tự lái hoặc thuê xe có tài xế tại Hà Phước Travel giúp gia đình bạn hoàn toàn chủ động thời gian.'
            },
            {
                id: 'art-4',
                title: 'Dịch vụ xe đưa đón sân bay Đà Nẵng 24/7 uy tín, giá trọn gói',
                date: '28/11/2026',
                driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
                excerpt: 'Cam kết đón đúng giờ, không phát sinh phụ phí chờ trễ chuyến bay, đa dạng dòng xe từ 4 chỗ đến Limousine.',
                content: 'CÔNG TY TNHH HÀ PHƯỚC TRAVEL cung cấp dịch vụ đưa đón sân bay Quốc tế Đà Nẵng về khách sạn trung tâm, biển Mỹ Khê, Hội An, Bà Nà và Huế 24/7. Chỉ từ 280.000₫/lượt cho xe riêng đời mới, tài xế theo dõi sát mã chuyến bay, đón tận sảnh ga đến và hỗ trợ hành lý chu đáo. Liên hệ ngay Hotline/Zalo 0935.492.452 để đặt xe nhanh.'
            }
        ];

        // Trạng thái giỏ hàng
        let cart = [];

        /**
         * Render 1 thẻ sản phẩm chuẩn Flatsome
         * - % giảm giá ở góc trái bên trên
         * - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn viền, không mất chữ
         * - Giá gốc gạch ngang + giá ưu đãi nổi bật
         */
        function createProductCardHTML(p) {
            const discount = calcDiscount(p.oldPrice, p.price);
            return `
                <article id="card-${p.id}" class="flatsome-card">
                    <div class="flatsome-img-box" onclick="openProductModal('${p.id}')">
                        <span class="flatsome-sale-badge">-${discount}%</span>
                        <img
                            src="${getDriveImgUrl(p.driveId)}"
                            data-drive-id="${p.driveId}"
                            data-fallback-text="${p.name}"
                            alt="${p.name}"
                            loading="lazy"
                            onerror="handleDriveImgError(this)"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[10px] sm:text-[11px] uppercase tracking-wide text-slate-400 font-medium">${p.catLabel}</div>
                            <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${p.id}')">${p.name}</h3>
                        </div>
                        <div class="pt-1.5 border-t border-slate-100 mt-1 space-y-2">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <del class="text-[11px] sm:text-xs text-slate-400 font-normal">${formatVND(p.oldPrice)}</del>
                                <ins class="no-underline text-[12.5px] sm:text-sm font-bold text-[#0B4D8C]">${formatVND(p.price)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span></ins>
                            </div>
                            <div class="flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${p.id}')"
                                    class="flex-1 py-1.5 px-2 rounded bg-[#0B4D8C] hover:bg-[#073563] text-white text-[11px] sm:text-xs font-semibold transition text-center">
                                    Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${p.id}')"
                                    class="py-1.5 px-2 rounded border border-slate-200 hover:border-[#E86F1F] hover:text-[#E86F1F] text-slate-600 text-[11px] sm:text-xs font-semibold transition">
                                    Chi tiết
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        /**
         * Render toàn bộ các danh mục sản phẩm & bài viết lên trang chủ
         */
        function renderAllSections() {
            document.getElementById('grid-4-cho').innerHTML = PRODUCTS.filter(p => p.category === '4-cho').map(createProductCardHTML).join('');
            document.getElementById('grid-5-cho').innerHTML = PRODUCTS.filter(p => p.category === '5-cho').map(createProductCardHTML).join('');
            document.getElementById('grid-7-cho').innerHTML = PRODUCTS.filter(p => p.category === '7-cho').map(createProductCardHTML).join('');
            document.getElementById('grid-xe-dien').innerHTML = PRODUCTS.filter(p => p.category === 'xe-dien').map(createProductCardHTML).join('');
            document.getElementById('grid-co-tai').innerHTML = PRODUCTS.filter(p => p.category === 'co-tai').map(createProductCardHTML).join('');
            document.getElementById('grid-dich-vu').innerHTML = PRODUCTS.filter(p => p.category === 'dich-vu').map(createProductCardHTML).join('');

            selectTransmissionTab('all');

            // Render danh mục bài viết trang chủ
            document.getElementById('grid-articles').innerHTML = ARTICLES.map(a => `
                <article class="flatsome-card cursor-pointer" onclick="openArticleModal('${a.id}')">
                    <div class="flatsome-img-box">
                        <img
                            src="${getDriveImgUrl(a.driveId)}"
                            data-drive-id="${a.driveId}"
                            data-fallback-text="TIN TUC HA PHUOC"
                            alt="${a.title}"
                            loading="lazy"
                            onerror="handleDriveImgError(this)"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between">
                        <div>
                            <div class="text-[10px] sm:text-[11px] text-slate-400 font-medium">${a.date}</div>
                            <h3 class="flatsome-product-title mt-1">${a.title}</h3>
                            <p class="hidden sm:block text-xs text-slate-500 leading-relaxed mt-1">${a.excerpt}</p>
                        </div>
                        <span class="inline-block mt-2 text-[11px] sm:text-xs font-semibold text-[#0B4D8C]">Đọc tiếp &rarr;</span>
                    </div>
                </article>
            `).join('');
        }

        /**
         * Lọc nhanh mục "Thuê xe số sàn / Số tự động"
         */
        function selectTransmissionTab(type) {
            const tabs = ['all', 'AT', 'EV', 'MT'];
            tabs.forEach(t => {
                const btn = document.getElementById('tab-trans-' + t);
                if (!btn) return;
                if (t === type) {
                    btn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold bg-[#0B4D8C] text-white transition';
                } else {
                    btn.className = 'px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-[#0B4D8C] transition';
                }
            });

            const container = document.getElementById('grid-transmission');
            const selfDrive = PRODUCTS.filter(p => ['4-cho', '5-cho', '7-cho', 'xe-dien'].includes(p.category));

            if (type === 'MT') {
                // Ghi chú hỗ trợ các dòng xe số sàn theo yêu cầu (Vios MT, Xpander MT...)
                const mtFriendly = [
                    PRODUCTS.find(p => p.id === 'car-vios'),
                    PRODUCTS.find(p => p.id === 'car-xpander')
                ].filter(Boolean);
                container.innerHTML = mtFriendly.map(p => createProductCardHTML({
                    ...p,
                    name: p.name.replace(' AT', ' (Có bản Số sàn MT)'),
                    price: p.price - 100000
                })).join('') + `
                    <div class="col-span-2 bg-white border border-dashed border-[#0B4D8C] rounded-lg p-4 flex flex-col justify-center">
                        <h4 class="text-xs sm:text-sm font-bold text-[#0B4D8C]">Cần thuê xe số sàn (MT) tiết kiệm?</h4>
                        <p class="text-xs text-slate-600 mt-1 leading-relaxed">Hà Phước Travel luôn có sẵn các dòng xe số sàn 4 chỗ và 7 chỗ đời mới với giá thuê chỉ từ <strong>600.000₫/ngày</strong>. Nhấn nút bên dưới để được giữ xe nhanh.</p>
                        <div class="mt-3">
                            <a href="#form-bao-gia" class="inline-block px-3.5 py-2 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-xs font-bold transition">Đặt xe số sàn ngay</a>
                        </div>
                    </div>
                `;
            } else if (type === 'AT') {
                container.innerHTML = selfDrive.filter(p => p.transmission === 'AT').slice(0, 4).map(createProductCardHTML).join('');
            } else if (type === 'EV') {
                container.innerHTML = selfDrive.filter(p => p.transmission === 'EV').map(createProductCardHTML).join('');
            } else {
                // Hiển thị đại diện 4 dòng phổ biến nhất
                const featuredIds = ['car-vios', 'car-cx5', 'car-xpander', 'ev-vf5'];
                container.innerHTML = featuredIds.map(id => PRODUCTS.find(p => p.id === id)).filter(Boolean).map(createProductCardHTML).join('');
            }
        }

        /**
         * Hiệu ứng nhấn nổi bật card sản phẩm khi chọn từ dropdown danh mục
         */
        function highlightProduct(id) {
            setTimeout(() => {
                const el = document.getElementById('card-' + id);
                if (el) {
                    el.scrollIntoView({ behavior: 'smooth', block: 'center' });
                    el.style.boxShadow = '0 0 0 3px #E86F1F';
                    setTimeout(() => { el.style.boxShadow = ''; }, 1800);
                }
            }, 150);
        }

        /**
         * SLIDER 2 BANNER TỰ TRƯỢT MỖI 3 GIÂY (3000ms)
         */
        let currentBanner = 0;
        const totalBanners = 2;
        let bannerTimer = null;

        function updateBannerUI() {
            const track = document.getElementById('bannerTrack');
            if (!track) return;
            track.style.transform = `translateX(-${currentBanner * 50}%)`;

            for (let i = 0; i < totalBanners; i++) {
                const dot = document.getElementById('dot' + i);
                if (!dot) continue;
                if (i === currentBanner) {
                    dot.className = 'w-6 h-1.5 md:w-8 md:h-2 rounded-full bg-amber-400 transition-all';
                } else {
                    dot.className = 'w-2.5 h-1.5 md:w-3 md:h-2 rounded-full bg-white/50 transition-all';
                }
            }
        }

        function goToBanner(idx) {
            currentBanner = (idx + totalBanners) % totalBanners;
            updateBannerUI();
            resetBannerInterval();
        }

        function resetBannerInterval() {
            if (bannerTimer) clearInterval(bannerTimer);
            bannerTimer = setInterval(() => {
                currentBanner = (currentBanner + 1) % totalBanners;
                updateBannerUI();
            }, 3000); // Tự trượt đúng 3 giây
        }

        /**
         * TÌM KIẾM SẢN PHẨM TRỰC TIẾP TRÊN HEADER
         */
        function initSearch() {
            const input = document.getElementById('searchInput');
            const dropdown = document.getElementById('searchDropdown');
            const form = document.getElementById('headerSearchForm');

            function doSearch() {
                const q = input.value.trim().toLowerCase();
                if (!q) {
                    dropdown.classList.add('hidden');
                    return;
                }
                const matches = PRODUCTS.filter(p =>
                    p.name.toLowerCase().includes(q) ||
                    p.catLabel.toLowerCase().includes(q)
                );

                if (matches.length === 0) {
                    dropdown.innerHTML = `<div class="p-3 text-xs text-slate-500 text-center">Không tìm thấy xe phù hợp với "${input.value}"</div>`;
                } else {
                    dropdown.innerHTML = matches.map(p => `
                        <div onclick="openProductModal('${p.id}'); document.getElementById('searchDropdown').classList.add('hidden');"
                             class="flex items-center gap-2.5 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
                            <img src="${getDriveImgUrl(p.driveId)}" data-drive-id="${p.driveId}" data-fallback-text="XE"
                                 onerror="handleDriveImgError(this)" class="w-12 h-9 object-cover rounded flex-shrink-0">
                            <div class="min-w-0 flex-1">
                                <div class="text-xs font-semibold text-slate-800 truncate">${p.name}</div>
                                <div class="text-[11px] font-bold text-[#0B4D8C]">${formatVND(p.price)}${p.unit}</div>
                            </div>
                        </div>
                    `).join('');
                }
                dropdown.classList.remove('hidden');
            }

            input.addEventListener('input', doSearch);
            form.addEventListener('submit', e => {
                e.preventDefault();
                doSearch();
            });

            document.addEventListener('click', e => {
                if (!form.contains(e.target) && !dropdown.contains(e.target)) {
                    dropdown.classList.add('hidden');
                }
            });
        }

        /**
         * MODAL CHI TIẾT SẢN PHẨM & ĐẶT XE NHANH
         */
        function openProductModal(id) {
            const p = PRODUCTS.find(item => item.id === id);
            if (!p) return;
            const discount = calcDiscount(p.oldPrice, p.price);
            const modal = document.getElementById('productModal');
            const content = document.getElementById('productModalContent');

            content.innerHTML = `
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-50">
                        <span class="flatsome-sale-badge">-${discount}%</span>
                        <img src="${getDriveImgUrl(p.driveId)}" data-drive-id="${p.driveId}" data-fallback-text="${p.name}"
                             onerror="handleDriveImgError(this)" alt="${p.name}" class="w-full aspect-[4/3] object-cover">
                    </div>
                    <div class="space-y-3">
                        <div class="text-xs uppercase font-semibold text-slate-400">${p.catLabel}</div>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-900">${p.name}</h3>
                        <div class="flex items-baseline gap-2">
                            <del class="text-xs sm:text-sm text-slate-400">${formatVND(p.oldPrice)}</del>
                            <ins class="no-underline text-lg sm:text-xl font-extrabold text-[#E86F1F]">${formatVND(p.price)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></ins>
                        </div>
                        <ul class="space-y-1.5 text-xs sm:text-sm text-slate-600 pt-1">
                            ${p.specs.map(s => `<li class="flex items-start gap-2"><span class="text-[#0B4D8C] font-bold">&#10003;</span><span>${s}</span></li>`).join('')}
                        </ul>
                        <div class="pt-3 flex flex-col gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeProductModal(); openCartDrawer();"
                                class="w-full py-2.5 rounded-lg bg-[#0B4D8C] hover:bg-[#073563] text-white text-xs sm:text-sm font-bold transition">
                                Thêm vào giỏ đặt xe
                            </button>
                            <a href="https://zalo.me/0935492452" target="_blank" rel="noopener"
                                class="w-full py-2.5 rounded-lg bg-[#E86F1F] hover:bg-[#C95B12] text-white text-xs sm:text-sm font-bold text-center transition">
                                Đặt nhanh qua Zalo: 0935.492.452
                            </a>
                        </div>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('productModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * MODAL ĐỌC BÀI VIẾT TIN TỨC
         */
        function openArticleModal(id) {
            const a = ARTICLES.find(item => item.id === id);
            if (!a) return;
            const modal = document.getElementById('articleModal');
            document.getElementById('articleModalContent').innerHTML = `
                <div class="space-y-3">
                    <div class="text-xs text-slate-400 font-medium">Ngày đăng: ${a.date} • CÔNG TY TNHH HÀ PHƯỚC TRAVEL</div>
                    <h3 class="text-base sm:text-xl font-extrabold text-[#0B4D8C] leading-snug">${a.title}</h3>
                    <img src="${getDriveImgUrl(a.driveId)}" data-drive-id="${a.driveId}" data-fallback-text="HA PHUOC TRAVEL"
                         onerror="handleDriveImgError(this)" alt="${a.title}" class="w-full max-h-64 object-cover rounded-lg border border-slate-200">
                    <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">${a.content}</p>
                    <div class="pt-2 border-t border-slate-200 flex items-center justify-between gap-2 text-xs">
                        <span class="font-semibold text-slate-600">Tư vấn đặt xe 24/7: <strong class="text-[#E86F1F]">0935.492.452</strong></span>
                        <a href="#form-bao-gia" onclick="closeArticleModal()" class="px-3.5 py-2 rounded-lg bg-[#0B4D8C] text-white font-semibold">Gửi yêu cầu</a>
                    </div>
                </div>
            `;
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeArticleModal() {
            const modal = document.getElementById('articleModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        /**
         * QUẢN LÝ GIỎ HÀNG / ĐƠN ĐẶT XE
         */
        function showToast(msg) {
            const toast = document.getElementById('toastNotice');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 2400);
        }

        function addToCart(productId) {
            const p = PRODUCTS.find(x => x.id === productId);
            if (!p) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...p, qty: 1 });
            }
            renderCart();
            showToast('Đã thêm "' + p.name + '" vào giỏ đặt xe');
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) cart.splice(idx, 1);
            renderCart();
        }

        function renderCart() {
            const badge = document.getElementById('cartCountBadge');
            const container = document.getElementById('cartItemsContainer');
            const totalEl = document.getElementById('cartTotalAmount');

            const totalQty = cart.reduce((sum, i) => sum + i.qty, 0);
            const totalMoney = cart.reduce((sum, i) => sum + i.price * i.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalMoney);

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-10 text-xs sm:text-sm text-slate-400">
                        Chưa có xe hoặc dịch vụ nào trong giỏ đặt xe.<br>
                        Hãy chọn dòng xe bạn yêu thích!
                    </div>
                `;
                return;
            }

            container.innerHTML = cart.map(item => `
                <div class="flex items-center gap-2.5 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveImgUrl(item.driveId)}" data-drive-id="${item.driveId}" data-fallback-text="XE"
                         onerror="handleDriveImgError(this)" class="w-16 h-12 object-cover rounded flex-shrink-0">
                    <div class="flex-1 min-w-0">
                        <div class="text-xs font-bold text-slate-800 truncate">${item.name}</div>
                        <div class="text-[11px] font-semibold text-[#0B4D8C]">${formatVND(item.price)}${item.unit}</div>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        function openCartDrawer() {
            document.getElementById('cartOverlay').classList.remove('hidden');
            document.getElementById('cartDrawer').classList.remove('translate-x-full');
        }

        function closeCartDrawer() {
            document.getElementById('cartOverlay').classList.add('hidden');
            document.getElementById('cartDrawer').classList.add('translate-x-full');
        }

        function submitCartOrder() {
            const phone = document.getElementById('cartPhoneInput').value.trim();
            const status = document.getElementById('cartStatusMsg');

            if (cart.length === 0) {
                status.className = 'text-xs p-2.5 rounded-lg bg-amber-50 border border-amber-200 text-amber-800';
                status.textContent = 'Vui lòng chọn ít nhất 1 xe hoặc dịch vụ trước khi đặt.';
                return;
            }
            if (!phone) {
                status.className = 'text-xs p-2.5 rounded-lg bg-red-50 border border-red-200 text-red-700';
                status.textContent = 'Vui lòng nhập số điện thoại để Hà Phước Travel liên hệ giữ xe.';
                return;
            }

            status.className = 'text-xs p-2.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800';
            status.innerHTML = '<strong>Đặt xe thành công!</strong> Nhân viên Hà Phước Travel (0935.492.452) sẽ gọi lại số <strong>' + phone + '</strong> trong ít phút.';
            cart = [];
            document.getElementById('cartPhoneInput').value = '';
            renderCart();
        }

        /**
         * MENU TRƯỢT MOBILE
         */
        function openMobileDrawer() {
            document.getElementById('mobileDrawerOverlay').classList.remove('hidden');
            document.getElementById('mobileDrawer').classList.remove('-translate-x-full');
        }

        function closeMobileDrawer() {
            document.getElementById('mobileDrawerOverlay').classList.add('hidden');
            document.getElementById('mobileDrawer').classList.add('-translate-x-full');
        }

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /**
         * KHỞI TẠO TOÀN BỘ SỰ KIỆN KHI TẢI TRANG
         */
        window.addEventListener('DOMContentLoaded', function () {
            renderAllSections();
            renderCart();
            initSearch();

            // Khởi chạy banner tự trượt 3 giây + hỗ trợ vuốt tay trên điện thoại
            updateBannerUI();
            resetBannerInterval();

            document.getElementById('bannerPrev').addEventListener('click', () => goToBanner(currentBanner - 1));
            document.getElementById('bannerNext').addEventListener('click', () => goToBanner(currentBanner + 1));

            const sliderEl = document.getElementById('heroSlider');
            let touchStartX = 0;
            sliderEl.addEventListener('touchstart', e => {
                touchStartX = e.changedTouches[0].screenX;
            }, { passive: true });
            sliderEl.addEventListener('touchend', e => {
                const diff = e.changedTouches[0].screenX - touchStartX;
                if (Math.abs(diff) > 40) {
                    goToBanner(diff < 0 ? currentBanner + 1 : currentBanner - 1);
                }
            }, { passive: true });

            // Gắn sự kiện Drawer Mobile & Giỏ hàng
            document.getElementById('mobileMenuBtn').addEventListener('click', openMobileDrawer);
            document.getElementById('mobileDrawerClose').addEventListener('click', closeMobileDrawer);
            document.getElementById('mobileDrawerOverlay').addEventListener('click', closeMobileDrawer);
            document.querySelectorAll('.mobile-nav-close').forEach(link => {
                link.addEventListener('click', closeMobileDrawer);
            });

            document.getElementById('cartOpenBtn').addEventListener('click', openCartDrawer);
            document.getElementById('cartCloseBtn').addEventListener('click', closeCartDrawer);
            document.getElementById('cartOverlay').addEventListener('click', closeCartDrawer);

            // Đóng modal khi click ra nền tối
            document.getElementById('productModal').addEventListener('click', e => {
                if (e.target.id === 'productModal') closeProductModal();
            });
            document.getElementById('articleModal').addEventListener('click', e => {
                if (e.target.id === 'articleModal') closeArticleModal();
            });

            // Xử lý Form yêu cầu & báo giá trang chủ
            document.getElementById('quoteForm').addEventListener('submit', function (e) {
                e.preventDefault();
                const name = document.getElementById('qName').value.trim();
                const phone = document.getElementById('qPhone').value.trim();
                const service = document.getElementById('qService').value;
                const msgBox = document.getElementById('quoteSuccessMsg');

                msgBox.innerHTML = 'Cảm ơn <strong>' + name + '</strong>! Yêu cầu báo giá <strong>' + service + '</strong> của bạn đã được ghi nhận. Hà Phước Travel sẽ liên hệ SĐT <strong>' + phone + '</strong> ngay lập tức.';
                msgBox.classList.remove('hidden');
                this.reset();
            });
        });
    </script>
</body>
</html>
