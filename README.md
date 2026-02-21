<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>عروض Forfait Yo | اختر خطتك المثالية</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700&display=swap');
        
        body {
            font-family: 'Tajawal', sans-serif;
            background-color: #f8f9fa;
        }

        .orange-bg { background-color: #FF7900; }
        .orange-text { color: #FF7900; }
        
        .card {
            transition: all 0.3s cubic-bezier(.25,.8,.25,1);
            border: 1px solid #eee;
        }

        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.1);
            border-color: #FF7900;
        }

        .filter-btn {
            transition: all 0.2s;
            white-space: nowrap;
        }

        .filter-btn.active {
            background-color: #FF7900;
            color: white;
            border-color: #FF7900;
            box-shadow: 0 4px 12px rgba(255, 121, 0, 0.3);
        }

        .whatsapp-btn {
            background-color: #25D366;
            color: white;
            transition: background 0.3s;
        }

        .whatsapp-btn:hover {
            background-color: #128C7E;
        }

        .sticky-header {
            position: sticky;
            top: 0;
            z-index: 50;
            backdrop-filter: blur(10px);
            background-color: rgba(255, 255, 255, 0.9);
        }
    </style>
</head>
<body class="pb-12">

    <!-- Header Navigation -->
    <nav class="sticky-header shadow-sm py-4 px-6 mb-8 border-b border-gray-100">
        <div class="max-w-7xl mx-auto flex justify-between items-center">
            <div class="flex items-center gap-2">
                <div class="w-10 h-10 orange-bg flex items-center justify-center rounded-lg shadow-sm">
                    <span class="text-white font-bold text-xl">Yo</span>
                </div>
                <h1 class="text-xl font-bold text-gray-800 hidden sm:block">عروض Forfait Yo</h1>
            </div>
            <div class="text-sm font-medium text-gray-500">تحديث: فبراير 2024</div>
        </div>
    </nav>

    <div class="max-w-7xl mx-auto px-4">
        
        <!-- Hero Section -->
        <div class="text-center mb-12">
            <h2 class="text-3xl md:text-5xl font-bold text-gray-900 mb-4">اكتشف أفضل عروض الأنترنت والمكالمات</h2>
            <p class="text-lg text-gray-600 max-w-2xl mx-auto italic">"بدون التزام، تحكم كامل، وتغطية 5G قوية"</p>
        </div>

        <!-- Scrollable Filters for Mobile -->
        <div class="flex overflow-x-auto pb-4 gap-3 mb-10 no-scrollbar justify-start md:justify-center">
            <button onclick="filterOffers('all')" class="filter-btn active px-8 py-2 border-2 rounded-full font-bold">الكل</button>
            <button onclick="filterOffers('49')" class="filter-btn px-6 py-2 border-2 border-gray-200 rounded-full font-bold">49 درهم</button>
            <button onclick="filterOffers('99')" class="filter-btn px-6 py-2 border-2 border-gray-200 rounded-full font-bold">99 درهم</button>
            <button onclick="filterOffers('149')" class="filter-btn px-6 py-2 border-2 border-gray-200 rounded-full font-bold">149 درهم</button>
            <button onclick="filterOffers('199')" class="filter-btn px-6 py-2 border-2 border-gray-200 rounded-full font-bold">199 درهم</button>
        </div>

        <!-- Offers Grid -->
        <div id="offers-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            
            <!-- 49 DH - Offer 1 -->
            <div class="card bg-white rounded-2xl p-6 flex flex-col" data-price="49">
                <div class="mb-4">
                    <span class="text-xs font-bold text-orange-500 bg-orange-50 px-2 py-1 rounded">الأكثر طلباً</span>
                    <h3 class="text-2xl font-bold mt-2">11Go + 1H</h3>
                </div>
                <div class="space-y-4 mb-8 flex-grow">
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-gray-50 flex items-center justify-center text-orange-500"><i class="fas fa-wifi"></i></div>
                        <div><span class="font-bold block">11 جيجا</span> <span class="text-xs text-gray-500">أنترنت سريع</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-gray-50 flex items-center justify-center text-orange-500"><i class="fas fa-clock"></i></div>
                        <div><span class="font-bold block">1 ساعة</span> <span class="text-xs text-gray-500">مكالمات وطنية</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-gray-50 flex items-center justify-center text-orange-500"><i class="fab fa-whatsapp"></i></div>
                        <div><span class="font-bold block">واتساب لا محدود</span> <span class="text-xs text-gray-500">حتى بعد نفاذ الرصيد</span></div>
                    </div>
                </div>
                <div class="pt-6 border-t mt-auto">
                    <div class="flex justify-between items-end mb-4">
                        <span class="text-gray-400 text-sm italic font-medium">شهرياً</span>
                        <span class="text-3xl font-black orange-text">49 <span class="text-base">DH</span></span>
                    </div>
                    <a href="https://wa.me/212647132547?text=أريد الاستفسار عن عرض Forfait Yo 11Go+1H بـ 49 درهم" target="_blank" class="whatsapp-btn w-full py-3 rounded-xl flex items-center justify-center gap-2 font-bold shadow-md">
                        <i class="fab fa-whatsapp text-xl"></i> اطلب الآن عبر واتساب
                    </a>
                </div>
            </div>

            <!-- 99 DH - New Offer -->
            <div class="card bg-white rounded-2xl p-6 flex flex-col border-purple-200" data-price="99">
                <div class="mb-4">
                    <span class="text-xs font-bold text-white bg-purple-500 px-3 py-1 rounded-full">عرض جديد 🔥</span>
                    <h3 class="text-2xl font-bold mt-2">30Go + 1H</h3>
                </div>
                <div class="space-y-4 mb-8 flex-grow">
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-500"><i class="fas fa-bolt"></i></div>
                        <div><span class="font-bold block">30 جيجا</span> <span class="text-xs text-gray-500">سعة ضخمة للأنترنت</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-500"><i class="fas fa-phone-alt"></i></div>
                        <div><span class="font-bold block">1 ساعة</span> <span class="text-xs text-gray-500">مكالمات وطنية</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-500"><i class="fab fa-whatsapp"></i></div>
                        <div><span class="font-bold block">واتساب لا محدود</span> <span class="text-xs text-gray-500">تواصل دائم</span></div>
                    </div>
                </div>
                <div class="pt-6 border-t mt-auto">
                    <div class="flex justify-between items-end mb-4">
                        <span class="text-gray-400 text-sm italic font-medium">شهرياً</span>
                        <span class="text-3xl font-black orange-text">99 <span class="text-base">DH</span></span>
                    </div>
                    <a href="https://wa.me/212647132547?text=أريد الاستفسار عن عرض Forfait Yo 30Go+1H الجديد بـ 99 درهم" target="_blank" class="whatsapp-btn w-full py-3 rounded-xl flex items-center justify-center gap-2 font-bold shadow-md">
                        <i class="fab fa-whatsapp text-xl"></i> اطلب الآن عبر واتساب
                    </a>
                </div>
            </div>

            <!-- 149 DH - Big Data -->
            <div class="card bg-white rounded-2xl p-6 flex flex-col border-purple-100" data-price="149">
                <div class="mb-4">
                    <span class="text-xs font-bold text-white bg-purple-500 px-3 py-1 rounded-full">للمحترفين</span>
                    <h3 class="text-2xl font-bold mt-2">40Go + 4H</h3>
                </div>
                <div class="space-y-4 mb-8 flex-grow">
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-500"><i class="fas fa-database"></i></div>
                        <div><span class="font-bold block">40 جيجا</span> <span class="text-xs text-gray-500">أنترنت بلا حدود تقريباً</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-purple-50 flex items-center justify-center text-purple-500"><i class="fas fa-headset"></i></div>
                        <div><span class="font-bold block">4 ساعات</span> <span class="text-xs text-gray-500">مكالمات لكل الشبكات</span></div>
                    </div>
                </div>
                <div class="pt-6 border-t mt-auto">
                    <div class="flex justify-between items-end mb-4">
                        <span class="text-gray-400 text-sm italic font-medium">شهرياً</span>
                        <span class="text-3xl font-black orange-text">149 <span class="text-base">DH</span></span>
                    </div>
                    <a href="https://wa.me/212647132547?text=أريد طلب عرض 40Go + 4H بـ 149 درهم" target="_blank" class="whatsapp-btn w-full py-3 rounded-xl flex items-center justify-center gap-2 font-bold shadow-md">
                        <i class="fab fa-whatsapp text-xl"></i> اطلب الآن عبر واتساب
                    </a>
                </div>
            </div>

            <!-- 199 DH - YO MAX -->
            <div class="card bg-white rounded-2xl p-6 flex flex-col border-yellow-200" data-price="199">
                <div class="mb-4">
                    <span class="text-xs font-bold text-yellow-700 bg-yellow-100 px-3 py-1 rounded-full uppercase">Yo Max ✨</span>
                    <h3 class="text-2xl font-bold mt-2">52Go + 10H</h3>
                </div>
                <div class="space-y-4 mb-8 flex-grow">
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-yellow-50 flex items-center justify-center text-yellow-600"><i class="fas fa-crown"></i></div>
                        <div><span class="font-bold block">52 جيجا</span> <span class="text-xs text-gray-500">السرعة القصوى 5G</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-yellow-50 flex items-center justify-center text-yellow-600"><i class="fas fa-phone-volume"></i></div>
                        <div><span class="font-bold block">10 ساعات</span> <span class="text-xs text-gray-500">مكالمات وفيرة جداً</span></div>
                    </div>
                    <div class="flex items-center gap-3 text-gray-700">
                        <div class="w-10 h-10 rounded-full bg-yellow-50 flex items-center justify-center text-yellow-600"><i class="fas fa-plus-circle"></i></div>
                        <div><span class="font-bold block">2 خدمات مجانية</span> <span class="text-xs text-gray-500">OSN, Anghami, Busuu</span></div>
                    </div>
                </div>
                <div class="pt-6 border-t mt-auto">
                    <div class="flex justify-between items-end mb-4">
                        <span class="text-gray-400 text-sm italic font-medium">شهرياً</span>
                        <span class="text-3xl font-black text-yellow-600">199 <span class="text-base">DH</span></span>
                    </div>
                    <a href="https://wa.me/212647132547?text=أريد الاستفسار عن عرض Yo Max الملكي بـ 199 درهم" target="_blank" class="whatsapp-btn w-full py-3 rounded-xl flex items-center justify-center gap-2 font-bold shadow-md">
                        <i class="fab fa-whatsapp text-xl"></i> اطلب الآن عبر واتساب
                    </a>
                </div>
            </div>

        </div>

        <!-- Why Choose Us -->
        <div class="mt-20 bg-orange-50 rounded-3xl p-8 md:p-12">
            <h3 class="text-2xl font-bold text-center mb-10">لماذا يختار الجميع عروض Forfait Yo؟</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="text-center">
                    <div class="w-16 h-16 orange-bg text-white rounded-2xl flex items-center justify-center mx-auto mb-4 text-2xl shadow-lg"><i class="fas fa-lock-open"></i></div>
                    <h4 class="font-bold text-lg mb-2">بدون التزام</h4>
                    <p class="text-gray-600 text-sm">يمكنك تغيير العرض أو إلغاؤه في أي وقت تريده بكل حرية.</p>
                </div>
                <div class="text-center">
                    <div class="w-16 h-16 orange-bg text-white rounded-2xl flex items-center justify-center mx-auto mb-4 text-2xl shadow-lg"><i class="fas fa-signal"></i></div>
                    <h4 class="font-bold text-lg mb-2">تغطية 5G/4G+</h4>
                    <p class="text-gray-600 text-sm">استمتع بأسرع أنترنت في المغرب مع تغطية أورنج الواسعة.</p>
                </div>
                <div class="text-center">
                    <div class="w-16 h-16 orange-bg text-white rounded-2xl flex items-center justify-center mx-auto mb-4 text-2xl shadow-lg"><i class="fas fa-sliders-h"></i></div>
                    <h4 class="font-bold text-lg mb-2">تحكم كامل</h4>
                    <p class="text-gray-600 text-sm">راقب استهلاكك وقم بتعبئة رصيدك مباشرة من تطبيق Orange.</p>
                </div>
            </div>
        </div>

        <!-- Footer -->
        <footer class="mt-20 text-center text-gray-400 text-sm">
            <p class="mb-2 font-bold text-gray-500">Orange Forfait Yo - وكيل معتمد</p>
            <p>جميع الحقوق محفوظة © 2024</p>
        </footer>
    </div>

    <!-- Floating Action Button for Mobile -->
    <a href="tel:212647132547" class="fixed bottom-6 left-6 w-14 h-14 orange-bg text-white rounded-full shadow-2xl flex items-center justify-center text-2xl md:hidden z-50">
        <i class="fas fa-phone-alt"></i>
    </a>

    <script>
        function filterOffers(price) {
            // Update active state of buttons
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active');
                if(btn.innerText.includes(price) || (price === 'all' && btn.innerText === 'الكل')) {
                    btn.classList.add('active');
                }
            });

            // Filtering logic with animation
            const cards = document.querySelectorAll('.card');
            cards.forEach(card => {
                if (price === 'all' || card.getAttribute('data-price') === price) {
                    card.style.display = 'flex';
                    card.style.opacity = '0';
                    setTimeout(() => {
                        card.style.opacity = '1';
                    }, 50);
                } else {
                    card.style.display = 'none';
                }
            });
        }
    </script>
</body>
</html>

