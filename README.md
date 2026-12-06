<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Công Ty TNHH Sơn Tuân Auto | Gara Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng - sontuanauto.com</title>
    <meta name="description" content="Công Ty TNHH Sơn Tuân Auto - Trung tâm bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện lạnh ô tô và cứu hộ 24/7 uy tín tại 145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng. Hotline: 0914.744.858.">
    <meta name="keywords" content="Sơn Tuân Auto, sontuanauto.com, gara ô tô Đà Nẵng, sửa chữa ô tô Hòa Xuân, bảo dưỡng ô tô Phạm Hùng, cứu hộ ô tô 24/7 Đà Nẵng">

    <!-- Thumbnail logo trang web khi chia sẻ đường link (Open Graph & Zalo/Facebook) -->
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Công Ty TNHH Sơn Tuân Auto">
    <meta property="og:url" content="https://sontuanauto.com">
    <meta property="og:title" content="Công Ty TNHH Sơn Tuân Auto - Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng">
    <meta property="og:description" content="145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng | Hotline: 0914.744.858. Bảo dưỡng định kỳ, Động cơ - Hộp số, Gầm - Lái - Phanh, Điện - Điện lạnh, Cứu hộ 24/7.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w1200">
    <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="Công Ty TNHH Sơn Tuân Auto - sontuanauto.com">
    <meta name="twitter:description" content="Gara sửa chữa, bảo dưỡng ô tô chuyên nghiệp tại 145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng.">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w256">

    <!-- Font Inter chuẩn giao diện hiện đại & Flatsome -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>

    <!-- Cấu hình Tailwind & Màu thương hiệu theo phong cách logo Sơn Tuân Auto -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            navy: '#0F2544',
                            dark: '#09172B',
                            red: '#C81E1E',
                            redHover: '#A31616',
                            gold: '#D97706',
                            light: '#F4F7FA'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Quy tắc chống tràn viền & không lệch sang phải trên mọi thiết bị */
        *, *::before, *::after {
            box-sizing: border-box;
        }
        html, body {
            width: 100%;
            max-width: 100%;
            margin: 0;
            padding: 0;
            overflow-x: hidden;
            scroll-behavior: smooth;
            font-family: 'Inter', sans-serif;
            color: #1E293B;
            background-color: #FFFFFF;
        }

        /* Khung Container chuẩn Flatsome: 95% màn hình trên máy tính, gọn gàng không tràn trên điện thoại */
        .ux-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 12px;
            padding-right: 12px;
        }
        @media (min-width: 1024px) {
            .ux-container {
                width: 95%;
                max-width: 95vw;
                padding-left: 0;
                padding-right: 0;
            }
        }

        /* Tỷ lệ chính xác cho 2 Banner tự trượt: Mobile 300x250 | Desktop 1920x1000 */
        .hero-slider-frame {
            position: relative;
            width: 100%;
            aspect-ratio: 300 / 250;
            overflow: hidden;
            background-color: #09172B;
        }
        @media (min-width: 768px) {
            .hero-slider-frame {
                aspect-ratio: 1920 / 1000;
            }
        }

        /* Chuyển cảnh mượt giữa 2 banner có kích thước hoàn toàn bằng nhau */
        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
        }
        .hero-slide.active {
            opacity: 1;
            visibility: visible;
            z-index: 10;
        }

        /* Ẩn thanh cuộn nhưng vẫn giữ khả năng vuốt mượt cho thanh danh mục phụ */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }

        /* Menu dropdown Flatsome trên máy tính */
        .nav-dropdown:hover .nav-dropdown-menu,
        .nav-dropdown:focus-within .nav-dropdown-menu {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
        }
        .nav-dropdown-menu {
            opacity: 0;
            visibility: hidden;
            transform: translateY(6px);
            transition: all 0.2s ease;
        }

        /* Hiệu ứng nhịp nhẹ cho nút liên hệ nổi */
        @keyframes softPulse {
            0%, 100% { box-shadow: 0 0 0 0 rgba(200, 30, 30, 0.45); }
            50% { box-shadow: 0 0 0 8px rgba(200, 30, 30, 0); }
        }
        .fab-pulse {
            animation: softPulse 2.2s infinite;
        }
    </style>

    <!-- Hàm xử lý dự phòng ảnh Google Drive đảm bảo tải ảnh ổn định 100% -->
    <script>
        function handleDriveImgError(img, fileId, fallbackLabel) {
            try {
                const attempt = parseInt(img.getAttribute('data-retry') || '0', 10);
                if (attempt === 0) {
                    img.setAttribute('data-retry', '1');
                    img.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w1200';
                } else if (attempt === 1) {
                    img.setAttribute('data-retry', '2');
                    img.src = 'https://drive.google.com/uc?export=view&id=' + fileId;
                } else {
                    img.onerror = null;
                    const text = encodeURIComponent(fallbackLabel || 'Son Tuan Auto');
                    img.src = 'https://placehold.co/800x550/0F2544/FFFFFF?text=' + text;
                }
            } catch (err) {
                img.onerror = null;
            }
        }
    </script>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- =====================================================================
         UX BUILDER HEADER: HÀNG 1 (LOGO NHỎ GỌN + TÌM KIẾM) | HÀNG 2 (DANH MỤC 1 HÀNG)
         (Không đặt nút Gọi ngay trên Header để tránh tràn viền)
         ===================================================================== -->
    <header id="site-header" class="sticky top-0 z-40 w-full bg-white border-b border-slate-200 shadow-sm">
        <!-- Hàng 1: Logo nhỏ gọn + Nút & Ô tìm kiếm -->
        <div class="ux-container py-2.5 md:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4 w-full">
                <!-- Logo chỉnh gọn nhỏ lại -->
                <a href="#trang-chu" class="flex items-center gap-2 sm:gap-2.5 shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w400"
                        alt="Logo Công Ty TNHH Sơn Tuân Auto"
                        class="h-9 sm:h-11 md:h-12 w-auto max-w-[115px] sm:max-w-[140px] object-contain rounded"
                        onerror="handleDriveImgError(this, '1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD', 'SON TUAN AUTO')"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-sm md:text-base font-extrabold text-brand-navy tracking-tight uppercase">SƠN TUÂN AUTO</span>
                        <span class="text-[11px] font-medium text-slate-500">sontuanauto.com</span>
                    </div>
                </a>

                <!-- Thanh tìm kiếm & nút tìm kiếm ở hàng trên -->
                <form id="header-search-form" onsubmit="handleSearchSubmit(event)" class="flex-1 max-w-md lg:max-w-lg flex items-center bg-slate-100 border border-slate-200 rounded-lg overflow-hidden focus-within:border-brand-red focus-within:bg-white transition">
                    <input
                        id="header-search-input"
                        type="text"
                        placeholder="Tìm dịch vụ bảo dưỡng, động cơ, phanh, điện lạnh..."
                        aria-label="Tìm kiếm dịch vụ Sơn Tuân Auto"
                        class="w-full min-w-0 bg-transparent px-3 py-2 text-xs sm:text-sm text-slate-800 placeholder-slate-400 focus:outline-none"
                    >
                    <button
                        type="submit"
                        aria-label="Tìm kiếm"
                        class="shrink-0 bg-brand-red hover:bg-brand-redHover text-white px-3 sm:px-4 py-2 text-xs sm:text-sm font-semibold flex items-center justify-center gap-1.5 transition cursor-pointer"
                    >
                        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 104.5 4.5a7.5 7.5 0 0012.15 12.15z"/>
                        </svg>
                        <span class="hidden sm:inline whitespace-nowrap">Tìm kiếm</span>
                    </button>
                </form>

                <!-- Nút mở danh mục trên điện thoại -->
                <button
                    type="button"
                    id="mobile-menu-toggle"
                    onclick="toggleMobileMenu()"
                    aria-label="Mở danh mục trang web"
                    class="lg:hidden shrink-0 inline-flex items-center justify-center p-2 rounded-lg border border-slate-200 bg-slate-50 text-brand-navy hover:bg-slate-100 transition"
                >
                    <svg id="icon-menu-open" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16"/>
                    </svg>
                    <svg id="icon-menu-close" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/>
                    </svg>
                </button>
            </div>
        </div>

        <!-- Hàng 2 (Desktop): Thanh danh mục 1 hàng gọn đẹp chuẩn Flatsome, không xuống dòng tên danh mục -->
        <nav aria-label="Danh mục chính" class="hidden lg:block w-full bg-brand-navy border-t border-slate-800/30">
            <div class="ux-container">
                <ul class="flex items-center justify-center flex-nowrap gap-1 xl:gap-3 py-0 m-0 list-none">
                    <li class="shrink-0">
                        <a href="#trang-chu" class="inline-flex items-center px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            Trang chủ
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#gioi-thieu" class="inline-flex items-center px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            Giới thiệu
                        </a>
                    </li>
                    <li class="relative shrink-0 nav-dropdown">
                        <a href="#dich-vu-sua-chua" class="inline-flex items-center gap-1 px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            <span>Dịch vụ sửa chữa</span>
                            <svg class="w-3.5 h-3.5 opacity-80" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7"/>
                            </svg>
                        </a>
                        <!-- Danh mục con 5 dịch vụ sửa chữa -->
                        <ul class="nav-dropdown-menu absolute left-0 top-full w-72 bg-white text-slate-800 rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
                            <li>
                                <a href="#dich-vu-sua-chua" onclick="filterServices('bao-duong')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                                    Bảo dưỡng định kỳ
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu-sua-chua" onclick="filterServices('dong-co')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                                    Sửa chữa Động cơ – Hộp số
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu-sua-chua" onclick="filterServices('gam-lai')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                                    Sửa chữa Hệ thống Gầm – Lái – Phanh
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu-sua-chua" onclick="filterServices('dien-lanh')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                                    Điện – Điện lạnh ô tô
                                </a>
                            </li>
                            <li>
                                <a href="#dich-vu-sua-chua" onclick="filterServices('cuu-ho')" class="block px-4 py-2.5 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red transition">
                                    Cứu hộ ô tô 24/7
                                </a>
                            </li>
                        </ul>
                    </li>
                    <li class="shrink-0">
                        <a href="#bang-gia" class="inline-flex items-center px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            Bảng giá
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#tin-tuc" class="inline-flex items-center px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            Tin tức
                        </a>
                    </li>
                    <li class="shrink-0">
                        <a href="#lien-he" class="inline-flex items-center px-3 xl:px-4 py-3 text-[13px] font-semibold uppercase tracking-wide text-white hover:text-amber-300 hover:bg-white/10 transition whitespace-nowrap">
                            Liên hệ
                        </a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- Thanh danh mục cuộn gọn trên điện thoại (hiển thị đẹp, chạm nhanh) -->
        <div class="lg:hidden w-full bg-brand-navy border-t border-slate-800/30">
            <div class="flex items-center flex-nowrap overflow-x-auto no-scrollbar px-2 py-2 gap-1.5">
                <a href="#trang-chu" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-white bg-white/10 whitespace-nowrap">Trang chủ</a>
                <a href="#gioi-thieu" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-slate-100 hover:bg-white/10 whitespace-nowrap">Giới thiệu</a>
                <a href="#dich-vu-sua-chua" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-slate-100 hover:bg-white/10 whitespace-nowrap">Dịch vụ sửa chữa</a>
                <a href="#bang-gia" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-slate-100 hover:bg-white/10 whitespace-nowrap">Bảng giá</a>
                <a href="#tin-tuc" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-slate-100 hover:bg-white/10 whitespace-nowrap">Tin tức</a>
                <a href="#lien-he" class="shrink-0 px-2.5 py-1.5 rounded text-[11px] font-semibold uppercase text-slate-100 hover:bg-white/10 whitespace-nowrap">Liên hệ</a>
            </div>
        </div>

        <!-- Menu xổ chi tiết trên điện thoại (bao gồm 5 mục con dịch vụ) -->
        <div id="mobile-menu-panel" class="hidden lg:hidden w-full bg-white border-t border-slate-200 shadow-lg">
            <div class="px-4 py-3 space-y-1 text-sm">
                <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2 font-semibold text-brand-navy border-b border-slate-100">Trang chủ</a>
                <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2 font-semibold text-brand-navy border-b border-slate-100">Giới thiệu</a>
                <div class="py-2 border-b border-slate-100">
                    <a href="#dich-vu-sua-chua" onclick="closeMobileMenu()" class="block font-semibold text-brand-red mb-1.5">Dịch vụ sửa chữa</a>
                    <div class="pl-3 space-y-1.5 text-[13px] text-slate-600 border-l-2 border-slate-200">
                        <a href="#dich-vu-sua-chua" onclick="filterServices('bao-duong'); closeMobileMenu();" class="block py-1 hover:text-brand-red">Bảo dưỡng định kỳ</a>
                        <a href="#dich-vu-sua-chua" onclick="filterServices('dong-co'); closeMobileMenu();" class="block py-1 hover:text-brand-red">Sửa chữa Động cơ – Hộp số</a>
                        <a href="#dich-vu-sua-chua" onclick="filterServices('gam-lai'); closeMobileMenu();" class="block py-1 hover:text-brand-red">Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
                        <a href="#dich-vu-sua-chua" onclick="filterServices('dien-lanh'); closeMobileMenu();" class="block py-1 hover:text-brand-red">Điện – Điện lạnh ô tô</a>
                        <a href="#dich-vu-sua-chua" onclick="filterServices('cuu-ho'); closeMobileMenu();" class="block py-1 hover:text-brand-red">Cứu hộ ô tô 24/7</a>
                    </div>
                </div>
                <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2 font-semibold text-brand-navy border-b border-slate-100">Bảng giá</a>
                <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2 font-semibold text-brand-navy border-b border-slate-100">Tin tức</a>
                <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2 font-semibold text-brand-navy">Liên hệ</a>
            </div>
        </div>
    </header>

    <!-- =====================================================================
         UX BUILDER SECTION 1: 2 ẢNH BANNER TỰ TRƯỢT CHUYÊN NGHIỆP
         Desktop: 1920 x 1000 px | Mobile: 300 x 250 px
         Chữ nằm gọn hoàn toàn bên trong, cách xa viền ảnh, không bị thiếu chữ
         ===================================================================== -->
    <section id="trang-chu" class="w-full bg-slate-100 pt-2 pb-4 md:pt-4 md:pb-6">
        <div class="ux-container">
            <div id="hero-slider" class="hero-slider-frame rounded-xl shadow-md select-none">

                <!-- Banner 1: Gara Sơn Tuân Auto - Trung tâm bảo dưỡng & sửa chữa toàn diện -->
                <div class="hero-slide active" data-slide="0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1MtQyxLcfOnNqDzraWxExHHYtY12sls0b=w1920"
                        alt="Xưởng sửa chữa Công Ty TNHH Sơn Tuân Auto tại 145-147 Phạm Hùng, Đà Nẵng"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, '1MtQyxLcfOnNqDzraWxExHHYtY12sls0b', 'SON TUAN AUTO DA NANG')"
                    >
                    <!-- Lớp phủ tối dịu đảm bảo chữ sắc nét, dễ đọc trên cả mobile & desktop -->
                    <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-dark/70 to-brand-dark/45"></div>

                    <!-- Vùng nội dung an toàn: padding lớn cách xa viền ảnh banner -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                        <div class="w-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-12 lg:px-28 lg:py-16 max-w-4xl text-center md:text-left">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                CÔNG TY TNHH SƠN TUÂN AUTO
                            </p>
                            <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 md:mb-4">
                                Gara Sửa Chữa &amp; Bảo Dưỡng Ô Tô Chuyên Nghiệp Đà Nẵng
                            </h1>
                            <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-2xl mx-auto md:mx-0">
                                Bảo dưỡng định kỳ, sửa chữa Động cơ – Hộp số, Gầm – Lái – Phanh, Điện lạnh &amp; Cứu hộ 24/7 tại 145-147 Phạm Hùng, P. Hoà Xuân.
                            </p>
                            <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                <a href="#form-bao-gia" class="inline-flex items-center justify-center bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm md:text-base font-bold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow transition">
                                    Yêu Cầu Báo Giá
                                </a>
                                <a href="#dich-vu-sua-chua" class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg backdrop-blur-sm transition">
                                    Xem Dịch Vụ
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Banner 2: Trang thiết bị hiện đại, chẩn đoán chuẩn xác & cứu hộ 24/7 -->
                <div class="hero-slide" data-slide="1">
                    <img
                        src="https://lh3.googleusercontent.com/d/1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA=w1920"
                        alt="Cơ sở vật chất hiện đại tại Gara Sơn Tuân Auto Đà Nẵng"
                        class="w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, '1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA', 'BAO DUONG O TO CHUYEN SAU')"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-brand-dark/90 via-brand-dark/70 to-brand-dark/45"></div>

                    <!-- Vùng nội dung an toàn: cách xa viền ảnh banner -->
                    <div class="absolute inset-0 flex items-center justify-center md:justify-start">
                        <div class="w-full px-8 py-6 sm:px-14 sm:py-10 md:px-20 md:py-12 lg:px-28 lg:py-16 max-w-4xl text-center md:text-left">
                            <p class="text-[10px] sm:text-xs md:text-sm font-semibold uppercase tracking-widest text-amber-300 mb-1.5 md:mb-3">
                                MINH BẠCH – CHUẨN XÁC – TẬN TÂM
                            </p>
                            <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold text-white leading-tight mb-2 md:mb-4">
                                Phụ Tùng Chính Hãng – Cứu Hộ Ô Tô 24/7 Nhanh Chóng
                            </h2>
                            <p class="text-[11px] sm:text-sm md:text-base lg:text-lg text-slate-200 leading-snug md:leading-relaxed mb-3.5 md:mb-6 max-w-2xl mx-auto md:mx-0">
                                Đội ngũ kỹ thuật viên tay nghề cao, máy đọc lỗi chuyên dụng, báo giá rõ ràng trước khi sửa chữa. Hotline hỗ trợ: 0914.744.858.
                            </p>
                            <div class="flex flex-wrap items-center justify-center md:justify-start gap-2 sm:gap-3">
                                <a href="tel:0914744858" class="inline-flex items-center justify-center bg-brand-red hover:bg-brand-redHover text-white text-[11px] sm:text-sm md:text-base font-bold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg shadow transition">
                                    Gọi 0914.744.858
                                </a>
                                <a href="#bang-gia" class="inline-flex items-center justify-center bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-sm md:text-base font-semibold px-3.5 py-2 sm:px-6 sm:py-3 rounded-lg backdrop-blur-sm transition">
                                    Xem Bảng Giá
                                </a>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng Trái / Phải nằm gọn sát cạnh không đè chữ -->
                <button
                    type="button"
                    onclick="changeSlide(-1)"
                    aria-label="Banner trước"
                    class="absolute left-2 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition cursor-pointer"
                >
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/>
                    </svg>
                </button>
                <button
                    type="button"
                    onclick="changeSlide(1)"
                    aria-label="Banner tiếp theo"
                    class="absolute right-2 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/40 hover:bg-brand-red text-white flex items-center justify-center transition cursor-pointer"
                >
                    <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/>
                    </svg>
                </button>

                <!-- Chấm chuyển slide -->
                <div class="absolute bottom-2.5 md:bottom-5 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" onclick="goToSlide(0)" id="dot-0" aria-label="Chuyển banner 1" class="w-6 h-2 rounded-full bg-brand-red transition-all cursor-pointer"></button>
                    <button type="button" onclick="goToSlide(1)" id="dot-1" aria-label="Chuyển banner 2" class="w-2.5 h-2 rounded-full bg-white/60 hover:bg-white transition-all cursor-pointer"></button>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 2: 4 GIÁ TRỊ CAM KẾT (MẪU OTOBAOKHOA / FLATSOME)
         ===================================================================== -->
    <section class="w-full py-6 md:py-8 bg-white border-b border-slate-100">
        <div class="ux-container">
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5">
                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3.5 md:p-5 flex flex-col sm:flex-row items-start sm:items-center gap-3">
                    <div class="w-10 h-10 shrink-0 rounded-lg bg-brand-navy text-white flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Bảo Hành Chu Đáo</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Phụ tùng chính hãng, xuất xứ rõ ràng</p>
                    </div>
                </div>

                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3.5 md:p-5 flex flex-col sm:flex-row items-start sm:items-center gap-3">
                    <div class="w-10 h-10 shrink-0 rounded-lg bg-brand-red text-white flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu Hộ Ô Tô 24/7</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh chóng mọi tuyến đường</p>
                    </div>
                </div>

                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3.5 md:p-5 flex flex-col sm:flex-row items-start sm:items-center gap-3">
                    <div class="w-10 h-10 shrink-0 rounded-lg bg-brand-navy text-white flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/>
                            <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ Thuật Viên Giỏi</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Chẩn đoán đúng bệnh, xử lý triệt để</p>
                    </div>
                </div>

                <div class="bg-slate-50 border border-slate-200/80 rounded-xl p-3.5 md:p-5 flex flex-col sm:flex-row items-start sm:items-center gap-3">
                    <div class="w-10 h-10 shrink-0 rounded-lg bg-brand-red text-white flex items-center justify-center">
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 14l6-6m-5.5.5h.01m4.99 5h.01M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16l3.5-2 3.5 2 3.5-2 3.5 2z"/>
                        </svg>
                    </div>
                    <div>
                        <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Minh Bạch Giá Cả</h3>
                        <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Báo giá rõ ràng trước khi sửa chữa</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 3: GIỚI THIỆU CÔNG TY TNHH SƠN TUÂN AUTO
         ===================================================================== -->
    <section id="gioi-thieu" class="w-full py-10 md:py-14 bg-white">
        <div class="ux-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                <!-- Cột trái: Ảnh xưởng thực tế sạch sẽ (không nhãn dán) -->
                <div class="lg:col-span-6">
                    <div class="grid grid-cols-2 gap-3">
                        <div class="col-span-2 overflow-hidden rounded-xl border border-slate-200 shadow-sm aspect-[16/10] bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1MtQyxLcfOnNqDzraWxExHHYtY12sls0b=w1200"
                                alt="Mặt tiền Gara Công Ty TNHH Sơn Tuân Auto 145-147 Phạm Hùng"
                                class="w-full h-full object-cover"
                                loading="lazy"
                                onerror="handleDriveImgError(this, '1MtQyxLcfOnNqDzraWxExHHYtY12sls0b', 'Gara Son Tuan Auto')"
                            >
                        </div>
                        <div class="overflow-hidden rounded-xl border border-slate-200 shadow-sm aspect-[4/3] bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA=w800"
                                alt="Khu vực xưởng sửa chữa ô tô Sơn Tuân Auto"
                                class="w-full h-full object-cover"
                                loading="lazy"
                                onerror="handleDriveImgError(this, '1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA', 'Xuong Sua Chua')"
                            >
                        </div>
                        <div class="overflow-hidden rounded-xl border border-slate-200 shadow-sm aspect-[4/3] bg-slate-100">
                            <img
                                src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w800"
                                alt="Kỹ thuật viên bảo dưỡng xe tại Sơn Tuân Auto"
                                class="w-full h-full object-cover"
                                loading="lazy"
                                onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Ky Thuat Vien')"
                            >
                        </div>
                    </div>
                </div>

                <!-- Cột phải: Nội dung giới thiệu doanh nghiệp -->
                <div class="lg:col-span-6">
                    <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-2">VỀ CÔNG TY TNHH SƠN TUÂN AUTO</p>
                    <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy leading-snug mb-4">
                        Điểm Đến Tin Cậy Cho Mọi Nhu Cầu Bảo Dưỡng &amp; Sửa Chữa Ô Tô Tại Đà Nẵng
                    </h2>
                    <p class="text-sm md:text-base text-slate-600 leading-relaxed mb-4">
                        Tọa lạc tại vị trí thuận tiện trên trục đường chính <strong>145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng</strong>, <strong>Công Ty TNHH Sơn Tuân Auto</strong> chuyên cung cấp giải pháp bảo dưỡng định kỳ, sửa chữa máy – gầm – điện – điện lạnh chuyên sâu và cứu hộ giao thông 24/7 cho các dòng xe du lịch phổ thông đến cao cấp.
                    </p>
                    <p class="text-sm md:text-base text-slate-600 leading-relaxed mb-5">
                        Với trang thiết bị cầu nâng hiện đại, máy đọc lỗi chẩn đoán chuyên hãng cùng đội ngũ thợ lành nghề tận tâm, Sơn Tuân Auto cam kết kiểm tra đúng lỗi, báo giá minh bạch từng hạng mục và sử dụng dầu nhớt, phụ tùng chính hãng giúp xe của quý khách vận hành bền bỉ, an toàn trên mọi hành trình.
                    </p>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-6">
                        <div class="flex items-start gap-2.5 p-3 rounded-lg bg-slate-50 border border-slate-200/70">
                            <span class="mt-0.5 text-brand-red font-bold">✓</span>
                            <div class="text-xs sm:text-sm text-slate-700">
                                <strong class="block text-brand-navy">Quy trình chuẩn xác</strong>
                                Kiểm tra tổng quát và thông báo tình trạng xe rõ ràng.
                            </div>
                        </div>
                        <div class="flex items-start gap-2.5 p-3 rounded-lg bg-slate-50 border border-slate-200/70">
                            <span class="mt-0.5 text-brand-red font-bold">✓</span>
                            <div class="text-xs sm:text-sm text-slate-700">
                                <strong class="block text-brand-navy">Thiết bị chuyên dụng</strong>
                                Hệ thống cầu nâng, máy chẩn đoán OBD-II &amp; dụng cụ tiêu chuẩn.
                            </div>
                        </div>
                    </div>

                    <div class="flex flex-wrap items-center gap-3">
                        <a href="#form-bao-gia" class="inline-flex items-center justify-center bg-brand-navy hover:bg-brand-dark text-white text-sm font-semibold px-5 py-2.5 rounded-lg transition">
                            Đặt Lịch Bảo Dưỡng
                        </a>
                        <a href="#ban-do-fanpage" class="inline-flex items-center justify-center border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-sm font-semibold px-5 py-2.5 rounded-lg transition">
                            Xem Vị Trí Gara
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 4: DỊCH VỤ SỬA CHỮA (2 CỘT TRÊN MOBILE, 3 CỘT DESKTOP)
         Tên sản phẩm/dịch vụ hiển thị đầy đủ, không cắt chữ, không tràn viền, không nhãn dán
         ===================================================================== -->
    <section id="dich-vu-sua-chua" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200/70">
        <div class="ux-container">
            <!-- Tiêu đề mục & bộ lọc danh mục chữ nhỏ gọn -->
            <div class="text-center max-w-3xl mx-auto mb-6 md:mb-8">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">DỊCH VỤ CHỦ LỰC</p>
                <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy mb-2">
                    Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng Ô Tô
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-slate-600">
                    Đáp ứng toàn diện các hạng mục chăm sóc kỹ thuật ô tô theo đúng tiêu chuẩn nhà sản xuất.
                </p>
            </div>

            <!-- Thanh danh mục lọc nhanh chữ nhỏ gọn, viết liền 1 hàng không gãy chữ -->
            <div class="flex items-center justify-start lg:justify-center flex-nowrap overflow-x-auto no-scrollbar gap-2 pb-4 mb-3">
                <button type="button" onclick="filterServices('all')" data-cat="all" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-brand-navy text-white whitespace-nowrap transition cursor-pointer">
                    Tất cả dịch vụ
                </button>
                <button type="button" onclick="filterServices('bao-duong')" data-cat="bao-duong" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red hover:text-brand-red whitespace-nowrap transition cursor-pointer">
                    Bảo dưỡng định kỳ
                </button>
                <button type="button" onclick="filterServices('dong-co')" data-cat="dong-co" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red hover:text-brand-red whitespace-nowrap transition cursor-pointer">
                    Động cơ – Hộp số
                </button>
                <button type="button" onclick="filterServices('gam-lai')" data-cat="gam-lai" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red hover:text-brand-red whitespace-nowrap transition cursor-pointer">
                    Gầm – Lái – Phanh
                </button>
                <button type="button" onclick="filterServices('dien-lanh')" data-cat="dien-lanh" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red hover:text-brand-red whitespace-nowrap transition cursor-pointer">
                    Điện – Điện lạnh
                </button>
                <button type="button" onclick="filterServices('cuu-ho')" data-cat="cuu-ho" class="service-tab shrink-0 px-3 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-200 hover:border-brand-red hover:text-brand-red whitespace-nowrap transition cursor-pointer">
                    Cứu hộ 24/7
                </button>
            </div>

            <!-- Thông báo kết quả tìm kiếm (chỉ hiển thị khi người dùng tìm kiếm) -->
            <div id="search-status-bar" class="hidden mb-4 p-3 rounded-lg bg-white border border-slate-200 flex items-center justify-between gap-2 text-xs sm:text-sm">
                <span id="search-status-text" class="text-slate-700"></span>
                <button type="button" onclick="resetSearch()" class="text-brand-red font-semibold hover:underline shrink-0 cursor-pointer">Xem tất cả</button>
            </div>

            <!-- Lưới sản phẩm / dịch vụ: 2 cột trên điện thoại, 3 cột trên máy tính -->
            <div id="services-grid" class="grid grid-cols-2 lg:grid-cols-3 gap-3 sm:gap-4 md:gap-6">

                <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="bao-duong" data-keywords="bao duong dinh ky thay nhot loc nhot loc gio 5000km 10000km 40000km">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w900"
                            alt="Bảo dưỡng định kỳ ô tô tại Sơn Tuân Auto"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0', 'Bao Duong Dinh Ky')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Bảo dưỡng định kỳ
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...) giúp xe vận hành êm ái và bền bỉ.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(0)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="#form-bao-gia" onclick="prefillService('Bảo dưỡng định kỳ')" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Báo giá
                            </a>
                        </div>
                    </div>
                </article>

                <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="dong-co" data-keywords="sua chua dong co hop so dai tu may hop so tu dong so san chay nhot may yeu hao xang">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w900"
                            alt="Sửa chữa Động cơ - Hộp số tại Sơn Tuân Auto"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 'Dong Co Hop So')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Sửa chữa Động cơ – Hộp số
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, rung giật và tình trạng hao xăng.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(1)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="#form-bao-gia" onclick="prefillService('Sửa chữa Động cơ – Hộp số')" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Báo giá
                            </a>
                        </div>
                    </div>
                </article>

                <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="gam-lai" data-keywords="sua chua he thong gam lai phanh can chinh thuoc lai thay phuoc giam xoc thang ro tuyn">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w900"
                            alt="Sửa chữa Hệ thống Gầm - Lái - Phanh tại Sơn Tuân Auto"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0', 'Gam Lai Phanh')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Sửa chữa Hệ thống Gầm – Lái – Phanh
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn và xử lý tiếng kêu gầm.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(2)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="#form-bao-gia" onclick="prefillService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Báo giá
                            </a>
                        </div>
                    </div>
                </article>

                <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="dien-lanh" data-keywords="dien dien lanh o to dieu hoa bom gas ve sinh dan lanh chan doan loi may doc loi khoi dong may phat">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w900"
                            alt="Sửa chữa Điện - Điện lạnh ô tô tại Sơn Tuân Auto"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ', 'Dien Dien Lanh')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Điện – Điện lạnh ô tô
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(3)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="#form-bao-gia" onclick="prefillService('Điện – Điện lạnh ô tô')" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Báo giá
                            </a>
                        </div>
                    </div>
                </article>

                <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="cuu-ho" data-keywords="cuu ho o to 24 7 kich binh ac quy thay lop du phong cau keo xe su co">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w900"
                            alt="Cứu hộ ô tô 24/7 Sơn Tuân Auto Đà Nẵng"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514', 'Cuu Ho 24/7')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Cứu hộ ô tô 24/7
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Kích bình ắc quy tận nơi, thay lốp dự phòng nhanh chóng, cẩu kéo xe gặp sự cố về xưởng an toàn 24/7.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(4)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="tel:0914744858" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Gọi ngay
                            </a>
                        </div>
                    </div>
                </article>

                <!-- Dịch vụ 6: Phụ tùng & Dầu nhớt chính hãng (cân đối 2 cột mobile & 3 cột desktop) -->
                <article class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col" data-category="bao-duong" data-keywords="phu tung dau nhot chinh hang kiem tra tong quat thay loc ac quy">
                    <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w900"
                            alt="Cung cấp phụ tùng và kiểm tra xe tổng quát tại Sơn Tuân Auto"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Phu Tung Chinh Hang')"
                        >
                    </div>
                    <div class="p-3 sm:p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <h3 class="text-[13px] sm:text-sm md:text-base font-bold text-brand-navy leading-snug break-words mb-1.5 md:mb-2">
                                Phụ tùng &amp; Kiểm tra tổng quát
                            </h3>
                            <p class="text-[11px] sm:text-xs md:text-sm text-slate-600 leading-relaxed mb-3">
                                Cung cấp phụ tùng thay thế chính hãng, dầu nhớt cao cấp, kiểm tra an toàn tổng quát trước đăng kiểm và đi xa.
                            </p>
                        </div>
                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2">
                            <button type="button" onclick="openServiceDetail(5)" class="text-[11px] sm:text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                                Xem chi tiết →
                            </button>
                            <a href="#form-bao-gia" onclick="prefillService('Phụ tùng & Kiểm tra tổng quát')" class="text-[11px] sm:text-xs font-semibold text-brand-navy hover:underline">
                                Báo giá
                            </a>
                        </div>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 5: BẢNG GIÁ DỊCH VỤ THAM KHẢO MINH BẠCH
         ===================================================================== -->
    <section id="bang-gia" class="w-full py-10 md:py-14 bg-white">
        <div class="ux-container">
            <div class="text-center max-w-3xl mx-auto mb-7 md:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">BẢNG GIÁ THAM KHẢO</p>
                <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy mb-2">
                    Bảng Giá Bảo Dưỡng &amp; Sửa Chữa Ô Tô
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-slate-600">
                    Chi phí minh bạch, kiểm tra thực tế và báo giá chi tiết từng hạng mục trước khi thực hiện.
                </p>
            </div>

            <div class="w-full overflow-x-auto rounded-xl border border-slate-200 shadow-sm">
                <table class="w-full text-left border-collapse min-w-[540px]">
                    <thead>
                        <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                            <th class="py-3.5 px-4 font-semibold">Hạng mục dịch vụ</th>
                            <th class="py-3.5 px-4 font-semibold">Nội dung thực hiện tiêu chuẩn</th>
                            <th class="py-3.5 px-4 font-semibold whitespace-nowrap">Chi phí tham khảo</th>
                            <th class="py-3.5 px-4 font-semibold text-center whitespace-nowrap">Đặt lịch</th>
                        </tr>
                    </thead>
                    <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700 bg-white">
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp 5.000km – 10.000km</td>
                            <td class="py-3.5 px-4">Thay nhớt động cơ, thay lọc nhớt, vệ sinh lọc gió động cơ &amp; điều hòa, kiểm tra gầm phanh.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 650.000đ</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="#form-bao-gia" onclick="prefillService('Bảo dưỡng cấp 5.000km – 10.000km')" class="inline-block bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Nhận báo giá</a>
                            </td>
                        </tr>
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Bảo dưỡng cấp lớn 40.000km+</td>
                            <td class="py-3.5 px-4">Thay dầu máy, dầu hộp số, dầu phanh, nước làm mát, lọc nhiên liệu, bugi, bảo dưỡng 4 bánh phanh.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 2.200.000đ</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="#form-bao-gia" onclick="prefillService('Bảo dưỡng cấp lớn 40.000km+')" class="inline-block bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Nhận báo giá</a>
                            </td>
                        </tr>
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                            <td class="py-3.5 px-4">Kiểm tra chẩn đoán, xử lý chảy nhớt, máy yếu, hao xăng, sửa chữa hộp số tự động / số sàn, đại tu máy.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Kiểm tra &amp; báo giá</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="#form-bao-gia" onclick="prefillService('Sửa chữa Động cơ – Hộp số')" class="inline-block bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Nhận báo giá</a>
                            </td>
                        </tr>
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                            <td class="py-3.5 px-4">Cân chỉnh thước lái, thay má phanh, láng đĩa phanh, thay phuộc giảm xóc, thay rô-tuyn, cao su càng A.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="#form-bao-gia" onclick="prefillService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="inline-block bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Nhận báo giá</a>
                            </td>
                        </tr>
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                            <td class="py-3.5 px-4">Đọc lỗi chuyên dụng OBD-II, vệ sinh dàn lạnh, nạp gas điều hòa chuẩn hãng, sửa máy phát/củ đề.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="#form-bao-gia" onclick="prefillService('Điện – Điện lạnh ô tô')" class="inline-block bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Nhận báo giá</a>
                            </td>
                        </tr>
                        <tr class="hover:bg-slate-50 transition">
                            <td class="py-3.5 px-4 font-bold text-brand-navy">Cứu hộ ô tô 24/7</td>
                            <td class="py-3.5 px-4">Kích bình ắc quy lưu động, thay lốp dự phòng, cẩu kéo xe gặp sự cố khu vực Đà Nẵng &amp; lân cận.</td>
                            <td class="py-3.5 px-4 font-bold text-brand-red whitespace-nowrap">Từ 250.000đ</td>
                            <td class="py-3.5 px-4 text-center">
                                <a href="tel:0914744858" class="inline-block bg-brand-red hover:bg-brand-redHover text-white text-xs font-semibold px-3 py-1.5 rounded-md transition whitespace-nowrap">Gọi 0914.744.858</a>
                            </td>
                        </tr>
                    </tbody>
                </table>
            </div>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-3 text-center">
                * Giá trên mang tính tham khảo tùy theo dòng xe (4 chỗ, 7 chỗ, bán tải, xe sang) và loại dầu nhớt/phụ tùng khách hàng lựa chọn. Gọi <strong>0914.744.858</strong> để nhận báo giá chính xác theo biển số/dòng xe.
            </p>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 6: HÌNH ẢNH THỰC TẾ TẠI GARA SƠN TUÂN AUTO
         (Đưa đầy đủ toàn bộ ảnh thực tế gara người dùng cung cấp + xem phóng to)
         ===================================================================== -->
    <section id="hinh-anh-gara" class="w-full py-10 md:py-14 bg-brand-light border-y border-slate-200/70">
        <div class="ux-container">
            <div class="text-center max-w-3xl mx-auto mb-7 md:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">HOẠT ĐỘNG TẠI XƯỞNG</p>
                <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy mb-2">
                    Hình Ảnh Thực Tế Tại Gara Sơn Tuân Auto
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-slate-600">
                    Không gian xưởng rộng rãi, quy trình tiếp nhận và sửa chữa thực tế tại 145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng.
                </p>
            </div>

            <!-- Lưới ảnh thực tế: 2 cột mobile, 3 cột tablet, 4-5 cột desktop gọn đẹp -->
            <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-3.5">
                <!-- Ảnh 1 -->
                <button type="button" onclick="openLightbox('1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Khu vực bảo dưỡng xe tại Gara Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1jExzF72wBtUtRnMLuPbChR_xIO2amiqy=w700" alt="Thực tế bảo dưỡng xe tại Sơn Tuân Auto 1" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 'Hinh Anh Gara 1')">
                </button>
                <!-- Ảnh 2 -->
                <button type="button" onclick="openLightbox('1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Kiểm tra kỹ thuật ô tô tại Gara Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 2" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 'Hinh Anh Gara 2')">
                </button>
                <!-- Ảnh 3 -->
                <button type="button" onclick="openLightbox('19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Hệ thống cầu nâng sửa chữa tại Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/19FKSSFk_7mhto7FhTzZSajWCLP2X7oby=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 3" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 'Hinh Anh Gara 3')">
                </button>
                <!-- Ảnh 4 -->
                <button type="button" onclick="openLightbox('1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Đội ngũ kỹ thuật viên thực hiện bảo dưỡng')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 4" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 'Hinh Anh Gara 4')">
                </button>
                <!-- Ảnh 5 -->
                <button type="button" onclick="openLightbox('1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Sửa chữa chuyên sâu tại Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 5" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', 'Hinh Anh Gara 5')">
                </button>
                <!-- Ảnh 6 -->
                <button type="button" onclick="openLightbox('1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Chăm sóc và kiểm tra động cơ tại xưởng')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 6" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', 'Hinh Anh Gara 6')">
                </button>
                <!-- Ảnh 7 -->
                <button type="button" onclick="openLightbox('1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Bảo dưỡng hệ thống phanh gầm tại Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 7" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', 'Hinh Anh Gara 7')">
                </button>
                <!-- Ảnh 8 -->
                <button type="button" onclick="openLightbox('1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Khách hàng tin tưởng đưa xe đến Sơn Tuân Auto')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 8" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', 'Hinh Anh Gara 8')">
                </button>
                <!-- Ảnh 9 -->
                <button type="button" onclick="openLightbox('1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Không gian tiếp nhận và sửa chữa xe chuyên nghiệp')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z=w700" alt="Thực tế sửa chữa xe tại Sơn Tuân Auto 9" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', 'Hinh Anh Gara 9')">
                </button>
                <!-- Ảnh 10 (Toàn cảnh Gara) -->
                <button type="button" onclick="openLightbox('1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA', 'Toàn cảnh Gara Sơn Tuân Auto 145-147 Phạm Hùng')" class="group overflow-hidden rounded-xl border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer focus:outline-none">
                    <img src="https://lh3.googleusercontent.com/d/1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA=w700" alt="Toàn cảnh Gara Sơn Tuân Auto Đà Nẵng" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" loading="lazy" onerror="handleDriveImgError(this, '1Tvnm0EXI0Kv5TQkNIXdmuwSv9WnQ50HA', 'Toan Canh Gara')">
                </button>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 7: DANH MỤC CÁC BÀI VIẾT & TIN TỨC TRANG CHỦ
         ===================================================================== -->
    <section id="tin-tuc" class="w-full py-10 md:py-14 bg-white">
        <div class="ux-container">
            <div class="text-center max-w-3xl mx-auto mb-7 md:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">TIN TỨC &amp; KINH NGHIỆM</p>
                <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy mb-2">
                    Danh Mục Các Bài Viết Chăm Sóc Xe
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-slate-600">
                    Cập nhật kiến thức bảo dưỡng, kinh nghiệm nhận biết hư hỏng sớm và mẹo sử dụng ô tô an toàn, tiết kiệm.
                </p>
            </div>

            <!-- Danh mục bài viết (3 bài sử dụng đúng 3 ảnh tin tức được cung cấp) -->
            <div class="grid grid-cols-1 md:grid-cols-3 gap-5 md:gap-6">

                <!-- Bài viết 1 -->
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1=w900"
                            alt="Các mốc bảo dưỡng ô tô định kỳ quan trọng"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1', 'Tin Tuc 1')"
                        >
                    </div>
                    <div class="p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[11px] font-medium text-slate-400 mb-1.5">Cẩm nang bảo dưỡng • Sơn Tuân Auto</p>
                            <h3 class="text-sm md:text-base font-bold text-brand-navy leading-snug mb-2">
                                Lịch Bảo Dưỡng Ô Tô Định Kỳ Theo Mốc 5.000km – 10.000km – 40.000km
                            </h3>
                            <p class="text-xs md:text-sm text-slate-600 leading-relaxed mb-4">
                                Bảo dưỡng đúng cấp giúp động cơ luôn êm ái, tiết kiệm nhiên liệu và phát hiện sớm các chi tiết hao mòn trước khi gây hư hỏng nặng.
                            </p>
                        </div>
                        <button type="button" onclick="openArticleModal(0)" class="inline-flex items-center text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                            Đọc bài viết →
                        </button>
                    </div>
                </article>

                <!-- Bài viết 2 -->
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1=w900"
                            alt="Dấu hiệu hệ thống gầm lái phanh cần kiểm tra"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1', 'Tin Tuc 2')"
                        >
                    </div>
                    <div class="p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[11px] font-medium text-slate-400 mb-1.5">Kỹ thuật an toàn • Sơn Tuân Auto</p>
                            <h3 class="text-sm md:text-base font-bold text-brand-navy leading-snug mb-2">
                                5 Dấu Hiệu Hệ Thống Gầm – Lái – Phanh Ô Tô Cần Kiểm Tra Ngay
                            </h3>
                            <p class="text-xs md:text-sm text-slate-600 leading-relaxed mb-4">
                                Vô lăng bị lệch, đạp phanh kêu rít, xe xóc mạnh khi qua gờ giảm tốc hay lốp mòn không đều là những cảnh báo không thể bỏ qua.
                            </p>
                        </div>
                        <button type="button" onclick="openArticleModal(1)" class="inline-flex items-center text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                            Đọc bài viết →
                        </button>
                    </div>
                </article>

                <!-- Bài viết 3 -->
                <article class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
                    <div class="w-full aspect-[16/10] bg-slate-100 overflow-hidden">
                        <img
                            src="https://lh3.googleusercontent.com/d/1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI=w900"
                            alt="Kinh nghiệm chăm sóc điều hòa và điện ô tô"
                            class="w-full h-full object-cover hover:scale-105 transition duration-300"
                            loading="lazy"
                            onerror="handleDriveImgError(this, '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI', 'Tin Tuc 3')"
                        >
                    </div>
                    <div class="p-4 md:p-5 flex-1 flex flex-col justify-between">
                        <div>
                            <p class="text-[11px] font-medium text-slate-400 mb-1.5">Điện – Điện lạnh • Sơn Tuân Auto</p>
                            <h3 class="text-sm md:text-base font-bold text-brand-navy leading-snug mb-2">
                                Nguyên Nhân Điều Hòa Ô Tô Kém Mát &amp; Cách Chẩn Đoán Lỗi Điện Chuẩn Xác
                            </h3>
                            <p class="text-xs md:text-sm text-slate-600 leading-relaxed mb-4">
                                Thời tiết nắng nóng tại Đà Nẵng khiến hệ thống lạnh hoạt động cường độ cao. Tìm hiểu lịch vệ sinh dàn lạnh và kiểm tra gas chuẩn kỹ thuật.
                            </p>
                        </div>
                        <button type="button" onclick="openArticleModal(2)" class="inline-flex items-center text-xs md:text-sm font-semibold text-brand-red hover:text-brand-navy transition cursor-pointer">
                            Đọc bài viết →
                        </button>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 8: FORM YÊU CẦU & BÁO GIÁ NGAY TRÊN TRANG CHỦ
         ===================================================================== -->
    <section id="form-bao-gia" class="w-full py-10 md:py-14 bg-brand-navy text-white">
        <div class="ux-container">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
                <!-- Cột thông tin hỗ trợ nhanh -->
                <div class="lg:col-span-5">
                    <p class="text-xs font-bold uppercase tracking-wider text-amber-300 mb-2">TƯ VẤN MIỄN PHÍ 24/7</p>
                    <h2 class="text-2xl md:text-3xl font-extrabold leading-snug mb-3">
                        Gửi Yêu Cầu Đặt Lịch &amp; Nhận Báo Giá Nhanh
                    </h2>
                    <p class="text-sm text-slate-200 leading-relaxed mb-6">
                        Để lại thông tin dòng xe và tình trạng cần kiểm tra. Kỹ thuật viên của <strong>Công Ty TNHH Sơn Tuân Auto</strong> sẽ liên hệ tư vấn và gửi báo giá chi tiết trong vòng 15 phút.
                    </p>
                    <div class="space-y-3 text-sm">
                        <div class="flex items-center gap-3">
                            <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                            </span>
                            <div>
                                <div class="text-xs text-slate-300">Hotline / Zalo hỗ trợ trực tiếp</div>
                                <a href="tel:0914744858" class="font-bold text-base text-white hover:text-amber-300">0914.744.858</a>
                            </div>
                        </div>
                        <div class="flex items-center gap-3">
                            <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                            </span>
                            <div>
                                <div class="text-xs text-slate-300">Địa chỉ xưởng dịch vụ</div>
                                <div class="font-semibold text-white">145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng</div>
                            </div>
                        </div>
                        <div class="flex items-center gap-3">
                            <span class="w-9 h-9 rounded-lg bg-white/10 flex items-center justify-center shrink-0 text-amber-300">
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
                            </span>
                            <div>
                                <div class="text-xs text-slate-300">Giờ mở cửa xưởng</div>
                                <div class="font-semibold text-white">Thứ 2 – Thứ 7: 07:30 – 18:00 (Cứu hộ 24/7)</div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Cột Form yêu cầu & báo giá -->
                <div class="lg:col-span-7">
                    <form id="quote-form" onsubmit="handleQuoteSubmit(event)" class="bg-white text-slate-800 rounded-xl p-5 sm:p-7 shadow-xl">
                        <h3 class="text-lg font-extrabold text-brand-navy mb-4">Form Yêu Cầu &amp; Báo Giá Dịch Vụ</h3>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-3.5">
                            <div>
                                <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                                <input id="q-name" name="name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:outline-none">
                            </div>
                            <div>
                                <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                <input id="q-phone" name="phone" type="tel" required placeholder="Ví dụ: 0914 744 858" class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:outline-none">
                            </div>
                            <div>
                                <label for="q-car" class="block text-xs font-semibold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                                <input id="q-car" name="car" type="text" placeholder="Ví dụ: Toyota Vios 2021, Mazda CX-5..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:outline-none">
                            </div>
                            <div>
                                <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                                <select id="q-service" name="service" required class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 bg-white focus:border-brand-red focus:outline-none">
                                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ (5.000km – 40.000km...)</option>
                                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                                    <option value="Phụ tùng & Kiểm tra tổng quát">Phụ tùng &amp; Kiểm tra tổng quát</option>
                                </select>
                            </div>
                        </div>
                        <div class="mb-4">
                            <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Mô tả tình trạng xe hoặc yêu cầu thêm</label>
                            <textarea id="q-note" name="note" rows="3" placeholder="Mô tả tình trạng xe, số km hiện tại hoặc khung giờ mong muốn đến gara..." class="w-full px-3.5 py-2.5 text-sm rounded-lg border border-slate-300 focus:border-brand-red focus:outline-none"></textarea>
                        </div>
                        <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-3">
                            <button type="submit" class="flex-1 bg-brand-red hover:bg-brand-redHover text-white text-sm font-bold py-3 px-6 rounded-lg shadow transition cursor-pointer">
                                Gửi Yêu Cầu Báo Giá Ngay
                            </button>
                            <a href="https://zalo.me/0914744858" target="_blank" rel="noopener noreferrer" class="inline-flex items-center justify-center bg-blue-600 hover:bg-blue-700 text-white text-sm font-semibold py-3 px-5 rounded-lg transition">
                                Nhắn Zalo Gửi Ảnh Xe
                            </a>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER SECTION 9: BẢN ĐỒ GOOGLE MAPS & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ
         ===================================================================== -->
    <section id="ban-do-fanpage" class="w-full py-10 md:py-14 bg-brand-light">
        <div class="ux-container">
            <div class="text-center max-w-3xl mx-auto mb-7 md:mb-9">
                <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">KẾT NỐI &amp; CHỈ ĐƯỜNG</p>
                <h2 class="text-2xl md:text-3xl font-extrabold text-brand-navy mb-2">
                    Bản Đồ Gara &amp; Fanpage Chính Thức Sơn Tuân Auto
                </h2>
                <p class="text-xs sm:text-sm md:text-base text-slate-600">
                    Ghé trực tiếp xưởng tại 145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng hoặc theo dõi hoạt động hằng ngày trên Facebook.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
                <!-- Cột trái: Bản đồ Google Maps nhúng trực tiếp ra ngoài trang chủ -->
                <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm md:text-base font-bold text-brand-navy">Bản Đồ Google Maps – Sơn Tuân Auto</h3>
                            <p class="text-xs text-slate-500">145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng</p>
                        </div>
                        <a
                            href="https://www.google.com/maps/search/?api=1&query=S%C6%A1n+Tu%C3%A2n+Auto+145-147+Ph%E1%BA%A1m+H%C3%B9ng+H%C3%B2a+Xu%C3%A2n+%C4%90%C3%A0+N%E1%BA%B5ng"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="inline-flex items-center gap-1.5 text-xs font-semibold text-white bg-brand-navy hover:bg-brand-red px-3 py-1.5 rounded-lg transition"
                        >
                            Mở chỉ đường →
                        </a>
                    </div>
                    <div class="w-full flex-1 min-h-[320px] md:min-h-[380px] bg-slate-100">
                        <iframe
                            title="Bản đồ Google Maps Công Ty TNHH Sơn Tuân Auto 145-147 Phạm Hùng Đà Nẵng"
                            src="https://maps.google.com/maps?q=145%20Ph%E1%BA%A1m%20H%C3%B9ng%2C%20H%C3%B2a%20Xu%C3%A2n%2C%20C%E1%BA%A9m%20L%E1%BB%87%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                            class="w-full h-full min-h-[320px] md:min-h-[380px] border-0"
                            loading="lazy"
                            referrerpolicy="no-referrer-when-downgrade"
                            allowfullscreen
                        ></iframe>
                    </div>
                </div>

                <!-- Cột phải: Fanpage Facebook đưa trực tiếp ra ngoài trang chủ -->
                <div class="lg:col-span-5 bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between gap-2">
                        <div>
                            <h3 class="text-sm md:text-base font-bold text-brand-navy">Fanpage Facebook Chính Thức</h3>
                            <p class="text-xs text-slate-500">Cập nhật hình ảnh sửa chữa thực tế mỗi ngày</p>
                        </div>
                        <a
                            href="https://www.facebook.com/profile.php?id=100087903351551"
                            target="_blank"
                            rel="noopener noreferrer"
                            class="inline-flex items-center gap-1.5 text-xs font-semibold text-white bg-[#1877F2] hover:bg-blue-700 px-3 py-1.5 rounded-lg transition shrink-0"
                        >
                            Truy cập Page
                        </a>
                    </div>

                    <!-- Khung nhúng Facebook Page Plugin + Thẻ xem trước trực quan luôn hiển thị đẹp -->
                    <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                        <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50">
                            <iframe
                                title="Fanpage Công Ty TNHH Sơn Tuân Auto"
                                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100087903351551&tabs=timeline&width=500&height=280&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                class="w-full h-[260px] md:h-[280px] border-0 overflow-hidden"
                                scrolling="no"
                                frameborder="0"
                                allowfullscreen="true"
                                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                loading="lazy"
                            ></iframe>
                        </div>

                        <!-- Khối thông tin Fanpage hiển thị sắc nét ngay bên dưới -->
                        <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3">
                            <div class="flex items-center gap-3 min-w-0">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w200"
                                    alt="Ảnh đại diện Fanpage Sơn Tuân Auto"
                                    class="w-11 h-11 rounded-full object-contain bg-white border border-slate-200 p-1 shrink-0"
                                    onerror="handleDriveImgError(this, '1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD', 'ST')"
                                >
                                <div class="min-w-0">
                                    <div class="text-sm font-bold text-brand-navy truncate">Công Ty TNHH Sơn Tuân Auto</div>
                                    <div class="text-xs text-slate-500 truncate">Gara Ô Tô • 145-147 Phạm Hùng, Đà Nẵng</div>
                                </div>
                            </div>
                            <a
                                href="https://www.facebook.com/profile.php?id=100087903351551"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="shrink-0 px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-700 text-white text-xs font-semibold transition"
                            >
                                Theo dõi
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- =====================================================================
         UX BUILDER FOOTER: LIÊN HỆ & THÔNG TIN CÔNG TY CHUẨN FLATSOME
         ===================================================================== -->
    <footer id="lien-he" class="w-full bg-brand-dark text-slate-300 pt-10 md:pt-12 pb-20 md:pb-8 border-t-4 border-brand-red">
        <div class="ux-container">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
                <!-- Cột 1: Logo & Thông tin Công ty -->
                <div class="lg:col-span-5">
                    <div class="flex items-center gap-3 mb-4">
                        <img
                            src="https://lh3.googleusercontent.com/d/1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD=w300"
                            alt="Logo Sơn Tuân Auto"
                            class="h-11 w-auto object-contain bg-white rounded-lg p-1"
                            onerror="handleDriveImgError(this, '1lfp1nYpS2njXunGtSTQg849Yk-N3vxRD', 'SON TUAN AUTO')"
                        >
                        <div>
                            <h3 class="text-base font-extrabold text-white uppercase">CÔNG TY TNHH SƠN TUÂN AUTO</h3>
                            <p class="text-xs text-amber-300">Website: sontuanauto.com</p>
                        </div>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-400 leading-relaxed mb-4">
                        Trung tâm sửa chữa, bảo dưỡng định kỳ và cứu hộ ô tô uy tín tại Hòa Xuân, TP. Đà Nẵng. Cam kết phụ tùng chính hãng, kỹ thuật chuẩn xác và báo giá minh bạch.
                    </p>
                    <ul class="space-y-2 text-xs sm:text-sm">
                        <li><strong class="text-white">Địa chỉ:</strong> 145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng</li>
                        <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0914744858" class="text-amber-300 font-bold hover:underline">0914.744.858</a></li>
                        <li><strong class="text-white">Mã số thuế:</strong> 0402171823</li>
                        <li><strong class="text-white">Fanpage:</strong> <a href="https://www.facebook.com/profile.php?id=100087903351551" target="_blank" rel="noopener noreferrer" class="text-sky-400 hover:underline">Sơn Tuân Auto Đà Nẵng</a></li>
                    </ul>
                </div>

                <!-- Cột 2: Dịch vụ sửa chữa -->
                <div class="lg:col-span-4">
                    <h4 class="text-sm font-bold uppercase tracking-wider text-white mb-4">Dịch Vụ Sửa Chữa</h4>
                    <ul class="space-y-2.5 text-xs sm:text-sm">
                        <li><a href="#dich-vu-sua-chua" onclick="filterServices('bao-duong')" class="hover:text-amber-300 transition">• Bảo dưỡng định kỳ (5.000km – 40.000km...)</a></li>
                        <li><a href="#dich-vu-sua-chua" onclick="filterServices('dong-co')" class="hover:text-amber-300 transition">• Sửa chữa Động cơ – Hộp số</a></li>
                        <li><a href="#dich-vu-sua-chua" onclick="filterServices('gam-lai')" class="hover:text-amber-300 transition">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
                        <li><a href="#dich-vu-sua-chua" onclick="filterServices('dien-lanh')" class="hover:text-amber-300 transition">• Điện – Điện lạnh ô tô</a></li>
                        <li><a href="#dich-vu-sua-chua" onclick="filterServices('cuu-ho')" class="hover:text-amber-300 transition">• Cứu hộ ô tô 24/7</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div class="lg:col-span-3">
                    <h4 class="text-sm font-bold uppercase tracking-wider text-white mb-4">Danh Mục Trang Web</h4>
                    <ul class="space-y-2.5 text-xs sm:text-sm">
                        <li><a href="#trang-chu" class="hover:text-amber-300 transition">• Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">• Giới thiệu</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">• Bảng giá dịch vụ</a></li>
                        <li><a href="#hinh-anh-gara" class="hover:text-amber-300 transition">• Hình ảnh thực tế tại gara</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">• Tin tức &amp; Cẩm nang xe</a></li>
                        <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">• Yêu cầu báo giá</a></li>
                    </ul>
                </div>
            </div>

            <div class="pt-6 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
                <p>© 2026 Công Ty TNHH Sơn Tuân Auto (sontuanauto.com). Bản quyền được bảo lưu.</p>
                <p>145-147 Phạm Hùng, P. Hoà Xuân, TP. Đà Nẵng • Hotline: 0914.744.858</p>
            </div>
        </div>
    </footer>

    <!-- =====================================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         Tương thích hoàn hảo trên máy tính (cụm nổi góc dưới phải) & điện thoại (thanh dưới gọn đẹp)
         ===================================================================== -->
    <!-- Phiên bản Máy tính & Tablet (>= 768px) -->
    <div class="hidden md:flex fixed right-4 bottom-5 z-50 flex-col gap-2.5">
        <a
            href="https://zalo.me/0914744858"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Chat Zalo Sơn Tuân Auto"
            class="group flex items-center gap-2.5 bg-[#0068FF] hover:bg-blue-700 text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
            <span class="text-xs font-bold whitespace-nowrap pr-1">Chat Zalo</span>
        </a>

        <a
            href="https://www.facebook.com/profile.php?id=100087903351551"
            target="_blank"
            rel="noopener noreferrer"
            aria-label="Facebook Sơn Tuân Auto"
            class="group flex items-center gap-2.5 bg-[#1877F2] hover:bg-blue-800 text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-[#1877F2] flex items-center justify-center shrink-0">
                <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
            </span>
            <span class="text-xs font-bold whitespace-nowrap pr-1">Facebook</span>
        </a>

        <a
            href="tel:0914744858"
            aria-label="Gọi Hotline 0914.744.858"
            class="fab-pulse flex items-center gap-2.5 bg-brand-red hover:bg-brand-redHover text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
        >
            <span class="w-7 h-7 rounded-full bg-white text-brand-red flex items-center justify-center shrink-0">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
            </span>
            <span class="text-xs font-extrabold whitespace-nowrap pr-1">0914.744.858</span>
        </a>
    </div>

    <!-- Phiên bản Điện thoại (< 768px): Thanh liên hệ nổi 3 nút cố định dưới cùng, không tràn viền -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-2">
        <div class="grid grid-cols-3 gap-2">
            <a
                href="https://zalo.me/0914744858"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 bg-[#0068FF] text-white py-2.5 px-2 rounded-lg text-xs font-bold shadow-sm"
            >
                <span class="bg-white text-[#0068FF] text-[10px] font-extrabold px-1 py-0.5 rounded">Zalo</span>
                <span>Zalo</span>
            </a>

            <a
                href="https://www.facebook.com/profile.php?id=100087903351551"
                target="_blank"
                rel="noopener noreferrer"
                class="flex items-center justify-center gap-1.5 bg-[#1877F2] text-white py-2.5 px-2 rounded-lg text-xs font-bold shadow-sm"
            >
                <svg class="w-4 h-4 fill-current shrink-0" viewBox="0 0 24 24"><path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/></svg>
                <span>Facebook</span>
            </a>

            <a
                href="tel:0914744858"
                class="flex items-center justify-center gap-1.5 bg-brand-red text-white py-2.5 px-2 rounded-lg text-xs font-extrabold shadow-sm"
            >
                <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                <span>Hotline</span>
            </a>
        </div>
    </div>

    <!-- =====================================================================
         MODAL CHI TIẾT DỊCH VỤ / BÀI VIẾT / LIGHTBOX / THÔNG BÁO (KHÔNG DÙNG ALERT)
         ===================================================================== -->
    <div id="info-modal" class="hidden fixed inset-0 z-[60] bg-black/70 backdrop-blur-xs flex items-center justify-center p-3 sm:p-5" onclick="closeModalOnBackdrop(event, 'info-modal')">
        <div class="bg-white rounded-2xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
            <div class="sticky top-0 bg-white border-b border-slate-200 px-5 py-3.5 flex items-center justify-between gap-3 z-10">
                <h3 id="modal-title" class="text-base sm:text-lg font-extrabold text-brand-navy">Chi tiết</h3>
                <button type="button" onclick="closeModal('info-modal')" aria-label="Đóng" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center cursor-pointer">✕</button>
            </div>
            <div id="modal-body" class="p-5 text-sm text-slate-700 leading-relaxed space-y-3"></div>
            <div class="border-t border-slate-100 px-5 py-3.5 flex flex-wrap items-center justify-end gap-2.5 bg-slate-50">
                <a href="tel:0914744858" class="bg-brand-red hover:bg-brand-redHover text-white text-xs sm:text-sm font-bold px-4 py-2 rounded-lg transition">Gọi 0914.744.858</a>
                <button type="button" onclick="closeModal('info-modal')" class="bg-slate-200 hover:bg-slate-300 text-slate-800 text-xs sm:text-sm font-semibold px-4 py-2 rounded-lg transition cursor-pointer">Đóng</button>
            </div>
        </div>
    </div>

    <!-- Lightbox xem ảnh thực tế tại Gara -->
    <div id="lightbox-modal" class="hidden fixed inset-0 z-[70] bg-black/85 flex items-center justify-center p-3 sm:p-6" onclick="closeModalOnBackdrop(event, 'lightbox-modal')">
        <div class="relative max-w-4xl w-full flex flex-col items-center">
            <button type="button" onclick="closeModal('lightbox-modal')" aria-label="Đóng ảnh" class="self-end mb-2 w-9 h-9 rounded-full bg-white/20 hover:bg-white/30 text-white flex items-center justify-center text-lg cursor-pointer">✕</button>
            <img id="lightbox-img" src="" alt="Hình ảnh thực tế Gara Sơn Tuân Auto" class="max-h-[78vh] w-auto max-w-full rounded-xl object-contain shadow-2xl">
            <p id="lightbox-caption" class="text-white text-xs sm:text-sm mt-3 text-center"></p>
        </div>
    </div>

    <!-- Hộp thông báo gửi form thành công -->
    <div id="toast-modal" class="hidden fixed inset-0 z-[80] bg-black/60 flex items-center justify-center p-4" onclick="closeModalOnBackdrop(event, 'toast-modal')">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 text-center shadow-2xl">
            <div class="w-12 h-12 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center mx-auto mb-3 text-2xl font-bold">✓</div>
            <h3 class="text-lg font-extrabold text-brand-navy mb-2">Gửi Yêu Cầu Thành Công!</h3>
            <p id="toast-message" class="text-sm text-slate-600 mb-5"></p>
            <button type="button" onclick="closeModal('toast-modal')" class="w-full bg-brand-navy hover:bg-brand-red text-white text-sm font-bold py-2.5 rounded-lg transition cursor-pointer">
                Đóng thông báo
            </button>
        </div>
    </div>

    <!-- =====================================================================
         JAVASCRIPT: ĐIỀU KHIỂN SLIDER 2 BANNER, TÌM KIẾM, BỘ LỌC, MODAL & FORM
         ===================================================================== -->
    <script>
        (function () {
            'use strict';

            /* -----------------------------------------------------------------
               1. DỮ LIỆU CHI TIẾT DỊCH VỤ & BÀI VIẾT
               ----------------------------------------------------------------- */
            const serviceDetails = [
                {
                    title: 'Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km...)',
                    imgId: '1a3CRD0OD18IqYnifu1aszKoBytwDypd0',
                    content: `
                        <p>Bảo dưỡng định kỳ đúng tiêu chuẩn giúp duy trì hiệu suất vận hành tối ưu, kéo dài tuổi thọ động cơ và đảm bảo an toàn tuyệt đối trên mọi cung đường.</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li><strong>Cấp 5.000km:</strong> Thay nhớt máy chính hãng, kiểm tra và vệ sinh lọc gió động cơ, lọc gió điều hòa, kiểm tra áp suất lốp, nước rửa kính, nước làm mát.</li>
                            <li><strong>Cấp 10.000km – 20.000km:</strong> Thay nhớt, lọc nhớt, đảo lốp, kiểm tra hệ thống phanh, rô-tuyn, giảm xóc và hệ thống điện bình ắc quy.</li>
                            <li><strong>Cấp lớn 40.000km+:</strong> Thay lọc nhiên liệu, lọc gió, dầu phanh, dầu hộp số, nước làm mát, bugi và bảo dưỡng toàn bộ hệ thống gầm – phanh.</li>
                        </ul>
                    `
                },
                {
                    title: 'Sửa chữa Động cơ – Hộp số',
                    imgId: '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX',
                    content: `
                        <p>Đội ngũ kỹ thuật viên máy – hộp số giàu kinh nghiệm tại Sơn Tuân Auto xử lý triệt để các pan bệnh phức tạp trên cả xe số tự động (AT, CVT, DCT) và số sàn (MT).</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li>Đại tu động cơ, xử lý máy nóng quá nhiệt, thổi gioăng mặt máy, động cơ kêu gõ bất thường.</li>
                            <li>Xử lý triệt để tình trạng chảy nhớt động cơ, hao nhớt, máy yếu, rung giật và hao xăng.</li>
                            <li>Sửa chữa, đại tu hộp số tự động/số sàn, thay dầu hộp số tuần hoàn chuyên dụng, xử lý trễ số, giật số.</li>
                        </ul>
                    `
                },
                {
                    title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh',
                    imgId: '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0',
                    content: `
                        <p>Hệ thống khung gầm, lái và phanh quyết định trực tiếp độ êm ái và sự an toàn của người ngồi trên xe.</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li>Cân chỉnh thước lái, sửa chữa thước lái điện/thủy lực bị rơ, chảy dầu hoặc lệch vô lăng.</li>
                            <li>Thay thế phuộc giảm xóc, cao su càng A, thanh cân bằng, rô-tuyn lái, rô-tuyn trụ giúp xe êm chắc không tiếng kêu lọc cọc.</li>
                            <li>Bảo dưỡng hệ thống phanh (thắng), thay má phanh chính hãng, láng đĩa phanh, thay dầu phanh định kỳ.</li>
                        </ul>
                    `
                },
                {
                    title: 'Điện – Điện lạnh ô tô',
                    imgId: '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ',
                    content: `
                        <p>Sơn Tuân Auto trang bị máy đọc lỗi chẩn đoán chuyên dụng giúp xác định chính xác nguyên nhân sự cố hệ thống điện và điều hòa trên xe.</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li>Sửa chữa hệ thống điều hòa ô tô: bơm gas lạnh đúng chuẩn, vệ sinh dàn lạnh nội soi không cần tháo taplo, thay lọc gas, sửa lốc lạnh.</li>
                            <li>Chẩn đoán, đọc xóa lỗi hộp đen ECU, hệ thống ABS, túi khí, cảm biến oxy, cảm biến lưu lượng khí nạp.</li>
                            <li>Kiểm tra, sửa chữa hệ thống khởi động (củ đề), máy phát điện, thay bình ắc quy chính hãng tận nơi.</li>
                        </ul>
                    `
                },
                {
                    title: 'Cứu hộ ô tô 24/7 Đà Nẵng',
                    imgId: '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514',
                    content: `
                        <p>Xe gặp sự cố giữa đường? Gọi ngay <strong>0914.744.858</strong>, đội cứu hộ Sơn Tuân Auto luôn sẵn sàng hỗ trợ nhanh chóng 24/7 tại Đà Nẵng và khu vực lân cận.</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li>Kích bình ắc quy, kiểm tra và thay thế bình ắc quy lưu động tận nơi.</li>
                            <li>Thay lốp dự phòng, vá vỏ lưu động xử lý sự cố xịt lốp khẩn cấp.</li>
                            <li>Cẩu kéo, vận chuyển xe gặp sự cố chết máy, tai nạn về xưởng sửa chữa an toàn, giá cả minh bạch.</li>
                        </ul>
                    `
                },
                {
                    title: 'Phụ tùng chính hãng & Kiểm tra tổng quát',
                    imgId: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu',
                    content: `
                        <p>Công Ty TNHH Sơn Tuân Auto cung cấp đầy đủ dầu nhớt, lọc gió, má phanh, ắc quy và phụ tùng thay thế chính hãng cho các dòng xe Toyota, Hyundai, Kia, Mazda, Ford, Honda, Mitsubishi...</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li>Kiểm tra an toàn tổng quát trước kỳ đăng kiểm hoặc trước các chuyến hành trình dài.</li>
                            <li>Cam kết phụ tùng rõ nguồn gốc, bảo hành theo tiêu chuẩn nhà sản xuất.</li>
                        </ul>
                    `
                }
            ];

            const articleDetails = [
                {
                    title: 'Lịch Bảo Dưỡng Ô Tô Định Kỳ Theo Mốc 5.000km – 10.000km – 40.000km',
                    imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
                    content: `
                        <p>Nhiều chủ xe thường chỉ mang xe đến gara khi có dấu hiệu hỏng hóc rõ rệt. Tuy nhiên, việc bảo dưỡng đúng định kỳ theo từng cấp km giúp tiết kiệm đến 40% chi phí sửa chữa về lâu dài:</p>
                        <p><strong>1. Mốc 5.000km (Cấp nhỏ):</strong> Thay dầu máy, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mực nước làm mát, dầu phanh, dầu trợ lực lái và áp suất lốp.</p>
                        <p><strong>2. Mốc 10.000km (Cấp trung bình):</strong> Thực hiện đầy đủ hạng mục cấp 5.000km kết hợp thay lọc nhớt mới, đảo vị trí 4 lốp giúp mòn đều và kiểm tra má phanh.</p>
                        <p><strong>3. Mốc 40.000km (Cấp lớn):</strong> Đây là mốc rất quan trọng cần thay lọc nhiên liệu, lọc gió động cơ, thay dầu hộp số, dầu phanh, nước làm mát, kiểm tra dây curoa và bugi. Quý khách có thể ghé trực tiếp Sơn Tuân Auto tại 145-147 Phạm Hùng để được kiểm tra miễn phí trước khi bảo dưỡng.</p>
                    `
                },
                {
                    title: '5 Dấu Hiệu Hệ Thống Gầm – Lái – Phanh Ô Tô Cần Kiểm Tra Ngay',
                    imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
                    content: `
                        <p>Khi lái xe hằng ngày, hãy chú ý 5 dấu hiệu cảnh báo sớm sau đây để kịp thời kiểm tra hệ thống gầm, lái và phanh:</p>
                        <ul class="list-disc pl-5 space-y-1.5">
                            <li><strong>Tiếng kêu lục cục dưới gầm:</strong> Thường do rô-tuyn cân bằng, cao su càng A hoặc phuộc giảm xóc đã bị rơ/rách.</li>
                            <li><strong>Đạp phanh kêu rít hoặc bị hẫng sâu:</strong> Má phanh đã mòn sát đế sắt hoặc hệ thống dầu phanh có bọt khí, cần kiểm tra ngay.</li>
                            <li><strong>Vô lăng bị nhao lái, rung lắc:</strong> Cần cân chỉnh lại độ chụm thước lái và kiểm tra cân bằng động bánh xe.</li>
                            <li><strong>Xe bị xóc cứng hoặc bồng bềnh:</strong> Phuộc giảm xóc bị chảy dầu, mất khả năng dập tắt dao động.</li>
                            <li><strong>Lốp mòn không đều một bên:</strong> Dấu hiệu rõ rệt của sai lệch góc đặt bánh xe hoặc thước lái.</li>
                        </ul>
                    `
                },
                {
                    title: 'Nguyên Nhân Điều Hòa Ô Tô Kém Mát & Cách Chẩn Đoán Lỗi Điện Chuẩn Xác',
                    imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
                    content: `
                        <p>Vào mùa nóng ở Đà Nẵng, hệ thống điều hòa ô tô hoạt động liên tục rất dễ gặp tình trạng làm lạnh chậm, gió yếu hoặc có mùi hôi khó chịu.</p>
                        <p><strong>Các nguyên nhân phổ biến gồm:</strong> Lọc gió điều hòa bám quá nhiều bụi bẩn, dàn lạnh tích tụ ẩm mốc, thiếu gas lạnh do hở phớt/ống dẫn, hoặc quạt giải nhiệt dàn nóng hoạt động yếu.</p>
                        <p>Tại <strong>Sơn Tuân Auto</strong>, chúng tôi sử dụng máy kiểm tra áp suất gas và máy đọc lỗi chuyên dụng giúp xác định chính xác từng cảm biến nhiệt độ, van tiết lưu hay lốc lạnh, đảm bảo khắc phục triệt để và làm lạnh sâu như mới.</p>
                    `
                }
            ];

            /* -----------------------------------------------------------------
               2. SLIDER 2 BANNER TỰ TRƯỢT + HỖ TRỢ VUỐT CHẠM (TOUCH SWIPE)
               ----------------------------------------------------------------- */
            let currentSlide = 0;
            const slides = document.querySelectorAll('.hero-slide');
            const totalSlides = slides.length;
            let slideTimer = null;

            function updateSlideUI(index) {
                slides.forEach((slide, i) => {
                    if (i === index) {
                        slide.classList.add('active');
                    } else {
                        slide.classList.remove('active');
                    }
                    const dot = document.getElementById('dot-' + i);
                    if (dot) {
                        if (i === index) {
                            dot.classList.remove('w-2.5', 'bg-white/60');
                            dot.classList.add('w-6', 'bg-brand-red');
                        } else {
                            dot.classList.remove('w-6', 'bg-brand-red');
                            dot.classList.add('w-2.5', 'bg-white/60');
                        }
                    }
                });
            }

            function startAutoSlide() {
                stopAutoSlide();
                slideTimer = setInterval(function () {
                    currentSlide = (currentSlide + 1) % totalSlides;
                    updateSlideUI(currentSlide);
                }, 5200);
            }

            function stopAutoSlide() {
                if (slideTimer) {
                    clearInterval(slideTimer);
                    slideTimer = null;
                }
            }

            window.changeSlide = function (step) {
                currentSlide = (currentSlide + step + totalSlides) % totalSlides;
                updateSlideUI(currentSlide);
                startAutoSlide();
            };

            window.goToSlide = function (index) {
                currentSlide = index;
                updateSlideUI(currentSlide);
                startAutoSlide();
            };

            // Hỗ trợ vuốt trái/phải trên điện thoại cho Slider Banner
            const sliderEl = document.getElementById('hero-slider');
            if (sliderEl) {
                let touchStartX = 0;
                sliderEl.addEventListener('touchstart', function (e) {
                    touchStartX = e.changedTouches[0].screenX;
                    stopAutoSlide();
                }, { passive: true });

                sliderEl.addEventListener('touchend', function (e) {
                    const touchEndX = e.changedTouches[0].screenX;
                    const diff = touchStartX - touchEndX;
                    if (Math.abs(diff) > 40) {
                        window.changeSlide(diff > 0 ? 1 : -1);
                    } else {
                        startAutoSlide();
                    }
                }, { passive: true });
            }

            /* -----------------------------------------------------------------
               3. MENU MOBILE
               ----------------------------------------------------------------- */
            window.toggleMobileMenu = function () {
                const panel = document.getElementById('mobile-menu-panel');
                const iconOpen = document.getElementById('icon-menu-open');
                const iconClose = document.getElementById('icon-menu-close');
                if (!panel) return;
                const isHidden = panel.classList.contains('hidden');
                panel.classList.toggle('hidden', !isHidden);
                if (iconOpen && iconClose) {
                    iconOpen.classList.toggle('hidden', isHidden);
                    iconClose.classList.toggle('hidden', !isHidden);
                }
            };

            window.closeMobileMenu = function () {
                const panel = document.getElementById('mobile-menu-panel');
                const iconOpen = document.getElementById('icon-menu-open');
                const iconClose = document.getElementById('icon-menu-close');
                if (panel) panel.classList.add('hidden');
                if (iconOpen) iconOpen.classList.remove('hidden');
                if (iconClose) iconClose.classList.add('hidden');
            };

            /* -----------------------------------------------------------------
               4. BỘ LỌC DANH MỤC DỊCH VỤ & TÌM KIẾM TRÊN HEADER
               ----------------------------------------------------------------- */
            function removeVietnameseTones(str) {
                return (str || '')
                    .normalize('NFD')
                    .replace(/[\u0300-\u036f]/g, '')
                    .replace(/đ/g, 'd')
                    .replace(/Đ/g, 'D')
                    .toLowerCase();
            }

            window.filterServices = function (category) {
                const cards = document.querySelectorAll('.service-card');
                const tabs = document.querySelectorAll('.service-tab');
                const statusBar = document.getElementById('search-status-bar');
                if (statusBar) statusBar.classList.add('hidden');

                tabs.forEach(function (btn) {
                    const isMatch = btn.getAttribute('data-cat') === category;
                    if (isMatch) {
                        btn.classList.remove('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                        btn.classList.add('bg-brand-navy', 'text-white');
                    } else {
                        btn.classList.remove('bg-brand-navy', 'text-white');
                        btn.classList.add('bg-white', 'text-slate-700', 'border', 'border-slate-200');
                    }
                });

                cards.forEach(function (card) {
                    if (category === 'all' || card.getAttribute('data-category') === category) {
                        card.classList.remove('hidden');
                    } else {
                        card.classList.add('hidden');
                    }
                });
            };

            window.handleSearchSubmit = function (event) {
                event.preventDefault();
                const input = document.getElementById('header-search-input');
                const rawQuery = (input ? input.value : '').trim();
                const normalizedQuery = removeVietnameseTones(rawQuery);
                const statusBar = document.getElementById('search-status-bar');
                const statusText = document.getElementById('search-status-text');
                const cards = document.querySelectorAll('.service-card');

                if (!normalizedQuery) {
                    window.filterServices('all');
                    return;
                }

                let matchCount = 0;
                cards.forEach(function (card) {
                    const text = removeVietnameseTones(card.textContent + ' ' + (card.getAttribute('data-keywords') || ''));
                    if (text.includes(normalizedQuery)) {
                        card.classList.remove('hidden');
                        matchCount++;
                    } else {
                        card.classList.add('hidden');
                    }
                });

                if (statusBar && statusText) {
                    statusBar.classList.remove('hidden');
                    statusText.textContent = matchCount > 0
                        ? 'Tìm thấy ' + matchCount + ' dịch vụ phù hợp với từ khóa "' + rawQuery + '".'
                        : 'Không tìm thấy dịch vụ khớp từ khóa "' + rawQuery + '". Quý khách vui lòng gọi 0914.744.858 để được tư vấn trực tiếp.';
                }

                const section = document.getElementById('dich-vu-sua-chua');
                if (section) {
                    section.scrollIntoView({ behavior: 'smooth', block: 'start' });
                }
            };

            window.resetSearch = function () {
                const input = document.getElementById('header-search-input');
                if (input) input.value = '';
                window.filterServices('all');
            };

            /* -----------------------------------------------------------------
               5. CHỌN SẴN DỊCH VỤ TRONG FORM BÁO GIÁ & GỬI FORM
               ----------------------------------------------------------------- */
            window.prefillService = function (serviceName) {
                const select = document.getElementById('q-service');
                if (!select) return;
                for (let i = 0; i < select.options.length; i++) {
                    if (select.options[i].value.toLowerCase().includes(serviceName.toLowerCase()) ||
                        serviceName.toLowerCase().includes(select.options[i].value.toLowerCase())) {
                        select.selectedIndex = i;
                        break;
                    }
                }
            };

            window.handleQuoteSubmit = function (event) {
                event.preventDefault();
                try {
                    const name = document.getElementById('q-name').value.trim();
                    const phone = document.getElementById('q-phone').value.trim();
                    const service = document.getElementById('q-service').value;
                    const toastMsg = document.getElementById('toast-message');
                    if (toastMsg) {
                        toastMsg.innerHTML = 'Cảm ơn <strong>' + name + '</strong> đã tin tưởng Công Ty TNHH Sơn Tuân Auto.<br>Chúng tôi đã tiếp nhận yêu cầu <strong>' + service + '</strong> và sẽ liên hệ lại qua số <strong>' + phone + '</strong> trong thời gian sớm nhất!';
                    }
                    document.getElementById('quote-form').reset();
                    document.getElementById('toast-modal').classList.remove('hidden');
                } catch (err) {
                    console.error('Lỗi gửi form báo giá:', err);
                }
            };

            /* -----------------------------------------------------------------
               6. MODAL CHI TIẾT DỊCH VỤ, BÀI VIẾT & LIGHTBOX ẢNH GARA
               ----------------------------------------------------------------- */
            window.openServiceDetail = function (index) {
                const item = serviceDetails[index];
                if (!item) return;
                document.getElementById('modal-title').textContent = item.title;
                document.getElementById('modal-body').innerHTML =
                    '<div class="w-full aspect-[16/10] rounded-xl overflow-hidden bg-slate-100 mb-3">' +
                    '<img src="https://lh3.googleusercontent.com/d/' + item.imgId + '=w1000" alt="' + item.title + '" class="w-full h-full object-cover" onerror="handleDriveImgError(this, \'' + item.imgId + '\', \'Son Tuan Auto\')">' +
                    '</div>' + item.content;
                document.getElementById('info-modal').classList.remove('hidden');
            };

            window.openArticleModal = function (index) {
                const item = articleDetails[index];
                if (!item) return;
                document.getElementById('modal-title').textContent = item.title;
                document.getElementById('modal-body').innerHTML =
                    '<div class="w-full aspect-[16/10] rounded-xl overflow-hidden bg-slate-100 mb-3">' +
                    '<img src="https://lh3.googleusercontent.com/d/' + item.imgId + '=w1000" alt="' + item.title + '" class="w-full h-full object-cover" onerror="handleDriveImgError(this, \'' + item.imgId + '\', \'Tin Tuc Son Tuan Auto\')">' +
                    '</div>' + item.content;
                document.getElementById('info-modal').classList.remove('hidden');
            };

            window.openLightbox = function (fileId, caption) {
                const img = document.getElementById('lightbox-img');
                const cap = document.getElementById('lightbox-caption');
                if (img) {
                    img.removeAttribute('data-retry');
                    img.onerror = function () { handleDriveImgError(img, fileId, 'Gara Son Tuan Auto'); };
                    img.src = 'https://lh3.googleusercontent.com/d/' + fileId + '=w1400';
                }
                if (cap) cap.textContent = caption || '';
                document.getElementById('lightbox-modal').classList.remove('hidden');
            };

            window.closeModal = function (modalId) {
                const el = document.getElementById(modalId);
                if (el) el.classList.add('hidden');
            };

            window.closeModalOnBackdrop = function (event, modalId) {
                if (event.target && event.target.id === modalId) {
                    window.closeModal(modalId);
                }
            };

            // Khởi chạy slider khi tải xong trang
            window.addEventListener('load', function () {
                updateSlideUI(0);
                startAutoSlide();
            });
        })();
    </script>
</body>
</html>
