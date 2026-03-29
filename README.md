<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title id="dynamic-title">منصة خدمات طلابية</title>
    
    <!-- Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;800&display=swap" rel="stylesheet">
    
    <!-- Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Chart.js for Analytics -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: { sans: ['Tajawal', 'sans-serif'] },
                    colors: {
                        // Colors will be dynamically injected via JS based on admin settings
                        primary: { DEFAULT: 'var(--color-primary)', hover: 'var(--color-primary-hover)' },
                        secondary: { DEFAULT: 'var(--color-secondary)', hover: 'var(--color-secondary-hover)' }
                    }
                }
            }
        }
    </script>

    <style>
        :root {
            --color-primary: #0ea5e9;
            --color-primary-hover: #0284c7;
            --color-secondary: #6366f1;
            --color-secondary-hover: #4f46e5;
        }
        body { font-family: 'Tajawal', sans-serif; }
        .glass-effect {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
        }
        .dark .glass-effect { background: rgba(30, 41, 59, 0.7); }
        .fade-in { animation: fadeIn 0.5s ease-in-out; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
        
        /* Custom Scrollbar */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #f1f1f1; }
        .dark ::-webkit-scrollbar-track { background: #1e293b; }
        ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
    </style>
</head>
<body class="bg-gray-50 text-gray-800 transition-colors duration-300 dark:bg-slate-900 dark:text-gray-100">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 glass-effect border-b border-gray-200 dark:border-slate-700 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20 items-center">
                <div class="flex items-center gap-3 cursor-pointer" onclick="app.navigate('home')">
                    <img id="nav-logo" src="" alt="Logo" class="h-10 w-10 rounded-lg object-cover bg-white shadow-sm">
                    <span id="nav-site-name" class="text-2xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-primary to-secondary">
                        اسم المنصة
                    </span>
                </div>
                
                <div class="hidden md:flex items-center space-x-8 space-x-reverse">
                    <button onclick="app.navigate('home')" class="hover:text-primary font-medium transition">الرئيسية</button>
                    <button onclick="document.getElementById('services-section').scrollIntoView({behavior: 'smooth'})" class="hover:text-primary font-medium transition">الخدمات</button>
                    <button onclick="app.showContactInfo()" class="hover:text-primary font-medium transition">تواصل معنا</button>
                    
                    <button onclick="app.toggleTheme()" class="p-2 rounded-full hover:bg-gray-200 dark:hover:bg-slate-700 transition">
                        <i id="theme-icon" class="fa-solid fa-moon text-gray-600 dark:text-yellow-400"></i>
                    </button>
                    
                    <button onclick="app.navigate('admin-login')" class="px-4 py-2 bg-slate-800 dark:bg-slate-700 text-white rounded-lg hover:bg-slate-700 dark:hover:bg-slate-600 transition text-sm">
                        لوحة الإدارة
                    </button>
                </div>
                
                <div class="md:hidden flex items-center">
                    <button onclick="app.toggleMobileMenu()" class="text-gray-600 dark:text-gray-300 focus:outline-none">
                        <i class="fa-solid fa-bars text-2xl"></i>
                    </button>
                </div>
            </div>
        </div>
        <div id="mobile-menu" class="hidden md:hidden bg-white dark:bg-slate-800 border-t dark:border-slate-700 p-4">
            <button onclick="app.navigate('home')" class="block w-full text-right py-2 hover:text-primary">الرئيسية</button>
            <button onclick="app.navigate('admin-login')" class="block w-full text-right py-2 text-red-500 mt-2">لوحة الإدارة</button>
        </div>
    </nav>

    <!-- Main Content -->
    <main id="app-content" class="pt-20 min-h-screen"></main>

    <!-- Footer -->
    <footer class="bg-white dark:bg-slate-900 border-t border-gray-200 dark:border-slate-800 pt-12 pb-8">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <div class="mb-6 flex justify-center space-x-6 space-x-reverse" id="footer-socials">
                <!-- Social links injected via JS -->
            </div>
            <p class="text-gray-500 dark:text-gray-400 text-sm">
                © <span id="footer-year"></span> <span id="footer-site-name"></span>. جميع الحقوق محفوظة.
            </p>
        </div>
    </footer>

    <!-- Toast -->
    <div id="toast" class="fixed bottom-5 left-5 transform translate-y-20 opacity-0 transition-all duration-300 z-50">
        <div class="bg-slate-800 dark:bg-white text-white dark:text-slate-900 px-6 py-3 rounded-lg shadow-xl flex items-center gap-3">
            <i id="toast-icon" class="fa-solid fa-check-circle text-green-400 dark:text-green-600"></i>
            <span id="toast-message" class="font-medium">تمت العملية بنجاح</span>
        </div>
    </div>

    <script>
        // --- Default Data & Configuration ---
        const defaultConfig = {
            siteName: "طلابي برو",
            logoUrl: "https://cdn-icons-png.flaticon.com/512/2997/2997319.png", // Default generic student icon
            primaryColor: "#0ea5e9", // Sky Blue
            secondaryColor: "#6366f1", // Indigo
            contact: {
                whatsapp: "966500000000",
                telegram: "username",
                instagram: "username",
                tiktok: "username",
                email: "support@example.com"
            },
            admin: {
                username: "admin",
                password: "1234"
            }
        };

        const defaultServices = [
            { id: 1, title: "حل الواجبات الجامعية", description: "حلول دقيقة ومفصلة للواجبات الجامعية في مختلف التخصصات.", price: "50 ر.س", image: "https://images.unsplash.com/photo-1434030216411-0b793f4b4173?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80", category: "أكاديمي" },
            { id: 2, title: "كتابة الأبحاث العلمية", description: "صياغة وكتابة أبحاث علمية متكاملة وفق المعايير الأكاديمية.", price: "200 ر.س", image: "https://images.unsplash.com/photo-1456513080510-7bf3a84b82f8?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80", category: "بحثي" },
            { id: 3, title: "تصميم عروض بوربوينت", description: "تصميم شرائح عرض احترافية وجذابة بصرياً.", price: "80 ر.س", image: "https://images.unsplash.com/photo-1542601906990-b4d3fb778b09?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80", category: "تصميم" }
        ];

        // --- Database Manager (LocalStorage Wrapper) ---
        const db = {
            getConfig: () => {
                const cfg = localStorage.getItem('site_config');
                return cfg ? JSON.parse(cfg) : defaultConfig;
            },
            saveConfig: (cfg) => localStorage.setItem('site_config', JSON.stringify(cfg)),
            
            getServices: () => {
                const svc = localStorage.getItem('services');
                return svc ? JSON.parse(svc) : defaultServices;
            },
            saveServices: (data) => localStorage.setItem('services', JSON.stringify(data)),
            
            getOrders: () => JSON.parse(localStorage.getItem('orders')) || [],
            addOrder: (order) => {
                const orders = db.getOrders();
                orders.unshift(order);
                localStorage.setItem('orders', JSON.stringify(orders));
            },
            updateOrderStatus: (id, status) => {
                const orders = db.getOrders();
                const idx = orders.findIndex(o => o.id === id);
                if (idx !== -1) { orders[idx].status = status; localStorage.setItem('orders', JSON.stringify(orders)); }
            },

            // Analytics Data
            getAnalytics: () => JSON.parse(localStorage.getItem('analytics')) || { visits: 0, countries: {} },
            trackVisit: () => {
                let data = db.getAnalytics();
                data.visits++;
                // Mocking country detection (In real world, use IP API)
                const countries = ['السعودية', 'مصر', 'الإمارات', 'الأردن', 'الكويت'];
                const randomCountry = countries[Math.floor(Math.random() * countries.length)];
                data.countries[randomCountry] = (data.countries[randomCountry] || 0) + 1;
                localStorage.setItem('analytics', JSON.stringify(data));
            }
        };

        // --- Application Logic ---
        const app = {
            state: { view: 'home', adminLoggedIn: false, darkMode: false },
            config: {},

            init: function() {
                // Load Config
                this.config = db.getConfig();
                this.applyThemeColors();
                
                // Track Visit
                db.trackVisit();

                // Dark Mode Init
                if (localStorage.getItem('theme') === 'dark' || (!('theme' in localStorage) && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
                    document.documentElement.classList.add('dark');
                    this.state.darkMode = true;
                    this.updateThemeIcon();
                }

                // Update Static UI Elements
                document.getElementById('dynamic-title').innerText = this.config.siteName;
                document.getElementById('nav-site-name').innerText = this.config.siteName;
                document.getElementById('nav-logo').src = this.config.logoUrl;
                document.getElementById('footer-site-name').innerText = this.config.siteName;
                document.getElementById('footer-year').innerText = new Date().getFullYear();
                this.renderFooterSocials();

                this.render();
            },

            applyThemeColors: function() {
                const root = document.documentElement;
                root.style.setProperty('--color-primary', this.config.primaryColor);
                // Simple logic to darken color for hover state
                root.style.setProperty('--color-primary-hover', this.config.primaryColor); 
                root.style.setProperty('--color-secondary', this.config.secondaryColor);
                root.style.setProperty('--color-secondary-hover', this.config.secondaryColor);
            },

            toggleTheme: function() {
                this.state.darkMode = !this.state.darkMode;
                document.documentElement.classList.toggle('dark');
                localStorage.setItem('theme', this.state.darkMode ? 'dark' : 'light');
                this.updateThemeIcon();
            },

            updateThemeIcon: function() {
                const icon = document.getElementById('theme-icon');
                icon.className = this.state.darkMode ? 'fa-solid fa-sun text-yellow-400' : 'fa-solid fa-moon text-gray-600';
            },

            toggleMobileMenu: function() {
                document.getElementById('mobile-menu').classList.toggle('hidden');
            },

            navigate: function(view) {
                this.state.view = view;
                window.scrollTo(0, 0);
                this.render();
            },

            showToast: function(msg, type = 'success') {
                const toast = document.getElementById('toast');
                document.getElementById('toast-message').innerText = msg;
                document.getElementById('toast-icon').className = type === 'success' ? 'fa-solid fa-check-circle text-green-400' : 'fa-solid fa-exclamation-circle text-red-400';
                toast.classList.remove('translate-y-20', 'opacity-0');
                setTimeout(() => toast.classList.add('translate-y-20', 'opacity-0'), 3000);
            },

            showContactInfo: function() {
                const c = this.config.contact;
                alert(`للتواصل المباشر:\nواتساب: ${c.whatsapp}\nتليجرام: ${c.telegram}\nانستجرام: ${c.instagram}\nتيك توك: ${c.tiktok}\nإيميل: ${c.email}`);
            },

            renderFooterSocials: function() {
                const c = this.config.contact;
                const container = document.getElementById('footer-socials');
                const icons = [
                    { platform: 'whatsapp', user: c.whatsapp, icon: 'fa-whatsapp', color: 'hover:text-green-500' },
                    { platform: 'telegram', user: c.telegram, icon: 'fa-telegram', color: 'hover:text-blue-400' },
                    { platform: 'instagram', user: c.instagram, icon: 'fa-instagram', color: 'hover:text-pink-500' },
                    { platform: 'tiktok', user: c.tiktok, icon: 'fa-tiktok', color: 'hover:text-gray-900 dark:hover:text-white' }
                ];
                
                container.innerHTML = icons.map(item => `
                    <a href="https://${item.platform}.com/${item.user}" target="_blank" class="text-gray-400 ${item.color} text-2xl transition transform hover:scale-110">
                        <i class="fa-brands ${item.icon}"></i>
                    </a>
                `).join('');
            },

            // --- Rendering Views ---
            render: function() {
                const container = document.getElementById('app-content');
                container.innerHTML = '';

                if (this.state.view === 'home') this.renderHome(container);
                else if (this.state.view === 'admin-login') this.renderAdminLogin(container);
                else if (this.state.view === 'admin-dashboard') {
                    if (!this.state.adminLoggedIn) { this.navigate('admin-login'); return; }
                    this.renderAdminDashboard(container);
                }
            },

            renderHome: function(container) {
                const services = db.getServices();
                container.innerHTML = `
                    <!-- Hero -->
                    <section class="relative overflow-hidden py-20 sm:py-32 bg-white dark:bg-slate-900">
                        <div class="absolute inset-0 z-0 opacity-10 dark:opacity-5 pointer-events-none">
                             <svg class="h-full w-full" viewBox="0 0 100 100" preserveAspectRatio="none"><path d="M0 100 C 20 0 50 0 100 100 Z" fill="url(#grad)" /><defs><linearGradient id="grad" x1="0%" y1="0%" x2="100%" y2="0%"><stop offset="0%" style="stop-color:var(--color-primary)"/><stop offset="100%" style="stop-color:var(--color-secondary)"/></linearGradient></defs></svg>
                        </div>
                        <div class="relative z-10 max-w-7xl mx-auto px-4 text-center">
                            <h1 class="text-4xl sm:text-6xl font-extrabold tracking-tight text-gray-900 dark:text-white mb-6">
                                شريكك الأكاديمي <br/><span class="text-primary">للتميز والنجاح</span>
                            </h1>
                            <p class="mt-4 text-xl text-gray-500 dark:text-gray-300 max-w-2xl mx-auto mb-10">
                                نقدم لك كافة الخدمات الطلابية التي تحتاجها بجودة عالية وسرعة في الإنجاز.
                            </p>
                            <button onclick="document.getElementById('services-section').scrollIntoView({behavior: 'smooth'})" class="px-8 py-3 bg-primary hover:bg-primary-hover text-white rounded-full font-bold shadow-lg transition transform hover:-translate-y-1">
                                تصفح الخدمات
                            </button>
                        </div>
                    </section>

                    <!-- Services -->
                    <section id="services-section" class="py-16 bg-gray-50 dark:bg-slate-800/50">
                        <div class="max-w-7xl mx-auto px-4">
                            <div class="text-center mb-12">
                                <h2 class="text-3xl font-bold text-gray-900 dark:text-white">خدماتنا المميزة</h2>
                            </div>
                            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                                ${services.map(s => `
                                    <div class="group bg-white dark:bg-slate-800 rounded-2xl shadow-sm hover:shadow-xl transition-all duration-300 overflow-hidden border border-gray-100 dark:border-slate-700 flex flex-col h-full fade-in">
                                        <div class="h-48 overflow-hidden relative">
                                            <img src="${s.image}" class="w-full h-full object-cover transform group-hover:scale-110 transition duration-500">
                                            <div class="absolute top-2 right-2 bg-white/90 dark:bg-slate-900/90 backdrop-blur px-3 py-1 rounded-full text-xs font-bold text-primary">
                                                ${s.category}
                                            </div>
                                        </div>
                                        <div class="p-6 flex flex-col flex-grow">
                                            <h3 class="text-xl font-bold text-gray-900 dark:text-white mb-2">${s.title}</h3>
                                            <p class="text-gray-500 dark:text-gray-400 text-sm mb-4 line-clamp-3 flex-grow">${s.description}</p>
                                            <div class="flex items-center justify-between mt-4 pt-4 border-t border-gray-100 dark:border-slate-700">
                                                <span class="text-lg font-bold text-primary">${s.price}</span>
                                                <button onclick="app.showOrderModal(${s.id})" class="px-4 py-2 bg-slate-900 dark:bg-white text-white dark:text-slate-900 rounded-lg text-sm font-medium hover:opacity-90 transition">
                                                    اطلب الآن
                                                </button>
                                            </div>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    </section>
                `;
            },

            showOrderModal: function(serviceId) {
                const services = db.getServices();
                const service = services.find(s => s.id === serviceId);
                const html = `
                    <div id="order-modal" class="fixed inset-0 z-[60] flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm fade-in">
                        <div class="bg-white dark:bg-slate-800 rounded-2xl w-full max-w-md p-6 shadow-2xl relative">
                            <button onclick="document.getElementById('order-modal').remove()" class="absolute top-4 left-4 text-gray-400 hover:text-gray-600"><i class="fa-solid fa-times text-xl"></i></button>
                            <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-1">طلب خدمة</h3>
                            <p class="text-primary font-medium mb-6">${service.title}</p>
                            <form onsubmit="app.submitOrder(event, ${service.id})" class="space-y-4">
                                <input type="text" name="name" required placeholder="الاسم الكامل" class="w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-slate-600 bg-white dark:bg-slate-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-primary outline-none">
                                <input type="tel" name="phone" required placeholder="رقم الهاتف / واتساب" class="w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-slate-600 bg-white dark:bg-slate-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-primary outline-none">
                                <textarea name="details" rows="3" required placeholder="تفاصيل الطلب" class="w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-slate-600 bg-white dark:bg-slate-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-primary outline-none"></textarea>
                                <button type="submit" class="w-full py-3 bg-primary hover:bg-primary-hover text-white font-bold rounded-lg shadow-lg transition">إرسال الطلب</button>
                            </form>
                        </div>
                    </div>
                `;
                document.body.insertAdjacentHTML('beforeend', html);
            },

            submitOrder: function(e, serviceId) {
                e.preventDefault();
                const form = e.target;
                const services = db.getServices();
                const service = services.find(s => s.id === serviceId);
                db.addOrder({
                    id: Date.now(),
                    serviceId: service.id,
                    serviceName: service.title,
                    customerName: form.name.value,
                    phone: form.phone.value,
                    details: form.details.value,
                    status: 'pending',
                    date: new Date().toLocaleDateString('ar-EG')
                });
                document.getElementById('order-modal').remove();
                this.showToast('تم إرسال طلبك بنجاح!');
            },

            // --- Admin Section ---
            renderAdminLogin: function(container) {
                container.innerHTML = `
                    <div class="min-h-[80vh] flex items-center justify-center px-4">
                        <div class="bg-white dark:bg-slate-800 p-8 rounded-2xl shadow-xl w-full max-w-md border border-gray-100 dark:border-slate-700">
                            <div class="text-center mb-8">
                                <div class="w-16 h-16 bg-primary/10 rounded-full flex items-center justify-center mx-auto mb-4 text-primary text-2xl"><i class="fa-solid fa-user-shield"></i></div>
                                <h2 class="text-2xl font-bold text-gray-900 dark:text-white">لوحة التحكم</h2>
                            </div>
                            <form onsubmit="app.handleLogin(event)" class="space-y-6">
                                <input type="text" id="login-user" placeholder="اسم المستخدم" class="w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-slate-600 bg-gray-50 dark:bg-slate-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-primary outline-none">
                                <input type="password" id="login-pass" placeholder="كلمة المرور" class="w-full px-4 py-2 rounded-lg border border-gray-300 dark:border-slate-600 bg-gray-50 dark:bg-slate-700 text-gray-900 dark:text-white focus:ring-2 focus:ring-primary outline-none">
                                <button type="submit" class="w-full py-3 bg-primary hover:bg-primary-hover text-white font-bold rounded-lg shadow transition">دخول</button>
                            </form>
                            <div class="mt-6 text-center"><button onclick="app.navigate('home')" class="text-sm text-gray-500 hover:text-primary">العودة للرئيسية</button></div>
                        </div>
                    </div>
                `;
            },

            handleLogin: function(e) {
                e.preventDefault();
                const u = document.getElementById('login-user').value;
                const p = document.getElementById('login-pass').value;
                const cfg = db.getConfig();
                
                if (u === cfg.admin.username && p === cfg.admin.password) {
                    this.state.adminLoggedIn = true;
                    this.showToast('تم تسجيل الدخول بنجاح');
                    this.navigate('admin-dashboard');
                } else {
                    this.showToast('بيانات الدخول غير صحيحة', 'error');
                }
            },

            renderAdminDashboard: function(container) {
                const orders = db.getOrders();
                const services = db.getServices();
                const analytics = db.getAnalytics();
                const cfg = db.getConfig();

                // Prepare Chart Data
                const countryLabels = Object.keys(analytics.countries);
                const countryData = Object.values(analytics.countries);

                container.innerHTML = `
                    <div class="flex h-screen overflow-hidden bg-gray-100 dark:bg-slate-900">
                        <!-- Sidebar -->
                        <aside class="w-64 bg-white dark:bg-slate-800 border-l border-gray-200 dark:border-slate-700 hidden md:flex flex-col">
                            <div class="p-6 border-b border-gray-200 dark:border-slate-700">
                                <h2 class="text-xl font-bold text-primary">لوحة الإدارة</h2>
                            </div>
                            <nav class="flex-1 p-4 space-y-2">
                                <button onclick="app.switchTab('dash-orders')" class="w-full text-right px-4 py-3 rounded-lg bg-primary/10 text-primary font-medium"><i class="fa-solid fa-list-check ml-2"></i> الطلبات</button>
                                <button onclick="app.switchTab('dash-services')" class="w-full text-right px-4 py-3 rounded-lg hover:bg-gray-50 dark:hover:bg-slate-700 text-gray-600 dark:text-gray-300 font-medium"><i class="fa-solid fa-box-open ml-2"></i> الخدمات</button>
                                <button onclick="app.switchTab('dash-analytics')" class="w-full text-right px-4 py-3 rounded-lg hover:bg-gray-50 dark:hover:bg-slate-700 text-gray-600 dark:text-gray-300 font-medium"><i class="fa-solid fa-chart-pie ml-2"></i> الإحصائيات</button>
                                <button onclick="app.switchTab('dash-settings')" class="w-full text-right px-4 py-3 rounded-lg hover:bg-gray-50 dark:hover:bg-slate-700 text-gray-600 dark:text-gray-300 font-medium"><i class="fa-solid fa-cog ml-2"></i> الإعدادات العامة</button>
                            </nav>
                            <div class="p-4 border-t border-gray-200 dark:border-slate-700">
                                <button onclick="app.logout()" class="w-full text-right px-4 py-2 text-red-500 hover:bg-red-50 dark:hover:bg-red-900/20 rounded-lg transition"><i class="fa-solid fa-sign-out-alt ml-2"></i> خروج</button>
                            </div>
                        </aside>

                        <!-- Content -->
                        <div class="flex-1 flex flex-col overflow-hidden">
                            <header class="bg-white dark:bg-slate-800 shadow-sm h-16 flex items-center justify-between px-6">
                                <h1 class="text-lg font-bold text-gray-800 dark:text-white">مرحباً، المدير</h1>
                                <button onclick="app.navigate('home')" class="text-sm text-primary hover:underline">عرض الموقع</button>
                            </header>
                            <main class="flex-1 overflow-y-auto p-6">
                                
                                <!-- Orders Tab -->
                                <div id="dash-orders" class="tab-content block fade-in">
                                    <h3 class="font-bold text-xl mb-4 text-gray-800 dark:text-white">إدارة الطلبات</h3>
                                    <div class="bg-white dark:bg-slate-800 rounded-xl shadow-sm overflow-hidden">
                                        <table class="w-full text-right">
                                            <thead class="bg-gray-50 dark:bg-slate-700/50 text-gray-500 text-sm">
                                                <tr><th class="px-6 py-3">الخدمة</th><th class="px-6 py-3">العميل</th><th class="px-6 py-3">الهاتف</th><th class="px-6 py-3">الحالة</th><th class="px-6 py-3">تحديث</th></tr>
                                            </thead>
                                            <tbody class="divide-y divide-gray-100 dark:divide-slate-700">
                                                ${orders.length === 0 ? '<tr><td colspan="5" class="p-4 text-center">لا توجد طلبات</td></tr>' : ''}
                                                ${orders.map(o => `
                                                    <tr class="hover:bg-gray-50 dark:hover:bg-slate-700/50">
                                                        <td class="px-6 py-4 font-medium">${o.serviceName}</td>
                                                        <td class="px-6 py-4">${o.customerName}</td>
                                                        <td class="px-6 py-4">${o.phone}</td>
                                                        <td class="px-6 py-4">
                                                            <span class="px-2 py-1 rounded-full text-xs font-bold ${o.status==='pending'?'bg-orange-100 text-orange-600':o.status==='processing'?'bg-blue-100 text-blue-600':'bg-green-100 text-green-600'}">
                                                                ${o.status==='pending'?'انتظار':o.status==='processing'?'جاري العمل':'مكتمل'}
                                                            </span>
                                                        </td>
                                                        <td class="px-6 py-4">
                                                            <select onchange="db.updateOrderStatus(${o.id}, this.value); app.render();" class="text-xs border rounded px-2 py-1 bg-white dark:bg-slate-700 dark:border-slate-600">
                                                                <option value="pending" ${o.status==='pending'?'selected':''}>انتظار</option>
                                                                <option value="processing" ${o.status==='processing'?'selected':''}>جاري العمل</option>
                                                                <option value="completed" ${o.status==='completed'?'selected':''}>مكتمل</option>
                                                            </select>
                                                        </td>
                                                    </tr>
                                                `).join('')}
                                            </tbody>
                                        </table>
                                    </div>
                                </div>

                                <!-- Services Tab -->
                                <div id="dash-services" class="tab-content hidden fade-in">
                                    <div class="flex justify-between items-center mb-6">
                                        <h3 class="font-bold text-xl text-gray-800 dark:text-white">الخدمات</h3>
                                        <button onclick="app.openServiceModal()" class="px-4 py-2 bg-primary text-white rounded-lg hover:bg-primary-hover text-sm font-medium"><i class="fa-solid fa-plus ml-1"></i> إضافة</button>
                                    </div>
                                    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
                                        ${services.map(s => `
                                            <div class="bg-white dark:bg-slate-800 rounded-xl shadow-sm border border-gray-100 dark:border-slate-700 overflow-hidden">
                                                <img src="${s.image}" class="w-full h-32 object-cover">
                                                <div class="p-4">
                                                    <h4 class="font-bold text-gray-900 dark:text-white">${s.title}</h4>
                                                    <p class="text-sm text-gray-500 mb-2">${s.price}</p>
                                                    <div class="flex gap-2 mt-2">
                                                        <button onclick="app.editService(${s.id})" class="flex-1 py-1 bg-blue-50 text-blue-600 rounded text-sm hover:bg-blue-100">تعديل</button>
                                                        <button onclick="if(confirm('حذف؟')){let sv=db.getServices().filter(x=>x.id!==${s.id});db.saveServices(sv);app.render();}" class="flex-1 py-1 bg-red-50 text-red-600 rounded text-sm hover:bg-red-100">حذف</button>
                                                    </div>
                                                </div>
                                            </div>
                                        `).join('')}
                                    </div>
                                </div>

                                <!-- Analytics Tab -->
                                <div id="dash-analytics" class="tab-content hidden fade-in">
                                    <h3 class="font-bold text-xl mb-6 text-gray-800 dark:text-white">إحصائيات الزوار</h3>
                                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                                        <div class="bg-white dark:bg-slate-800 p-6 rounded-xl shadow-sm">
                                            <h4 class="text-center font-bold mb-4">إجمالي الزيارات: ${analytics.visits}</h4>
                                            <canvas id="visitsChart"></canvas>
                                        </div>
                                        <div class="bg-white dark:bg-slate-800 p-6 rounded-xl shadow-sm">
                                            <h4 class="text-center font-bold mb-4">التوزيع الجغرافي (محاكي)</h4>
                                            <canvas id="geoChart"></canvas>
                                            <p class="text-xs text-center text-gray-500 mt-4">* يتم تحديد الدولة بناءً على محاكاة عشوائية لعدم وجود API حقيقي في هذا الملف.</p>
                                        </div>
                                    </div>
                                    <script>
                                        // Render Charts after DOM insertion
                                        setTimeout(() => {
                                            new Chart(document.getElementById('visitsChart'), {
                                                type: 'line',
                                                data: {
                                                    labels: ['أسبوع 1', 'أسبوع 2', 'أسبوع 3', 'أسبوع 4'],
                                                    datasets: [{
                                                        label: 'الزيارات',
                                                        data: [Math.floor(${analytics.visits}/4), Math.floor(${analytics.visits}/3), Math.floor(${analytics.visits}/2), ${analytics.visits}],
                                                        borderColor: '${cfg.primaryColor}',
                                                        tension: 0.4
                                                    }]
                                                }
                                            });
                                            new Chart(document.getElementById('geoChart'), {
                                                type: 'doughnut',
                                                data: {
                                                    labels: ${JSON.stringify(countryLabels)},
                                                    datasets: [{
                                                        data: ${JSON.stringify(countryData)},
                                                        backgroundColor: ['#0ea5e9', '#6366f1', '#ec4899', '#10b981', '#f59e0b']
                                                    }]
                                                }
                                            });
                                        }, 100);
                                    <\/script>
                                </div>

                                <!-- Settings Tab -->
                                <div id="dash-settings" class="tab-content hidden fade-in">
                                    <h3 class="font-bold text-xl mb-6 text-gray-800 dark:text-white">إعدادات المنصة</h3>
                                    
                                    <div class="bg-white dark:bg-slate-800 rounded-xl shadow-sm p-6 mb-6">
                                        <h4 class="font-bold text-lg mb-4 border-b pb-2 dark:border-slate-700">الهوية البصرية</h4>
                                        <form onsubmit="app.saveSettings(event)" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                            <div>
                                                <label class="block text-sm font-medium mb-1">اسم المنصة</label>
                                                <input type="text" name="siteName" value="${cfg.siteName}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                            </div>
                                            <div>
                                                <label class="block text-sm font-medium mb-1">رابط الشعار (Logo URL)</label>
                                                <input type="url" name="logoUrl" value="${cfg.logoUrl}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                            </div>
                                            <div>
                                                <label class="block text-sm font-medium mb-1">اللون الرئيسي (Primary)</label>
                                                <input type="color" name="primaryColor" value="${cfg.primaryColor}" class="w-full h-10 rounded cursor-pointer">
                                            </div>
                                            <div>
                                                <label class="block text-sm font-medium mb-1">اللون الثانوي (Secondary)</label>
                                                <input type="color" name="secondaryColor" value="${cfg.secondaryColor}" class="w-full h-10 rounded cursor-pointer">
                                            </div>
                                            <div class="md:col-span-2 mt-4">
                                                <button type="submit" class="px-6 py-2 bg-primary text-white rounded hover:bg-primary-hover">حفظ الهوية</button>
                                            </div>
                                        </form>
                                    </div>

                                    <div class="bg-white dark:bg-slate-800 rounded-xl shadow-sm p-6 mb-6">
                                        <h4 class="font-bold text-lg mb-4 border-b pb-2 dark:border-slate-700">بيانات التواصل</h4>
                                        <form onsubmit="app.saveContactSettings(event)" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                                            <div><label class="block text-sm font-medium mb-1">واتساب</label><input type="text" name="whatsapp" value="${cfg.contact.whatsapp}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <div><label class="block text-sm font-medium mb-1">تليجرام</label><input type="text" name="telegram" value="${cfg.contact.telegram}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <div><label class="block text-sm font-medium mb-1">انستجرام</label><input type="text" name="instagram" value="${cfg.contact.instagram}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <div><label class="block text-sm font-medium mb-1">تيك توك</label><input type="text" name="tiktok" value="${cfg.contact.tiktok}" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <div class="md:col-span-2 mt-4"><button type="submit" class="px-6 py-2 bg-primary text-white rounded hover:bg-primary-hover">حفظ التواصل</button></div>
                                        </form>
                                    </div>

                                    <div class="bg-white dark:bg-slate-800 rounded-xl shadow-sm p-6">
                                        <h4 class="font-bold text-lg mb-4 border-b pb-2 dark:border-slate-700 text-red-500">أمان الحساب</h4>
                                        <form onsubmit="app.saveAdminCredentials(event)" class="max-w-md space-y-4">
                                            <div><label class="block text-sm font-medium mb-1">اسم مستخدم جديد</label><input type="text" name="newUser" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <div><label class="block text-sm font-medium mb-1">كلمة مرور جديدة</label><input type="password" name="newPass" class="w-full px-3 py-2 rounded border dark:bg-slate-700 dark:border-slate-600"></div>
                                            <button type="submit" class="px-6 py-2 bg-red-600 text-white rounded hover:bg-red-700">تحديث بيانات الدخول</button>
                                        </form>
                                    </div>
                                </div>

                            </main>
                        </div>
                    </div>
                `;
            },

            switchTab: function(tabId) {
                document.querySelectorAll('.tab-content').forEach(el => el.classList.add('hidden'));
                document.getElementById(tabId).classList.remove('hidden');
                // Reset button styles (simplified)
                const btns = document.querySelectorAll('aside nav button');
                btns.forEach(b => b.className = "w-full text-right px-4 py-3 rounded-lg hover:bg-gray-50 dark:hover:bg-slate-700 text-gray-600 dark:text-gray-300 font-medium");
                event.currentTarget.className = "w-full text-right px-4 py-3 rounded-lg bg-primary/10 text-primary font-medium";
            },

            logout: function() {
                this.state.adminLoggedIn = false;
                this.navigate('home');
                this.showToast('تم الخروج');
            },

            // --- Settings Actions ---
            saveSettings: function(e) {
                e.preventDefault();
                const f = e.target;
                const cfg = db.getConfig();
                cfg.siteName = f.siteName.value;
                cfg.logoUrl = f.logoUrl.value;
                cfg.primaryColor = f.primaryColor.value;
                cfg.secondaryColor = f.secondaryColor.value;
                db.saveConfig(cfg);
                this.config = cfg;
                this.applyThemeColors();
                this.init(); // Reload UI
                this.showToast('تم تحديث الهوية البصرية');
            },

            saveContactSettings: function(e) {
                e.preventDefault();
                const f = e.target;
                const cfg = db.getConfig();
                cfg.contact.whatsapp = f.whatsapp.value;
                cfg.contact.telegram = f.telegram.value;
                cfg.contact.instagram = f.instagram.value;
                cfg.contact.tiktok = f.tiktok.value;
                db.saveConfig(cfg);
                this.config = cfg;
                this.renderFooterSocials();
                this.showToast('تم تحديث بيانات التواصل');
            },

            saveAdminCredentials: function(e) {
                e.preventDefault();
                const f = e.target;
                if(!f.newUser.value || !f.newPass.value) return this.showToast('يرجى ملء جميع الحقول', 'error');
                
                const cfg = db.getConfig();
                cfg.admin.username = f.newUser.value;
                cfg.admin.password = f.newPass.value;
                db.saveConfig(cfg);
                this.config = cfg;
                f.reset();
                this.showToast('تم تغيير بيانات الدخول بنجاح. يرجى تذكرها!');
            },

            // --- Service CRUD Helpers ---
            openServiceModal: function(service = null) {
                const isEdit = !!service;
                const html = `
                    <div id="service-modal" class="fixed inset-0 z-[60] flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm fade-in">
                        <div class="bg-white dark:bg-slate-800 rounded-2xl w-full max-w-lg p-6 shadow-2xl relative">
                            <button onclick="document.getElementById('service-modal').remove()" class="absolute top-4 left-4 text-gray-400"><i class="fa-solid fa-times text-xl"></i></button>
                            <h3 class="text-2xl font-bold text-gray-900 dark:text-white mb-6">${isEdit ? 'تعديل خدمة' : 'إضافة خدمة'}</h3>
                            <form onsubmit="app.saveService(event, ${isEdit ? service.id : 'null'})" class="space-y-4">
                                <input type="text" name="title" value="${service ? service.title : ''}" required placeholder="العنوان" class="w-full px-4 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                <div class="grid grid-cols-2 gap-4">
                                    <input type="text" name="price" value="${service ? service.price : ''}" required placeholder="السعر" class="w-full px-4 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                    <input type="text" name="category" value="${service ? service.category : ''}" required placeholder="التصنيف" class="w-full px-4 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                </div>
                                <input type="url" name="image" value="${service ? service.image : ''}" required placeholder="رابط الصورة" class="w-full px-4 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">
                                <textarea name="description" rows="3" required placeholder="الوصف" class="w-full px-4 py-2 rounded border dark:bg-slate-700 dark:border-slate-600">${service ? service.description : ''}</textarea>
                                <button type="submit" class="w-full py-3 bg-primary text-white font-bold rounded shadow">${isEdit ? 'حفظ' : 'إضافة'}</button>
                            </form>
                        </div>
                    </div>
                `;
                document.body.insertAdjacentHTML('beforeend', html);
            },
            editService: function(id) {
                const s = db.getServices().find(x => x.id === id);
                this.openServiceModal(s);
            },
            saveService: function(e, id) {
                e.preventDefault();
                const f = e.target;
                let services = db.getServices();
                const newData = {
                    id: id || Date.now(),
                    title: f.title.value, price: f.price.value, category: f.category.value,
                    image: f.image.value, description: f.description.value
                };
                if (id) {
                    const idx = services.findIndex(x => x.id === id);
                    services[idx] = newData;
                } else {
                    services.push(newData);
                }
                db.saveServices(services);
                document.getElementById('service-modal').remove();
                this.render();
                this.showToast('تم الحفظ بنجاح');
            }
        };

        // Initialize
        app.init();
    </script>
</body>
</html>

