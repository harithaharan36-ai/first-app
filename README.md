# first-app
Small gaming app
name is new
<!DOCTYPE html>

<html class="dark" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Mind Games | Ignite Your Genius</title>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<link href="https://fonts.googleapis.com/css2?family=Spline+Sans:wght@300;400;500;600;700;800&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script id="tailwind-config">
        tailwind.config = {
            darkMode: "class",
            theme: {
                extend: {
                    colors: {
                        "primary": "#13c8ec",
                        "background-light": "#f6f8f8",
                        "background-dark": "#101f22",
                    },
                    fontFamily: {
                        "display": ["Spline Sans", "sans-serif"]
                    },
                    borderRadius: { "DEFAULT": "1rem", "lg": "2rem", "xl": "3rem", "full": "9999px" },
                },
            },
        }
    </script>
<style>
        body {
            font-family: "Spline Sans", sans-serif;
        }
        .floating-emoji {
            position: absolute;
            pointer-events: none;
            z-index: 0;
            opacity: 0.6;
            filter: blur(1px);
        }
        .glass-card {
            background: rgba(40, 54, 57, 0.4);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
            transition: all 0.3s ease;
        }
        .glass-card:hover {
            background: rgba(40, 54, 57, 0.6);
            border-color: #13c8ec;
            transform: translateY(-4px);
            box-shadow: 0 10px 30px -10px rgba(19, 200, 236, 0.3);
        }
    </style>
</head>
<body class="bg-background-light dark:bg-background-dark text-slate-900 dark:text-white min-h-screen overflow-x-hidden">
<!-- Top Navigation Bar -->
<header class="sticky top-0 z-50 w-full border-b border-solid border-slate-200 dark:border-[#283639] bg-background-light/80 dark:bg-background-dark/80 backdrop-blur-md px-4 md:px-10 lg:px-40 py-3">
<div class="max-w-[1200px] mx-auto flex items-center justify-between">
<div class="flex items-center gap-8">
<div class="flex items-center gap-3 text-primary">
<div class="size-8 flex items-center justify-center bg-primary/20 rounded-lg">
<span class="material-symbols-outlined text-primary text-2xl">psychology</span>
</div>
<h2 class="text-slate-900 dark:text-white text-xl font-bold leading-tight tracking-tight">MindGames</h2>
</div>
<nav class="hidden md:flex items-center gap-8">
<a class="text-slate-600 dark:text-slate-300 hover:text-primary dark:hover:text-primary text-sm font-medium transition-colors" href="#">Leaderboard</a>
<a class="text-slate-600 dark:text-slate-300 hover:text-primary dark:hover:text-primary text-sm font-medium transition-colors" href="#">Challenges</a>
<a class="text-slate-600 dark:text-slate-300 hover:text-primary dark:hover:text-primary text-sm font-medium transition-colors" href="#">Games</a>
</nav>
</div>
<div class="flex items-center gap-4 flex-1 justify-end">
<label class="hidden sm:flex items-stretch rounded-full h-10 max-w-64 bg-slate-200 dark:bg-[#283639] border-none flex-1 overflow-hidden">
<div class="text-slate-500 dark:text-[#9db4b9] flex items-center justify-center pl-4">
<span class="material-symbols-outlined text-xl">search</span>
</div>
<input class="w-full border-none bg-transparent focus:ring-0 text-slate-900 dark:text-white placeholder:text-slate-500 dark:placeholder:text-[#9db4b9] px-3 text-sm font-normal" placeholder="Find a puzzle..."/>
</label>
<button class="flex items-center justify-center rounded-full h-10 px-5 bg-primary text-background-dark text-sm font-bold tracking-tight hover:scale-105 transition-transform active:scale-95">
                    Profile
                </button>
<div class="hidden sm:block bg-center bg-no-repeat aspect-square bg-cover rounded-full size-10 border-2 border-primary/30" data-alt="User avatar placeholder" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuACuCzF05KShaXip73a2HeMRrmlAqIrokNpq6qhsWtrHNf3GplT3gy0E69KMcByN5BiypUjy5uUgJU2RORg3K-ux8bXMlFIbyPtBowkUgrYfa39jwzbjeH-xUlLpT3yosS6xHg0-_uMNge75hYbXNMtMgXxylOujTMmwh6G38qTfH5IN70H8FNxzF6rPjCybXiaWKMxfTdryD8QJlqhi3op7M--mjXohXnd5J65rRTv5HU-qZWSs7bzXN5c6sGLWjAB5LKnQXA4Fdqa");'></div>
</div>
</div>
</header>
<main class="relative">
<!-- Floating Playground Decorations -->
<div class="absolute inset-0 overflow-hidden pointer-events-none">
<span class="floating-emoji text-5xl left-[10%] top-[15%] rotate-12">💡</span>
<span class="floating-emoji text-6xl right-[15%] top-[10%] -rotate-12">🧩</span>
<span class="floating-emoji text-4xl left-[5%] top-[60%] rotate-45">⚙️</span>
<span class="floating-emoji text-5xl right-[8%] top-[70%] -rotate-[20deg]">🧠</span>
<span class="floating-emoji text-3xl left-[20%] top-[85%] rotate-12">⚡</span>
<span class="floating-emoji text-4xl right-[25%] top-[40%] rotate-[30deg]">🎨</span>
</div>
<!-- Hero Section -->
<section class="px-4 md:px-40 py-12 md:py-20 flex justify-center">
<div class="max-w-[960px] w-full text-center relative z-10">
<div class="bg-gradient-to-br from-primary/10 to-transparent p-1 rounded-xl">
<div class="flex min-h-[480px] flex-col gap-8 bg-cover bg-center bg-no-repeat rounded-xl items-center justify-center p-8 overflow-hidden relative shadow-2xl" data-alt="Abstract vibrant digital playground background" style='background-image: linear-gradient(rgba(16, 31, 34, 0.8), rgba(16, 31, 34, 0.6)), url("https://lh3.googleusercontent.com/aida-public/AB6AXuAXPsooW290wiDFfvyeMcj3V_PRzxE85H8G9kqSRBnUaF72xqQIy86d1AXeI4C76h7IsVNujuzzuXRAkRLXuhxpLFXT1v3JgeIpl3KprVZOxCwBX_myiVHUt1V_9BaLekuq64RJxTb_ME5D7hG89pCwhiACs8Cqm9cX_WPxskquIzWTYArovyvCfWK6zydjd5102Av6BJoWagf9SK7NszgcQth1Qy4eOc1qkjCuDhnZQk56OGucsH2f2TWCOzJSWzHOlLJf4hwikLTM");'>
<div class="flex flex-col gap-4 max-w-2xl animate-fade-in">
<span class="text-primary font-bold tracking-widest uppercase text-xs">Level Up Your Mind</span>
<h1 class="text-white text-5xl md:text-7xl font-black leading-tight tracking-tight">
                                Ignite Your <span class="text-transparent bg-clip-text bg-gradient-to-r from-primary to-cyan-200">Genius</span>
</h1>
<p class="text-slate-300 text-lg md:text-xl font-normal leading-relaxed max-w-lg mx-auto">
                                The ultimate digital playground to sharpen logic, speed, and creative thinking through gamified challenges.
                            </p>
</div>
<div class="flex flex-col sm:flex-row gap-4">
<button class="flex min-w-[180px] cursor-pointer items-center justify-center rounded-full h-14 px-8 bg-primary text-background-dark text-lg font-bold hover:shadow-[0_0_20px_rgba(19,200,236,0.5)] transition-all">
                                Start Playing
                            </button>
<button class="flex min-w-[180px] cursor-pointer items-center justify-center rounded-full h-14 px-8 border-2 border-white/20 text-white text-lg font-bold hover:bg-white/10 transition-all">
                                How it Works
                            </button>
</div>
</div>
</div>
</div>
</section>
<!-- Stats Section -->
<section class="px-4 md:px-40 pb-16">
<div class="max-w-[960px] mx-auto">
<div class="grid grid-cols-1 md:grid-cols-3 gap-6">
<div class="flex flex-col gap-2 rounded-xl p-8 glass-card">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-primary">extension</span>
<p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Puzzles Solved</p>
</div>
<p class="text-slate-900 dark:text-white text-4xl font-bold leading-tight mt-2">1.2M+</p>
<p class="text-emerald-400 text-sm font-medium flex items-center gap-1">
<span class="material-symbols-outlined text-sm">trending_up</span>
                            +12% this week
                        </p>
</div>
<div class="flex flex-col gap-2 rounded-xl p-8 glass-card">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-primary">group</span>
<p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Active Thinkers</p>
</div>
<p class="text-slate-900 dark:text-white text-4xl font-bold leading-tight mt-2">45k</p>
<p class="text-emerald-400 text-sm font-medium flex items-center gap-1">
<span class="material-symbols-outlined text-sm">trending_up</span>
                            +5.2% growth
                        </p>
</div>
<div class="flex flex-col gap-2 rounded-xl p-8 glass-card">
<div class="flex items-center gap-3">
<span class="material-symbols-outlined text-primary">bolt</span>
<p class="text-slate-400 text-sm font-medium uppercase tracking-wider">Brain Power Gained</p>
</div>
<p class="text-slate-900 dark:text-white text-4xl font-bold leading-tight mt-2">250%</p>
<p class="text-emerald-400 text-sm font-medium flex items-center gap-1">
<span class="material-symbols-outlined text-sm">trending_up</span>
                            +18% average
                        </p>
</div>
</div>
</div>
</section>
<!-- Game Categories Grid -->
<section class="px-4 md:px-40 pb-24">
<div class="max-w-[960px] mx-auto">
<div class="flex items-center justify-between px-4 pb-8">
<div>
<h2 class="text-slate-900 dark:text-white text-3xl font-bold leading-tight tracking-tight">Explore Categories</h2>
<p class="text-slate-500 dark:text-slate-400 mt-1">Pick a challenge and start training</p>
</div>
<button class="text-primary font-semibold text-sm hover:underline">View All Games</button>
</div>
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 p-4">
<!-- Logic Riddles -->
<div class="flex flex-col gap-4 pb-4 glass-card p-4 rounded-xl cursor-pointer group">
<div class="w-full bg-center bg-no-repeat aspect-square bg-cover rounded-lg overflow-hidden relative shadow-lg" data-alt="Abstract logic puzzle visualization" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuDxoTQAtyiazWcvoGfBGfaL0Id46PAPGh_QMztlxjM7E6RhXRSIUfFsIWDDVZBoFpBsiYX1EU2TYgOQuA5WIJxqrncVyhzHq2jL-gfWrx443kNaD7at4Y2eBIlwyYCRsIKYDNIuKXiPlJyMQ0zXhj_kEMUw72GyGYMrP7L2-6qytpoc9amIWcKGLAYS5QEgHGjGIPRfY6EfduMKMptea04lt4t0neIDodG-njyFvj2V-LmnKtcbHUAtvaAPdHcxDfwNhOvS2fq-MM8y");'>
<div class="absolute inset-0 bg-primary/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
<span class="material-symbols-outlined text-white text-5xl">play_circle</span>
</div>
</div>
<div class="px-1">
<div class="flex items-center gap-2 mb-1">
<span class="text-xl">🧩</span>
<p class="text-slate-900 dark:text-white text-lg font-bold leading-normal">Logic Riddles</p>
</div>
<p class="text-slate-500 dark:text-[#9db4b9] text-sm font-normal leading-normal line-clamp-2">Master the art of deduction and critical analysis.</p>
</div>
</div>
<!-- Pattern Recognition -->
<div class="flex flex-col gap-4 pb-4 glass-card p-4 rounded-xl cursor-pointer group">
<div class="w-full bg-center bg-no-repeat aspect-square bg-cover rounded-lg overflow-hidden relative shadow-lg" data-alt="Colorful geometric patterns" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuBk7sQmlPGCf052sZkoUtv4QS-WH0VqmvuyrN1WjFdwxbJhegT321-7rH7kkqPqztB5Z6u5DLIHDK56o9KVIigk9xfBCz8w4wMbeMcRdUAasOrpTrsmNjWqHXnferJCW56POM_JW63ZlxqL0C8gOstEBkvrz4gBYrrh6oilIleuUxlYWisYHFHVLBsyNzV_i6Vz10poB3zqQss6eW25sgXjKY_2OPBD9PbLBrHU1i50pUPsUgfhJrV_ri2flDr8zbPkE4L4_Zy8RBxn");'>
<div class="absolute inset-0 bg-primary/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
<span class="material-symbols-outlined text-white text-5xl">play_circle</span>
</div>
</div>
<div class="px-1">
<div class="flex items-center gap-2 mb-1">
<span class="text-xl">👁️</span>
<p class="text-slate-900 dark:text-white text-lg font-bold leading-normal">Patterns</p>
</div>
<p class="text-slate-500 dark:text-[#9db4b9] text-sm font-normal leading-normal line-clamp-2">Enhance your visual acuity and spot hidden details.</p>
</div>
</div>
<!-- Speed Math -->
<div class="flex flex-col gap-4 pb-4 glass-card p-4 rounded-xl cursor-pointer group">
<div class="w-full bg-center bg-no-repeat aspect-square bg-cover rounded-lg overflow-hidden relative shadow-lg" data-alt="Digital math symbols and numbers" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuDcsy4MYvuR-ypxHBQB3AwnyYKLPUFLYiewrtIRMR2H_h81ONv4FtOvwJJX4a4ZI-DTeo472D9DPF9u1wWvUC3a5pmC3uDlXtCagfD1kewPzub2TfaLFk0xl1CPLgW7IbLTAz9GIOfEOJHmzMoE8PNZPy5Aaw5-toltpaV4P_m-eXV1V2n6wSYAk4nstDjV-VFgXbGsDdQJiqfF0yFeAEyfszU3NLiAxZ2Kx8CVcYMKhUXVnOMgPeO_Yk0hiso0ydAFmpgsuW5WmS_t");'>
<div class="absolute inset-0 bg-primary/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
<span class="material-symbols-outlined text-white text-5xl">play_circle</span>
</div>
</div>
<div class="px-1">
<div class="flex items-center gap-2 mb-1">
<span class="text-xl">⚡</span>
<p class="text-slate-900 dark:text-white text-lg font-bold leading-normal">Speed Math</p>
</div>
<p class="text-slate-500 dark:text-[#9db4b9] text-sm font-normal leading-normal line-clamp-2">Sharpen your mental math with rapid-fire calculations.</p>
</div>
</div>
<!-- Creative Flow -->
<div class="flex flex-col gap-4 pb-4 glass-card p-4 rounded-xl cursor-pointer group">
<div class="w-full bg-center bg-no-repeat aspect-square bg-cover rounded-lg overflow-hidden relative shadow-lg" data-alt="Abstract colorful light flow" style='background-image: url("https://lh3.googleusercontent.com/aida-public/AB6AXuD10zuMYYtIK1HPiPDGkTZcrNV2fh_KZCZ-XhT7B8sMZUuTwmJo0qhUkw7adpdbt7P1ZHhGWjk5yRVUrRkCYLBd7q9Vy77iqZj8CXuQWhHvh5YwI_9UcghraWUcBdRwSPzmnf_aHZ5XKsz-K2-x4yiyj6RNBmI7RgMLluWnuXbFuFF0ovbdqIelPZ4MqWNQe0H_Bxs9FlWQKmgdYNBUcBTxgkSVDHim5fF-QHEJ_OwP4ZWyy4lagSw_DwfJTX6XVP4-wB9KHRvlbLyB");'>
<div class="absolute inset-0 bg-primary/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
<span class="material-symbols-outlined text-white text-5xl">play_circle</span>
</div>
</div>
<div class="px-1">
<div class="flex items-center gap-2 mb-1">
<span class="text-xl">🎨</span>
<p class="text-slate-900 dark:text-white text-lg font-bold leading-normal">Creative Flow</p>
</div>
<p class="text-slate-500 dark:text-[#9db4b9] text-sm font-normal leading-normal line-clamp-2">Unlock lateral thinking and solve unique puzzles.</p>
</div>
</div>
</div>
</div>
</section>
</main>
<!-- Footer -->
<footer class="bg-slate-100 dark:bg-[#0a1416] py-16 px-4 md:px-40 border-t border-slate-200 dark:border-white/5">
<div class="max-w-[960px] mx-auto grid grid-cols-1 md:grid-cols-4 gap-12">
<div class="col-span-1 md:col-span-2">
<div class="flex items-center gap-3 text-primary mb-6">
<span class="material-symbols-outlined text-2xl">psychology</span>
<h2 class="text-slate-900 dark:text-white text-2xl font-bold">MindGames</h2>
</div>
<p class="text-slate-500 dark:text-slate-400 mb-8 max-w-sm">
                    Making cognitive development fun, social, and rewarding. Join the world's most engaging brain training platform.
                </p>
<div class="flex gap-4">
<a class="size-10 rounded-full bg-slate-200 dark:bg-white/10 flex items-center justify-center hover:bg-primary transition-colors" href="#">
<span class="material-symbols-outlined">share</span>
</a>
<a class="size-10 rounded-full bg-slate-200 dark:bg-white/10 flex items-center justify-center hover:bg-primary transition-colors" href="#">
<span class="material-symbols-outlined">forum</span>
</a>
</div>
</div>
<div>
<h4 class="text-slate-900 dark:text-white font-bold mb-6">Platform</h4>
<ul class="space-y-4 text-slate-500 dark:text-slate-400 text-sm">
<li><a class="hover:text-primary transition-colors" href="#">Games Library</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Global Leaderboard</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Daily Challenges</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Pro Membership</a></li>
</ul>
</div>
<div>
<h4 class="text-slate-900 dark:text-white font-bold mb-6">Support</h4>
<ul class="space-y-4 text-slate-500 dark:text-slate-400 text-sm">
<li><a class="hover:text-primary transition-colors" href="#">Help Center</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Privacy Policy</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Terms of Service</a></li>
<li><a class="hover:text-primary transition-colors" href="#">Contact Us</a></li>
</ul>
</div>
</div>
<div class="max-w-[960px] mx-auto mt-16 pt-8 border-t border-slate-200 dark:border-white/5 flex flex-col md:flex-row justify-between items-center gap-4">
<p class="text-slate-400 text-xs">© 2024 MindGames. All rights reserved.</p>
<div class="flex items-center gap-2">
<span class="size-2 bg-emerald-500 rounded-full animate-pulse"></span>
<span class="text-slate-400 text-xs">Servers Online</span>
</div>
</div>
</footer>
</body></html>
