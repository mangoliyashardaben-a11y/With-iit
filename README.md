<!DOCTYPE html>
<html lang="gu">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>JEE CBT Simulator &amp; College Predictor</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    body { font-family: system-ui, -apple-system, sans-serif; }
    .font-display { font-family: system-ui, -apple-system, sans-serif; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen">

  <!-- Top Bar -->
  <header class="bg-white border-b border-slate-200 px-4 py-3.5 sticky top-0 z-20">
    <div class="max-w-6xl mx-auto flex flex-wrap items-center justify-between gap-3">
      <div class="space-y-1">
        <div class="flex flex-wrap items-center gap-2">
          <span id="activeTrackBadge" class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-indigo-50 text-indigo-700 border border-indigo-200">
            JEE MAIN • +4 / -1
          </span>
          <span id="quickExamModePill" class="text-[10px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200">
            Mode: JEE Main
          </span>
        </div>
        <p class="text-[11px] text-slate-500 hidden sm:block">
          JEE Main &amp; JEE Advanced CBT Simulator • 41 PCM Chapters • Percentile, AIR &amp; IIT/NIT/IISc College Predictor
        </p>
      </div>

      <!-- Exam Mode Switcher (Top) -->
      <div class="flex items-center bg-slate-100 p-1 rounded-2xl border border-slate-200" role="group" aria-label="JEE Exam Mode Switcher">
        <button type="button" onclick="setJeeExamType('MAIN')" id="track-btn-MAIN" class="track-switch-btn px-3 py-1.5 rounded-xl text-xs font-extrabold bg-indigo-600 text-white shadow-2xs transition cursor-pointer">
          JEE Main
        </button>
        <button type="button" onclick="setJeeExamType('ADVANCED')" id="track-btn-ADVANCED" class="track-switch-btn px-3 py-1.5 rounded-xl text-xs font-extrabold text-slate-600 hover:text-slate-900 transition cursor-pointer">
          JEE Advanced
        </button>
        <button type="button" onclick="setJeeExamType('BOTH')" id="track-btn-BOTH" class="track-switch-btn px-3 py-1.5 rounded-xl text-xs font-extrabold text-slate-600 hover:text-slate-900 transition cursor-pointer">
          Main + Adv
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-6xl mx-auto p-4 sm:p-6 space-y-8">

    <!-- Hero Section -->
    <section class="bg-slate-900 text-white rounded-3xl p-6 sm:p-8 flex flex-col lg:flex-row lg:items-center justify-between gap-6">
      <div class="space-y-3 max-w-3xl">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-500/20 border border-indigo-400/30 text-indigo-200 text-xs font-semibold">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span data-i18n="heroTag">JEE MAIN &amp; JEE ADVANCED CBT ENGINE • MCQ, MULTI-CORRECT &amp; NUMERICAL</span>
        </div>
        <h1 class="font-display text-2xl sm:text-3xl font-extrabold tracking-tight" data-i18n="heroTitle">
          તમારી પસંદગીના ચેપ્ટર્સ, લેવલ અને સમય મુજબ JEE Main / JEE Advanced પેપર બનાવો
        </h1>
        <p class="text-sm text-slate-300 leading-relaxed" data-i18n="heroDesc">
          JEE Main અથવા JEE Advanced પસંદ કરો; 41 PCM ચેપ્ટર્સમાંથી ચેપ્ટર્સ શોધો અથવા પસંદ કરો, Single-Correct, Multiple-Correct (Partial Marking) અને Numerical પ્રશ્નો સાથે ટેસ્ટ આપો, અને AIR / CRL તથા IIT, IISc, IISER, RGIPT, NIT, IIIT અને DAU/DAIICT કોલેજો જુઓ.
        </p>
      </div>
      <div class="flex flex-wrap sm:flex-nowrap gap-3 shrink-0">
        <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-4 text-center min-w-[110px]">
          <div id="builderSelectedChapCount" class="font-display text-2xl font-extrabold text-emerald-400">41</div>
          <div class="text-[11px] text-slate-300 mt-0.5" data-i18n="statChaps">પસંદ કરેલ ચેપ્ટર્સ</div>
        </div>
        <div class="bg-white/10 backdrop-blur-md border border-white/15 rounded-2xl p-4 text-center min-w-[110px]">
          <div id="builderAvailableQCount" class="font-display text-2xl font-extrabold text-indigo-300">3</div>
          <div class="text-[11px] text-slate-300 mt-0.5" data-i18n="statAvailQ">ઉપલબ્ધ પ્રશ્નો</div>
        </div>
      </div>
    </section>

    <!-- Step 1: Configuration Bar -->
    <section class="bg-white rounded-3xl border border-slate-200 p-5 sm:p-7 shadow-xs space-y-6">
      <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-4">
        <div class="space-y-0.5">
          <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
            <i class="fa-solid fa-gear text-indigo-600"></i>
            <span data-i18n="step1Title">૧. પરીક્ષા મોડ (JEE Main / JEE Advanced), માર્કિંગ, લેવલ અને સમય સેટ કરો</span>
          </h2>
          <p id="examModeHintText" class="text-xs text-slate-500">JEE Main: Single-correct MCQ (+4/-1), 180 min / custom timer, NIT/IIIT/DAU/GFTI rank &amp; college outlook.</p>
        </div>

        <div class="flex items-center bg-slate-100 p-1 rounded-2xl border border-slate-200" role="group" aria-label="JEE Exam Type">
          <button type="button" onclick="setJeeExamType('MAIN')" id="jee-mode-MAIN" class="jee-mode-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold bg-indigo-600 text-white shadow-2xs transition cursor-pointer">
            JEE Main
          </button>
          <button type="button" onclick="setJeeExamType('ADVANCED')" id="jee-mode-ADVANCED" class="jee-mode-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold text-slate-600 hover:text-slate-900 transition cursor-pointer">
            JEE Advanced
          </button>
          <button type="button" onclick="setJeeExamType('BOTH')" id="jee-mode-BOTH" class="jee-mode-btn px-3.5 py-1.5 rounded-xl text-xs font-extrabold text-slate-600 hover:text-slate-900 transition cursor-pointer">
            Main + Adv
          </button>
        </div>
      </div>

      <!-- Paper Structure & Marking Rules Strip -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 p-4 rounded-2xl bg-slate-50 border border-slate-200/80">
        <div class="space-y-2">
          <label class="block text-[11px] font-bold uppercase tracking-wider text-slate-500" data-i18n="paperStructLabel">
            પેપર સ્ટ્રક્ચર (Paper 1 / Paper 2 / CBT Mode)
          </label>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="setJeePaperStructure('STANDARD')" data-pstruct="STANDARD" class="pstruct-btn py-2 px-2.5 rounded-xl border border-indigo-600 bg-indigo-600 text-white text-xs font-bold transition cursor-pointer">
              Main / Standard
            </button>
            <button type="button" onclick="setJeePaperStructure('PAPER_1')" data-pstruct="PAPER_1" class="pstruct-btn py-2 px-2.5 rounded-xl border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 text-xs font-bold transition cursor-pointer">
              Adv. Paper 1
            </button>
            <button type="button" onclick="setJeePaperStructure('PAPER_2')" data-pstruct="PAPER_2" class="pstruct-btn py-2 px-2.5 rounded-xl border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 text-xs font-bold transition cursor-pointer">
              Adv. Paper 2
            </button>
          </div>
        </div>

        <div class="space-y-2">
          <label class="block text-[11px] font-bold uppercase tracking-wider text-slate-500" data-i18n="markingRuleLabel">
            માર્કિંગ નિયમ (Marking Scheme)
          </label>
          <div class="grid grid-cols-3 gap-2">
            <button type="button" onclick="setMarkingScheme('4_-1')" data-ms="4_-1" class="ms-btn py-2 px-2.5 rounded-xl border border-indigo-600 bg-indigo-600 text-white text-xs font-bold transition cursor-pointer">
              +4 / -1 (Main)
            </button>
            <button type="button" onclick="setMarkingScheme('3_-1')" data-ms="3_-1" class="ms-btn py-2 px-2.5 rounded-xl border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 text-xs font-bold transition cursor-pointer">
              +3 / -1 (Adv)
            </button>
            <button type="button" onclick="setMarkingScheme('4_-2')" data-ms="4_-2" class="ms-btn py-2 px-2.5 rounded-xl border border-slate-200 bg-white text-slate-700 hover:bg-slate-100 text-xs font-bold transition cursor-pointer">
              +4 / -2 (Adv)
            </button>
          </div>
        </div>
      </div>

      <!-- Time Limit -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="space-y-2.5 md:col-span-2">
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500" data-i18n="timeLabel">
            સમય મર્યાદા (Time Limit in Minutes)
          </label>
          <div class="grid grid-cols-4 gap-2">
            <button type="button" onclick="setTimeLimit(20)" data-time="20" class="time-btn py-2.5 rounded-xl border border-indigo-600 bg-indigo-600 text-white text-xs font-bold transition cursor-pointer">20m</button>
            <button type="button" onclick="setTimeLimit(60)" data-time="60" class="time-btn py-2.5 rounded-xl border border-slate-200 text-xs font-bold bg-slate-50 hover:bg-slate-100 transition cursor-pointer">60m</button>
            <button type="button" onclick="setTimeLimit(120)" data-time="120" class="time-btn py-2.5 rounded-xl border border-slate-200 text-xs font-bold bg-slate-50 hover:bg-slate-100 transition cursor-pointer">120m</button>
            <button type="button" onclick="setTimeLimit(180)" data-time="180" class="time-btn py-2.5 rounded-xl border border-slate-200 text-xs font-bold bg-slate-50 hover:bg-slate-100 transition cursor-pointer">180m</button>
          </div>
          <div class="flex items-center gap-2 pt-1">
            <span class="text-xs text-slate-500">Custom Mins:</span>
            <input type="number" id="customTimeInput" min="1" max="240" value="20" onchange="setTimeLimit(parseInt(this.value, 10) || 20)" class="w-24 px-3 py-1.5 rounded-xl border border-slate-300 text-sm font-bold text-slate-900 focus:ring-2 focus:ring-indigo-500 focus:outline-none">
            <span class="text-xs text-slate-400">મિનિટ (Paper 1/2: 180m)</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Step 2: Chapter Selection Grid -->
    <section class="space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <div class="space-y-0.5">
          <h2 class="font-display text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
            <i class="fa-solid fa-layer-group text-indigo-600"></i>
            <span data-i18n="step2Title">૨. તમારા પ્રમાણે ચેપ્ટર્સ પસંદ કરો (41 JEE Main &amp; JEE Advanced Chapters)</span>
          </h2>
          <p class="text-xs text-slate-500">
            <span class="font-bold text-sky-700">Main + Adv</span> ચેપ્ટર્સ બંને પરીક્ષા માટે છે અને <span class="font-bold text-violet-700">Adv Focus</span> ચેપ્ટર્સ JEE Advanced માટે ખાસ છે.
          </p>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <input type="search" id="chapterSearchInput" oninput="renderChapterSelector()" placeholder="Search chapter (e.g. Optics, Conic, Mole)..." class="px-3.5 py-1.5 rounded-xl text-xs font-medium border border-slate-200 bg-white text-slate-800 focus:outline-none focus:ring-2 focus:ring-indigo-500 w-56">
          <button type="button" onclick="selectJeeAdvancedPreset()" class="px-3.5 py-1.5 rounded-xl text-xs font-bold bg-violet-50 text-violet-800 hover:bg-violet-100 border border-violet-200 transition cursor-pointer">
            <i class="fa-solid fa-graduation-cap mr-1"></i> Select Adv Focus
          </button>
          <button type="button" onclick="selectAllChaptersGlobal(true)" class="px-3.5 py-1.5 rounded-xl text-xs font-semibold bg-indigo-50 text-indigo-700 hover:bg-indigo-100 border border-indigo-200 transition cursor-pointer">
            Select All PCM
          </button>
          <button type="button" onclick="selectAllChaptersGlobal(false)" class="px-3.5 py-1.5 rounded-xl text-xs font-semibold bg-white text-slate-600 hover:bg-slate-100 border border-slate-200 transition cursor-pointer">
            Clear All
          </button>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6" id="chapterSelectionGrid"></div>
    </section>

    <!-- Live Question Preview / CBT Box -->
    <section class="bg-white rounded-3xl border border-slate-200 overflow-hidden shadow-xs">
      <div class="bg-slate-900 text-white px-5 py-3.5 flex flex-wrap items-center justify-between gap-2.5">
        <div class="flex flex-wrap items-center gap-2.5">
          <span id="liveSubjectBadge" class="px-3 py-1 rounded-lg text-xs font-bold uppercase tracking-wider bg-indigo-500/25 text-indigo-200 border border-indigo-400/30">Physics</span>
          <span id="liveQTypeBadge" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-violet-500/25 text-violet-200 border border-violet-400/30">Single-Correct MCQ</span>
          <span id="liveDiffBadge" class="px-2.5 py-1 rounded-lg text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-400/30">Hard</span>
          <span class="text-sm font-medium text-slate-300">Q. <strong id="liveQNum" class="text-white">1</strong> / <span id="liveQTotal">3</span></span>
        </div>
      </div>

      <div class="p-5 sm:p-7 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2 text-xs">
          <span id="liveMarkingInfoText" class="text-slate-500 font-medium">Marks: <strong class="text-emerald-600">+4</strong> Correct | <strong class="text-rose-600">-1</strong> Wrong | <strong class="text-slate-600">0</strong> Empty</span>
          <span id="liveChapterTopicTag" class="px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 font-semibold">Electrostatics • Dipole</span>
        </div>

        <div id="liveQuestionText" class="text-base sm:text-lg font-semibold text-slate-900 leading-relaxed"></div>
        <div id="liveOptionsList" class="space-y-3 pt-1"></div>

        <div id="liveNumericalBox" class="hidden pt-2 space-y-2">
          <label for="liveNumericalInput" class="block text-xs font-bold uppercase tracking-wider text-slate-600">
            Enter Numerical Value (Integer or Decimal up to 2 places)
          </label>
          <input type="text" inputmode="decimal" id="liveNumericalInput" oninput="handleNumericalInputChange(this.value)" placeholder="e.g. 24 or 1.45" class="w-full sm:w-72 px-4 py-3 rounded-2xl border-2 border-indigo-200 focus:border-indigo-600 focus:outline-none font-mono text-base font-bold text-slate-900 bg-slate-50">
          <p class="text-[11px] text-slate-500">JEE Advanced Numerical Type: exact or within ±0.05 tolerance is evaluated accurately.</p>
        </div>
      </div>
    </section>

    <!-- College Predictor Filter -->
    <section class="bg-white rounded-3xl border border-slate-200 p-5 sm:p-6 shadow-xs space-y-4">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <h3 class="font-display text-lg font-bold text-slate-900">કોલેજ ભલામણ (College Predictor)</h3>
        <div class="flex items-center gap-2">
          <select id="collegeTypeFilter" onchange="renderCollegeRecommendations()" class="px-3.5 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 text-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500">
            <option value="ALL">All Matching Institutes</option>
            <option value="IIT">IITs — JEE Advanced</option>
            <option value="NIT">NITs incl. SVNIT Surat (JEE Main)</option>
            <option value="IIIT_DAU">IIITs &amp; DAU/DAIICT (JEE Main)</option>
            <option value="GFTI_ADV">GFTIs, IISc, IISER &amp; RGIPT</option>
          </select>
        </div>
      </div>
      <div id="collegeResultsContainer" class="grid grid-cols-1 md:grid-cols-2 gap-3 text-sm"></div>
    </section>

    <!-- VIEW 6: PAST TEST HISTORY -->
    <section id="view-history" class="space-y-6">
      <div class="bg-white rounded-3xl border border-slate-200 p-6 sm:p-8 shadow-xs flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div class="space-y-1">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-50 text-indigo-700 border border-indigo-200 text-xs font-bold">
            <i class="fa-solid fa-clock-rotate-left"></i> Exam Performance Log
          </div>
          <h2 class="font-display text-2xl font-bold text-slate-900">અગાઉ આપેલા ટેસ્ટની હિસ્ટ્રી (Test History)</h2>
          <p class="text-sm text-slate-600">તમારા બધા પૂર્ણ કરેલા કસ્ટમ JEE Main / JEE Advanced ટેસ્ટના માર્ક્સ, અંદાજિત Percentile, AIR / CRL, Eligible Colleges અને Weak Topics અહીંથી ફરી જોઈ શકો છો.</p>
        </div>
        <select id="historyTrackFilter" onchange="renderTestHistory()" class="px-3.5 py-2 rounded-xl text-xs font-bold border border-slate-200 bg-slate-50 text-slate-700 focus:outline-none focus:ring-2 focus:ring-indigo-500">
          <option value="ALL">All JEE Tests</option>
          <option value="MAIN">JEE Main Only</option>
          <option value="ADVANCED">JEE Advanced Only</option>
          <option value="BOTH">Main + Adv Mixed</option>
        </select>
      </div>
      <div id="testHistoryContainer" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

  </main>

  <script>
    const JEE_QUESTION_BANK = [
      {
        id: "P1",
        subject: "Physics",
        chapter: "Electrostatics",
        topic: "Electric Dipole",
        type: "single",
        examLevel: "MAIN",
        difficulty: "Hard",
        question: "An electric dipole of moment p is placed in a uniform electric field E such that p is perpendicular to E. What is the net force on the dipole?",
        options: ["pE", "2pE", "Zero", "pE / 2"],
        answer: 2
      },
      {
        id: "C1",
        subject: "Chemistry",
        chapter: "Chemical Bonding",
        topic: "Hybridization",
        type: "single",
        examLevel: "BOTH",
        difficulty: "Medium",
        question: "What is the hybridization of the central xenon atom in XeF4?",
        options: ["sp3", "sp3d", "sp3d2", "dsp2"],
        answer: 2
      },
      {
        id: "M1",
        subject: "Mathematics",
        chapter: "Coordinate Geometry",
        topic: "Straight Lines",
        type: "numerical",
        examLevel: "ADVANCED",
        difficulty: "Hard",
        question: "Find the distance between the parallel lines 3x + 4y - 10 = 0 and 3x + 4y + 15 = 0.",
        answer: 5,
        tolerance: 0.05
      }
    ];

    const PCM_CHAPTERS = {
      Physics: ["Units & Measurements", "Kinematics", "Laws of Motion", "Work, Energy & Power", "Rotational Motion", "Gravitation", "Properties of Solids & Liquids", "Thermodynamics", "Kinetic Theory", "Oscillations & Waves", "Electrostatics", "Current Electricity", "Magnetic Effects", "Electromagnetic Induction", "Optics & Modern Physics"],
      Chemistry: ["Mole Concept", "Atomic Structure", "Chemical Bonding", "Thermodynamics", "Equilibrium", "Redox & Electrochemistry", "Chemical Kinetics", "p-Block Elements", "d & f Block", "Coordination Compounds", "General Organic Chemistry", "Hydrocarbons", "Aldehydes & Ketones", "Biomolecules"],
      Mathematics: ["Sets & Functions", "Quadratic Equations", "Sequences & Series", "Trigonometry", "Straight Lines", "Conic Sections", "Limits & Continuity", "Differentiation", "Integration", "Differential Equations", "Vectors & 3D", "Probability"]
    };

    const COLLEGES = [
      { name: "IIT Bombay", type: "IIT", branch: "CSE / EE" 
