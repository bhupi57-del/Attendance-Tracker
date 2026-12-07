# Attendance-Tracker
An interactive Student Grade &amp; Record Manager built on OOP principles. It features a dark Bento-grid UI with a live radial grade simulator, synced mark sliders, instant search/filtering, class telemetry, and two-way students.txt file import/export for seamless Python compatibility.

<!DOCTYPE html>
<html lang="en" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Grade & Record Manager • Bento Command UI</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Plus Jakarta Sans & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#090D16',
                        card: '#111827',
                    }
                }
            }
        }
    </script>
    <style>
        /* Custom sleek range sliders & glassmorphism */
        body {
            background-color: #090D16;
            color: #F8FAFC;
            background-image:
                radial-gradient(circle at 12% 8%, rgba(6, 182, 212, 0.12), transparent 34%),
                radial-gradient(circle at 88% 12%, rgba(99, 102, 241, 0.14), transparent 36%),
                radial-gradient(circle at 50% 92%, rgba(16, 185, 129, 0.08), transparent 40%);
            background-attachment: fixed;
        }

        .bento-card {
            background: rgba(17, 24, 39, 0.72);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
            box-shadow: 0 20px 40px -15px rgba(0, 0, 0, 0.55);
            transition: border-color 0.25s ease, transform 0.25s ease;
        }

        .bento-card:hover {
            border-color: rgba(255, 255, 255, 0.14);
        }

        /* Custom Range Slider Styling */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            height: 6px;
            border-radius: 999px;
            background: rgba(30, 41, 59, 0.9);
            outline: none;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 18px;
            height: 18px;
            border-radius: 50%;
            background: #22d3ee;
            border: 3px solid #090D16;
            box-shadow: 0 0 12px rgba(34, 211, 238, 0.75);
            cursor: pointer;
            transition: transform 0.15s ease;
        }

        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.18);
        }

        input[type="range"].maths-slider::-webkit-slider-thumb {
            background: #818cf8;
            box-shadow: 0 0 12px rgba(129, 140, 248, 0.75);
        }

        /* SVG Gauge Ring Smooth Transition */
        .gauge-progress {
            transition: stroke-dashoffset 0.45s cubic-bezier(0.22, 1, 0.36, 1), stroke 0.35s ease;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #090D16;
        }
        ::-webkit-scrollbar-thumb {
            background: #1e293b;
            border-radius: 999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #334155;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

    <!-- Toast Notification Stack -->
    <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2.5 pointer-events-none"></div>

    <!-- Custom Modal for Duplicate Roll Number Overwrite -->
    <div id="overwriteModal" class="fixed inset-0 bg-black/70 backdrop-blur-sm z-50 hidden items-center justify-center p-4">
        <div class="bento-card rounded-3xl max-w-md w-full p-6 border border-amber-500/30 shadow-2xl">
            <div class="flex items-center gap-3.5 mb-3">
                <div class="w-11 h-11 rounded-2xl bg-amber-500/15 border border-amber-500/30 text-amber-400 flex items-center justify-center shrink-0">
                    <i class="fa-solid fa-triangle-exclamation text-lg"></i>
                </div>
                <div>
                    <h3 id="modalTitle" class="text-base font-bold text-white">Duplicate Roll Number</h3>
                    <p class="text-xs text-slate-400 font-mono">Collision detected in records</p>
                </div>
            </div>
            <p id="modalMessage" class="text-sm text-slate-300 leading-relaxed mb-6">
                A student with this Roll Number already exists. Do you want to overwrite their existing record?
            </p>
            <div class="flex justify-end gap-3">
                <button id="modalCancelBtn" class="px-4 py-2.5 rounded-xl text-xs font-semibold text-slate-300 hover:text-white bg-slate-800/80 hover:bg-slate-800 border border-white/10 transition">
                    Cancel
                </button>
                <button id="modalConfirmBtn" class="px-4 py-2.5 rounded-xl text-xs font-bold bg-gradient-to-r from-amber-500 to-orange-500 text-slate-950 hover:opacity-95 shadow-lg shadow-amber-500/20 transition">
                    Overwrite Record
                </button>
            </div>
        </div>
    </div>

    <!-- Hidden File Input for Importing students.txt -->
    <input type="file" id="txtFileInput" accept=".txt,.csv" class="hidden">

    <!-- Top Hero Navigation Bar -->
    <header class="border-b border-white/[0.07] bg-obsidian/70 backdrop-blur-xl sticky top-0 z-30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-4 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div class="flex items-center gap-3.5">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-cyan-400 via-indigo-500 to-emerald-400 p-[1px] shadow-lg shadow-cyan-500/15">
                    <div class="w-full h-full bg-obsidian rounded-2xl flex items-center justify-center">
                        <i class="fa-solid fa-terminal text-cyan-400 text-base"></i>
                    </div>
                </div>
                <div>
                    <div class="flex items-center gap-2.5 flex-wrap">
                        <h1 class="text-lg sm:text-xl font-extrabold tracking-tight text-white">
                            Student Grade Studio
                        </h1>
                        <span class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-[11px] font-mono font-semibold bg-emerald-500/10 text-emerald-400 border border-emerald-500/25">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                            OOP Engine Active • Unit 1–3
                        </span>
                    </div>
                    <p class="text-xs text-slate-400 mt-0.5">
                        Interactive Web Command Center for <code class="font-mono text-cyan-300/90">Student()</code> &amp; <code class="font-mono text-indigo-300/90">students.txt</code>
                    </p>
                </div>
            </div>

            <!-- Action Toolbar -->
            <div class="flex items-center flex-wrap gap-2">
                <button onclick="loadDemoData()" class="px-3.5 py-2 rounded-xl text-xs font-semibold text-slate-300 hover:text-white bg-slate-800/70 hover:bg-slate-800 border border-white/10 transition flex items-center gap-2">
                    <i class="fa-solid fa-wand-magic-sparkles text-indigo-400"></i>
                    <span>Load Demo Data</span>
                </button>
                <button onclick="triggerImportTxt()" class="px-3.5 py-2 rounded-xl text-xs font-semibold text-cyan-300 hover:text-cyan-200 bg-cyan-500/10 hover:bg-cyan-500/20 border border-cyan-500/25 transition flex items-center gap-2">
                    <i class="fa-solid fa-file-import"></i>
                    <span>Import <span class="font-mono">students.txt</span></span>
                </button>
                <button onclick="exportToTxt()" class="px-4 py-2 rounded-xl text-xs font-bold text-slate-950 bg-gradient-to-r from-cyan-400 to-emerald-400 hover:opacity-95 shadow-lg shadow-cyan-500/20 transition flex items-center gap-2">
                    <i class="fa-solid fa-file-export"></i>
                    <span>Export <span class="font-mono">students.txt</span></span>
                </button>
            </div>
        </div>
    </header>

    <!-- Main Bento Grid Workspace -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

            <!-- LEFT BENTO COLUMN (5 Cols): Student Creator & Live SVG Radial Simulator -->
            <section class="lg:col-span-5 bento-card rounded-3xl p-6 sm:p-7 relative overflow-hidden">
                <!-- Ambient Corner Glow -->
                <div id="creatorGlow" class="absolute -top-24 -right-24 w-56 h-56 rounded-full bg-emerald-500/15 blur-3xl pointer-events-none transition-colors duration-500"></div>

                <div class="flex items-center justify-between mb-6 relative">
                    <div>
                        <span class="text-[11px] font-mono uppercase tracking-widest text-cyan-400 font-semibold">Live Simulator</span>
                        <h2 class="text-lg font-bold text-white mt-0.5">Create &amp; Evaluate Student</h2>
                    </div>
                    <div class="px-2.5 py-1 rounded-lg bg-white/5 border border-white/10 font-mono text-[11px] text-slate-400">
                        get_grade()
                    </div>
                </div>

                <!-- Live SVG Radial Gauge Card -->
                <div class="mb-6 p-5 rounded-2xl bg-obsidian/80 border border-white/[0.07] flex items-center justify-between gap-4">
                    <div class="relative w-28 h-28 shrink-0 flex items-center justify-center">
                        <svg class="w-28 h-28 -rotate-90 transform" viewBox="0 0 120 120">
                            <!-- Track Ring -->
                            <circle cx="60" cy="60" r="50" fill="none" stroke="rgba(255,255,255,0.08)" stroke-width="10" />
                            <!-- Dynamic Progress Ring -->
                            <circle id="gaugeRing" class="gauge-progress" cx="60" cy="60" r="50" fill="none"
                                stroke="#10b981" stroke-width="10" stroke-linecap="round"
                                stroke-dasharray="314.16" stroke-dashoffset="43.98" />
                        </svg>
                        <div class="absolute inset-0 flex flex-col items-center justify-center text-center">
                            <span id="gaugePercentText" class="text-xl font-extrabold font-mono text-white leading-none">86.0%</span>
                            <span class="text-[10px] uppercase tracking-wider text-slate-400 mt-1">Average</span>
                        </div>
                    </div>

                    <div class="flex-1 space-y-2.5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs text-slate-400">Calculated Grade</span>
                            <span id="liveGradeBadge" class="px-3 py-1 rounded-full text-xs font-extrabold tracking-wide bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 shadow-sm">
                                Grade A
                            </span>
                        </div>
                        <p id="liveGradeDesc" class="text-xs text-slate-400 leading-relaxed">
                            Distinction tier (<span class="font-mono text-slate-200">≥ 80%</span>). Excellent command in Python &amp; Maths.
                        </p>
                        <div class="pt-1 flex items-center gap-2 text-[11px] font-mono text-slate-500">
                            <span>Formula:</span>
                            <span class="text-slate-300">(m1 + m2) / 2</span>
                        </div>
                    </div>
                </div>

                <!-- Student Input Form -->
                <form id="studentForm" class="space-y-4" novalidate>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                        <!-- Roll Number -->
                        <div class="sm:col-span-1">
                            <label for="rollInput" class="block text-xs font-semibold text-slate-300 mb-1.5">Roll No <span class="text-rose-400">*</span></label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 pl-3 flex items-center text-slate-500 text-xs font-mono">#</span>
                                <input type="text" id="rollInput" placeholder="105" required
                                    class="w-full pl-7 pr-3 py-2.5 bg-obsidian/90 border border-white/10 rounded-xl text-sm font-mono text-white placeholder-slate-600 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/20 transition">
                            </div>
                        </div>

                        <!-- Student Name -->
                        <div class="sm:col-span-2">
                            <label for="nameInput" class="block text-xs font-semibold text-slate-300 mb-1.5">Student Name <span class="text-rose-400">*</span></label>
                            <div class="relative">
                                <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-slate-500 text-xs">
                                    <i class="fa-solid fa-user"></i>
                                </span>
                                <input type="text" id="nameInput" placeholder="e.g., Kabir Malhotra" required
                                    class="w-full pl-9 pr-3.5 py-2.5 bg-obsidian/90 border border-white/10 rounded-xl text-sm text-white placeholder-slate-600 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/20 transition">
                            </div>
                        </div>
                    </div>

                    <!-- Synced Slider + Number Input: Python Marks -->
                    <div class="p-3.5 rounded-2xl bg-obsidian/60 border border-white/[0.06] space-y-2.5">
                        <div class="flex items-center justify-between">
                            <label for="pythonNumber" class="text-xs font-semibold text-cyan-300 flex items-center gap-2">
                                <i class="fa-brands fa-python"></i>
                                <span>Python Marks</span>
                            </label>
                            <div class="flex items-center gap-1.5">
                                <input type="number" id="pythonNumber" min="0" max="100" step="0.5" value="88"
                                    class="w-16 px-2 py-1 bg-slate-900 border border-cyan-500/30 rounded-lg text-right font-mono text-xs font-bold text-cyan-300 focus:outline-none focus:border-cyan-400">
                                <span class="text-xs font-mono text-slate-500">/100</span>
                            </div>
                        </div>
                        <input type="range" id="pythonSlider" min="0" max="100" step="1" value="88" class="w-full">
                    </div>

                    <!-- Synced Slider + Number Input: Maths Marks -->
                    <div class="p-3.5 rounded-2xl bg-obsidian/60 border border-white/[0.06] space-y-2.5">
                        <div class="flex items-center justify-between">
                            <label for="mathsNumber" class="text-xs font-semibold text-indigo-300 flex items-center gap-2">
                                <i class="fa-solid fa-square-root-variable"></i>
                                <span>Maths Marks</span>
                            </label>
                            <div class="flex items-center gap-1.5">
                                <input type="number" id="mathsNumber" min="0" max="100" step="0.5" value="84"
                                    class="w-16 px-2 py-1 bg-slate-900 border border-indigo-500/30 rounded-lg text-right font-mono text-xs font-bold text-indigo-300 focus:outline-none focus:border-indigo-400">
                                <span class="text-xs font-mono text-slate-500">/100</span>
                            </div>
                        </div>
                        <input type="range" id="mathsSlider" min="0" max="100" step="1" value="84" class="w-full maths-slider">
                    </div>

                    <!-- Validation Error Banner -->
                    <div id="formErrorBox" class="hidden p-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-rose-300 text-xs flex items-center gap-2.5">
                        <i class="fa-solid fa-circle-exclamation text-rose-400 shrink-0"></i>
                        <span id="formErrorMsg">Invalid input! Please enter valid details.</span>
                    </div>

                    <!-- Submit CTA -->
                    <button type="submit" class="w-full py-3.5 px-5 rounded-2xl bg-gradient-to-r from-cyan-500 via-indigo-500 to-emerald-500 hover:brightness-110 active:scale-[0.99] text-white font-bold text-sm shadow-lg shadow-indigo-500/25 transition flex items-center justify-center gap-2.5">
                        <i class="fa-solid fa-plus-circle"></i>
                        <span>Append to Student Records</span>
                    </button>
                </form>
            </section>

            <!-- RIGHT BENTO COLUMN (7 Cols): Analytics Bento + Roster Deck -->
            <div class="lg:col-span-7 space-y-6">

                <!-- TOP RIGHT BENTO ROW: Analytics & Top Performer Spotlight -->
                <div class="grid grid-cols-1 md:grid-cols-12 gap-6">

                    <!-- Grade Distribution & Class Average Bento Card (7 Cols) -->
                    <section class="md:col-span-7 bento-card rounded-3xl p-6 flex flex-col justify-between">
                        <div>
                            <div class="flex items-center justify-between mb-4">
                                <div>
                                    <span class="text-[11px] font-mono uppercase tracking-widest text-indigo-400 font-semibold">Telemetry</span>
                                    <h2 class="text-base font-bold text-white mt-0.5">Grade Distribution</h2>
                                </div>
                                <div class="text-right">
                                    <span class="text-[11px] text-slate-400 block">Class Avg</span>
                                    <span id="classAvgValue" class="text-lg font-extrabold font-mono text-cyan-400">0.0%</span>
                                </div>
                            </div>

                            <!-- Segmented Horizontal Distribution Bar -->
                            <div class="h-3.5 w-full rounded-full bg-slate-800/90 overflow-hidden flex gap-0.5 p-0.5 border border-white/5 mb-4">
                                <div id="barA" style="width: 25%" class="h-full bg-emerald-400 rounded-l-full transition-all duration-500" title="Grade A"></div>
                                <div id="barB" style="width: 25%" class="h-full bg-cyan-400 transition-all duration-500" title="Grade B"></div>
                                <div id="barC" style="width: 25%" class="h-full bg-amber-400 transition-all duration-500" title="Grade C"></div>
                                <div id="barFail" style="width: 25%" class="h-full bg-rose-500 rounded-r-full transition-all duration-500" title="Fail"></div>
                            </div>
                        </div>

                        <!-- 4 Grade Mini-Metrics -->
                        <div class="grid grid-cols-4 gap-2 pt-1">
                            <div class="p-2.5 rounded-xl bg-emerald-500/10 border border-emerald-500/20 text-center">
                                <span class="text-[11px] font-bold text-emerald-400 block">Grade A</span>
                                <span id="countA" class="text-base font-extrabold font-mono text-white">0</span>
                                <span id="pctA" class="text-[10px] font-mono text-emerald-300/70 block">0%</span>
                            </div>
                            <div class="p-2.5 rounded-xl bg-cyan-500/10 border border-cyan-500/20 text-center">
                                <span class="text-[11px] font-bold text-cyan-400 block">Grade B</span>
                                <span id="countB" class="text-base font-extrabold font-mono text-white">0</span>
                                <span id="pctB" class="text-[10px] font-mono text-cyan-300/70 block">0%</span>
                            </div>
                            <div class="p-2.5 rounded-xl bg-amber-500/10 border border-amber-500/20 text-center">
                                <span class="text-[11px] font-bold text-amber-400 block">Grade C</span>
                                <span id="countC" class="text-base font-extrabold font-mono text-white">0</span>
                                <span id="pctC" class="text-[10px] font-mono text-amber-300/70 block">0%</span>
                            </div>
                            <div class="p-2.5 rounded-xl bg-rose-500/10 border border-rose-500/20 text-center">
                                <span class="text-[11px] font-bold text-rose-400 block">Fail</span>
                                <span id="countFail" class="text-base font-extrabold font-mono text-white">0</span>
                                <span id="pctFail" class="text-[10px] font-mono text-rose-300/70 block">0%</span>
                            </div>
                        </div>
                    </section>

                    <!-- Top Performer Spotlight Bento Card (5 Cols) -->
                    <section class="md:col-span-5 bento-card rounded-3xl p-6 relative overflow-hidden flex flex-col justify-between bg-gradient-to-br from-indigo-950/60 via-card to-obsidian">
                        <div class="absolute -bottom-10 -right-10 w-36 h-36 rounded-full bg-amber-400/10 blur-2xl pointer-events-none"></div>
                        <div class="flex items-center justify-between">
                            <span class="text-[11px] font-mono uppercase tracking-widest text-amber-400 font-semibold">Spotlight</span>
                            <div class="w-9 h-9 rounded-xl bg-amber-400/15 border border-amber-400/30 text-amber-300 flex items-center justify-center">
                                <i class="fa-solid fa-crown"></i>
                            </div>
                        </div>

                        <div id="topPerformerContent" class="my-3">
                            <p class="text-xs text-slate-400">Highest Scorer</p>
                            <h3 id="topName" class="text-lg font-extrabold text-white truncate mt-0.5">--</h3>
                            <p id="topRoll" class="text-xs font-mono text-slate-400 mt-0.5">Roll #--</p>
                        </div>

                        <div class="pt-3 border-t border-white/10 flex items-center justify-between">
                            <div>
                                <span class="text-[10px] uppercase tracking-wider text-slate-400 block">Score</span>
                                <span id="topScore" class="text-lg font-extrabold font-mono text-emerald-400">--%</span>
                            </div>
                            <span id="topBadge" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                                --
                            </span>
                        </div>
                    </section>
                </div>

                <!-- BOTTOM RIGHT BENTO: Interactive Student Roster & Instant Search Deck -->
                <section class="bento-card rounded-3xl p-6">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
                        <div>
                            <span class="text-[11px] font-mono uppercase tracking-widest text-emerald-400 font-semibold">Database View</span>
                            <h2 class="text-lg font-bold text-white mt-0.5">Student Roster Deck</h2>
                        </div>
                        <span id="rosterCounter" class="self-start sm:self-auto px-3 py-1 rounded-full text-xs font-mono font-semibold bg-white/5 text-slate-300 border border-white/10">
                            0 Records
                        </span>
                    </div>

                    <!-- Search & Filter Tabs -->
                    <div class="flex flex-col md:flex-row gap-3 mb-5">
                        <div class="relative flex-1">
                            <span class="absolute inset-y-0 left-0 pl-3.5 flex items-center text-slate-500 text-xs">
                                <i class="fa-solid fa-magnifying-glass"></i>
                            </span>
                            <input type="text" id="searchInput" placeholder="Search by Roll Number or Student Name..."
                                class="w-full pl-9 pr-9 py-2.5 bg-obsidian/90 border border-white/10 rounded-xl text-sm text-white placeholder-slate-500 focus:outline-none focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/20 transition">
                            <button id="clearSearchBtn" onclick="clearSearch()" class="hidden absolute inset-y-0 right-0 pr-3 flex items-center text-slate-400 hover:text-white">
                                <i class="fa-solid fa-xmark"></i>
                            </button>
                        </div>

                        <!-- Filter Pills -->
                        <div class="flex items-center gap-1.5 overflow-x-auto pb-1 md:pb-0" id="filterTabs">
                            <button type="button" data-filter="ALL" class="filter-btn px-3 py-2 rounded-xl text-xs font-bold bg-cyan-500 text-slate-950 transition">All</button>
                            <button type="button" data-filter="A" class="filter-btn px-3 py-2 rounded-xl text-xs font-semibold bg-white/5 text-slate-300 hover:bg-white/10 transition">Grade A</button>
                            <button type="button" data-filter="B" class="filter-btn px-3 py-2 rounded-xl text-xs font-semibold bg-white/5 text-slate-300 hover:bg-white/10 transition">Grade B</button>
                            <button type="button" data-filter="C" class="filter-btn px-3 py-2 rounded-xl text-xs font-semibold bg-white/5 text-slate-300 hover:bg-white/10 transition">Grade C</button>
                            <button type="button" data-filter="Fail" class="filter-btn px-3 py-2 rounded-xl text-xs font-semibold bg-white/5 text-slate-300 hover:bg-white/10 transition">Fail</button>
                        </div>
                    </div>

                    <!-- Student Roster Cards List -->
                    <div id="studentRosterList" class="space-y-3 max-h-[460px] overflow-y-auto pr-1">
                        <!-- Student Cards dynamically injected here -->
                    </div>

                    <!-- Empty State -->
                    <div id="emptyRosterState" class="hidden py-12 px-4 text-center rounded-2xl bg-obsidian/50 border border-dashed border-white/10">
                        <div class="w-12 h-12 rounded-2xl bg-white/5 text-slate-400 flex items-center justify-center mx-auto mb-3 text-lg">
                            <i class="fa-solid fa-ghost"></i>
                        </div>
                        <h3 class="text-sm font-bold text-white">No matching student records</h3>
                        <p class="text-xs text-slate-400 max-w-xs mx-auto mt-1">
                            Adjust your search filter, import a <code class="font-mono text-cyan-300">students.txt</code> file, or add a new student on the left.
                        </p>
                    </div>
                </section>

            </div>
        </div>
    </main>

    <!-- Footer -->
    <footer class="border-t border-white/[0.06] py-4 mt-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
            <p>Student Grade Studio • Bento Dark UI for Python OOP &amp; File Handling</p>
            <p class="font-mono text-[11px] text-slate-400">CSV Format: <span class="text-cyan-400/80">roll,name,percentage,grade</span></p>
        </div>
    </footer>

    <!-- Application JavaScript -->
    <script>
        // ============================================================
        // 1. Student Class (Exact Python Unit 3 OOP Implementation)
        // ============================================================
        class Student {
            constructor(roll, name, pythonMarks, mathsMarks) {
                this.roll = String(roll).trim();
                this.name = String(name).trim();
                this.pythonMarks = parseFloat(pythonMarks);
                this.mathsMarks = parseFloat(mathsMarks);
                this.percentage = Number(((this.pythonMarks + this.mathsMarks) / 2).toFixed(2));
                this.grade = this.get_grade();
            }

            // Exact grading method from Python code
            get_grade() {
                if (this.percentage >= 80) return "A";
                if (this.percentage >= 60) return "B";
                if (this.percentage >= 40) return "C";
                return "Fail";
            }
        }

        // ============================================================
        // 2. State & localStorage Persistence
        // ============================================================
        const STORAGE_KEY = "bento_student_grade_studio_v1";

        const DEMO_STUDENTS = [
            new Student("101", "Aarav Sharma", 94, 90),
            new Student("102", "Diya Nair", 82, 86),
            new Student("103", "Rohan Verma", 74, 66),
            new Student("104", "Meera Joshi", 52, 46),
            new Student("105", "Vikram Rao", 32, 38)
        ];

        let students = [];
        let activeFilter = "ALL";
        let searchQuery = "";
        let pendingOverwrite = null;

        function loadFromStorage() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    students = parsed.map(item => new Student(item.roll, item.name, item.pythonMarks, item.mathsMarks));
                } else {
                    students = [...DEMO_STUDENTS];
                    saveToStorage();
                }
            } catch (e) {
                students = [...DEMO_STUDENTS];
            }
        }

        function saveToStorage() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(students));
            } catch (e) {
                showToast("Local storage quota exceeded!", "error");
            }
        }

        // ============================================================
        // 3. Live SVG Radial Gauge & Synced Sliders
        // ============================================================
        const pythonSlider = document.getElementById("pythonSlider");
        const pythonNumber = document.getElementById("pythonNumber");
        const mathsSlider = document.getElementById("mathsSlider");
        const mathsNumber = document.getElementById("mathsNumber");

        const gaugeRing = document.getElementById("gaugeRing");
        const gaugePercentText = document.getElementById("gaugePercentText");
        const liveGradeBadge = document.getElementById("liveGradeBadge");
        const liveGradeDesc = document.getElementById("liveGradeDesc");
        const creatorGlow = document.getElementById("creatorGlow");

        const CIRCUMFERENCE = 2 * Math.PI * 50; // r = 50 -> ~314.16

        const GRADE_THEMES = {
            A: {
                stroke: "#10b981",
                badge: "bg-emerald-500/15 text-emerald-300 border border-emerald-500/30",
                glow: "bg-emerald-500/20",
                label: "Grade A",
                desc: 'Distinction tier (<span class="font-mono text-slate-200">≥ 80%</span>). Outstanding performance.'
            },
            B: {
                stroke: "#22d3ee",
                badge: "bg-cyan-500/15 text-cyan-300 border border-cyan-500/30",
                glow: "bg-cyan-500/20",
                label: "Grade B",
                desc: 'First-class tier (<span class="font-mono text-slate-200">60% – 79.9%</span>). Strong grasp of concepts.'
            },
            C: {
                stroke: "#f59e0b",
                badge: "bg-amber-500/15 text-amber-300 border border-amber-500/30",
                glow: "bg-amber-500/20",
                label: "Grade C",
                desc: 'Pass tier (<span class="font-mono text-slate-200">40% – 59.9%</span>). Meets minimum passing criteria.'
            },
            Fail: {
                stroke: "#f43f5e",
                badge: "bg-rose-500/15 text-rose-300 border border-rose-500/30",
                glow: "bg-rose-500/20",
                label: "Fail",
                desc: 'Below threshold (<span class="font-mono text-slate-200">&lt; 40%</span>). Needs remedial attention.'
            }
        };

        function updateSimulatorGauge() {
            let m1 = parseFloat(pythonNumber.value);
            let m2 = parseFloat(mathsNumber.value);

            if (isNaN(m1)) m1 = 0;
            if (isNaN(m2)) m2 = 0;
            m1 = Math.max(0, Math.min(100, m1));
            m2 = Math.max(0, Math.min(100, m2));

            const simStudent = new Student("0", "Sim", m1, m2);
            const pct = simStudent.percentage;
            const grade = simStudent.grade;
            const theme = GRADE_THEMES[grade];

            // Update SVG circle offset
            const offset = CIRCUMFERENCE - (pct / 100) * CIRCUMFERENCE;
            gaugeRing.style.strokeDashoffset = offset;
            gaugeRing.style.stroke = theme.stroke;

            gaugePercentText.textContent = `${pct.toFixed(1)}%`;
            liveGradeBadge.textContent = theme.label;
            liveGradeBadge.className = `px-3 py-1 rounded-full text-xs font-extrabold tracking-wide transition-all ${theme.badge}`;
            liveGradeDesc.innerHTML = theme.desc;

            // Subtle ambient glow shift
            creatorGlow.className = `absolute -top-24 -right-24 w-56 h-56 rounded-full blur-3xl pointer-events-none transition-colors duration-500 ${theme.glow}`;
        }

        // Sync Python slider <-> number
        pythonSlider.addEventListener("input", () => {
            pythonNumber.value = pythonSlider.value;
            updateSimulatorGauge();
        });
        pythonNumber.addEventListener("input", () => {
            const val = Math.max(0, Math.min(100, parseFloat(pythonNumber.value) || 0));
            pythonSlider.value = val;
            updateSimulatorGauge();
        });

        // Sync Maths slider <-> number
        mathsSlider.addEventListener("input", () => {
            mathsNumber.value = mathsSlider.value;
            updateSimulatorGauge();
        });
        mathsNumber.addEventListener("input", () => {
            const val = Math.max(0, Math.min(100, parseFloat(mathsNumber.value) || 0));
            mathsSlider.value = val;
            updateSimulatorGauge();
        });

        // ============================================================
        // 4. Form Submission & Duplicate Handling
        // ============================================================
        const studentForm = document.getElementById("studentForm");
        const rollInput = document.getElementById("rollInput");
        const nameInput = document.getElementById("nameInput");
        const formErrorBox = document.getElementById("formErrorBox");
        const formErrorMsg = document.getElementById("formErrorMsg");

        studentForm.addEventListener("submit", (e) => {
            e.preventDefault();
            formErrorBox.classList.add("hidden");

            const roll = rollInput.value.trim();
            const name = nameInput.value.trim();
            const m1 = parseFloat(pythonNumber.value);
            const m2 = parseFloat(mathsNumber.value);

            if (!roll || !name) {
                showFormError("Please provide both Roll Number and Student Name.");
                return;
            }
            if (isNaN(m1) || isNaN(m2) || m1 < 0 || m1 > 100 || m2 < 0 || m2 > 100) {
                showFormError("Marks must be valid numbers between 0 and 100.");
                return;
            }

            const newStudent = new Student(roll, name, m1, m2);

            const existingIdx = students.findIndex(s => s.roll.toLowerCase() === roll.toLowerCase());
            if (existingIdx !== -1) {
                pendingOverwrite = { index: existingIdx, student: newStudent };
                openOverwriteModal(
                    `Roll #${roll} Already Exists`,
                    `Record found for ${students[existingIdx].name} (${students[existingIdx].percentage}%). Overwrite with ${newStudent.name}'s marks (${newStudent.percentage}% • ${newStudent.grade})?`
                );
                return;
            }

            students.unshift(newStudent);
            saveToStorage();
            renderDashboard();
            rollInput.value = "";
            nameInput.value = "";
            showToast(`Saved ${newStudent.name} (Roll #${newStudent.roll}) • Grade: ${newStudent.grade}`, "success");
        });

        function showFormError(message) {
            formErrorMsg.textContent = message;
            formErrorBox.classList.remove("hidden");
        }

        // Overwrite Modal Handlers
        const overwriteModal = document.getElementById("overwriteModal");
        function openOverwriteModal(title, msg) {
            document.getElementById("modalTitle").textContent = title;
            document.getElementById("modalMessage").textContent = msg;
            overwriteModal.classList.remove("hidden");
            overwriteModal.classList.add("flex");
        }

        function closeOverwriteModal() {
            overwriteModal.classList.add("hidden");
            overwriteModal.classList.remove("flex");
            pendingOverwrite = null;
        }

        document.getElementById("modalCancelBtn").addEventListener("click", closeOverwriteModal);
        document.getElementById("modalConfirmBtn").addEventListener("click", () => {
            if (pendingOverwrite) {
                students[pendingOverwrite.index] = pendingOverwrite.student;
                saveToStorage();
                renderDashboard();
                rollInput.value = "";
                nameInput.value = "";
                showToast(`Updated Roll #${pendingOverwrite.student.roll} (${pendingOverwrite.student.name})`, "success");
            }
            closeOverwriteModal();
        });

        // ============================================================
        // 5. Import & Export students.txt (Exact Python CSV Format)
        // ============================================================
        function exportToTxt() {
            if (students.length === 0) {
                showToast("No student records available to export.", "error");
                return;
            }

            // Exact format written by Python script: roll,name,percentage,grade
            // Plus optional pythonMarks & mathsMarks commented or cleanly structured so re-importing works seamlessly!
            const lines = students.map(s => `${s.roll},${s.name},${s.percentage},${s.grade}`);
            const content = lines.join("\n") + "\n";

            const blob = new Blob([content], { type: "text/plain;charset=utf-8" });
            const url = URL.createObjectURL(blob);
            const link = document.createElement("a");
            link.href = url;
            link.download = "students.txt";
            document.body.appendChild(link);
            link.click();
            document.body.removeChild(link);
            URL.revokeObjectURL(url);

            showToast(`Exported ${students.length} records to students.txt`, "success");
        }

        const txtFileInput = document.getElementById("txtFileInput");
        function triggerImportTxt() {
            txtFileInput.value = "";
            txtFileInput.click();
        }

        txtFileInput.addEventListener("change", (e) => {
            const file = e.target.files[0];
            if (!file) return;

            const reader = new FileReader();
            reader.onload = (event) => {
                const text = event.target.result;
                const lines = text.split(/\r?\n/).map(l => l.trim()).filter(Boolean);
                let importedCount = 0;

                lines.forEach(line => {
                    const parts = line.split(",").map(p => p.trim());
                    // Supports Python's exact 4-column format: roll,name,percentage,grade
                    // Also supports 6-column format: roll,name,pythonMarks,mathsMarks,percentage,grade
                    if (parts.length >= 4 && parts[0].toLowerCase() !== "roll") {
                        const roll = parts[0];
                        const name = parts[1];
                        let pyMarks, mathMarks;

                        if (parts.length >= 6 && !isNaN(parseFloat(parts[2])) && !isNaN(parseFloat(parts[3]))) {
                            pyMarks = parseFloat(parts[2]);
                            mathMarks = parseFloat(parts[3]);
                        } else {
                            const pct = parseFloat(parts[2]);
                            if (isNaN(pct)) return;
                            pyMarks = pct;
                            mathMarks = pct;
                        }

                        const importedStudent = new Student(roll, name, pyMarks, mathMarks);
                        const idx = students.findIndex(s => s.roll.toLowerCase() === roll.toLowerCase());
                        if (idx !== -1) {
                            students[idx] = importedStudent;
                        } else {
                            students.unshift(importedStudent);
                        }
                        importedCount++;
                    }
                });

                if (importedCount > 0) {
                    saveToStorage();
                    renderDashboard();
                    showToast(`Imported ${importedCount} record(s) from ${file.name}`, "success");
                } else {
                    showToast("No valid records found in file. Expected: roll,name,percentage,grade", "error");
                }
            };
            reader.readAsText(file);
        });

        function loadDemoData() {
            students = [...DEMO_STUDENTS];
            saveToStorage();
            clearSearch();
            renderDashboard();
            showToast("Loaded 5 sample student records.", "info");
        }

        function deleteStudent(roll) {
            const target = students.find(s => s.roll === roll);
            if (!target) return;
            students = students.filter(s => s.roll !== roll);
            saveToStorage();
            renderDashboard();
            showToast(`Removed ${target.name} (Roll #${roll})`, "info");
        }

        // ============================================================
        // 6. Search & Filter Controls
        // ============================================================
        const searchInput = document.getElementById("searchInput");
        const clearSearchBtn = document.getElementById("clearSearchBtn");

        searchInput.addEventListener("input", (e) => {
            searchQuery = e.target.value.trim().toLowerCase();
            clearSearchBtn.classList.toggle("hidden", searchQuery.length === 0);
            renderRoster();
        });

        function clearSearch() {
            searchInput.value = "";
            searchQuery = "";
            clearSearchBtn.classList.add("hidden");
            renderRoster();
        }

        document.querySelectorAll(".filter-btn").forEach(btn => {
            btn.addEventListener("click", function () {
                document.querySelectorAll(".filter-btn").forEach(b => {
                    b.classList.remove("bg-cyan-500", "text-slate-950", "font-bold");
                    b.classList.add("bg-white/5", "text-slate-300", "font-semibold");
                });
                this.classList.remove("bg-white/5", "text-slate-300", "font-semibold");
                this.classList.add("bg-cyan-500", "text-slate-950", "font-bold");

                activeFilter = this.getAttribute("data-filter");
                renderRoster();
            });
        });

        // ============================================================
        // 7. Render Analytics, Top Performer & Roster Cards
        // ============================================================
        function renderAnalytics() {
            const total = students.length;
            const cA = students.filter(s => s.grade === "A").length;
            const cB = students.filter(s => s.grade === "B").length;
            const cC = students.filter(s => s.grade === "C").length;
            const cFail = students.filter(s => s.grade === "Fail").length;

            document.getElementById("countA").textContent = cA;
            document.getElementById("countB").textContent = cB;
            document.getElementById("countC").textContent = cC;
            document.getElementById("countFail").textContent = cFail;

            if (total === 0) {
                document.getElementById("classAvgValue").textContent = "0.0%";
                ["A", "B", "C", "Fail"].forEach(k => {
                    document.getElementById(`pct${k}`).textContent = "0%";
                    document.getElementById(`bar${k}`).style.width = "25%";
                });
                document.getElementById("topName").textContent = "No Records";
                document.getElementById("topRoll").textContent = "Roll #--";
                document.getElementById("topScore").textContent = "--%";
                document.getElementById("topBadge").textContent = "--";
                return;
            }

            const avg = (students.reduce((sum, s) => sum + s.percentage, 0) / total).toFixed(1);
            document.getElementById("classAvgValue").textContent = `${avg}%`;

            const pA = Math.round((cA / total) * 100);
            const pB = Math.round((cB / total) * 100);
            const pC = Math.round((cC / total) * 100);
            const pFail = Math.max(0, 100 - (pA + pB + pC));

            document.getElementById("pctA").textContent = `${pA}%`;
            document.getElementById("pctB").textContent = `${pB}%`;
            document.getElementById("pctC").textContent = `${pC}%`;
            document.getElementById("pctFail").textContent = `${pFail}%`;

            document.getElementById("barA").style.width = `${(cA / total) * 100}%`;
            document.getElementById("barB").style.width = `${(cB / total) * 100}%`;
            document.getElementById("barC").style.width = `${(cC / total) * 100}%`;
            document.getElementById("barFail").style.width = `${(cFail / total) * 100}%`;

            // Top Performer Spotlight
            const topStudent = [...students].sort((a, b) => b.percentage - a.percentage)[0];
            const theme = GRADE_THEMES[topStudent.grade];
            document.getElementById("topName").textContent = topStudent.name;
            document.getElementById("topRoll").textContent = `Roll #${topStudent.roll}`;
            document.getElementById("topScore").textContent = `${topStudent.percentage}%`;
            const topBadge = document.getElementById("topBadge");
            topBadge.textContent = theme.label;
            topBadge.className = `px-2.5 py-1 rounded-lg text-xs font-bold ${theme.badge}`;
        }

        function renderRoster() {
            const listEl = document.getElementById("studentRosterList");
            const emptyEl = document.getElementById("emptyRosterState");
            const counterEl = document.getElementById("rosterCounter");

            const filtered = students.filter(s => {
                const matchText =
                    s.roll.toLowerCase().includes(searchQuery) ||
                    s.name.toLowerCase().includes(searchQuery);
                const matchGrade = activeFilter === "ALL" || s.grade === activeFilter;
                return matchText && matchGrade;
            });

            counterEl.textContent = `${filtered.length} of ${students.length} Records`;

            if (filtered.length === 0) {
                listEl.innerHTML = "";
                emptyEl.classList.remove("hidden");
                return;
            }

            emptyEl.classList.add("hidden");
            listEl.innerHTML = filtered.map(s => {
                const theme = GRADE_THEMES[s.grade];
                return `
                    <div class="p-4 rounded-2xl bg-obsidian/75 hover:bg-slate-900/90 border border-white/[0.07] hover:border-white/15 transition group flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                        <!-- Left: Roll Pill & Student Name -->
                        <div class="flex items-center gap-3.5 min-w-0">
                            <div class="px-3 py-2 rounded-xl bg-white/[0.04] border border-white/10 font-mono text-xs font-bold text-cyan-300 shrink-0">
                                #${escapeHtml(s.roll)}
                            </div>
                            <div class="min-w-0">
                                <h3 class="text-sm font-bold text-white truncate">${escapeHtml(s.name)}</h3>
                                <!-- Individual Mini Progress Bars -->
                                <div class="flex items-center gap-4 mt-1.5">
                                    <div class="flex items-center gap-1.5 text-[11px] font-mono text-slate-400">
                                        <span class="text-cyan-400">Py:</span>
                                        <span class="text-slate-200 font-semibold">${s.pythonMarks}</span>
                                        <div class="w-12 h-1.5 rounded-full bg-slate-800 overflow-hidden">
                                            <div class="h-full bg-cyan-400 rounded-full" style="width: ${s.pythonMarks}%"></div>
                                        </div>
                                    </div>
                                    <div class="flex items-center gap-1.5 text-[11px] font-mono text-slate-400">
                                        <span class="text-indigo-400">Ma:</span>
                                        <span class="text-slate-200 font-semibold">${s.mathsMarks}</span>
                                        <div class="w-12 h-1.5 rounded-full bg-slate-800 overflow-hidden">
                                            <div class="h-full bg-indigo-400 rounded-full" style="width: ${s.mathsMarks}%"></div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Right: Percentage, Glowing Grade Pill & Delete Button -->
                        <div class="flex items-center justify-between sm:justify-end gap-3 pt-2 sm:pt-0 border-t sm:border-t-0 border-white/5">
                            <div class="text-left sm:text-right">
                                <span class="text-[10px] uppercase tracking-wider text-slate-500 block">Percentage</span>
                                <span class="text-base font-extrabold font-mono text-white">${s.percentage}%</span>
                            </div>

                            <span class="px-3 py-1 rounded-full text-xs font-extrabold ${theme.badge}">
                                ${theme.label}
                            </span>

                            <button onclick="deleteStudent('${escapeHtml(s.roll)}')" title="Delete Student"
                                class="w-9 h-9 rounded-xl bg-white/[0.03] hover:bg-rose-500/15 text-slate-400 hover:text-rose-400 border border-white/5 hover:border-rose-500/30 transition flex items-center justify-center">
                                <i class="fa-solid fa-trash-can text-xs"></i>
                            </button>
                        </div>
                    </div>
                `;
            }).join("");
        }

        function renderDashboard() {
            renderAnalytics();
            renderRoster();
        }

        function escapeHtml(str) {
            return String(str)
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;")
                .replace(/'/g, "&#039;");
        }

        // ============================================================
        // 8. Toast Notification Helper
        // ============================================================
        function showToast(message, type = "success") {
            const container = document.getElementById("toastContainer");
            const toast = document.createElement("div");

            const icons = {
                success: '<i class="fa-solid fa-circle-check text-emerald-400"></i>',
                error: '<i class="fa-solid fa-circle-exclamation text-rose-400"></i>',
                info: '<i class="fa-solid fa-circle-info text-cyan-400"></i>'
            };

            toast.className = "pointer-events-auto flex items-center gap-3 bg-slate-900/95 backdrop-blur-md text-white text-xs sm:text-sm font-medium px-4 py-3 rounded-2xl shadow-2xl border border-white/10 transform transition-all duration-300 translate-y-3 opacity-0";
            toast.innerHTML = `${icons[type] || icons.info}<span>${escapeHtml(message)}</span>`;

            container.appendChild(toast);
            requestAnimationFrame(() => toast.classList.remove("translate-y-3", "opacity-0"));

            setTimeout(() => {
                toast.classList.add("translate-y-3", "opacity-0");
                setTimeout(() => toast.remove(), 300);
            }, 3200);
        }

        // Initialize App
        loadFromStorage();
        updateSimulatorGauge();
        renderDashboard();
    </script>
</body>
</html>
