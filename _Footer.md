<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MIRROR // ILLUSION — Custom Footer Component</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700;800&family=JetBrains+Mono:wght@300;400;500;600&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    colors: {
                        mirror: {
                            bg: '#070706',
                            surface: '#0e0f12',
                            card: 'rgba(14, 15, 18, 0.75)',
                            border: 'rgba(255, 90, 0, 0.15)',
                            orange: '#ff5a00',
                            orangeGlow: 'rgba(255, 90, 0, 0.35)',
                            amber: '#f59e0b',
                            text: '#f3f4f6',
                            muted: '#9ca3af'
                        }
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Cinzel', 'serif'],
                        mono: ['JetBrains Mono', 'monospace']
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #070706;
            color: #f3f4f6;
            font-family: 'Inter', sans-serif;
        }

        /* Glassmorphism surface styling */
        .glass-footer {
            background: linear-gradient(180deg, rgba(14, 15, 18, 0.85) 0%, rgba(7, 7, 6, 0.98) 100%);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-top: 1px solid rgba(255, 90, 0, 0.2);
            box-shadow: 0 -10px 40px -10px rgba(0, 0, 0, 0.8), inset 0 1px 0 0 rgba(255, 255, 255, 0.05);
        }

        .glass-card {
            background: rgba(18, 20, 26, 0.65);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.07);
            transition: all 0.3s cubic-bezier(0.16, 1, 0.3, 1);
        }

        .glass-card:hover {
            border-color: rgba(255, 90, 0, 0.4);
            box-shadow: 0 8px 30px rgba(255, 90, 0, 0.12);
        }

        /* Pulsing Glow Effect */
        .pulse-orange-glow {
            box-shadow: 0 0 20px rgba(255, 90, 0, 0.25);
            animation: orange-pulse 4s infinite ease-in-out;
        }

        @keyframes orange-pulse {
            0%, 100% { box-shadow: 0 0 15px rgba(255, 90, 0, 0.2); }
            50% { box-shadow: 0 0 30px rgba(255, 90, 0, 0.45); }
        }

        /* Continuous Rotating Accent Ring */
        .continuous-rotate {
            animation: spin-continuous 30s linear infinite;
        }

        @keyframes spin-continuous {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }

        /* Glowing text effects */
        .text-glow-orange {
            text-shadow: 0 0 12px rgba(255, 90, 0, 0.5);
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #070706;
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(255, 90, 0, 0.3);
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #ff5a00;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-[#ff5a00] selection:text-black">

    <!-- Demo Content Area (representing page body) -->
    <main class="flex-grow flex items-center justify-center p-8 text-center relative overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_center,_var(--tw-gradient-stops))] from-amber-900/10 via-mirror-bg to-mirror-bg pointer-events-none"></div>
        <div class="max-w-2xl z-10 space-y-4">
            <span class="inline-block px-3 py-1 rounded-full text-xs font-mono bg-[#ff5a00]/10 border border-[#ff5a00]/30 text-[#ff5a00] uppercase tracking-widest">
                MIRROR // ILLUSION SYSTEM
            </span>
            <h1 class="font-display text-4xl md:text-5xl font-bold tracking-tight text-white">
                Human Architecture & Resilience
            </h1>
            <p class="text-slate-400 text-sm md:text-base leading-relaxed">
                A unified framework for physical mastery, circadian sync, and somatic regulation engineered by Prakash Mishra.
            </p>
            <div class="pt-2">
                <a href="#footer" class="inline-flex items-center gap-2 text-xs font-mono text-[#ff5a00] hover:text-white transition uppercase tracking-wider">
                    <span>Scroll to preview component</span>
                    <i data-lucide="arrow-down" class="w-4 h-4"></i>
                </a>
            </div>
        </div>
    </main>

    <!-- UNIFIED SLEEK CUSTOM FOOTER COMPONENT -->
    <footer id="footer" class="glass-footer text-slate-300 relative z-30 pt-16 pb-8 px-6 md:px-12 overflow-hidden">
        
        <!-- Background Ambient Orange Radial Glows -->
        <div class="absolute top-0 left-1/4 -translate-y-1/2 w-96 h-96 bg-[#ff5a00]/10 rounded-full blur-[120px] pointer-events-none"></div>
        <div class="absolute bottom-0 right-1/4 translate-y-1/2 w-96 h-96 bg-amber-600/10 rounded-full blur-[120px] pointer-events-none"></div>

        <div class="max-w-7xl mx-auto">
            
            <!-- TOP SECTION: Brand Header + Daily Affirmation Generator -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 pb-12 border-b border-white/10">
                
                <!-- Brand Info & Creator Signature (5 Cols) -->
                <div class="lg:col-span-5 space-y-5">
                    <div class="flex items-center gap-3">
                        <div class="relative w-10 h-10 rounded-xl bg-gradient-to-tr from-[#ff5a00] via-amber-500 to-orange-400 p-[1px] flex items-center justify-center shadow-lg shadow-[#ff5a00]/20">
                            <div class="w-full h-full bg-[#070706] rounded-[11px] flex items-center justify-center">
                                <span class="font-display font-bold text-[#ff5a00] text-lg">M</span>
                            </div>
                        </div>
                        <div>
                            <a href="#" class="font-display text-xl font-extrabold tracking-widest text-white hover:text-[#ff5a00] transition flex items-center gap-1.5">
                                <span class="text-[#ff5a00]">MIRROR</span>
                                <span class="text-slate-500 text-sm font-mono">//</span>
                                <span>ILLUSION</span>
                            </a>
                            <p class="text-[11px] font-mono tracking-widest text-[#ff5a00]/80 uppercase">Human Mental Health & Vitality</p>
                        </div>
                    </div>

                    <p class="text-xs text-slate-400 leading-relaxed max-w-md">
                        Architected by <strong class="text-white font-semibold">Prakash Mishra</strong>. A holistic blueprint integrating circadian alignment, somatic nervous system regulation, Zone 2 energy conditioning, and daily mental resilience.
                    </p>

                    <!-- Creator GitHub Badge -->
                    <div class="flex items-center gap-3 pt-1">
                        <a href="https://github.com/prakashmishraauthor-alt/Mental-health" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-lg bg-slate-900/90 border border-[#ff5a00]/30 hover:border-[#ff5a00] text-xs font-mono text-slate-300 hover:text-white transition shadow-sm group">
                            <i data-lucide="github" class="w-4 h-4 text-[#ff5a00] group-hover:scale-110 transition"></i>
                            <span>@prakashmishraauthor-alt</span>
                            <i data-lucide="external-link" class="w-3 h-3 text-slate-500"></i>
                        </a>
                    </div>
                </div>

                <!-- Interactive Daily Affirmation & Mind Generator (7 Cols) -->
                <div class="lg:col-span-7 flex flex-col justify-between">
                    <div class="glass-card rounded-2xl p-5 relative overflow-hidden group">
                        
                        <!-- Top Bar of Quote Card -->
                        <div class="flex items-center justify-between pb-3 mb-3 border-b border-white/5">
                            <div class="flex items-center gap-2">
                                <span class="w-2 h-2 rounded-full bg-[#ff5a00] animate-ping"></span>
                                <span class="text-[11px] font-mono uppercase text-[#ff5a00] font-bold tracking-wider">DAILY SOMATIC AFFIRMATION</span>
                            </div>
                            <button onclick="generateNewQuote()" class="flex items-center gap-1.5 text-[11px] font-mono text-slate-400 hover:text-[#ff5a00] transition bg-slate-900/80 px-2.5 py-1 rounded-md border border-white/10 hover:border-[#ff5a00]/40">
                                <i data-lucide="refresh-cw" id="quoteRefreshIcon" class="w-3 h-3"></i>
                                <span>Generate</span>
                            </button>
                        </div>

                        <!-- Quote Output Text -->
                        <div class="min-h-[64px] flex items-center">
                            <blockquote id="quoteDisplay" class="text-sm md:text-base font-serif italic text-slate-200 leading-relaxed transition-all duration-300">
                                "You are not the noisy chatter of the mind; you are the silent, grounded observer beneath it."
                            </blockquote>
                        </div>

                        <div class="mt-3 flex items-center justify-between text-[11px] font-mono text-slate-500">
                            <span id="quoteCategory" class="text-amber-500/90">• Consciousness & Ego</span>
                            <span class="text-slate-600">Press button to refresh focus</span>
                        </div>
                    </div>
                </div>

            </div>

            <!-- MIDDLE SECTION: Site Links + Live System Status Indicators -->
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-12 gap-8 py-10 border-b border-white/10">
                
                <!-- Quick Navigation Links (6 Cols) -->
                <div class="lg:col-span-6 grid grid-cols-2 sm:grid-cols-3 gap-6">
                    <div>
                        <h4 class="font-mono text-xs font-bold text-[#ff5a00] uppercase tracking-wider mb-4 flex items-center gap-2">
                            <i data-lucide="compass" class="w-3.5 h-3.5"></i> Navigation
                        </h4>
                        <ul class="space-y-2.5 text-xs">
                            <li><a href="#top" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-[#ff5a00] font-bold">•</span> Home</a></li>
                            <li><a href="pages/my-lifestyle.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> My Lifestyle</a></li>
                            <li><a href="pages/aerobic.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Aerobic Engine</a></li>
                            <li><a href="pages/body.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Body Architecture</a></li>
                            <li><a href="pages/sleep-wake.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Sleep & Awakening</a></li>
                        </ul>
                    </div>

                    <div>
                        <h4 class="font-mono text-xs font-bold text-[#ff5a00] uppercase tracking-wider mb-4 flex items-center gap-2">
                            <i data-lucide="zap" class="w-3.5 h-3.5"></i> Practices
                        </h4>
                        <ul class="space-y-2.5 text-xs">
                            <li><a href="pages/my-breath.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Vagal Breathwork</a></li>
                            <li><a href="pages/my-movement.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Somatic Flow</a></li>
                            <li><a href="pages/my-relaxations.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> NSDR Decompression</a></li>
                            <li><a href="pages/my-flexibility.html" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Mobility Matrix</a></li>
                        </ul>
                    </div>

                    <div>
                        <h4 class="font-mono text-xs font-bold text-[#ff5a00] uppercase tracking-wider mb-4 flex items-center gap-2">
                            <i data-lucide="book-open" class="w-3.5 h-3.5"></i> Resources
                        </h4>
                        <ul class="space-y-2.5 text-xs">
                            <li><a href="https://github.com/prakashmishraauthor-alt/Mental-health/wiki" target="_blank" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Repository Wiki</a></li>
                            <li><a href="https://github.com/prakashmishraauthor-alt/Mental-health/blob/main/README.md" target="_blank" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Blueprint Docs</a></li>
                            <li><a href="#journal" class="hover:text-[#ff5a00] transition flex items-center gap-1.5"><span class="text-slate-600">•</span> Mastery Journal</a></li>
                        </ul>
                    </div>
                </div>

                <!-- Live Mental Health & Circadian System Indicators (6 Cols) -->
                <div class="lg:col-span-6 space-y-3">
                    <h4 class="font-mono text-xs font-bold text-[#ff5a00] uppercase tracking-wider mb-4 flex items-center gap-2">
                        <i data-lucide="activity" class="w-3.5 h-3.5"></i> Real-time System Metrics
                    </h4>

                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        
                        <!-- Metric 1: Zone 2 Sync -->
                        <div class="glass-card rounded-xl p-3.5 border border-white/5 flex flex-col justify-between">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[10px] font-mono text-slate-400 uppercase">AEROBIC SYNC</span>
                                <span class="w-2 h-2 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]"></span>
                            </div>
                            <div>
                                <span class="text-sm font-bold font-mono text-white block">Zone 2 Active</span>
                                <span class="text-[10px] text-emerald-400/90 font-mono">130–145 BPM Optimum</span>
                            </div>
                        </div>

                        <!-- Metric 2: Circadian Phase -->
                        <div class="glass-card rounded-xl p-3.5 border border-white/5 flex flex-col justify-between">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[10px] font-mono text-slate-400 uppercase">CIRCADIAN RHYTHM</span>
                                <span class="w-2 h-2 rounded-full bg-[#ff5a00] shadow-[0_0_8px_#ff5a00]"></span>
                            </div>
                            <div>
                                <span id="circadianPhaseText" class="text-sm font-bold font-mono text-white block">Daylight Focus</span>
                                <span id="circadianSubText" class="text-[10px] text-[#ff5a00]/90 font-mono">Cortisol Peak</span>
                            </div>
                        </div>

                        <!-- Metric 3: Heart Space -->
                        <div class="glass-card rounded-xl p-3.5 border border-white/5 flex flex-col justify-between">
                            <div class="flex items-center justify-between mb-2">
                                <span class="text-[10px] font-mono text-slate-400 uppercase">HEART SPACE</span>
                                <span class="w-2 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#f59e0b]"></span>
                            </div>
                            <div>
                                <span class="text-sm font-bold font-mono text-white block">Somatic Balance</span>
                                <span class="text-[10px] text-amber-400/90 font-mono">Parasympathetic ON</span>
                            </div>
                        </div>

                    </div>

                    <!-- System Pulse Notice -->
                    <div class="p-3 rounded-xl bg-slate-900/60 border border-white/5 flex items-center justify-between text-xs">
                        <div class="flex items-center gap-2">
                            <i data-lucide="shield-check" class="w-4 h-4 text-[#ff5a00]"></i>
                            <span class="text-slate-300">Local Privacy First — No trackers, local session state only.</span>
                        </div>
                        <span class="text-[10px] font-mono text-slate-500">v2.4.0</span>
                    </div>
                </div>

            </div>

            <!-- BOTTOM SECTION: Copyright & Action Row -->
            <div class="pt-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs font-mono text-slate-500">
                
                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-4">
                    <span>© <span id="copyrightYear">2026</span> Prakash Mishra</span>
                    <span class="hidden sm:inline text-slate-700">•</span>
                    <span class="text-slate-400">MIRROR // ILLUSION Framework</span>
                </div>

                <!-- Back to Top Button -->
                <div class="flex items-center gap-4">
                    <a href="https://github.com/prakashmishraauthor-alt" target="_blank" class="hover:text-[#ff5a00] transition flex items-center gap-1">
                        <i data-lucide="github" class="w-3.5 h-3.5"></i> GitHub
                    </a>
                    <button onclick="scrollToTop()" class="px-3.5 py-1.5 rounded-lg bg-slate-900 hover:bg-[#ff5a00] hover:text-black text-slate-300 font-bold border border-white/10 transition flex items-center gap-1.5 shadow-md">
                        <span>TOP</span>
                        <i data-lucide="arrow-up" class="w-3.5 h-3.5"></i>
                    </button>
                </div>

            </div>

        </div>
    </footer>

    <script>
        // Array of Mental Health, Somatic, and Mind Affirmations
        const mentalAffirmations = [
            { quote: "You are not the noisy chatter of the mind; you are the silent, grounded observer beneath it.", category: "• Consciousness & Ego" },
            { quote: "Slow your exhale longer than your inhale to instantly signal safety to your nervous system.", category: "• Vagal Tone Protocol" },
            { quote: "Zone 2 physical movement clears the fog of mind and restores neurotransmitter balance.", category: "• Aerobic Conditioning" },
            { quote: "Guard your morning sunlight exposure as strictly as your evening digital sunset.", category: "• Circadian Sync" },
            { quote: "Bring warmth to your hands, place them over your eyes, and feel your physical presence return.", category: "• Somatic Grounding" },
            { quote: "Stress lives in future projections; peace lives in this exact inhalation.", category: "• Mindful Presence" }
        ];

        let currentQuoteIdx = 0;

        // Initialize Lucide Icons
        lucide.createIcons();

        // Update Affirmation Quote
        function generateNewQuote() {
            const icon = document.getElementById('quoteRefreshIcon');
            if (icon) icon.classList.add('animate-spin');

            currentQuoteIdx = (currentQuoteIdx + 1) % mentalAffirmations.length;
            const quoteEl = document.getElementById('quoteDisplay');
            const catEl = document.getElementById('quoteCategory');

            if (quoteEl) {
                quoteEl.style.opacity = '0';
                setTimeout(() => {
                    quoteEl.innerText = `"${mentalAffirmations[currentQuoteIdx].quote}"`;
                    catEl.innerText = mentalAffirmations[currentQuoteIdx].category;
                    quoteEl.style.opacity = '1';
                    if (icon) icon.classList.remove('animate-spin');
                }, 200);
            }
        }

        // Dynamically compute circadian phase based on real hour
        function updateCircadianPhase() {
            const hour = new Date().getHours();
            const phaseEl = document.getElementById('circadianPhaseText');
            const subEl = document.getElementById('circadianSubText');

            if (!phaseEl || !subEl) return;

            if (hour >= 6 && hour < 12) {
                phaseEl.innerText = "Morning Awakening";
                subEl.innerText = "Cortisol & Sunlight Sync";
            } else if (hour >= 12 && hour < 18) {
                phaseEl.innerText = "Daylight Focus";
                subEl.innerText = "Peak Physical Efficiency";
            } else if (hour >= 18 && hour < 22) {
                phaseEl.innerText = "Wind-down Phase";
                subEl.innerText = "Digital Sunset Initiated";
            } else {
                phaseEl.innerText = "Deep Sleep Window";
                subEl.innerText = "Melatonin & Glymphatic Clearing";
            }
        }

        // Smooth scroll to top function
        function scrollToTop() {
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // On DOM Content Loaded
        document.addEventListener('DOMContentLoaded', () => {
            updateCircadianPhase();
            const yearEl = document.getElementById('copyrightYear');
            if (yearEl) yearEl.innerText = new Date().getFullYear();
        });
    </script>
</body>
</html>