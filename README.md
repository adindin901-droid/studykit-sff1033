<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SSF 1033 | Premium Interactive Study Dashboard</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdn.jsdelivr.net/npm/remixicon@3.5.0/fonts/remixicon.css" rel="stylesheet">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['Fira Code', 'monospace'],
                    },
                    colors: {
                        premium: {
                            50: '#f8fafc',
                            100: '#f1f5f9',
                            200: '#e2e8f0',
                            300: '#cbd5e1',
                            400: '#94a3b8',
                            500: '#64748b',
                            600: '#475569',
                            700: '#334155',
                            800: '#1e293b',
                            900: '#0f172a',
                            amber: '#f59e0b',
                            rose: '#f43f5e',
                            emerald: '#10b981',
                            indigo: '#6366f1'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            font-family: 'Inter', sans-serif;
            scroll-behavior: smooth;
        }
        /* Custom scrollbar matching premium UI */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        body.dark ::-webkit-scrollbar-thumb {
            background: rgba(255, 255, 255, 0.1);
            border-radius: 999px;
        }
        body:not(.dark) ::-webkit-scrollbar-thumb {
            background: rgba(0, 0, 0, 0.1);
            border-radius: 999px;
        }
        /* Glassmorphism effects */
        .glass-panel {
            background: rgba(255, 255, 255, 0.75);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.25);
        }
        .dark .glass-panel {
            background: rgba(15, 23, 42, 0.65);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.05);
        }
        /* Hover reveal card effect */
        .reveal-card .reveal-content {
            opacity: 0;
            transform: translateY(4px);
            transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .reveal-card:hover .reveal-content {
            opacity: 1;
            transform: translateY(0);
        }
        /* Micro animations */
        .tab-transition {
            transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
        }
    </style>
</head>
<body class="bg-slate-50 dark:bg-slate-950 text-slate-900 dark:text-slate-50 min-h-screen flex flex-col transition-colors duration-300">

    <header class="sticky top-0 z-40 w-full glass-panel border-b transition-colors duration-300">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-9 h-9 bg-gradient-to-tr from-indigo-500 to-purple-600 rounded-xl flex items-center justify-between justify-center text-white shadow-md shadow-indigo-500/20">
                    <i class="ri-compass-3-line text-lg m-auto"></i>
                </div>
                <div>
                    <h1 class="text-sm font-bold tracking-tight">SSF 1033</h1>
                    <p class="text-xs text-slate-500 dark:text-slate-400 font-medium">Introduction to Malaysian Social History</p>
                </div>
            </div>

            <div class="flex items-center gap-4">
                <div class="relative hidden md:block w-64">
                    <span class="absolute inset-y-0 left-0 flex items-center pl-3 pointer-events-none text-slate-400">
                        <i class="ri-search-line"></i>
                    </span>
                    <input type="text" id="global-search" oninput="handleSearch(this.value)" placeholder="Search topics, terms, events..." class="w-full pl-9 pr-4 py-1.5 text-xs bg-slate-100 dark:bg-slate-900/60 border border-transparent focus:border-indigo-500/50 rounded-lg outline-none transition-all">
                </div>

                <button onclick="toggleDarkMode()" class="p-2 rounded-lg bg-slate-100 dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:text-indigo-500 transition-colors">
                    <i id="theme-icon" class="ri-moon-line text-sm"></i>
                </button>
            </div>
        </div>
    </header>

    <div class="max-w-7xl mx-auto w-full px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row gap-6 py-6 flex-grow">
        
        <aside class="w-full md:w-64 flex-shrink-0 md:sticky md:top-24 h-auto md:h-[calc(100vh-120px)] flex flex-col gap-4 overflow-y-auto pb-4">
            <div class="glass-panel p-4 rounded-xl shadow-sm border flex flex-col gap-1">
                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider px-2 mb-2 block">Study Modules</span>
                
                <button onclick="switchView('overview')" id="nav-overview" class="nav-btn active flex items-center justify-between px-3 py-2 text-xs font-medium rounded-lg text-left bg-indigo-50 dark:bg-indigo-950/40 text-indigo-600 dark:text-indigo-400 tab-transition w-full">
                    <span class="flex items-center gap-2.5"><i class="ri-dashboard-line"></i> Dashboard Overview</span>
                </button>

                <button onclick="switchView('notes')" id="nav-notes" class="nav-btn flex items-center justify-between px-3 py-2 text-xs font-medium rounded-lg text-left text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-900/60 tab-transition w-full mt-1">
                    <span class="flex items-center gap-2.5"><i class="ri-book-open-line"></i> Deep Dive Notes</span>
                </button>

                <button onclick="switchView('flashcards')" id="nav-flashcards" class="nav-btn flex items-center justify-between px-3 py-2 text-xs font-medium rounded-lg text-left text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-900/60 tab-transition w-full mt-1">
                    <span class="flex items-center gap-2.5"><i class="ri-id-card-line"></i> Active Flashcards</span>
                </button>

                <button onclick="switchView('quiz')" id="nav-quiz" class="nav-btn flex items-center justify-between px-3 py-2 text-xs font-medium rounded-lg text-left text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-900/60 tab-transition w-full mt-1">
                    <span class="flex items-center gap-2.5"><i class="ri-checkbox-circle-line"></i> Exam Simulation</span>
                </button>

                <button onclick="switchView('revision')" id="nav-revision" class="nav-btn flex items-center justify-between px-3 py-2 text-xs font-medium rounded-lg text-left text-slate-600 dark:text-slate-400 hover:bg-slate-100 dark:hover:bg-slate-900/60 tab-transition w-full mt-1">
                    <span class="flex items-center gap-2.5"><i class="ri-flashlight-line"></i> Ultra-Condensed Summary</span>
                </button>
            </div>

            <div class="glass-panel p-4 rounded-xl shadow-sm border text-xs flex flex-col gap-2">
                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider mb-1 block">Course Syllabus Progress</span>
                <div class="flex justify-between items-center text-slate-500 dark:text-slate-400 font-medium">
                    <span>Topics Mastery</span>
                    <span id="progress-percentage" class="text-indigo-600 dark:text-indigo-400 font-bold">0%</span>
                </div>
                <div class="w-full bg-slate-200 dark:bg-slate-800 h-2 rounded-full overflow-hidden">
                    <div id="progress-bar" class="bg-indigo-500 h-full rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
                <p id="progress-status-text" class="text-[11px] text-slate-400 mt-1">Check components complete inside notes to level up your score.</p>
            </div>
        </aside>

        <main class="flex-grow flex flex-col gap-6">

            <section id="view-overview" class="view-section flex flex-col gap-6">
                <div class="relative bg-gradient-to-r from-slate-900 via-indigo-950 to-purple-950 text-white p-6 sm:p-8 rounded-2xl overflow-hidden shadow-xl shadow-indigo-950/10 border border-slate-800">
                    <div class="absolute right-0 bottom-0 opacity-10 pointer-events-none transform translate-x-12 translate-y-12">
                        <i class="ri-government-line text-[240px]"></i>
                    </div>
                    <div class="relative max-w-xl flex flex-col gap-2">
                        <span class="inline-flex px-2.5 py-0.5 rounded-full text-[10px] font-semibold bg-indigo-500/20 text-indigo-300 border border-indigo-500/30 w-fit uppercase tracking-wider">Academic Portal</span>
                        <h2 class="text-xl sm:text-2xl font-extrabold tracking-tight bg-gradient-to-r from-white via-slate-200 to-indigo-200 bg-clip-text text-transparent">ssf 1033 Architecture of Identity</h2>
                        <p class="text-xs sm:text-sm text-slate-300 font-normal leading-relaxed mt-1">An integrated analytical portal designed to critique official frameworks and surface marginalized frameworks—"history from below"—spanning from prehistoric origins through colonial encounters to current social shifts.</p>
                        <div class="flex flex-wrap items-center gap-3 mt-4">
                            <button onclick="switchView('notes')" class="px-4 py-2 bg-white text-indigo-950 rounded-xl text-xs font-semibold shadow-md hover:bg-slate-100 active:scale-95 transition-all">Launch Deep Dive Notes</button>
                            <button onclick="switchView('revision')" class="px-4 py-2 bg-white/10 text-white border border-white/20 rounded-xl text-xs font-semibold hover:bg-white/20 active:scale-95 transition-all">Exam Summary Sprint</button>
                        </div>
                    </div>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="glass-panel p-5 rounded-xl border shadow-sm lg:col-span-2 flex flex-col gap-3">
                        <div class="flex items-center gap-2 border-b pb-2">
                            <i class="ri-compass-discover-line text-indigo-500 text-lg"></i>
                            <h3 class="text-xs font-bold uppercase tracking-wider">Intelligent Revision Strategy & Timetable</h3>
                        </div>
                        <p class="text-xs text-slate-500 leading-relaxed">This curriculum centers on the dynamic tension between <strong>"Official Frameworks"</strong> (designed for nation-building post-May 1969) and <strong>"Missing Stories"</strong> (marginalized actors, women, and labor groups). Prioritize high-weightage sections accordingly.</p>
                        
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mt-2">
                            <div class="p-3 bg-amber-500/5 border border-amber-500/20 rounded-xl flex flex-col gap-1">
                                <span class="flex items-center gap-1.5 text-xs font-bold text-amber-600 dark:text-amber-400"><i class="ri-alarm-warning-line"></i> Priority Tier I (Weight: 45%)</span>
                                <h4 class="text-xs font-semibold mt-1">Labor Left, Student Mobilizations & Women Movement</h4>
                                <p class="text-[11px] text-slate-400">Analysis of AMCJA-PUTERA’s 1947 People's Constitution, 1974 Baling demonstrations, and non-mainstream violence-against-women campaigns.</p>
                            </div>
                            <div class="p-3 bg-indigo-500/5 border border-indigo-500/20 rounded-xl flex flex-col gap-1">
                                <span class="flex items-center gap-1.5 text-xs font-bold text-indigo-600 dark:text-indigo-400"><i class="ri-line-chart-line"></i> Priority Tier II (Weight: 35%)</span>
                                <h4 class="text-xs font-semibold mt-1">Prehistory Controversies & Secret Societies</h4>
                                <p class="text-[11px] text-slate-400">Critique of the Out-of-Malaysia thesis at Bukit Bunuh vs. the Out-of-Africa baseline model; structural evolution of Hakka gold mining kongsi.</p>
                            </div>
                        </div>

                        <div class="mt-2 text-xs">
                            <span class="font-bold block text-slate-400 text-[10px] uppercase mb-2">High Efficiency Revision Timetable</span>
                            <div class="space-y-1.5 font-medium">
                                <div class="flex items-center justify-between p-2 bg-slate-100 dark:bg-slate-900 rounded-lg"><span class="text-slate-500">Day 1</span><span>Epistemology: Historiography vs. Official History Critique (LU1 - LU3)</span></div>
                                <div class="flex items-center justify-between p-2 bg-slate-100 dark:bg-slate-900 rounded-lg"><span class="text-slate-500">Day 2</span><span>Deep Archaeology & Pre-Islamic Hindu-Buddhist Kingdoms (LU4 - LU5)</span></div>
                                <div class="flex items-center justify-between p-2 bg-slate-100 dark:bg-slate-900 rounded-lg"><span class="text-slate-500">Day 3</span><span>Political Economy of Left, Labor Movement & Student Mobilizations (LU8, LU10)</span></div>
                                <div class="flex items-center justify-between p-2 bg-slate-100 dark:bg-slate-900 rounded-lg"><span class="text-slate-500">Day 4</span><span>Social Formations: Secret Societies & Malaysian Women Movements (LU9, LU11)</span></div>
                            </div>
                        </div>
                    </div>

                    <div class="glass-panel p-5 rounded-xl border shadow-sm flex flex-col gap-3">
                        <div class="flex items-center gap-2 border-b pb-2">
                            <i class="ri-alarm-line text-rose-500 text-lg"></i>
                            <h3 class="text-xs font-bold uppercase tracking-wider">Exam Traps & Reminders</h3>
                        </div>
                        <div class="space-y-3 text-xs leading-relaxed">
                            <div class="flex gap-2.5 items-start">
                                <div class="w-2 h-2 rounded-full bg-rose-500 mt-1.5 flex-shrink-0"></div>
                                <div>
                                    <strong class="text-rose-500">The 1511 Fall Trap:</strong> Official historical material posits Malayan independence was entirely lost in 1511. Academic critique points out that this version focuses strictly on Malacca, ignoring independent sovereignty across Brunei, Sulu, and East Malaysian indigenous polities.
                                </div>
                            </div>
                            <div class="flex gap-2.5 items-start">
                                <div class="w-2 h-2 rounded-full bg-amber-500 mt-1.5 flex-shrink-0"></div>
                                <div>
                                    <strong class="text-amber-500">Dating Methods Distinction:</strong> Be ready to explain why the Bukit Bunuh 1.83 million-year dating is critiqued—fission track dating on suevite rock was used, which has an inherently high standard error margin, not radiocarbon matching on human fossils.
                                </div>
                            </div>
                            <div class="flex gap-2.5 items-start">
                                <div class="w-2 h-2 rounded-full bg-indigo-500 mt-1.5 flex-shrink-0"></div>
                                <div>
                                    <strong class="text-indigo-500">Mainstream vs. Feminist Waves:</strong> Do not group all women's groups together. The NCWO is mainstream/non-confrontational, focusing on elite legal lobbying. JAG and AWAM are activist, addressing structural violence and sexual inequality.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </section>

            <section id="view-notes" class="view-section hidden flex flex-col gap-6">
                
                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 1 LU 2 History vs Historiography Ranke Annales Epistemology">
                    <div onclick="toggleAccordion('ch1-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch1" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 01 & 02</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Epistemology & Methodology: Foundations of Social History</h3>
                            </div>
                        </div>
                        <i id="ch1-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch1-body" class="p-5 flex flex-col gap-4">
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div class="p-4 bg-slate-50 dark:bg-slate-900 rounded-xl border">
                                <span class="inline-flex items-center gap-1 text-[10px] font-bold text-indigo-500 uppercase tracking-wider mb-1"><i class="ri-key-line"></i> Definition Node</span>
                                <h4 class="text-xs font-bold mb-1">History vs. Historiography</h4>
                                <p class="text-xs text-slate-500 leading-relaxed"><strong>History</strong> constitutes the expansive timeline of past occurrences or human actions. <strong>Historiography</strong> is the dynamic process of filtering authentic artifacts into systematic written narratives with distinct points of view.</p>
                            </div>
                            <div class="p-4 bg-slate-50 dark:bg-slate-900 rounded-xl border">
                                <span class="inline-flex items-center gap-1 text-[10px] font-bold text-purple-500 uppercase tracking-wider mb-1"><i class="ri-git-merge-line"></i> Methodological Divide</span>
                                <h4 class="text-xs font-bold mb-1">Ranke School vs. Annales School</h4>
                                <p class="text-xs text-slate-500 leading-relaxed">The <strong>Ranke School</strong> attempts absolute neutrality, focusing on elite, diplomatic state actions. The <strong>Annales School</strong> focuses on structural, micro-level history from below, tracking everyday actions of ordinary citizens.</p>
                            </div>
                        </div>

                        <div class="p-4 bg-slate-50 dark:bg-slate-900/40 rounded-xl border flex flex-col gap-3">
                            <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Visual Mapping: Structural Components of Social History</span>
                            <div class="flex flex-col sm:flex-row items-center justify-between gap-4 py-2">
                                <div class="px-4 py-2 bg-indigo-500 text-white rounded-lg text-xs font-bold text-center w-full sm:w-auto shadow-sm">Historical Evidence<br><span class="text-[10px] font-normal opacity-90">(Raw Artifacts / Primary Data)</span></div>
                                <div class="text-indigo-500 font-bold text-center rotate-90 sm:rotate-0"><i class="ri-arrow-right-line text-xl"></i></div>
                                <div class="px-4 py-2 bg-purple-600 text-white rounded-lg text-xs font-bold text-center w-full sm:w-auto shadow-sm">Analytical Perspective<br><span class="text-[10px] font-normal opacity-90">(Class / Race / Gender Lenses)</span></div>
                                <div class="text-purple-500 font-bold text-center rotate-90 sm:rotate-0"><i class="ri-arrow-right-line text-xl text-center"></i></div>
                                <div class="px-4 py-2 bg-emerald-600 text-white rounded-lg text-xs font-bold text-center w-full sm:w-auto shadow-sm">Historiography Output<br><span class="text-[10px] font-normal opacity-90">(Meaningful Social Narrative)</span></div>
                            </div>
                        </div>

                        <div class="p-3.5 bg-amber-500/5 border border-amber-500/20 rounded-xl">
                            <span class="text-xs font-bold text-amber-600 dark:text-amber-400 block mb-1"><i class="ri-lightbulb-line"></i> Lecturer Emphasis & Core Analytical Trap</span>
                            <p class="text-xs text-slate-500 leading-relaxed">"Evidence = History. No evidence = effectively non-existent in academic study." However, remember that data collection is driven by political power—what is recorded reflects the dynamic preferences of elite selectors, which creates the systemic need for a critical <em>"cockroach view"</em> (history from below).</p>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 3 Official vs Missing History Critique May 1969 Alliance Coalition">
                    <div onclick="toggleAccordion('ch2-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch2" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 03</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Official vs. Missing History of Malaysia</h3>
                            </div>
                        </div>
                        <i id="ch2-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch2-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">The construction of Malaysia's <strong>Official History (OH)</strong> serves a specific socio-political function: generating internal solidarity after the ethnic riots of May 1969. It establishes an imagined national identity to justify the governance structures of the Alliance/Barisan Nasional communal coalition model.</p>
                        
                        <div class="overflow-x-auto border rounded-xl">
                            <table class="w-full text-xs text-left font-medium">
                                <thead class="bg-slate-100 dark:bg-slate-900 text-[11px] font-bold text-slate-500 uppercase tracking-wider border-b">
                                    <tr>
                                        <th class="p-3">Analytical Dimension</th>
                                        <th class="p-3">Official History Framework</th>
                                        <th class="p-3">Missing History Critique</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y text-slate-500">
                                    <tr>
                                        <td class="p-3 font-semibold text-slate-800 dark:text-slate-200">Nationalism Beginnings</td>
                                        <td class="p-3">Began directly with elite resistance against the Portuguese in 1511.</td>
                                        <td class="p-3">Focuses too heavily on Malacca elites, marginalizing Borneo states, labor unions, and non-communal left networks.</td>
                                    </tr>
                                    <tr>
                                        <td class="p-3 font-semibold text-slate-800 dark:text-slate-200">Independence Struggle</td>
                                        <td class="p-3">Framed as a smooth constitutional process driven exclusively by UMNO & Alliance elites.</td>
                                        <td class="p-3">Highlights radical, cross-ethnic grassroots agitation led by AMCJA-PUTERA, CPM, and active worker unions.</td>
                                    </tr>
                                    <tr>
                                        <td class="p-3 font-semibold text-slate-800 dark:text-slate-200">Social Fabric Representation</td>
                                        <td class="p-3">Pluralist-communal, Islamic-dominant timeline mapping.</td>
                                        <td class="p-3">Exposes marginalization of Orang Asli/Asal, progressive women, and non-state economic actors.</td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 4 Prehistory Evolution Out-of-Africa Out-of-Malaysia Bukit Bunuh">
                    <div onclick="toggleAccordion('ch3-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch3" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 04</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Deep Prehistory & Evolution Archetypes</h3>
                            </div>
                        </div>
                        <i id="ch3-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch3-body" class="p-5 flex flex-col gap-4">
                        <div class="p-4 bg-slate-50 dark:bg-slate-900 border rounded-xl flex flex-col gap-2">
                            <h4 class="text-xs font-bold flex items-center gap-2"><i class="ri-global-line text-indigo-500"></i> The Great Evolutionary Hypothesis Clash</h4>
                            <p class="text-xs text-slate-500 leading-relaxed">The baseline model of human migration is the <strong>Out-of-Africa Theory</strong>, where Homo erectus moved outward roughly 2 million years ago. Local state archaeology platforms highlight the <strong>Out-of-Malaysia Theory</strong>, built on a single suevite-embedded stone hand-axe found at Bukit Bunuh, dated to 1.83 million years ago, positioning the peninsula as an independent point of human origin rather than a simple migration bridge.</p>
                        </div>

                        <div class="p-4 bg-slate-900 text-slate-100 font-mono text-xs rounded-xl border border-slate-800 flex flex-col gap-1.5 shadow-inner">
                            <span class="text-slate-400 text-[10px] uppercase font-sans tracking-widest block font-bold">Archaeological Methodology Node</span>
                            <div>Standard Error Vector Formula for Fission-Track Dating:</div>
                            <div class="text-center text-indigo-400 py-2 text-sm font-semibold">
                                \[\sigma_{Age} = \text{Age} \times \sqrt{\frac{1}{N_s} + \frac{1}{N_i} + \left(\frac{\sigma_{\phi}}{\phi}\right)^2}\]
                            </div>
                            <div class="text-[11px] text-slate-400 font-sans leading-relaxed">Critique: Paleoanthropologists (e.g., John Hawks) question the Out-of-Malaysia theory because fission track dating measures radioactive tracks in impact suevite rock, producing a high standard error vector (\(\sigma_{Age}\)), without recovering physical human skeletal remains.</div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 5 Hindu-Buddhist Past Bujang Valley Santubong Indianization Mandi Safar">
                    <div onclick="toggleAccordion('ch4-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch4" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 05</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Ancient History: Pre-Islamic Indianization & Coastal Entrepôts</h3>
                            </div>
                        </div>
                        <i id="ch4-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch4-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">Official curricula often show a clean transition from prehistory directly to the introduction of Islam, marginalizing over 1,000 years of deep <strong>Hindu-Buddhist regional history</strong>. Early coastal trade entrepôts—including Bujang Valley, Santubong, and Kuala Selinsing—conducted extensive intra-regional trade before the creation of the Malacca Sultanate.</p>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 my-2">
                            <div class="p-3.5 bg-slate-50 dark:bg-slate-900 border rounded-xl">
                                <h4 class="text-xs font-bold text-indigo-500 mb-1">Bujang Valley Framework</h4>
                                <p class="text-xs text-slate-500">A major fourth to eleventh-century trade hub at the base of Gunung Jerai. It transitioned from Buddhist to Hindu systems following the eleventh-century Chola imperial occupation. It was documented by Chinese monk I-Tsing as <em>Qie-zha</em> and by Arab merchants as <em>Kalah</em>.</p>
                            </div>
                            <div class="p-3.5 bg-slate-50 dark:bg-slate-900 border rounded-xl">
                                <h4 class="text-xs font-bold text-purple-500 mb-1">Cultural Case: Mandi Safar Festival</h4>
                                <p class="text-xs text-slate-500">Historically celebrated on the final Wednesday of Safar. It contains direct matches with ancient South Indian bathing festivals recorded in the <em>Paripadal</em> text (bullock cart caravans, youthful match-making, chaperoned spaces). It was later assigned an Islamic framework to preserve the practice within the Malacca Sultanate.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 8 Politics of the Left Labor Movement AMCJA PUTERA Peoples Constitution">
                    <div onclick="toggleAccordion('ch5-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch5" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 08</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Politics of the Left & The Organized Labor Movement</h3>
                            </div>
                        </div>
                        <i id="ch5-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch5-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">Organized capitalism under British rule, integrated with massive Chinese and Indian labor patterns, systematically remade the economic structures of Malaya, triggering radical resistance movements in opposition to elite political alliances.</p>

                        <div class="p-4 bg-slate-50 dark:bg-slate-900/40 rounded-xl border flex flex-col gap-2.5">
                            <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">Historical Process Flow: The Left-Labor Axis (1947 - 1948)</span>
                            <div class="grid grid-cols-1 md:grid-cols-4 gap-3 text-center text-[11px] font-semibold">
                                <div class="p-2.5 bg-indigo-500/10 text-indigo-600 dark:text-indigo-400 border border-indigo-500/20 rounded-lg"><strong>1. Alliance Building</strong><br>PUTERA and AMCJA combine forces under Tan Cheng Lock.</div>
                                <div class="p-2.5 bg-purple-500/10 text-purple-600 dark:text-purple-400 border border-purple-500/20 rounded-lg"><strong>2. The Alternative Constitution</strong><br>1947 People's Constitution demands cross-ethnic citizenship named "Melayu".</div>
                                <div class="p-2.5 bg-amber-500/10 text-amber-600 dark:text-amber-400 border border-amber-500/20 rounded-lg"><strong>3. Direct Confrontation</strong><br>October 20, 1947: Country-wide Hartal halts the domestic economic engine.</div>
                                <div class="p-2.5 bg-rose-500/10 text-rose-600 dark:text-rose-400 border border-rose-500/20 rounded-lg"><strong>4. Imperial Suppressive Crackdown</strong><br>1948 Emergency declared; PMFTU banned; space cleared for right-wing dominance.</div>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 9 Malaysian Womens Movement NCWO JAG AWAM Feminist Waves">
                    <div onclick="toggleAccordion('ch6-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch6" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 09</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">The Malaysian Women’s Movement: Dual Historical Pathways</h3>
                            </div>
                        </div>
                        <i id="ch6-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch6-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">The evolution of the Malaysian Women's Movement split into two separate strategic pathways, heavily limited by a patriarchal state structure.</p>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div class="p-4 border rounded-xl bg-slate-50 dark:bg-slate-900/60 flex flex-col gap-1.5">
                                <span class="text-[10px] font-bold text-indigo-500 uppercase tracking-wider">Stream A: Mainstream / Constitutional Lobbying</span>
                                <h4 class="text-xs font-bold">NCWO Framework (Est. 1960)</h4>
                                <p class="text-xs text-slate-500 leading-relaxed">Multi-racial, elite, urban professional base. It utilized strictly non-confrontational lobbying tactics targeting equal pay and marital civil service rights, but avoided mobilization within rural sectors or electronic manufacturing zones.</p>
                            </div>
                            <div class="p-4 border rounded-xl bg-slate-50 dark:bg-slate-900/60 flex flex-col gap-1.5">
                                <span class="text-[10px] font-bold text-purple-500 uppercase tracking-wider">Stream B: Non-Mainstream / Structural Activism</span>
                                <h4 class="text-xs font-bold">JAG, AWAM & SIS Alliances (1980s)</h4>
                                <p class="text-xs text-slate-500 leading-relaxed">Feminist, non-hierarchical, democratic models framing issues around discrimination and systemic inequality. They mounted aggressive public campaigns resulting in the passing of the Domestic Violence Act in 1994, and launched the 11-point Women's Agenda for Change (WAC) during the 1999 Reformasi wave.</p>
                            </div>
                        </div>

                        <div class="p-4 bg-slate-900 text-slate-100 rounded-xl border border-slate-800 flex items-start gap-4">
                            <div class="w-10 h-10 bg-indigo-500/20 text-indigo-400 border border-indigo-500/30 rounded-xl flex items-center justify-center flex-shrink-0 text-lg"><i class="ri-shield-user-line m-auto"></i></div>
                            <div class="flex flex-col gap-1 text-xs">
                                <span class="text-[10px] font-bold text-indigo-400 uppercase tracking-widest font-mono">Core Biography Focus: Irene Fernandez (1946-2014)</span>
                                <p class="text-slate-300 font-medium">An activist who focused on foreign plantation workers, domestic helpers, and electronic sector laborers. She set up <strong>Tenaganita</strong> in 1991. Following her 1995 publication documenting systematic malnutrition and sexual abuse in migrant detention camps, she was arrested for "maliciously publishing false news," initiating a 13-year legal battle that ended in acquittal and won her the 2005 Alternative Nobel Prize.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 10 Student Movement UMSU Teluk Gong Baling 1974 AUKU">
                    <div onclick="toggleAccordion('ch7-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch7" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 10</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">History of the Malaysian Student Movement</h3>
                            </div>
                        </div>
                        <i id="ch7-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch7-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">During the formative post-independence decades, university campuses functioned as vital, highly autonomous political epicenters. The student movement routinely mobilized in solidarity with disenfranchised rural community groups.</p>

                        <div class="space-y-3 text-xs">
                            <div class="p-3 bg-slate-50 dark:bg-slate-900 rounded-xl border flex flex-col gap-0.5">
                                <span class="font-bold text-slate-800 dark:text-slate-200">The 1967 Teluk Gong Crisis</span>
                                <span class="text-slate-500">The University of Malaya Students Union (UMSU) and the Socialist Club directly back rural squatter families occupying state lands, demonstrating active student-peasant solidarity networks.</span>
                            </div>
                            <div class="p-3 bg-slate-50 dark:bg-slate-900 rounded-xl border flex flex-col gap-0.5">
                                <span class="font-bold text-slate-800 dark:text-slate-200">The 1974 Baling Crisis & Government Backlash</span>
                                <span class="text-slate-500">Mass hunger strikes by rubber smallholders over low commodity prices sparked massive street demonstrations. In response, the state implemented strict amendments to the University and University Colleges Act (AUKU), criminalizing student political affiliation and crushing student autonomy.</span>
                            </div>
                        </div>
                    </div>
                </div>

                <div class="glass-panel rounded-xl border shadow-sm overflow-hidden content-card" data-search-content="LU 11 Secret Societies Hakka Gold Mining Kongsi Triad Ho Shun Red White Flag">
                    <div onclick="toggleAccordion('ch8-body')" class="p-4 bg-slate-100/50 dark:bg-slate-900/50 border-b flex items-center justify-between cursor-pointer group">
                        <div class="flex items-center gap-3">
                            <input type="checkbox" id="check-ch8" onclick="event.stopPropagation(); updateProgress()" class="w-4 m-0 h-4 accent-indigo-600 rounded">
                            <div>
                                <span class="text-[10px] font-bold text-slate-400 uppercase tracking-wider block">Lecture Module 11</span>
                                <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200 group-hover:text-indigo-500 transition-colors">Secret Societies: Alternative Governance Formations</h3>
                            </div>
                        </div>
                        <i id="ch8-body-icon" class="ri-arrow-down-s-line text-lg text-slate-400 group-hover:text-slate-600 transition-colors"></i>
                    </div>

                    <div id="ch8-body" class="p-5 flex flex-col gap-4">
                        <p class="text-xs text-slate-500 leading-relaxed">Rather than functioning solely as criminal networks, early secret societies (<strong>Kongsi</strong> or <strong>Hui</strong>) originated as crucial mutual-aid structures for newly arrived, disenfranchised immigrants navigating frontier environments.</p>

                        <div class="grid grid-cols-1 lg:grid-cols-3 gap-4 text-xs">
                            <div class="p-3.5 bg-slate-50 dark:bg-slate-900 rounded-xl border flex flex-col gap-1">
                                <span class="font-bold text-slate-800 dark:text-slate-200">Hakka Mining Kongsi</span>
                                <p class="text-slate-500 leading-relaxed">Egalitarian communities of gold miners in Sambas and Bau (such as the Twelve Kongsi). Office-bearers were democratically elected, leaders shared communal spaces, and the 1776 <strong>Ho-shun Federation</strong> actively challenged local Malay sultanate monopolies.</p>
                            </div>
                            <div class="p-3.5 bg-slate-50 dark:bg-slate-900 rounded-xl border flex flex-col gap-1">
                                <span class="font-bold text-slate-800 dark:text-slate-200">Straits Triad Clashes</span>
                                <p class="text-slate-500 leading-relaxed">Rivalry between dialect-based triads—primarily the Hakka-dominated <strong>Hai San</strong> and the Cantonese-dominated <strong>Ghee Hin</strong>—over tin mining zones led to the Larut Civil Wars, prompting British intervention via the 1874 Pangkor Treaty.</p>
                            </div>
                            <div class="p-3.5 bg-slate-50 dark:bg-slate-900 rounded-xl border flex flex-col gap-1">
                                <span class="font-bold text-slate-800 dark:text-slate-200">Cross-Ethnic Alliances</span>
                                <p class="text-slate-500 leading-relaxed">The Penang Riots of 1867 demonstrated unexpected cross-ethnic alignments: the Malay <strong>White Flag Society</strong> allied with the Ghee Hin triad, while the rival Malay <strong>Red Flag Society</strong> partnered with the Toh Peh Kong triad.</p>
                            </div>
                        </div>
                    </div>
                </div>

            </section>

            <section id="view-flashcards" class="view-section hidden flex flex-col gap-4">
                <div class="glass-panel p-4 rounded-xl border flex justify-between items-center text-xs">
                    <span class="text-slate-500 font-medium">Active Recall Flashcards Mode</span>
                    <span id="card-counter" class="font-mono bg-slate-100 dark:bg-slate-900 px-2 py-1 rounded border font-semibold text-indigo-500">Card 1 / 4</span>
                </div>

                <div onclick="flipCard()" class="glass-panel min-h-[220px] rounded-2xl border flex items-center justify-between justify-center p-6 text-center cursor-pointer shadow-md select-none hover:border-indigo-500/50 transition-all relative group reveal-card bg-gradient-to-b from-white to-slate-50/50 dark:from-slate-900 dark:to-slate-950">
                    <div class="absolute top-3 right-4 text-[10px] uppercase font-mono tracking-wider text-slate-400 group-hover:text-indigo-500 transition-colors flex items-center gap-1">
                        <i class="ri-refresh-line"></i> Click to Reveal Explanation
                    </div>
                    
                    <div id="card-display-text" class="text-sm font-semibold max-w-xl text-slate-800 dark:text-slate-100 leading-relaxed m-auto">
                        Loading...
                    </div>
                </div>

                <div class="flex items-center justify-between gap-4">
                    <button onclick="prevCard()" class="px-4 py-2 border rounded-xl text-xs font-semibold bg-white dark:bg-slate-900 hover:bg-slate-50 active:scale-95 transition-all flex items-center gap-1"><i class="ri-arrow-left-s-line"></i> Back</button>
                    <button onclick="nextCard()" class="px-4 py-2 bg-indigo-600 text-white rounded-xl text-xs font-semibold hover:bg-indigo-500 shadow-md shadow-indigo-600/10 active:scale-95 transition-all flex items-center gap-1">Next Card <i class="ri-arrow-right-s-line"></i></button>
                </div>
            </section>

            <section id="view-quiz" class="view-section hidden flex flex-col gap-6">
                <div class="glass-panel p-4 rounded-xl border flex justify-between items-center text-xs">
                    <span class="text-slate-500 font-medium">Interactive Self-Assessment Simulator</span>
                    <button onclick="resetQuiz()" class="text-indigo-500 font-bold flex items-center gap-1"><i class="ri-refresh-line"></i> Clear Score</button>
                </div>

                <div id="quiz-anchor" class="flex flex-col gap-6">
                    </div>

                <button onclick="evaluateQuizSubmit()" class="w-full py-3 bg-gradient-to-r from-indigo-600 to-purple-600 text-white rounded-xl text-xs font-bold shadow-md shadow-indigo-600/10 hover:opacity-95 active:scale-[0.99] transition-all">Submit Answers & Calculate Mastery Score</button>
            </section>

            <section id="view-revision" class="view-section hidden flex flex-col gap-5">
                <div class="p-4 bg-amber-500/10 border border-amber-500/20 text-amber-800 dark:text-amber-300 rounded-xl text-xs leading-relaxed">
                    <strong>Last-Minute High Efficiency Summary:</strong> This node acts as an ultra-condensed repository of exam high-yield items. Review these core themes right before entering the examination hall.
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                    <div class="glass-panel p-5 rounded-xl border shadow-sm flex flex-col gap-2">
                        <span class="text-[10px] font-bold text-indigo-500 uppercase font-mono tracking-wider">High Yield Node 01</span>
                        <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200">The 1947 People's Constitution Architecture</h3>
                        <p class="text-xs text-slate-500 leading-relaxed">Drafted by the <strong>PUTERA-AMCJA</strong> progressive cross-ethnic coalition as a direct counter-proposal to the British-UMNO-Rulers framework. Key features included: integration of Singapore into a unified nation, a popularly elected central parliament, special educational advancement mechanisms for Malays, and a uniform citizenship named <strong>"Melayu"</strong> to establish political identity based on territorial residency rather than ethnic origin.</p>
                    </div>

                    <div class="glass-panel p-5 rounded-xl border shadow-sm flex flex-col gap-2">
                        <span class="text-[10px] font-bold text-purple-500 uppercase font-mono tracking-wider">High Yield Node 02</span>
                        <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200">Hakka Gold Mining Kongsi Structural Blueprint</h3>
                        <p class="text-xs text-slate-500 leading-relaxed">Hakka gold miners in Sambas and Bau utilized the <strong>Kongsi</strong> framework as an egalitarian form of frontier self-government. Office-bearers were democratically elected, finances were processed by clerks (<em>ts'ai-ku</em>), and work zones were managed by overseers (<em>huo-chang</em>). Leaders lived in the main hall alongside members, forming federations like the <strong>Ho-shun Federation</strong> to resist economic monopolies imposed by coastal Malay rulers.</p>
                    </div>

                    <div class="glass-panel p-5 rounded-xl border shadow-sm flex flex-col gap-2">
                        <span class="text-[10px] font-bold text-emerald-500 uppercase font-mono tracking-wider">High Yield Node 03</span>
                        <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200">The 1974 Student Radicalization Breakline</h3>
                        <p class="text-xs text-slate-500 leading-relaxed">The <strong>1974 Baling Crisis</strong> marks the transition point in Malaysian university campus history. University students organized mass street actions in solidarity with rural rubber smallholders facing starvation due to crashing international commodity prices. The state neutralized this student-peasant solidarity axis by enacting strict updates to the <strong>Universities and University Colleges Act (AUKU)</strong>, effectively eliminating campus autonomy.</p>
                    </div>

                    <div class="glass-panel p-5 rounded-xl border shadow-sm flex flex-col gap-2">
                        <span class="text-[10px] font-bold text-amber-500 uppercase font-mono tracking-wider">High Yield Node 04</span>
                        <h3 class="text-xs font-bold text-slate-800 dark:text-slate-200">Non-Mainstream Violence Campaign Wave</h3>
                        <p class="text-xs text-slate-500 leading-relaxed">While the mainstream NCWO focused on non-confrontational lobbying for elite equal pay, activist groups like <strong>JAG</strong> and <strong>AWAM</strong> launched grassroots campaigns in the 1980s addressing domestic abuse and sexual harassment. This collective mobilization led directly to the historic passing of the <strong>Domestic Violence Act</strong> in 1994, which was formally introduced despite resistance from conservative political elements.</p>
                    </div>
                </div>
            </section>

        </main>
    </div>

    <footer class="mt-auto border-t py-4 glass-panel text-center text-[11px] text-slate-400 font-medium transition-colors">
        SSF 1033 Micro-Portal System • Designed for Offline High Efficiency Revision Block
    </footer>

    <script>
        // Module Database Structure
        const flashcardData = [
            { q: "What distinguishes History from Historiography?", a: "History is the raw timeline of chronological actions in the past; Historiography is the specific process of interpreting, selecting primary materials, and writing those events into a narrative with a distinct point of view." },
            { q: "What was the socio-political purpose behind building Malaysia's 'Official History' after 1969?", a: "It was built following the May 1969 ethnic riots to create an ideology of national unity and validate the power-sharing model of the UMNO-led communal political coalition." },
            { q: "Why is the 1.83 million-year Out-of-Malaysia theory at Bukit Bunuh contested by paleoanthropologists?", a: "Because it relies on fission track dating of meteorite-impact suevite rock rather than carbon matching of actual human fossil remains, leaving a high margin of standard error." },
            { q: "What made the 1947 People's Constitution drafted by PUTERA-AMCJA conceptually progressive?", a: "It rejected communal political models by demanding an independently elected central assembly, cross-ethnic citizenship titled 'Melayu,' and absolute gender equality." }
        ];

        const quizData = [
            {
                q: "Which specific historical school of thought focuses on tracking the everyday stories of ordinary people and micro-level social interactions rather than elite diplomatic actions?",
                o: ["Ranke School", "Annales School", "Marxist Structuralist School", "Positivist Empirical School"],
                a: 1,
                hint: "This school represents the 'cockroach view' or history from below."
            },
            {
                q: "What cross-ethnic alliance model emerged during the historic 1867 Penang Triad Riots?",
                o: ["Hai San partnered with the Red Flag society", "Ghee Hin allied with the White Flag society, while Hai San allied with the Red Flag society", "Ghee Hin allied with the White Flag society, while the Red Flag society allied with the Toh Peh Kong triad", "All secret societies combined against British colonial forces"],
                a: 2,
                hint: "Review the unexpected connections between Malay flag groups and Chinese tin triads."
            },
            {
                q: "What specific domestic event triggered the implementation of the strict 1948 Emergency Regulation, resulting in the banning of the Pan-Malayan Federation of Trade Unions (PMFTU)?",
                o: ["The 1947 country-wide Hartal", "The Teluk Gong squatter occupation campaign", "The assassination of three colonial estate managers in Perak", "The public signing of the alternative People's Constitution"],
                a: 2,
                hint: "This specific direct action took place in rubber plantation sectors in Perak."
            }
        ];

        let currentCardIndex = 0;
        let isCardFlipped = false;

        // Dark/Light Mode Switcher Logic
        function toggleDarkMode() {
            const body = document.body;
            const themeIcon = document.getElementById('theme-icon');
            if (body.classList.contains('dark')) {
                body.classList.remove('dark');
                themeIcon.className = 'ri-moon-line text-sm';
                localStorage.setItem('theme', 'light');
            } else {
                body.add('dark');
                body.classList.add('dark');
                themeIcon.className = 'ri-sun-line text-sm';
                localStorage.setItem('theme', 'dark');
            }
        }

        // Accordion Panel Toggle Action
        function toggleAccordion(id) {
            const el = document.getElementById(id);
            const icon = document.getElementById(id + '-icon');
            if (el.classList.contains('hidden')) {
                el.classList.remove('hidden');
                icon.className = 'ri-arrow-up-s-line text-lg text-slate-500';
            } else {
                el.classList.add('hidden');
                icon.className = 'ri-arrow-down-s-line text-lg text-slate-400';
            }
        }

        // Tab Navigation Engine Logic
        function switchView(viewId) {
            document.querySelectorAll('.view-section').forEach(s => s.classList.add('hidden'));
            document.getElementById('view-' + viewId).classList.remove('hidden');
            
            document.querySelectorAll('.nav-btn').forEach(b => {
                b.classList.remove('bg-indigo-50', 'dark:bg-indigo-950/40', 'text-indigo-600', 'dark:text-indigo-400');
                b.classList.add('text-slate-600', 'dark:text-slate-400');
            });
            
            const activeBtn = document.getElementById('nav-' + viewId);
            if (activeBtn) {
                activeBtn.classList.remove('text-slate-600', 'dark:text-slate-400');
                activeBtn.classList.add('bg-indigo-50', 'dark:bg-indigo-950/40', 'text-indigo-600', 'dark:text-indigo-400');
            }
            
            if (viewId === 'flashcards') renderCard();
        }

        // Live Syllabus Progress Tracker Check system
        function updateProgress() {
            const checkboxes = [
                document.getElementById('check-ch1'),
                document.getElementById('check-ch2'),
                document.getElementById('check-ch3'),
                document.getElementById('check-ch4'),
                document.getElementById('check-ch5'),
                document.getElementById('check-ch6'),
                document.getElementById('check-ch7'),
                document.getElementById('check-ch8')
            ];
            
            let checkedCount = 0;
            checkboxes.forEach(cb => { if (cb && cb.checked) checkedCount++; });
            
            const pct = Math.round((checkedCount / checkboxes.length) * 100);
            document.getElementById('progress-percentage').innerText = pct + '%';
            document.getElementById('progress-bar').style.width = pct + '%';
            
            const statusTxt = document.getElementById('progress-status-text');
            if (pct === 100) statusTxt.className = "text-[11px] text-emerald-500 font-bold mt-1";
            else if (pct > 50) statusTxt.className = "text-[11px] text-indigo-500 font-semibold mt-1";
        }

        // Global Search Content Matrix Filter
        function handleSearch(val) {
            const query = val.toLowerCase().trim();
            document.querySelectorAll('.content-card').forEach(card => {
                const searchTxt = card.getAttribute('data-search-content').toLowerCase();
                if (searchTxt.includes(query)) {
                    card.classList.remove('hidden');
                } else {
                    card.classList.add('hidden');
                }
            });
        }

        // Active Recall Flashcard Controller Engine
        function renderCard() {
            const card = flashcardData[currentCardIndex];
            document.getElementById('card-counter').innerText = `Card ${currentCardIndex + 1} / ${flashcardData.length}`;
            document.getElementById('card-display-text').innerHTML = isCardFlipped ? `<span class="text-xs font-normal text-slate-400 block mb-2">Explanation Response:</span><p class="text-slate-700 dark:text-slate-300 font-medium">${card.a}</p>` : `<span class="text-[10px] font-bold text-indigo-500 uppercase tracking-widest block mb-2">Syllabus Prompt</span> ${card.q}`;
        }

        function flipCard() {
            isCardFlipped = !isCardFlipped;
            renderCard();
        }

         Emily active movement scripts
        function nextCard() {
            isCardFlipped = false;
            currentCardIndex = (currentCardIndex + 1) % flashcardData.length;
            renderCard();
        }

        function prevCard() {
            isCardFlipped = false;
            currentCardIndex = (currentCardIndex - 1 + flashcardData.length) % flashcardData.length;
            renderCard();
        }

        // Interactive Assessment MCQ Engine Architecture
        function renderQuizSystem() {
            const anchor = document.getElementById('quiz-anchor');
            anchor.innerHTML = '';
            
            quizData.forEach((q, qIdx) => {
                let optionsHtml = '';
                q.o.forEach((opt, oIdx) => {
                    optionsHtml += `
                        <label class="flex items-center gap-3 p-3 bg-white dark:bg-slate-900 border rounded-xl cursor-pointer hover:border-indigo-500/30 transition-all text-xs font-medium text-slate-600 dark:text-slate-300">
                            <input type="radio" name="quiz-q-${qIdx}" value="${oIdx}" class="w-4 h-4 accent-indigo-600 m-0">
                            <span>${opt}</span>
                        </label>
                    `;
                });

                anchor.innerHTML += `
                    <div class="glass-panel p-5 rounded-2xl border shadow-sm flex flex-col gap-3">
                        <span class="text-[10px] font-mono font-bold text-indigo-500 uppercase tracking-widest">Question Module 0${qIdx + 1}</span>
                        <h4 class="text-xs font-bold text-slate-800 dark:text-slate-100 leading-relaxed">${q.q}</h4>
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-3 my-1">${optionsHtml}</div>
                        <div onclick="toggleAccordion('hint-${qIdx}')" class="text-[11px] text-slate-400 hover:text-indigo-500 cursor-pointer flex items-center gap-1 font-medium w-fit"><i class="ri-question-line"></i> Strategic Exam Hint Trigger</div>
                        <p id="hint-${qIdx}" class="hidden text-[11px] text-amber-600 dark:text-amber-400 p-3 bg-amber-500/5 border border-amber-500/10 rounded-xl leading-relaxed">${q.hint}</p>
                        <div id="quiz-feedback-${qIdx}" class="hidden text-xs p-3 rounded-xl font-semibold leading-relaxed"></div>
                    </div>
                 Clone array element matrix
                `;
            });
        }

        function evaluateQuizSubmit() {
            let correctSum = 0;
            quizData.forEach((q, qIdx) => {
                const checkedRadio = document.querySelector(`input[name="quiz-q-${qIdx}"]:checked`);
                const feedbackBlock = document.getElementById(`quiz-feedback-${qIdx}`);
                feedbackBlock.classList.remove('hidden', 'bg-emerald-500/10', 'text-emerald-600', 'bg-rose-500/10', 'text-rose-600');
                
                if (checkedRadio) {
                    const chosenVal = parseInt(checkedRadio.value);
                    if (chosenVal === q.a) {
  
