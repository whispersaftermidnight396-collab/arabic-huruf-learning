<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>আরবি হরফ ও নোকতা শিক্ষা - কোরআন শিক্ষার প্রথম ধাপ</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Google Fonts: Hind Siliguri & Noto Sans Bengali for Bengali, Amiri & Scheherazade New for crisp Arabic -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Hind+Siliguri:wght@400;500;600;700&family=Scheherazade+New:wght@400;700&display=swap" rel="stylesheet">

    <style>
        body {
            font-family: 'Hind Siliguri', sans-serif;
            background: linear-gradient(135deg, #f0fdf4 0%, #eff6ff 50%, #fdf4ff 100%);
            min-height: 100vh;
            user-select: none;
            -webkit-user-select: none;
        }

        .arabic-font {
            font-family: 'Scheherazade New', 'Amiri', serif;
            line-height: 1.2;
        }

        /* Custom Animations */
        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            20% { transform: translateX(-10px); }
            40% { transform: translateX(10px); }
            60% { transform: translateX(-8px); }
            80% { transform: translateX(8px); }
        }

        .animate-shake {
            animation: shake 0.45s cubic-bezier(.36,.07,.19,.97) both;
        }

        @keyframes popIn {
            0% { transform: scale(0.7); opacity: 0; }
            70% { transform: scale(1.08); }
            100% { transform: scale(1); opacity: 1; }
        }

        .animate-pop {
            animation: popIn 0.35s ease-out forwards;
        }

        @keyframes floatGlow {
            0%, 100% { box-shadow: 0 0 15px rgba(16, 185, 129, 0.25); }
            50% { box-shadow: 0 0 28px rgba(16, 185, 129, 0.55); }
        }

        .glow-success {
            animation: floatGlow 2s infinite;
        }

        /* Drag & Drop Visual Cues */
        .drop-zone {
            transition: all 0.2s ease;
        }

        .drop-zone.drag-over {
            transform: scale(1.03);
            background-color: rgba(59, 130, 246, 0.12);
            border-color: #2563eb;
            border-style: solid;
        }

        .draggable-item {
            cursor: grab;
            transition: transform 0.15s ease, box-shadow 0.15s ease;
            touch-action: manipulation;
        }

        .draggable-item:active {
            cursor: grabbing;
            transform: scale(0.95);
        }

        .selected-piece {
            ring: 4px;
            outline: 3px solid #2563eb;
            outline-offset: 2px;
            transform: scale(1.06);
            background-color: #eff6ff !important;
        }

        /* Custom Scrollbar for top letter bar */
        .no-scrollbar::-webkit-scrollbar {
            height: 6px;
        }
        .no-scrollbar::-webkit-scrollbar-track {
            background: #e2e8f0;
            border-radius: 10px;
        }
        .no-scrollbar::-webkit-scrollbar-thumb {
            background: #94a3b8;
            border-radius: 10px;
        }
    </style>
</head>
<body class="text-slate-800 flex flex-col">

    <!-- Top Navigation & Header -->
    <header class="bg-white/90 backdrop-blur-md border-b border-slate-200 sticky top-0 z-30 shadow-sm">
        <div class="max-w-6xl mx-auto px-3 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 sm:w-12 sm:h-12 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 text-white flex items-center justify-center shadow-md arabic-font text-2xl sm:text-3xl font-bold">
                    ب
                </div>
                <div>
                    <h1 class="text-lg sm:text-2xl font-bold text-slate-900 leading-tight">আরবি হরফ ও নোকতা শিক্ষা</h1>
                    <p class="text-xs sm:text-sm text-slate-500 font-medium">হরফ ও নোকতা মিলিয়ে কোরআন শিক্ষার প্রথম ধাপ</p>
                </div>
            </div>

            <div class="flex items-center gap-2 sm:gap-3">
                <!-- Similar Letters Comparison Button -->
                <button onclick="toggleModal('similarModal', true)" class="px-3 py-2 rounded-xl bg-purple-100 hover:bg-purple-200 text-purple-800 font-semibold text-xs sm:text-sm flex items-center gap-1.5 transition shadow-sm border border-purple-200">
                    <span>🎨</span>
                    <span>একই রকম হরফের পার্থক্য</span>
                </button>

                <!-- Score / Completed Counter -->
                <div class="px-3 py-1.5 rounded-xl bg-emerald-50 border border-emerald-200 flex items-center gap-2">
                    <span class="text-emerald-600 font-bold text-sm sm:text-base">অর্জিত:</span>
                    <span id="progressCount" class="px-2 py-0.5 bg-emerald-600 text-white rounded-lg font-bold text-xs sm:text-sm">০ / ২৯</span>
                </div>
            </div>
        </div>

        <!-- Horizontal 29-Letter Progress Bar (Right-to-Left order like Arabic) -->
        <div class="bg-slate-50 border-t border-slate-200/80 py-2 px-2 sm:px-6">
            <div class="max-w-6xl mx-auto">
                <div id="letterNavBar" dir="rtl" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar pb-1">
                    <!-- Populated by JavaScript -->
                </div>
            </div>
        </div>
    </header>

    <!-- Main Interactive Learning Workspace -->
    <main class="flex-1 max-w-6xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6 flex flex-col gap-4 sm:gap-6">

        <!-- Target Letter Instruction Banner -->
        <section class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border border-slate-200/80 flex flex-col md:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-4 text-center md:text-left">
                <div id="targetBadgeColor" class="w-14 h-14 sm:w-16 sm:h-16 rounded-2xl flex items-center justify-center text-white font-bold text-2xl sm:text-3xl shadow-inner shrink-0 bg-blue-600">
                    <span id="stepNumber">১</span>
                </div>
                <div>
                    <div class="flex flex-wrap items-center justify-center md:justify-start gap-2">
                        <span class="text-xs font-bold uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600">তৈরি করুন</span>
                        <span id="familyTag" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800">একক হরফ</span>
                    </div>
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 mt-1">
                        হরফ: <span id="targetName" class="text-blue-600 underline decoration-wavy decoration-blue-300 underline-offset-4">আলিফ</span>
                    </h2>
                    <p id="targetSubtext" class="text-sm sm:text-base text-slate-600 mt-0.5">
                        সঠিক মূল হরফটি নিচের ঝুড়ি থেকে টেনে মাঝের ঘরে বসান।
                    </p>
                </div>
            </div>

            <!-- Action & Hint Controls -->
            <div class="flex flex-wrap items-center justify-center gap-2 sm:gap-3">
                <button onclick="pronounceCurrentLetter()" class="px-3.5 py-2.5 rounded-xl bg-sky-50 hover:bg-sky-100 text-sky-700 border border-sky-200 font-semibold text-sm flex items-center gap-1.5 transition" title="উচ্চারণ শুনুন">
                    <span>🔊</span>
                    <span>উচ্চারণ</span>
                </button>
                <button id="hintBtn" onclick="toggleHint()" class="px-3.5 py-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-800 border border-amber-200 font-semibold text-sm flex items-center gap-1.5 transition">
                    <span>💡</span>
                    <span>সংকেত দেখুন</span>
                </button>
                <button onclick="resetBoard()" class="px-3.5 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm flex items-center gap-1.5 transition">
                    <span>🔄</span>
                    <span>মুছে ফেলুন</span>
                </button>
            </div>
        </section>

        <!-- Hint Box (Hidden by default) -->
        <div id="hintBox" class="hidden bg-amber-50 border-2 border-amber-300 rounded-2xl p-3.5 sm:p-4 flex items-center justify-between gap-4 animate-pop">
            <div class="flex items-center gap-3">
                <span class="text-2xl">💡</span>
                <div>
                    <p class="font-bold text-amber-900 text-sm sm:text-base">সাহায্য / সংকেত:</p>
                    <p id="hintText" class="text-amber-800 text-sm sm:text-base"></p>
                </div>
            </div>
            <div class="bg-white px-4 py-1 rounded-xl border border-amber-200 shadow-sm text-center">
                <span class="text-[11px] text-slate-400 block">পূর্ণ রূপ</span>
                <span id="hintPreviewChar" class="arabic-font text-4xl sm:text-5xl font-bold">ا</span>
            </div>
        </div>

        <!-- Two-Column Workspace: Left = Construction Board, Right = Parts Tray -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">

            <!-- LEFT: Construction Stage (নির্মাণ বোর্ড) -->
            <div class="lg:col-span-6 flex flex-col">
                <div id="constructionCard" class="bg-white rounded-3xl p-4 sm:p-6 shadow-lg border-2 border-slate-200 flex-1 flex flex-col justify-between relative overflow-hidden">
                    
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-sm font-bold text-slate-500 flex items-center gap-1.5">
                            <span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span>
                            হরফ তৈরির বোর্ড
                        </span>
                        <span class="text-xs text-slate-400 font-medium">টেনে আনুন অথবা ক্লিক করে বসান</span>
                    </div>

                    <!-- Interactive 3-Tier Drop Stage -->
                    <div id="stageContainer" class="my-auto py-3 px-4 rounded-2xl bg-slate-50/90 border-2 border-dashed border-slate-300 flex flex-col items-center justify-center gap-2 min-h-[300px] sm:min-h-[340px] relative">
                        
                        <!-- Zone 1: Top Dots Drop Zone (উপরের নোকতা) -->
                        <div id="zone-top" data-zone="top" onclick="handleZoneClick('top')"
                             class="drop-zone w-full max-w-[260px] h-16 sm:h-20 rounded-2xl border-2 border-dashed border-slate-300 bg-white/80 flex items-center justify-center relative cursor-pointer group">
                            <span id="placeholder-top" class="text-xs sm:text-sm text-slate-400 font-medium pointer-events-none group-hover:text-blue-500">
                                ⬆️ উপরের নোকতা (যদি থাকে)
                            </span>
                            <div id="content-top" class="flex items-center justify-center"></div>
                            <button id="clear-top" onclick="clearZone(event, 'top')" class="hidden absolute right-2 top-2 w-6 h-6 rounded-full bg-rose-100 text-rose-600 hover:bg-rose-200 text-xs font-bold flex items-center justify-center" title="নোকতা সরান">✕</button>
                        </div>

                        <!-- Zone 2: Base Letter Shape Drop Zone (মূল হরফ) -->
                        <div id="zone-base" data-zone="base" onclick="handleZoneClick('base')"
                             class="drop-zone w-full max-w-[260px] h-32 sm:h-36 rounded-2xl border-2 border-dashed border-blue-300 bg-white flex items-center justify-center relative cursor-pointer shadow-inner group">
                            <span id="placeholder-base" class="text-sm sm:text-base text-blue-400 font-semibold pointer-events-none text-center px-2 group-hover:text-blue-600">
                                ✍️ মূল হরফ (নোকতা ছাড়া) এখানে বসান
                            </span>
                            <div id="content-base" class="flex items-center justify-center"></div>
                            <button id="clear-base" onclick="clearZone(event, 'base')" class="hidden absolute right-2 top-2 w-6 h-6 rounded-full bg-rose-100 text-rose-600 hover:bg-rose-200 text-xs font-bold flex items-center justify-center" title="হরফ সরান">✕</button>
                        </div>

                        <!-- Zone 3: Bottom / Inside Dots Drop Zone (নিচের বা ভেতরের নোকতা) -->
                        <div id="zone-bottom" data-zone="bottom" onclick="handleZoneClick('bottom')"
                             class="drop-zone w-full max-w-[260px] h-16 sm:h-20 rounded-2xl border-2 border-dashed border-slate-300 bg-white/80 flex items-center justify-center relative cursor-pointer group">
                            <span id="placeholder-bottom" class="text-xs sm:text-sm text-slate-400 font-medium pointer-events-none group-hover:text-blue-500">
                                ⬇️ নিচের / ভেতরের নোকতা (যদি থাকে)
                            </span>
                            <div id="content-bottom" class="flex items-center justify-center"></div>
                            <button id="clear-bottom" onclick="clearZone(event, 'bottom')" class="hidden absolute right-2 top-2 w-6 h-6 rounded-full bg-rose-100 text-rose-600 hover:bg-rose-200 text-xs font-bold flex items-center justify-center" title="নোকতা সরান">✕</button>
                        </div>

                    </div>

                    <!-- Feedback Banner Area -->
                    <div id="feedbackBanner" class="hidden mt-4 p-3.5 rounded-2xl border text-center animate-pop">
                        <p id="feedbackTitle" class="font-bold text-base sm:text-lg"></p>
                        <p id="feedbackDetail" class="text-xs sm:text-sm mt-0.5"></p>
                    </div>

                    <!-- Verify / Next Buttons -->
                    <div class="mt-4 flex items-center gap-3">
                        <button id="verifyBtn" onclick="checkAnswer()" class="flex-1 py-3.5 px-6 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 text-white font-bold text-base sm:text-lg shadow-md hover:shadow-lg transition transform active:scale-98 flex items-center justify-center gap-2">
                            <span>✅</span>
                            <span>সঠিক হয়েছে কি যাচাই করুন</span>
                        </button>

                        <button id="nextBtn" onclick="nextLetter()" class="hidden flex-1 py-3.5 px-6 rounded-2xl bg-gradient-to-r from-blue-600 to-indigo-600 hover:from-blue-700 hover:to-indigo-700 text-white font-bold text-base sm:text-lg shadow-md hover:shadow-lg transition transform active:scale-98 flex items-center justify-center gap-2 animate-pop">
                            <span>পরবর্তী হরফ</span>
                            <span>➔</span>
                        </button>
                    </div>
                </div>
            </div>

            <!-- RIGHT: Parts Tray (হরফ ও নোকতার ঝুড়ি) -->
            <div class="lg:col-span-6 flex flex-col gap-4">
                
                <!-- Base Shapes Selection Box -->
                <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border border-slate-200">
                    <div class="flex items-center justify-between mb-3">
                        <h3 class="font-bold text-slate-800 text-base sm:text-lg flex items-center gap-2">
                            <span class="w-7 h-7 rounded-lg bg-blue-100 text-blue-700 flex items-center justify-center text-sm font-bold">১</span>
                            <span>মূল হরফ বাছাই করুন (নোকতা ছাড়া)</span>
                        </h3>
                        <span class="text-xs text-slate-400">সঠিক আকৃতিটি নিন</span>
                    </div>

                    <div id="baseShapesTray" class="grid grid-cols-3 sm:grid-cols-3 gap-2.5 sm:gap-3">
                        <!-- Draggable dotless Arabic base shapes injected via JS -->
                    </div>
                </div>

                <!-- Dots Selection Box -->
                <div class="bg-white rounded-3xl p-4 sm:p-5 shadow-md border border-slate-200 flex-1 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-3">
                            <h3 class="font-bold text-slate-800 text-base sm:text-lg flex items-center gap-2">
                                <span class="w-7 h-7 rounded-lg bg-rose-100 text-rose-700 flex items-center justify-center text-sm font-bold">২</span>
                                <span>নোকতা বাছাই করুন (প্রয়োজন হলে)</span>
                            </h3>
                            <span class="text-xs text-slate-400">উপরে বা নিচে বসান</span>
                        </div>

                        <div id="dotsTray" class="grid grid-cols-3 gap-3">
                            <!-- 1 Dot -->
                            <div draggable="true" data-type="dot" data-count="1" onclick="selectPiece(this)"
                                 class="draggable-item bg-slate-50 hover:bg-rose-50 border-2 border-slate-200 hover:border-rose-300 rounded-2xl p-3 sm:p-4 flex flex-col items-center justify-center gap-1.5 shadow-sm">
                                <div class="h-12 flex items-center justify-center">
                                    <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full bg-rose-600 shadow-sm inline-block"></span>
                                </div>
                                <span class="text-xs sm:text-sm font-bold text-slate-700">১টি নোকতা</span>
                            </div>

                            <!-- 2 Dots -->
                            <div draggable="true" data-type="dot" data-count="2" onclick="selectPiece(this)"
                                 class="draggable-item bg-slate-50 hover:bg-amber-50 border-2 border-slate-200 hover:border-amber-300 rounded-2xl p-3 sm:p-4 flex flex-col items-center justify-center gap-1.5 shadow-sm">
                                <div class="h-12 flex items-center justify-center gap-2">
                                    <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full bg-amber-600 shadow-sm inline-block"></span>
                                    <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full bg-amber-600 shadow-sm inline-block"></span>
                                </div>
                                <span class="text-xs sm:text-sm font-bold text-slate-700">২টি নোকতা</span>
                            </div>

                            <!-- 3 Dots -->
                            <div draggable="true" data-type="dot" data-count="3" onclick="selectPiece(this)"
                                 class="draggable-item bg-slate-50 hover:bg-purple-50 border-2 border-slate-200 hover:border-purple-300 rounded-2xl p-3 sm:p-4 flex flex-col items-center justify-center gap-1.5 shadow-sm">
                                <div class="h-12 flex flex-col items-center justify-center gap-1">
                                    <span class="w-3.5 h-3.5 sm:w-4 sm:h-4 rounded-full bg-purple-600 shadow-sm inline-block"></span>
                                    <div class="flex gap-2">
                                        <span class="w-3.5 h-3.5 sm:w-4 sm:h-4 rounded-full bg-purple-600 shadow-sm inline-block"></span>
                                        <span class="w-3.5 h-3.5 sm:w-4 sm:h-4 rounded-full bg-purple-600 shadow-sm inline-block"></span>
                                    </div>
                                </div>
                                <span class="text-xs sm:text-sm font-bold text-slate-700">৩টি নোকতা</span>
                            </div>
                        </div>
                    </div>

                    <!-- Helpful Color Legend Note -->
                    <div class="mt-4 p-3 rounded-2xl bg-gradient-to-r from-indigo-50 to-purple-50 border border-indigo-100 flex items-start gap-2.5">
                        <span class="text-lg">🎨</span>
                        <p class="text-xs sm:text-sm text-indigo-900 leading-relaxed">
                            <strong>রঙের বিশেষ সুবিধা:</strong> যে হরফগুলো দেখতে একই রকম (যেমন: <b>ب ت ث</b> বা <b>ج ح خ</b>), সেগুলো সহজে চেনার জন্য প্রতিটি হরফকে আলাদা রঙে সাজানো হয়েছে।
                        </p>
                    </div>
                </div>

            </div>
        </div>
    </main>

    <!-- Modal: Similar Looking Letters Comparison (একই রকম দেখতে হরফগুলোর রঙিন তালিকা) -->
    <div id="similarModal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-3 sm:p-6">
        <div class="bg-white rounded-3xl max-w-4xl w-full max-h-[88vh] flex flex-col shadow-2xl overflow-hidden animate-pop">
            <div class="px-5 py-4 bg-gradient-to-r from-purple-600 to-indigo-600 text-white flex items-center justify-between">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold">🎨 একই রকম দেখতে হরফগুলোর পার্থক্য</h3>
                    <p class="text-xs sm:text-sm text-purple-100">প্রতিটি হরফের আলাদা রঙ ও নোকতার অবস্থান লক্ষ্য করুন</p>
                </div>
                <button onclick="toggleModal('similarModal', false)" class="w-9 h-9 rounded-full bg-white/20 hover:bg-white/30 flex items-center justify-center text-white font-bold text-lg">✕</button>
            </div>
            
            <div id="similarGroupsContainer" class="p-4 sm:p-6 overflow-y-auto grid grid-cols-1 sm:grid-cols-2 gap-4 bg-slate-50">
                <!-- Populated by JavaScript -->
            </div>

            <div class="px-5 py-3 bg-white border-t border-slate-200 flex justify-end">
                <button onclick="toggleModal('similarModal', false)" class="px-5 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white font-semibold text-sm">
                    বুঝেছি, বন্ধ করুন
                </button>
            </div>
        </div>
    </div>

    <!-- Completion Celebration Modal -->
    <div id="celebrationModal" class="hidden fixed inset-0 z-50 bg-slate-900/70 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 text-center shadow-2xl animate-pop">
            <div class="w-20 h-20 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-4xl mx-auto mb-4 shadow-inner">
                🎉
            </div>
            <h3 class="text-2xl sm:text-3xl font-bold text-slate-900">মাশাআল্লাহ! মোবারকবাদ!</h3>
            <p class="text-slate-600 mt-2 text-base">
                আপনি আরবি বর্ণমালার ২৯টি হরফ এবং তাদের সঠিক নোকতার অবস্থান সফলভাবে সম্পন্ন করেছেন!
            </p>
            <div class="mt-6 flex flex-col sm:flex-row gap-3 justify-center">
                <button onclick="restartAll()" class="px-5 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold shadow-md">
                    🔄 আবার শুরু থেকে অনুশীলন করুন
                </button>
                <button onclick="toggleModal('celebrationModal', false)" class="px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold">
                    বন্ধ করুন
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * Complete Database of 29 Arabic Letters (Huruf)
         * Each look-alike family has distinct colors so learners can visually differentiate sibling letters.
         * Dotless base forms use authentic Arabic rasm Unicode characters (e.g., ٮ, ح, د, ر, س, ص, ط, ع, ڡ, ك, ل, م, ں, ه, و, ء, ى, ا).
         */
        const ARABIC_LETTERS = [
            {
                id: 1,
                char: 'ا',
                baseId: 'alif',
                baseChar: 'ا',
                name: 'আলিফ',
                pronunciation: 'Alif (আলিফ)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#0f766e', // Teal-700
                bgClass: 'bg-teal-600',
                textClass: 'text-teal-700',
                borderClass: 'border-teal-300',
                hint: 'আলিফ একদম সোজা লাঠির মতো। এতে কোনো নোকতা নেই।'
            },
            {
                id: 2,
                char: 'ب',
                baseId: 'ba_group',
                baseChar: 'ٮ',
                name: 'বা',
                pronunciation: 'Ba (বা)',
                family: 'ব-ত-ছা পরিবার (নৌকার মতো)',
                dotPos: 'bottom',
                dotCount: 1,
                colorHex: '#2563eb', // Vibrant Blue
                bgClass: 'bg-blue-600',
                textClass: 'text-blue-600',
                borderClass: 'border-blue-300',
                hint: 'বা (ب) দেখতে নৌকার মতো এবং এর নিচে ১টি নোকতা থাকে।'
            },
            {
                id: 3,
                char: 'ت',
                baseId: 'ba_group',
                baseChar: 'ٮ',
                name: 'তা',
                pronunciation: 'Ta (তা)',
                family: 'ব-ত-ছা পরিবার (নৌকার মতো)',
                dotPos: 'top',
                dotCount: 2,
                colorHex: '#ea580c', // Vibrant Orange
                bgClass: 'bg-orange-600',
                textClass: 'text-orange-600',
                borderClass: 'border-orange-300',
                hint: 'তা (ت) এর মূল হরফ নৌকার মতো এবং উপরে ২টি নোকতা থাকে।'
            },
            {
                id: 4,
                char: 'ث',
                baseId: 'ba_group',
                baseChar: 'ٮ',
                name: 'ছা',
                pronunciation: 'Tha (ছা)',
                family: 'ব-ত-ছা পরিবার (নৌকার মতো)',
                dotPos: 'top',
                dotCount: 3,
                colorHex: '#9333ea', // Vibrant Purple
                bgClass: 'bg-purple-600',
                textClass: 'text-purple-600',
                borderClass: 'border-purple-300',
                hint: 'ছা (ث) এর মূল হরফ নৌকার মতো এবং উপরে ৩টি নোকতা থাকে।'
            },
            {
                id: 5,
                char: 'ج',
                baseId: 'jim_group',
                baseChar: 'ح',
                name: 'জীম',
                pronunciation: 'Jeem (জীম)',
                family: 'জীম-হা-খা পরিবার',
                dotPos: 'bottom',
                dotCount: 1,
                colorHex: '#059669', // Emerald Green
                bgClass: 'bg-emerald-600',
                textClass: 'text-emerald-600',
                borderClass: 'border-emerald-300',
                hint: 'জীম (ج) এর পেটের ভেতরে (নিচের ঘরে) ১টি নোকতা থাকে।'
            },
            {
                id: 6,
                char: 'ح',
                baseId: 'jim_group',
                baseChar: 'ح',
                name: 'হা',
                pronunciation: 'Ha (হা)',
                family: 'জীম-হা-খা পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#0284c7', // Sky Blue
                bgClass: 'bg-sky-600',
                textClass: 'text-sky-600',
                borderClass: 'border-sky-300',
                hint: 'হা (ح) একদম খালি থাকে, এতে কোনো নোকতা নেই।'
            },
            {
                id: 7,
                char: 'خ',
                baseId: 'jim_group',
                baseChar: 'ح',
                name: 'খা',
                pronunciation: 'Kha (খা)',
                family: 'জীম-হা-খা পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#e11d48', // Crimson Rose
                bgClass: 'bg-rose-600',
                textClass: 'text-rose-600',
                borderClass: 'border-rose-300',
                hint: 'খা (خ) এর মাথার উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 8,
                char: 'د',
                baseId: 'dal_group',
                baseChar: 'د',
                name: 'দাল',
                pronunciation: 'Dal (দাল)',
                family: 'দাল-যাল পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#0d9488', // Teal
                bgClass: 'bg-teal-600',
                textClass: 'text-teal-600',
                borderClass: 'border-teal-300',
                hint: 'দাল (د) এর উপরে বা নিচে কোনো নোকতা নেই।'
            },
            {
                id: 9,
                char: 'ذ',
                baseId: 'dal_group',
                baseChar: 'د',
                name: 'যাল',
                pronunciation: 'Dhal (যাল)',
                family: 'দাল-যাল পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#d97706', // Amber
                bgClass: 'bg-amber-600',
                textClass: 'text-amber-600',
                borderClass: 'border-amber-300',
                hint: 'যাল (ذ) দেখতে দাল-এর মতো, তবে এর উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 10,
                char: 'ر',
                baseId: 'ra_group',
                baseChar: 'ر',
                name: 'রা',
                pronunciation: 'Ra (রা)',
                family: 'রা-ঝা পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#4f46e5', // Indigo
                bgClass: 'bg-indigo-600',
                textClass: 'text-indigo-600',
                borderClass: 'border-indigo-300',
                hint: 'রা (ر) বাঁকানো চাঁদের মতো এবং এতে কোনো নোকতা নেই।'
            },
            {
                id: 11,
                char: 'ز',
                baseId: 'ra_group',
                baseChar: 'ر',
                name: 'ঝা',
                pronunciation: 'Zay (ঝা)',
                family: 'রা-ঝা পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#db2777', // Pink
                bgClass: 'bg-pink-600',
                textClass: 'text-pink-600',
                borderClass: 'border-pink-300',
                hint: 'ঝা (ز) দেখতে রা-এর মতো, তবে এর উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 12,
                char: 'س',
                baseId: 'sin_group',
                baseChar: 'س',
                name: 'সীন',
                pronunciation: 'Seen (সীন)',
                family: 'সীন-শীন পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#16a34a', // Green
                bgClass: 'bg-green-600',
                textClass: 'text-green-600',
                borderClass: 'border-green-300',
                hint: 'সীন (س) এর তিনটি দাঁত আছে এবং এতে কোনো নোকতা নেই।'
            },
            {
                id: 13,
                char: 'ش',
                baseId: 'sin_group',
                baseChar: 'س',
                name: 'শীন',
                pronunciation: 'Sheen (শীন)',
                family: 'সীন-শীন পরিবার',
                dotPos: 'top',
                dotCount: 3,
                colorHex: '#7c3aed', // Violet
                bgClass: 'bg-violet-600',
                textClass: 'text-violet-600',
                borderClass: 'border-violet-300',
                hint: 'শীন (ش) দেখতে সীন-এর মতো, তবে উপরে ৩টি নোকতা থাকে।'
            },
            {
                id: 14,
                char: 'ص',
                baseId: 'sad_group',
                baseChar: 'ص',
                name: 'ছোয়াদ',
                pronunciation: 'Sad (ছোয়াদ)',
                family: 'ছোয়াদ-দোয়াদ পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#0891b2', // Cyan
                bgClass: 'bg-cyan-600',
                textClass: 'text-cyan-600',
                borderClass: 'border-cyan-300',
                hint: 'ছোয়াদ (ص) এ কোনো নোকতা থাকে না।'
            },
            {
                id: 15,
                char: 'ض',
                baseId: 'sad_group',
                baseChar: 'ص',
                name: 'দোয়াদ',
                pronunciation: 'Dad (দোয়াদ)',
                family: 'ছোয়াদ-দোয়াদ পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#dc2626', // Red
                bgClass: 'bg-red-600',
                textClass: 'text-red-600',
                borderClass: 'border-red-300',
                hint: 'দোয়াদ (ض) দেখতে ছোয়াদ-এর মতো, তবে উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 16,
                char: 'ط',
                baseId: 'ta_group',
                baseChar: 'ط',
                name: 'তোয়া',
                pronunciation: 'Ta (তোয়া)',
                family: 'তোয়া-যোয়া পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#1d4ed8', // Blue-700
                bgClass: 'bg-blue-700',
                textClass: 'text-blue-700',
                borderClass: 'border-blue-300',
                hint: 'তোয়া (ط) এ কোনো নোকতা থাকে না।'
            },
            {
                id: 17,
                char: 'ظ',
                baseId: 'ta_group',
                baseChar: 'ط',
                name: 'যোয়া',
                pronunciation: 'Dha (যোয়া)',
                family: 'তোয়া-যোয়া পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#c026d3', // Fuchsia
                bgClass: 'bg-fuchsia-600',
                textClass: 'text-fuchsia-600',
                borderClass: 'border-fuchsia-300',
                hint: 'যোয়া (ظ) দেখতে তোয়া-এর মতো, তবে উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 18,
                char: 'ع',
                baseId: 'ain_group',
                baseChar: 'ع',
                name: 'আইন',
                pronunciation: 'Ain (আইন)',
                family: 'আইন-গাইন পরিবার',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#047857', // Emerald-700
                bgClass: 'bg-emerald-700',
                textClass: 'text-emerald-700',
                borderClass: 'border-emerald-300',
                hint: 'আইন (ع) এ কোনো নোকতা নেই।'
            },
            {
                id: 19,
                char: 'غ',
                baseId: 'ain_group',
                baseChar: 'ع',
                name: 'গাইন',
                pronunciation: 'Ghain (গাইন)',
                family: 'আইন-গাইন পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#6d28d9', // Purple-700
                bgClass: 'bg-purple-700',
                textClass: 'text-purple-700',
                borderClass: 'border-purple-300',
                hint: 'গাইন (غ) দেখতে আইন-এর মতো, তবে উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 20,
                char: 'ف',
                baseId: 'fa_group',
                baseChar: 'ڡ',
                name: 'ফা',
                pronunciation: 'Fa (ফা)',
                family: 'ফা-ক্বাফ পরিবার',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#0284c7', // Sky-600
                bgClass: 'bg-sky-600',
                textClass: 'text-sky-600',
                borderClass: 'border-sky-300',
                hint: 'ফা (ف) এর গোল মাথার উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 21,
                char: 'ق',
                baseId: 'qaf_group',
                baseChar: 'ٯ',
                name: 'ক্বাফ',
                pronunciation: 'Qaf (ক্বাফ)',
                family: 'ফা-ক্বাফ পরিবার',
                dotPos: 'top',
                dotCount: 2,
                colorHex: '#ea580c', // Orange-600
                bgClass: 'bg-orange-600',
                textClass: 'text-orange-600',
                borderClass: 'border-orange-300',
                hint: 'ক্বাফ (ق) এর গোল মাথার উপরে ২টি নোকতা থাকে।'
            },
            {
                id: 22,
                char: 'ك',
                baseId: 'kaf',
                baseChar: 'ك',
                name: 'কাফ',
                pronunciation: 'Kaf (কাফ)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#4338ca', // Indigo-700
                bgClass: 'bg-indigo-700',
                textClass: 'text-indigo-700',
                borderClass: 'border-indigo-300',
                hint: 'কাফ (ك) এর ভেতরে ছোট্ট বাঁকানো চিহ্ন থাকে, তবে কোনো নোকতা নেই।'
            },
            {
                id: 23,
                char: 'ل',
                baseId: 'lam',
                baseChar: 'ل',
                name: 'লাম',
                pronunciation: 'Lam (লাম)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#0f766e', // Teal-700
                bgClass: 'bg-teal-700',
                textClass: 'text-teal-700',
                borderClass: 'border-teal-300',
                hint: 'লাম (ل) বড়শির মতো বাঁকানো এবং এতে কোনো নোকতা নেই।'
            },
            {
                id: 24,
                char: 'م',
                baseId: 'mim',
                baseChar: 'م',
                name: 'মীম',
                pronunciation: 'Meem (মীম)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#be185d', // Pink-700
                bgClass: 'bg-pink-700',
                textClass: 'text-pink-700',
                borderClass: 'border-pink-300',
                hint: 'মীম (م) এ কোনো নোকতা থাকে না।'
            },
            {
                id: 25,
                char: 'ن',
                baseId: 'nun',
                baseChar: 'ں',
                name: 'নূন',
                pronunciation: 'Noon (নূন)',
                family: 'একক হরফ',
                dotPos: 'top',
                dotCount: 1,
                colorHex: '#15803d', // Green-700
                bgClass: 'bg-green-700',
                textClass: 'text-green-700',
                borderClass: 'border-green-300',
                hint: 'নূন (ن) গভীর বাটির মতো এবং এর উপরে ১টি নোকতা থাকে।'
            },
            {
                id: 26,
                char: 'ه',
                baseId: 'ha_round',
                baseChar: 'ه',
                name: 'হা (গোল হা)',
                pronunciation: 'Ha (হা)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#b45309', // Amber-700
                bgClass: 'bg-amber-700',
                textClass: 'text-amber-700',
                borderClass: 'border-amber-300',
                hint: 'গোল হা (ه) তে কোনো নোকতা নেই।'
            },
            {
                id: 27,
                char: 'و',
                baseId: 'waw',
                baseChar: 'و',
                name: 'ওয়াও',
                pronunciation: 'Waw (ওয়াও)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#1e40af', // Blue-800
                bgClass: 'bg-blue-800',
                textClass: 'text-blue-800',
                borderClass: 'border-blue-300',
                hint: 'ওয়াও (و) এ কোনো নোকতা থাকে না।'
            },
            {
                id: 28,
                char: 'ء',
                baseId: 'hamza',
                baseChar: 'ء',
                name: 'হামজা',
                pronunciation: 'Hamza (হামজা)',
                family: 'একক হরফ',
                dotPos: 'none',
                dotCount: 0,
                colorHex: '#6b21a8', // Purple-800
                bgClass: 'bg-purple-800',
                textClass: 'text-purple-800',
                borderClass: 'border-purple-300',
                hint: 'হামজা (ء) ছোট্ট এবং এতে কোনো নোকতা নেই।'
            },
            {
                id: 29,
                char: 'ي',
                baseId: 'ya',
                baseChar: 'ى',
                name: 'ইয়া',
                pronunciation: 'Ya (ইয়া)',
                family: 'একক হরফ',
                dotPos: 'bottom',
                dotCount: 2,
                colorHex: '#0369a1', // Sky-700
                bgClass: 'bg-sky-700',
                textClass: 'text-sky-700',
                borderClass: 'border-sky-300',
                hint: 'ইয়া (ي) এর নিচে ২টি নোকতা থাকে।'
            }
        ];

        // Unique Dotless Base Shapes Pool for Distractor Generation
        const BASE_SHAPES_POOL = [
            { baseId: 'alif', baseChar: 'ا', label: 'খাড়া আকৃতি' },
            { baseId: 'ba_group', baseChar: 'ٮ', label: 'নৌকা আকৃতি' },
            { baseId: 'jim_group', baseChar: 'ح', label: 'জীম/হা আকৃতি' },
            { baseId: 'dal_group', baseChar: 'د', label: 'দাল/যাল আকৃতি' },
            { baseId: 'ra_group', baseChar: 'ر', label: 'রা/ঝা আকৃতি' },
            { baseId: 'sin_group', baseChar: 'س', label: 'তিন দাঁত আকৃতি' },
            { baseId: 'sad_group', baseChar: 'ص', label: 'ছোয়াদ আকৃতি' },
            { baseId: 'ta_group', baseChar: 'ط', label: 'তোয়া আকৃতি' },
            { baseId: 'ain_group', baseChar: 'ع', label: 'আইন আকৃতি' },
            { baseId: 'fa_group', baseChar: 'ڡ', label: 'ফা আকৃতি' },
            { baseId: 'qaf_group', baseChar: 'ٯ', label: 'ক্বাফ আকৃতি' },
            { baseId: 'kaf', baseChar: 'ك', label: 'কাফ আকৃতি' },
            { baseId: 'lam', baseChar: 'ل', label: 'লাম আকৃতি' },
            { baseId: 'mim', baseChar: 'م', label: 'মীম আকৃতি' },
            { baseId: 'nun', baseChar: 'ں', label: 'নূন বাটি আকৃতি' },
            { baseId: 'ha_round', baseChar: 'ه', label: 'গোল হা আকৃতি' },
            { baseId: 'waw', baseChar: 'و', label: 'ওয়াও আকৃতি' },
            { baseId: 'hamza', baseChar: 'ء', label: 'হামজা আকৃতি' },
            { baseId: 'ya', baseChar: 'ى', label: 'ইয়া আকৃতি' }
        ];

        // Similar Letter Families for the Comparison Guide Modal
        const SIMILAR_FAMILIES = [
            {
                title: '১. ব - ত - ছা পরিবার (নৌকার মতো আকৃতি)',
                letters: [2, 3, 4]
            },
            {
                title: '২. জীম - হা - খা পরিবার',
                letters: [5, 6, 7]
            },
            {
                title: '৩. দাল - যাল পরিবার',
                letters: [8, 9]
            },
            {
                title: '৪. রা - ঝা পরিবার',
                letters: [10, 11]
            },
            {
                title: '৫. সীন - শীন পরিবার',
                letters: [12, 13]
            },
            {
                title: '৬. ছোয়াদ - দোয়াদ পরিবার',
                letters: [14, 15]
            },
            {
                title: '৭. তোয়া - যোয়া পরিবার',
                letters: [16, 17]
            },
            {
                title: '৮. আইন - গাইন পরিবার',
                letters: [18, 19]
            },
            {
                title: '৯. ফা - ক্বাফ পরিবার',
                letters: [20, 21]
            }
        ];

        // Application State
        let currentIndex = 0;
        let completedIds = new Set();
        let boardState = {
            base: null,   // { baseId, baseChar }
            top: 0,       // dot count (0, 1, 2, 3)
            bottom: 0     // dot count (0, 1, 2, 3)
        };
        let selectedPiece = null; // For click/tap-to-place mode
        let draggedData = null;   // For HTML5 drag-and-drop
        let isSolved = false;

        // Bengali Digits Helper
        function toBengaliNum(num) {
            const bnDigits = ['০', '১', '২', '৩', '৪', '৫', '৬', '৭', '৮', '৯'];
            return String(num).split('').map(d => bnDigits[d] || d).join('');
        }

        // Web Audio API Sound Effects (No external URLs needed)
        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();

        function playSound(type) {
            try {
                if (audioCtx.state === 'suspended') {
                    audioCtx.resume();
                }
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.connect(gain);
                gain.connect(audioCtx.destination);

                if (type === 'place') {
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(520, now);
                    osc.frequency.exponentialRampToValueAtTime(680, now + 0.08);
                    gain.gain.setValueAtTime(0.15, now);
                    gain.gain.exponentialRampToValueAtTime(0.01, now + 0.09);
                    osc.start(now);
                    osc.stop(now + 0.09);
                } else if (type === 'success') {
                    // Pleasant ascending triad chime
                    const notes = [523.25, 659.25, 783.99, 1046.50];
                    notes.forEach((freq, idx) => {
                        const o = audioCtx.createOscillator();
                        const g = audioCtx.createGain();
                        o.type = 'triangle';
                        o.frequency.setValueAtTime(freq, now + idx * 0.09);
                        g.gain.setValueAtTime(0.18, now + idx * 0.09);
                        g.gain.exponentialRampToValueAtTime(0.001, now + idx * 0.09 + 0.35);
                        o.connect(g);
                        g.connect(audioCtx.destination);
                        o.start(now + idx * 0.09);
                        o.stop(now + idx * 0.09 + 0.35);
                    });
                } else if (type === 'error') {
                    osc.type = 'sawtooth';
                    osc.frequency.setValueAtTime(210, now);
                    osc.frequency.linearRampToValueAtTime(155, now + 0.25);
                    gain.gain.setValueAtTime(0.14, now);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.28);
                    osc.start(now);
                    osc.stop(now + 0.28);
                }
            } catch (e) {
                // Ignore audio errors if blocked by browser
            }
        }

        // Speech Synthesis Pronunciation (if Arabic TTS voice is available)
        function pronounceCurrentLetter() {
            const letter = ARABIC_LETTERS[currentIndex];
            playSound('place');
            if ('speechSynthesis' in window) {
                window.speechSynthesis.cancel();
                const utterance = new SpeechSynthesisUtterance(letter.char);
                utterance.lang = 'ar-SA';
                utterance.rate = 0.8;
                window.speechSynthesis.speak(utterance);
            }
        }

        // Initialize Top 29-Letter Navigation Bar
        function renderLetterNavBar() {
            const nav = document.getElementById('letterNavBar');
            nav.innerHTML = '';

            ARABIC_LETTERS.forEach((item, idx) => {
                const isCurrent = idx === currentIndex;
                const isDone = completedIds.has(item.id);

                const btn = document.createElement('button');
                btn.onclick = () => loadLetter(idx);
                btn.className = `shrink-0 w-10 h-11 sm:w-11 sm:h-12 rounded-xl flex flex-col items-center justify-center border transition relative ${
                    isCurrent
                        ? `${item.bgClass} text-white border-transparent shadow-md scale-105 font-bold`
                        : isDone
                            ? 'bg-emerald-50 border-emerald-300 text-emerald-800 hover:bg-emerald-100'
                            : 'bg-white border-slate-200 text-slate-700 hover:bg-slate-100'
                }`;

                btn.innerHTML = `
                    <span class="arabic-font text-xl sm:text-2xl leading-none">${item.char}</span>
                    <span class="text-[9px] font-sans leading-none mt-0.5 ${isCurrent ? 'text-white/90' : 'text-slate-400'}">${toBengaliNum(item.id)}</span>
                    ${isDone && !isCurrent ? '<span class="absolute -top-1 -right-1 w-3.5 h-3.5 bg-emerald-500 text-white rounded-full text-[9px] flex items-center justify-center">✓</span>' : ''}
                `;
                btn.title = `${item.name} (${item.char})`;
                nav.appendChild(btn);

                if (isCurrent) {
                    setTimeout(() => {
                        btn.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
                    }, 50);
                }
            });

            document.getElementById('progressCount').textContent = `${toBengaliNum(completedIds.size)} / ২৯`;
        }

        // Render Similar Letters Comparison Modal Content
        function renderSimilarModal() {
            const container = document.getElementById('similarGroupsContainer');
            container.innerHTML = '';

            SIMILAR_FAMILIES.forEach(group => {
                const card = document.createElement('div');
                card.className = 'bg-white rounded-2xl p-4 border border-slate-200 shadow-sm';

                let lettersHtml = '';
                group.letters.forEach(id => {
                    const l = ARABIC_LETTERS.find(x => x.id === id);
                    let dotDesc = 'নোকতা নেই';
                    if (l.dotCount > 0) {
                        const posText = l.dotPos === 'top' ? 'উপরে' : 'নিচে/ভেতরে';
                        dotDesc = `${posText} ${toBengaliNum(l.dotCount)}টি নোকতা`;
                    }

                    lettersHtml += `
                        <div class="flex-1 rounded-xl p-2.5 border ${l.borderClass} bg-slate-50/70 flex flex-col items-center text-center">
                            <span class="arabic-font text-5xl font-bold ${l.textClass} leading-tight">${l.char}</span>
                            <span class="font-bold text-slate-800 text-sm mt-1">${l.name}</span>
                            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full mt-1 text-white ${l.bgClass}">
                                ${dotDesc}
                            </span>
                        </div>
                    `;
                });

                card.innerHTML = `
                    <h4 class="font-bold text-slate-800 text-sm mb-3 border-b border-slate-100 pb-1.5">${group.title}</h4>
                    <div class="flex items-stretch justify-between gap-2" dir="rtl">
                        ${lettersHtml}
                    </div>
                `;
                container.appendChild(card);
            });
        }

        // Load Specific Letter Level
        function loadLetter(index) {
            currentIndex = index;
            isSolved = false;
            const letter = ARABIC_LETTERS[currentIndex];

            // Update Header Info
            document.getElementById('stepNumber').textContent = toBengaliNum(letter.id);
            const badge = document.getElementById('targetBadgeColor');
            badge.className = `w-14 h-14 sm:w-16 sm:h-16 rounded-2xl flex items-center justify-center text-white font-bold text-2xl sm:text-3xl shadow-inner shrink-0 ${letter.bgClass}`;

            document.getElementById('familyTag').textContent = letter.family;
            const targetNameEl = document.getElementById('targetName');
            targetNameEl.textContent = `${letter.name} (${letter.pronunciation})`;
            targetNameEl.className = `${letter.textClass} underline decoration-wavy underline-offset-4`;

            document.getElementById('targetSubtext').textContent =
                `সঠিক মূল হরফটি মাঝের ঘরে বসান এবং প্রয়োজনীয় নোকতা উপরে বা নিচে দিন।`;

            // Update Hint Box
            document.getElementById('hintBox').classList.add('hidden');
            document.getElementById('hintText').textContent = letter.hint;
            const previewChar = document.getElementById('hintPreviewChar');
            previewChar.textContent = letter.char;
            previewChar.className = `arabic-font text-4xl sm:text-5xl font-bold ${letter.textClass}`;

            // Populate Base Shapes Tray (1 Correct + 5 Distractors = 6 Choices)
            renderBaseShapesTray(letter);

            // Reset Board
            resetBoard();
            renderLetterNavBar();
        }

        // Generate 6 Base Shapes (Correct Shape + 5 Distinct Distractors)
        function renderBaseShapesTray(targetLetter) {
            const tray = document.getElementById('baseShapesTray');
            tray.innerHTML = '';

            const correctShape = BASE_SHAPES_POOL.find(s => s.baseId === targetLetter.baseId);
            const others = BASE_SHAPES_POOL.filter(s => s.baseId !== targetLetter.baseId);

            // Shuffle distractors and pick 5
            const shuffledOthers = others.sort(() => Math.random() - 0.5).slice(0, 5);
            const choices = [correctShape, ...shuffledOthers].sort(() => Math.random() - 0.5);

            choices.forEach(shape => {
                const card = document.createElement('div');
                card.setAttribute('draggable', 'true');
                card.dataset.type = 'base';
                card.dataset.baseId = shape.baseId;
                card.dataset.baseChar = shape.baseChar;
                card.onclick = () => selectPiece(card);

                // Color the correct base shape with the letter's distinct family color to reinforce visual memory
                const isTargetBase = shape.baseId === targetLetter.baseId;
                const charColorClass = isTargetBase ? targetLetter.textClass : 'text-slate-700';

                card.className = `draggable-item bg-slate-50 hover:bg-blue-50 border-2 border-slate-200 hover:border-blue-400 rounded-2xl p-2 sm:p-3 flex flex-col items-center justify-center shadow-sm min-h-[92px] sm:min-h-[104px]`;
                card.innerHTML = `
                    <span class="arabic-font text-5xl sm:text-6xl font-bold ${charColorClass} leading-none pointer-events-none">${shape.baseChar}</span>
                `;

                setupDraggableEvents(card);
                tray.appendChild(card);
            });
        }

        // Reset Construction Board
        function resetBoard() {
            boardState = { base: null, top: 0, bottom: 0 };
            isSolved = false;
            clearSelectionHighlight();

            // Reset zones UI
            renderZoneUI('top');
            renderZoneUI('base');
            renderZoneUI('bottom');

            // Hide feedback and show Verify button
            const feedback = document.getElementById('feedbackBanner');
            feedback.classList.add('hidden');
            document.getElementById('constructionCard').classList.remove('glow-success', 'border-emerald-400');
            document.getElementById('constructionCard').classList.add('border-slate-200');

            document.getElementById('verifyBtn').classList.remove('hidden');
            document.getElementById('nextBtn').classList.add('hidden');
        }

        // Render Dot Visuals HTML
        function getDotsVisualHTML(count, colorClass = 'bg-rose-600') {
            if (count === 1) {
                return `<span class="w-5 h-5 sm:w-6 sm:h-6 rounded-full ${colorClass} shadow-md inline-block animate-pop"></span>`;
            } else if (count === 2) {
                return `
                    <div class="flex items-center gap-3 animate-pop">
                        <span class="w-5 h-5 sm:w-6 sm:h-6 rounded-full ${colorClass} shadow-md inline-block"></span>
                        <span class="w-5 h-5 sm:w-6 sm:h-6 rounded-full ${colorClass} shadow-md inline-block"></span>
                    </div>
                `;
            } else if (count === 3) {
                return `
                    <div class="flex flex-col items-center gap-1.5 animate-pop">
                        <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full ${colorClass} shadow-md inline-block"></span>
                        <div class="flex gap-3">
                            <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full ${colorClass} shadow-md inline-block"></span>
                            <span class="w-4 h-4 sm:w-5 sm:h-5 rounded-full ${colorClass} shadow-md inline-block"></span>
                        </div>
                    </div>
                `;
            }
            return '';
        }

        // Update Individual Drop Zone UI
        function renderZoneUI(zoneName) {
            const letter = ARABIC_LETTERS[currentIndex];
            const placeholder = document.getElementById(`placeholder-${zoneName}`);
            const content = document.getElementById(`content-${zoneName}`);
            const clearBtn = document.getElementById(`clear-${zoneName}`);

            if (zoneName === 'base') {
                if (boardState.base) {
                    placeholder.classList.add('hidden');
                    clearBtn.classList.remove('hidden');
                    const colorClass = boardState.base.baseId === letter.baseId ? letter.textClass : 'text-slate-800';
                    content.innerHTML = `<span class="arabic-font text-8xl sm:text-9xl font-bold ${colorClass} leading-none animate-pop">${boardState.base.baseChar}</span>`;
                } else {
                    placeholder.classList.remove('hidden');
                    clearBtn.classList.add('hidden');
                    content.innerHTML = '';
                }
            } else {
                const dotCount = boardState[zoneName];
                if (dotCount > 0) {
                    placeholder.classList.add('hidden');
                    clearBtn.classList.remove('hidden');
                    content.innerHTML = getDotsVisualHTML(dotCount, letter.bgClass);
                } else {
                    placeholder.classList.remove('hidden');
                    clearBtn.classList.add('hidden');
                    content.innerHTML = '';
                }
            }
        }

        // Clear a specific zone
        function clearZone(event, zoneName) {
            event.stopPropagation();
            if (isSolved) return;
            if (zoneName === 'base') {
                boardState.base = null;
            } else {
                boardState[zoneName] = 0;
            }
            renderZoneUI(zoneName);
            document.getElementById('feedbackBanner').classList.add('hidden');
        }

        // Click-to-Select Piece (Accessibility & Easy Mobile Tap)
        function selectPiece(el) {
            if (isSolved) return;
            clearSelectionHighlight();
            el.classList.add('selected-piece');

            if (el.dataset.type === 'base') {
                selectedPiece = {
                    type: 'base',
                    baseId: el.dataset.baseId,
                    baseChar: el.dataset.baseChar
                };
            } else {
                selectedPiece = {
                    type: 'dot',
                    count: parseInt(el.dataset.count, 10)
                };
            }
            playSound('place');
        }

        function clearSelectionHighlight() {
            document.querySelectorAll('.selected-piece').forEach(el => el.classList.remove('selected-piece'));
            selectedPiece = null;
        }

        // Handle Clicking on a Drop Zone (Places currently selected piece)
        function handleZoneClick(zoneName) {
            if (isSolved || !selectedPiece) return;
            placeItemIntoZone(selectedPiece, zoneName);
            clearSelectionHighlight();
        }

        // Place Item Logic (Used by both Drag-and-Drop and Tap-to-Place)
        function placeItemIntoZone(item, zoneName) {
            if (isSolved) return;

            if (item.type === 'base') {
                if (zoneName !== 'base') {
                    showTemporaryWarning('মূল হরফটি মাঝের বড় ঘরে বসান!');
                    return;
                }
                boardState.base = { baseId: item.baseId, baseChar: item.baseChar };
                renderZoneUI('base');
                playSound('place');
            } else if (item.type === 'dot') {
                if (zoneName === 'base') {
                    showTemporaryWarning('নোকতা উপরের অথবা নিচের ঘরে বসান!');
                    return;
                }
                boardState[zoneName] = item.count;
                renderZoneUI(zoneName);
                playSound('place');
            }
            document.getElementById('feedbackBanner').classList.add('hidden');
        }

        function showTemporaryWarning(msg) {
            playSound('error');
            const banner = document.getElementById('feedbackBanner');
            banner.className = 'mt-4 p-3 rounded-2xl border border-amber-300 bg-amber-50 text-amber-900 text-center animate-pop';
            document.getElementById('feedbackTitle').textContent = '⚠️ সতর্কতা';
            document.getElementById('feedbackDetail').textContent = msg;
            banner.classList.remove('hidden');
        }

        // HTML5 Drag & Drop Setup
        function setupDraggableEvents(el) {
            el.addEventListener('dragstart', (e) => {
                if (isSolved) {
                    e.preventDefault();
                    return;
                }
                if (el.dataset.type === 'base') {
                    draggedData = {
                        type: 'base',
                        baseId: el.dataset.baseId,
                        baseChar: el.dataset.baseChar
                    };
                } else {
                    draggedData = {
                        type: 'dot',
                        count: parseInt(el.dataset.count, 10)
                    };
                }
                e.dataTransfer.effectAllowed = 'copy';
            });

            el.addEventListener('dragend', () => {
                draggedData = null;
                document.querySelectorAll('.drop-zone').forEach(z => z.classList.remove('drag-over'));
            });
        }

        function initDropZones() {
            // Setup drag events for static dot items
            document.querySelectorAll('#dotsTray .draggable-item').forEach(setupDraggableEvents);

            // Setup drop zones
            document.querySelectorAll('.drop-zone').forEach(zone => {
                zone.addEventListener('dragover', (e) => {
                    e.preventDefault();
                    zone.classList.add('drag-over');
                });

                zone.addEventListener('dragleave', () => {
                    zone.classList.remove('drag-over');
                });

                zone.addEventListener('drop', (e) => {
                    e.preventDefault();
                    zone.classList.remove('drag-over');
                    if (draggedData) {
                        placeItemIntoZone(draggedData, zone.dataset.zone);
                        draggedData = null;
                    }
                });
            });
        }

        // Verify Answer (সঠিক বা ভুল যাচাই)
        function checkAnswer() {
            const letter = ARABIC_LETTERS[currentIndex];
            const banner = document.getElementById('feedbackBanner');
            const title = document.getElementById('feedbackTitle');
            const detail = document.getElementById('feedbackDetail');
            const stage = document.getElementById('stageContainer');

            // 1. Check if base letter is placed
            if (!boardState.base) {
                triggerError('ভুল হয়েছে ❌ — আপনি এখনো কোনো মূল হরফ বসাননি!', 'ডান পাশের ঝুড়ি থেকে সঠিক হরফটি টেনে মাঝের ঘরে বসান।');
                return;
            }

            // 2. Check if base shape matches
            if (boardState.base.baseId !== letter.baseId) {
                triggerError(
                    `ভুল হয়েছে ❌ — মূল হরফটি "${letter.name}" এর সঠিক আকৃতি নয়!`,
                    `আবার চেষ্টা করুন অথবা উপরে "সংকেত দেখুন" বাটনে ক্লিক করুন।`
                );
                return;
            }

            // 3. Check dots placement & count
            const expectedTop = letter.dotPos === 'top' ? letter.dotCount : 0;
            const expectedBottom = letter.dotPos === 'bottom' ? letter.dotCount : 0;

            if (boardState.top !== expectedTop || boardState.bottom !== expectedBottom) {
                let specificError = '';
                if (letter.dotCount === 0) {
                    specificError = `"${letter.name} (${letter.char})" হরফে কোনো নোকতা থাকে না! অতিরিক্ত নোকতা সরিয়ে ফেলুন।`;
                } else {
                    const posBn = letter.dotPos === 'top' ? 'উপরে' : 'নিচে/ভেতরে';
                    specificError = `নোকতার সংখ্যা বা অবস্থান ভুল হয়েছে! "${letter.name}" হরফের ${posBn} ${toBengaliNum(letter.dotCount)}টি নোকতা হবে।`;
                }
                triggerError('ভুল হয়েছে ❌ — নোকতা সঠিক হয়নি!', specificError);
                return;
            }

            // 4. Everything is Correct!
            isSolved = true;
            completedIds.add(letter.id);
            playSound('success');
            pronounceCurrentLetter();

            // Display unified final colored letter cleanly on the board
            document.getElementById('zone-top').classList.add('opacity-40');
            document.getElementById('zone-bottom').classList.add('opacity-40');
            document.getElementById('clear-top').classList.add('hidden');
            document.getElementById('clear-base').classList.add('hidden');
            document.getElementById('clear-bottom').classList.add('hidden');

            document.getElementById('content-base').innerHTML = `
                <span class="arabic-font text-8xl sm:text-9xl font-bold ${letter.textClass} leading-none animate-pop">${letter.char}</span>
            `;

            banner.className = 'mt-4 p-4 rounded-2xl border-2 border-emerald-400 bg-emerald-50 text-emerald-900 text-center animate-pop';
            const dotSummary = letter.dotCount === 0
                ? 'কোনো নোকতা নেই'
                : `${letter.dotPos === 'top' ? 'উপরে' : 'নিচে/ভেতরে'} ${toBengaliNum(letter.dotCount)}টি নোকতা`;

            title.textContent = `মাশাআল্লাহ! একদম সঠিক হয়েছে ✅`;
            detail.textContent = `এটি "${letter.name} (${letter.char})" — ${dotSummary}।`;
            banner.classList.remove('hidden');

            const card = document.getElementById('constructionCard');
            card.classList.remove('border-slate-200');
            card.classList.add('border-emerald-400', 'glow-success');

            document.getElementById('verifyBtn').classList.add('hidden');
            const nextBtn = document.getElementById('nextBtn');
            nextBtn.classList.remove('hidden');
            if (currentIndex === ARABIC_LETTERS.length - 1) {
                nextBtn.innerHTML = '<span>সম্পন্ন করুন</span> <span>🏆</span>';
            } else {
                nextBtn.innerHTML = '<span>পরবর্তী হরফ</span> <span>➔</span>';
            }

            renderLetterNavBar();
        }

        function triggerError(titleMsg, detailMsg) {
            playSound('error');
            const stage = document.getElementById('stageContainer');
            stage.classList.remove('animate-shake');
            void stage.offsetWidth; // trigger reflow
            stage.classList.add('animate-shake');

            const banner = document.getElementById('feedbackBanner');
            banner.className = 'mt-4 p-3.5 rounded-2xl border-2 border-rose-300 bg-rose-50 text-rose-900 text-center animate-pop';
            document.getElementById('feedbackTitle').textContent = titleMsg;
            document.getElementById('feedbackDetail').textContent = detailMsg;
            banner.classList.remove('hidden');
        }

        // Advance to Next Letter
        function nextLetter() {
            // Restore zone opacity
            document.getElementById('zone-top').classList.remove('opacity-40');
            document.getElementById('zone-bottom').classList.remove('opacity-40');

            if (currentIndex < ARABIC_LETTERS.length - 1) {
                loadLetter(currentIndex + 1);
            } else {
                toggleModal('celebrationModal', true);
            }
        }

        function restartAll() {
            completedIds.clear();
            toggleModal('celebrationModal', false);
            document.getElementById('zone-top').classList.remove('opacity-40');
            document.getElementById('zone-bottom').classList.remove('opacity-40');
            loadLetter(0);
        }

        function toggleHint() {
            const hintBox = document.getElementById('hintBox');
            hintBox.classList.toggle('hidden');
        }

        function toggleModal(modalId, show) {
            const modal = document.getElementById(modalId);
            if (show) {
                modal.classList.remove('hidden');
            } else {
                modal.classList.add('hidden');
            }
        }

        // Initialize App on Load
        window.addEventListener('DOMContentLoaded', () => {
            initDropZones();
            renderSimilarModal();
            loadLetter(0);
        });
    </script>
</body>
</html>
