# Calculator--Ind
```html
<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CalcHub — Calculator & Utility Dashboard</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
            mono: ['JetBrains Mono', 'Fira Code', 'monospace'],
          },
          colors: {
            brand: {
              50: '#eef2ff',
              100: '#e0e7ff',
              500: '#6366f1',
              600: '#4f46e5',
              700: '#4338ca',
            }
          }
        }
      }
    };
  </script>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css" />
  <style>
    /* Custom scrollbar for history & notes */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(100, 116, 139, 0.35);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(100, 116, 139, 0.55);
    }
    .calc-btn {
      transition: transform 0.08s ease, background-color 0.15s ease, box-shadow 0.15s ease;
    }
    .calc-btn:active {
      transform: scale(0.95);
    }
    .tab-panel {
      animation: fadeIn 0.2s ease-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100 font-sans antialiased min-h-screen transition-colors duration-200 overflow-x-hidden">

  <!-- Toast Notification Container -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 pointer-events-none opacity-0 translate-y-3 transition-all duration-200">
    <div class="flex items-center gap-2.5 px-4 py-2.5 rounded-xl bg-slate-900 text-white dark:bg-white dark:text-slate-900 shadow-xl text-sm font-medium">
      <i id="toast-icon" class="fa-solid fa-check-circle text-emerald-400 dark:text-emerald-600"></i>
      <span id="toast-msg">Copied to clipboard</span>
    </div>
  </div>

  <!-- Main App Shell -->
  <div class="flex flex-col md:flex-row min-h-screen">

    <!-- Sidebar Navigation (Desktop) / Top Header (Mobile) -->
    <aside class="w-full md:w-64 lg:w-72 bg-white dark:bg-slate-900 border-b md:border-b-0 md:border-r border-slate-200 dark:border-slate-800 flex flex-col shrink-0 z-20">
      <!-- Brand Header -->
      <div class="p-4 md:p-5 flex items-center justify-between border-b border-slate-100 dark:border-slate-800">
        <div class="flex items-center gap-3">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-violet-600 flex items-center justify-center text-white shadow-md shadow-indigo-500/20">
            <i class="fa-solid fa-calculator text-base"></i>
          </div>
          <div>
            <h1 class="font-bold text-base tracking-tight leading-none">CalcHub</h1>
            <p class="text-[11px] text-slate-500 dark:text-slate-400 mt-0.5">Utility Dashboard</p>
          </div>
        </div>
        <!-- Theme Toggle Button -->
        <button id="theme-toggle" type="button" aria-label="Toggle dark mode"
          class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 transition-colors">
          <i id="theme-icon" class="fa-solid fa-sun text-sm"></i>
        </button>
      </div>

      <!-- Navigation Tabs -->
      <nav class="p-2 md:p-3 flex md:flex-col gap-1.5 overflow-x-auto md:overflow-x-visible no-scrollbar">
        <button data-tab="calculator" class="nav-btn active flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all bg-indigo-50 text-indigo-600 dark:bg-indigo-500/15 dark:text-indigo-400">
          <i class="fa-solid fa-square-root-variable w-5 text-center"></i>
          <span>Calculator</span>
        </button>
        <button data-tab="converter" class="nav-btn flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800/80">
          <i class="fa-solid fa-right-left w-5 text-center"></i>
          <span>Unit Converter</span>
        </button>
        <button data-tab="finance" class="nav-btn flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800/80">
          <i class="fa-solid fa-percent w-5 text-center"></i>
          <span>% &amp; Finance</span>
        </button>
        <button data-tab="notes" class="nav-btn flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800/80">
          <i class="fa-solid fa-note-sticky w-5 text-center"></i>
          <span>Quick Notes</span>
          <span id="notes-badge" class="ml-auto hidden md:inline-flex items-center justify-center px-2 py-0.5 text-[11px] font-semibold rounded-full bg-slate-200 dark:bg-slate-700 text-slate-600 dark:text-slate-300">0</span>
        </button>
      </nav>

      <!-- Sidebar Footer / Keyboard Shortcut Hint -->
      <div class="hidden md:block mt-auto p-4 border-t border-slate-100 dark:border-slate-800">
        <div class="p-3 rounded-xl bg-slate-50 dark:bg-slate-800/50 border border-slate-200/70 dark:border-slate-700/50 text-xs text-slate-500 dark:text-slate-400 space-y-1.5">
          <div class="font-semibold text-slate-700 dark:text-slate-300 flex items-center gap-1.5">
            <i class="fa-regular fa-keyboard"></i> Shortcuts
          </div>
          <div class="flex justify-between"><span>Calculate</span><kbd class="font-mono px-1.5 py-0.5 rounded bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">Enter</kbd></div>
          <div class="flex justify-between"><span>Clear All</span><kbd class="font-mono px-1.5 py-0.5 rounded bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">Esc</kbd></div>
          <div class="flex justify-between"><span>Backspace</span><kbd class="font-mono px-1.5 py-0.5 rounded bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700">⌫</kbd></div>
        </div>
      </div>
    </aside>

    <!-- Main Workspace Area -->
    <main class="flex-1 p-4 sm:p-6 lg:p-8 max-w-6xl w-full mx-auto">

      <!-- ===================================== -->
      <!-- 1. STANDARD / SCIENTIFIC CALCULATOR   -->
      <!-- ===================================== -->
      <section id="tab-calculator" class="tab-panel">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold tracking-tight">Calculator</h2>
            <p class="text-sm text-slate-500 dark:text-slate-400">Standard &amp; scientific modes with keyboard support and memory.</p>
          </div>
          <!-- Mode Toggle -->
          <div class="inline-flex p-1 rounded-xl bg-slate-200/80 dark:bg-slate-800 self-start">
            <button id="mode-std" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-white dark:bg-slate-900 text-slate-900 dark:text-white shadow-sm">Standard</button>
            <button id="mode-sci" class="px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white">Scientific</button>
          </div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5">
          <!-- Calculator Card -->
          <div class="lg:col-span-8 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-4 sm:p-5 flex flex-col">
            <!-- Display Screen -->
            <div class="relative rounded-2xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 p-4 sm:p-5 mb-4">
              <div class="flex items-center justify-between gap-2 mb-1">
                <div class="flex items-center gap-2">
                  <span id="mem-indicator" class="hidden px-2 py-0.5 rounded-md bg-indigo-100 dark:bg-indigo-500/20 text-indigo-700 dark:text-indigo-300 text-[11px] font-mono font-semibold">M: 0</span>
                  <span id="angle-indicator" class="hidden px-2 py-0.5 rounded-md bg-slate-200 dark:bg-slate-800 text-slate-600 dark:text-slate-300 text-[11px] font-mono font-semibold cursor-pointer" title="Click to toggle DEG / RAD">DEG</span>
                </div>
                <button id="calc-copy-btn" type="button" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg text-xs font-medium text-slate-500 hover:text-slate-800 dark:text-slate-400 dark:hover:text-white hover:bg-slate-200/70 dark:hover:bg-slate-800 transition-colors">
                  <i class="fa-regular fa-copy"></i> Copy
                </button>
              </div>
              <div id="calc-expression" class="font-mono text-right text-sm sm:text-base text-slate-500 dark:text-slate-400 min-h-[24px] break-all"></div>
              <div id="calc-display" class="font-mono text-right text-3xl sm:text-4xl font-semibold tracking-tight text-slate-900 dark:text-white overflow-x-auto whitespace-nowrap py-1">0</div>
            </div>

            <!-- Memory Row -->
            <div class="grid grid-cols-5 gap-2 mb-2.5">
              <button data-mem="MC" class="calc-btn py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800/80 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300">MC</button>
              <button data-mem="MR" class="calc-btn py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800/80 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300">MR</button>
              <button data-mem="M+" class="calc-btn py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800/80 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300">M+</button>
              <button data-mem="M-" class="calc-btn py-2 rounded-xl text-xs font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800/80 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300">M-</button>
              <button id="send-to-note-btn" class="calc-btn py-2 rounded-xl text-xs font-semibold bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/15 dark:hover:bg-indigo-500/25 text-indigo-600 dark:text-indigo-400" title="Save current result to Quick Notes">
                <i class="fa-solid fa-plus mr-1"></i>Note
              </button>
            </div>

            <!-- Scientific Buttons Row (hidden in Standard mode) -->
            <div id="sci-panel" class="hidden grid grid-cols-5 gap-2 mb-2.5">
              <button data-sci="sin(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">sin</button>
              <button data-sci="cos(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">cos</button>
              <button data-sci="tan(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">tan</button>
              <button data-sci="log(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">log</button>
              <button data-sci="ln(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">ln</button>
              <button data-sci="sqrt(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">√x</button>
              <button data-sci="^" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">xʸ</button>
              <button data-sci="(" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">(</button>
              <button data-sci=")" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">)</button>
              <button data-sci="π" class="calc-btn py-2.5 rounded-xl text-xs sm:text-sm font-mono font-medium bg-violet-50 hover:bg-violet-100 dark:bg-violet-500/15 dark:hover:bg-violet-500/25 text-violet-700 dark:text-violet-300">π</button>
            </div>

            <!-- Main Keypad -->
            <div class="grid grid-cols-4 gap-2.5">
              <button data-action="clear" class="calc-btn py-3.5 sm:py-4 rounded-xl text-sm sm:text-base font-semibold bg-rose-50 hover:bg-rose-100 dark:bg-rose-500/15 dark:hover:bg-rose-500/25 text-rose-600 dark:text-rose-400">AC</button>
              <button data-action="backspace" class="calc-btn py-3.5 sm:py-4 rounded-xl text-sm sm:text-base font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200"><i class="fa-solid fa-delete-left"></i></button>
              <button data-val="%" class="calc-btn py-3.5 sm:py-4 rounded-xl text-sm sm:text-base font-semibold bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200">%</button>
              <button data-val="/" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/20 dark:hover:bg-indigo-500/30 text-indigo-600 dark:text-indigo-400">÷</button>

              <button data-val="7" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">7</button>
              <button data-val="8" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">8</button>
              <button data-val="9" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">9</button>
              <button data-val="*" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/20 dark:hover:bg-indigo-500/30 text-indigo-600 dark:text-indigo-400">×</button>

              <button data-val="4" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">4</button>
              <button data-val="5" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">5</button>
              <button data-val="6" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">6</button>
              <button data-val="-" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/20 dark:hover:bg-indigo-500/30 text-indigo-600 dark:text-indigo-400">−</button>

              <button data-val="1" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">1</button>
              <button data-val="2" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">2</button>
              <button data-val="3" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">3</button>
              <button data-val="+" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/20 dark:hover:bg-indigo-500/30 text-indigo-600 dark:text-indigo-400">+</button>

              <button data-action="negate" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">±</button>
              <button data-val="0" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">0</button>
              <button data-val="." class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-slate-50 hover:bg-slate-100 dark:bg-slate-800/60 dark:hover:bg-slate-800 border border-slate-200/70 dark:border-slate-700/60">.</button>
              <button data-action="equals" class="calc-btn py-3.5 sm:py-4 rounded-xl text-lg font-semibold bg-indigo-600 hover:bg-indigo-700 text-white shadow-md shadow-indigo-600/25">=</button>
            </div>
          </div>

          <!-- Calculation History Panel -->
          <div class="lg:col-span-4 bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-4 sm:p-5 flex flex-col max-h-[540px]">
            <div class="flex items-center justify-between mb-3 pb-2.5 border-b border-slate-100 dark:border-slate-800">
              <h3 class="font-semibold text-sm flex items-center gap-2">
                <i class="fa-solid fa-clock-rotate-left text-indigo-500"></i> History Log
              </h3>
              <button id="clear-history-btn" class="text-xs font-medium text-rose-500 hover:text-rose-600 dark:text-rose-400 transition-colors">
                Clear
              </button>
            </div>
            <div id="history-list" class="flex-1 overflow-y-auto space-y-2 pr-1">
              <!-- Populated by JS -->
            </div>
          </div>
        </div>
      </section>

      <!-- ===================================== -->
      <!-- 2. UNIT CONVERTER                     -->
      <!-- ===================================== -->
      <section id="tab-converter" class="tab-panel hidden">
        <div class="mb-5">
          <h2 class="text-xl sm:text-2xl font-bold tracking-tight">Unit Converter</h2>
          <p class="text-sm text-slate-500 dark:text-slate-400">Fast, accurate conversions across length, weight, temperature, data, and area.</p>
        </div>

        <!-- Category Pills -->
        <div id="conv-categories" class="flex flex-wrap gap-2 mb-5">
          <button data-cat="length" class="conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-indigo-600 text-white shadow-sm">
            <i class="fa-solid fa-ruler mr-1.5"></i>Length
          </button>
          <button data-cat="weight" class="conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800">
            <i class="fa-solid fa-weight-hanging mr-1.5"></i>Weight
          </button>
          <button data-cat="temperature" class="conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800">
            <i class="fa-solid fa-temperature-half mr-1.5"></i>Temperature
          </button>
          <button data-cat="data" class="conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800">
            <i class="fa-solid fa-hard-drive mr-1.5"></i>Data
          </button>
          <button data-cat="area" class="conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800">
            <i class="fa-solid fa-vector-square mr-1.5"></i>Area
          </button>
        </div>

        <!-- Converter Card -->
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-5 sm:p-6">
          <div class="grid grid-cols-1 md:grid-cols-11 gap-4 items-end">
            <!-- From -->
            <div class="md:col-span-5 space-y-2">
              <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">From</label>
              <input id="conv-input" type="number" step="any" value="1"
                class="w-full px-4 py-3 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-lg font-semibold focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <select id="conv-from"
                class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
            </div>

            <!-- Swap Button -->
            <div class="md:col-span-1 flex justify-center md:pb-1">
              <button id="conv-swap" type="button" aria-label="Swap units"
                class="w-11 h-11 rounded-xl bg-indigo-50 hover:bg-indigo-100 dark:bg-indigo-500/15 dark:hover:bg-indigo-500/25 text-indigo-600 dark:text-indigo-400 flex items-center justify-center transition-transform active:scale-90">
                <i class="fa-solid fa-arrow-right-arrow-left md:rotate-0 rotate-90"></i>
              </button>
            </div>

            <!-- To -->
            <div class="md:col-span-5 space-y-2">
              <label class="block text-xs font-semibold uppercase tracking-wider text-slate-500 dark:text-slate-400">To</label>
              <div class="relative">
                <input id="conv-output" type="text" readonly
                  class="w-full pl-4 pr-12 py-3 rounded-xl bg-indigo-50/50 dark:bg-indigo-500/10 border border-indigo-200 dark:border-indigo-500/30 font-mono text-lg font-semibold text-indigo-700 dark:text-indigo-300 focus:outline-none" />
                <button id="conv-copy-btn" type="button" title="Copy result"
                  class="absolute right-2.5 top-1/2 -translate-y-1/2 p-2 rounded-lg text-indigo-600 dark:text-indigo-400 hover:bg-indigo-100 dark:hover:bg-indigo-500/20 transition-colors">
                  <i class="fa-regular fa-copy"></i>
                </button>
              </div>
              <select id="conv-to"
                class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm font-medium focus:outline-none focus:ring-2 focus:ring-indigo-500"></select>
            </div>
          </div>

          <div class="mt-5 pt-4 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500 dark:text-slate-400">
            <span id="conv-formula" class="font-mono"></span>
            <span class="flex items-center gap-1.5"><i class="fa-solid fa-bolt text-amber-500"></i> Live conversion</span>
          </div>
        </div>
      </section>

      <!-- ===================================== -->
      <!-- 3. PERCENTAGE & FINANCE CALCULATOR    -->
      <!-- ===================================== -->
      <section id="tab-finance" class="tab-panel hidden">
        <div class="mb-5">
          <h2 class="text-xl sm:text-2xl font-bold tracking-tight">Percentage &amp; Finance</h2>
          <p class="text-sm text-slate-500 dark:text-slate-400">Quick calculators for percentages, discounts, and loan EMIs.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
          <!-- Percentage of X -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-5">
            <h3 class="font-semibold text-sm flex items-center gap-2 mb-4">
              <span class="w-7 h-7 rounded-lg bg-indigo-50 dark:bg-indigo-500/15 text-indigo-600 dark:text-indigo-400 flex items-center justify-center text-xs"><i class="fa-solid fa-percent"></i></span>
              Percentage of a Number
            </h3>
            <div class="flex items-center gap-2 mb-4">
              <input id="pct-p" type="number" step="any" value="18" class="w-24 px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              <span class="text-sm text-slate-500">% of</span>
              <input id="pct-x" type="number" step="any" value="1500" class="flex-1 min-w-0 px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            </div>
            <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800">
              <div>
                <div class="text-[11px] uppercase tracking-wider text-slate-500">Result</div>
                <div id="pct-res" class="font-mono text-xl font-bold text-indigo-600 dark:text-indigo-400">270</div>
              </div>
              <button data-copy-target="pct-res" class="copy-btn p-2 rounded-lg text-slate-500 hover:bg-slate-200 dark:hover:bg-slate-800"><i class="fa-regular fa-copy"></i></button>
            </div>
          </div>

          <!-- % Change -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-5">
            <h3 class="font-semibold text-sm flex items-center gap-2 mb-4">
              <span class="w-7 h-7 rounded-lg bg-emerald-50 dark:bg-emerald-500/15 text-emerald-600 dark:text-emerald-400 flex items-center justify-center text-xs"><i class="fa-solid fa-chart-line"></i></span>
              Percentage Change
            </h3>
            <div class="grid grid-cols-2 gap-3 mb-4">
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">From Value</label>
                <input id="chg-from" type="number" step="any" value="200" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">To Value</label>
                <input id="chg-to" type="number" step="any" value="250" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
            </div>
            <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800">
              <div>
                <div class="text-[11px] uppercase tracking-wider text-slate-500">Change</div>
                <div id="chg-res" class="font-mono text-xl font-bold text-emerald-600 dark:text-emerald-400">+25.00%</div>
              </div>
              <button data-copy-target="chg-res" class="copy-btn p-2 rounded-lg text-slate-500 hover:bg-slate-200 dark:hover:bg-slate-800"><i class="fa-regular fa-copy"></i></button>
            </div>
          </div>

          <!-- Discount Calculator -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-5">
            <h3 class="font-semibold text-sm flex items-center gap-2 mb-4">
              <span class="w-7 h-7 rounded-lg bg-amber-50 dark:bg-amber-500/15 text-amber-600 dark:text-amber-400 flex items-center justify-center text-xs"><i class="fa-solid fa-tag"></i></span>
              Discount Calculator
            </h3>
            <div class="grid grid-cols-2 gap-3 mb-4">
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">Original Price</label>
                <input id="disc-price" type="number" step="any" value="1999" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">Discount (%)</label>
                <input id="disc-pct" type="number" step="any" value="25" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
            </div>
            <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800">
              <div>
                <div class="text-[11px] uppercase tracking-wider text-slate-500">Final Price <span id="disc-saved" class="text-emerald-600 dark:text-emerald-400 ml-1">(Save 499.75)</span></div>
                <div id="disc-res" class="font-mono text-xl font-bold text-slate-900 dark:text-white">1499.25</div>
              </div>
              <button data-copy-target="disc-res" class="copy-btn p-2 rounded-lg text-slate-500 hover:bg-slate-200 dark:hover:bg-slate-800"><i class="fa-regular fa-copy"></i></button>
            </div>
          </div>

          <!-- EMI / Loan Calculator -->
          <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-5">
            <h3 class="font-semibold text-sm flex items-center gap-2 mb-4">
              <span class="w-7 h-7 rounded-lg bg-violet-50 dark:bg-violet-500/15 text-violet-600 dark:text-violet-400 flex items-center justify-center text-xs"><i class="fa-solid fa-landmark"></i></span>
              EMI / Loan Calculator
            </h3>
            <div class="grid grid-cols-3 gap-2.5 mb-4">
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">Principal</label>
                <input id="emi-p" type="number" step="any" value="500000" class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">Rate (%/yr)</label>
                <input id="emi-r" type="number" step="any" value="8.5" class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
              <div>
                <label class="text-[11px] text-slate-500 block mb-1">Months</label>
                <input id="emi-n" type="number" step="1" value="60" class="w-full px-2.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 font-mono text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
              </div>
            </div>
            <div class="flex items-center justify-between p-3.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800">
              <div>
                <div class="text-[11px] uppercase tracking-wider text-slate-500">Monthly EMI <span id="emi-int" class="text-slate-400 ml-1"></span></div>
                <div id="emi-res" class="font-mono text-xl font-bold text-violet-600 dark:text-violet-400">10,258.27</div>
              </div>
              <button data-copy-target="emi-res" class="copy-btn p-2 rounded-lg text-slate-500 hover:bg-slate-200 dark:hover:bg-slate-800"><i class="fa-regular fa-copy"></i></button>
            </div>
          </div>
        </div>
      </section>

      <!-- ===================================== -->
      <!-- 4. QUICK NOTES / SCRATCHPAD           -->
      <!-- ===================================== -->
      <section id="tab-notes" class="tab-panel hidden">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
          <div>
            <h2 class="text-xl sm:text-2xl font-bold tracking-tight">Quick Notes &amp; Scratchpad</h2>
            <p class="text-sm text-slate-500 dark:text-slate-400">Save calculation notes, budgets, or formulas locally in your browser.</p>
          </div>
          <button id="clear-notes-btn" class="self-start px-3.5 py-2 rounded-xl text-xs font-semibold bg-rose-50 hover:bg-rose-100 dark:bg-rose-500/15 dark:hover:bg-rose-500/25 text-rose-600 dark:text-rose-400 transition-colors">
            <i class="fa-regular fa-trash-can mr-1.5"></i>Clear All
          </button>
        </div>

        <!-- Add Note Form -->
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-4 sm:p-5 mb-5">
          <div class="flex flex-col sm:flex-row gap-3">
            <input id="note-title" type="text" placeholder="Title (optional)" class="sm:w-52 px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <input id="note-body" type="text" placeholder="Write a calculation note, e.g., Split dinner 4 ways = ₹645 each" class="flex-1 px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-950 border border-slate-200 dark:border-slate-800 text-sm focus:outline-none focus:ring-2 focus:ring-indigo-500" />
            <button id="add-note-btn" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-700 text-white text-sm font-semibold shadow-sm transition-colors whitespace-nowrap">
              <i class="fa-solid fa-plus mr-1.5"></i>Save Note
            </button>
          </div>
        </div>

        <!-- Notes Grid -->
        <div id="notes-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
          <!-- Populated by JS -->
        </div>
      </section>

    </main>
  </div>

  <script>
    // =========================================================================
    // UTILITIES: Toast & Copy to Clipboard (iFrame safe via execCommand)
    // =========================================================================
    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-msg').textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-3');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-3');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2000);
    }

    function copyText(text) {
      try {
        const ta = document.createElement('textarea');
        ta.value = String(text);
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        showToast('Copied: ' + String(text).slice(0, 28));
      } catch (e) {
        showToast('Copy failed');
      }
    }

    // Safe localStorage wrapper
    const store = {
      get(key, fallback) {
        try {
          const val = localStorage.getItem(key);
          return val ? JSON.parse(val) : fallback;
        } catch { return fallback; }
      },
      set(key, val) {
        try { localStorage.setItem(key, JSON.stringify(val)); } catch {}
      }
    };

    // =========================================================================
    // THEME TOGGLE (Dark / Light)
    // =========================================================================
    const htmlEl = document.documentElement;
    const themeToggle = document.getElementById('theme-toggle');
    const themeIcon = document.getElementById('theme-icon');

    function applyTheme(dark) {
      htmlEl.classList.toggle('dark', dark);
      themeIcon.className = dark ? 'fa-solid fa-sun text-sm text-amber-400' : 'fa-solid fa-moon text-sm text-slate-600';
      store.set('calchub_dark', dark);
    }
    applyTheme(store.get('calchub_dark', true));
    themeToggle.addEventListener('click', () => applyTheme(!htmlEl.classList.contains('dark')));

    // =========================================================================
    // TAB NAVIGATION
    // =========================================================================
    let activeTab = 'calculator';
    const navBtns = document.querySelectorAll('.nav-btn');
    const panels = document.querySelectorAll('.tab-panel');

    navBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const target = btn.dataset.tab;
        activeTab = target;
        navBtns.forEach(b => {
          const isActive = b.dataset.tab === target;
          b.className = isActive
            ? 'nav-btn active flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all bg-indigo-50 text-indigo-600 dark:bg-indigo-500/15 dark:text-indigo-400'
            : 'nav-btn flex items-center gap-3 px-3.5 py-2.5 rounded-xl text-sm font-medium whitespace-nowrap transition-all text-slate-600 hover:bg-slate-100 dark:text-slate-400 dark:hover:bg-slate-800/80';
        });
        panels.forEach(p => p.classList.toggle('hidden', p.id !== 'tab-' + target));
      });
    });

    // =========================================================================
    // 1. CALCULATOR (Standard / Scientific, Memory, History, Keyboard)
    // =========================================================================
    let expr = '';
    let lastResult = '0';
    let justEvaluated = false;
    let memoryVal = store.get('calchub_mem', 0);
    let calcHistory = store.get('calchub_history', []);
    let isDeg = true;

    const displayEl = document.getElementById('calc-display');
    const exprEl = document.getElementById('calc-expression');
    const memIndicator = document.getElementById('mem-indicator');
    const angleIndicator = document.getElementById('angle-indicator');
    const sciPanel = document.getElementById('sci-panel');
    const historyList = document.getElementById('history-list');

    function updateMemUI() {
      if (memoryVal !== 0) {
        memIndicator.textContent = 'M: ' + formatNum(memoryVal);
        memIndicator.classList.remove('hidden');
      } else {
        memIndicator.classList.add('hidden');
      }
      store.set('calchub_mem', memoryVal);
    }

    function formatNum(n) {
      if (!Number.isFinite(n)) return 'Error';
      const rounded = Math.round(n * 1e10) / 1e10;
      return String(rounded);
    }

    function renderDisplay() {
      displayEl.textContent = expr || '0';
    }

    function evaluateExpression(raw) {
      let s = raw
        .replace(/×/g, '*')
        .replace(/÷/g, '/')
        .replace(/−/g, '-')
        .replace(/π/g, 'Math.PI')
        .replace(/\^/g, '**')
        .replace(/sqrt\(/g, 'Math.sqrt(')
        .replace(/log\(/g, 'Math.log10(')
        .replace(/ln\(/g, 'Math.log(');

      const factor = isDeg ? '(Math.PI/180)*' : '';
      s = s
        .replace(/sin\(/g, `Math.sin(${factor}`)
        .replace(/cos\(/g, `Math.cos(${factor}`)
        .replace(/tan\(/g, `Math.tan(${factor}`);

      // Percentage handling: e.g., 50% -> (50/100)
      s = s.replace(/(\d+(\.\d+)?)%/g, '($1/100)');

      // Auto-close unmatched parentheses
      const openCount = (s.match(/\(/g) || []).length;
      const closeCount = (s.match(/\)/g) || []).length;
      if (openCount > closeCount) s += ')'.repeat(openCount - closeCount);

      // Guard against invalid characters
      if (!/^[0-9+\-*/().,\sMathPIsqrtlogsincoant\*]+$/.test(s.replace(/Math\.\w+/g, ''))) {
        throw new Error('Invalid');
      }
      const fn = new Function('"use strict"; return (' + s + ');');
      const res = fn();
      if (typeof res !== 'number' || !Number.isFinite(res)) throw new Error('Math Error');
      return formatNum(res);
    }

    function calculate() {
      if (!expr) return;
      try {
        const res = evaluateExpression(expr);
        exprEl.textContent = expr + ' =';
        calcHistory.unshift({ expr, result: res, time: new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) });
        if (calcHistory.length > 40) calcHistory.pop();
        store.set('calchub_history', calcHistory);
        renderHistory();
        expr = res;
        lastResult = res;
        justEvaluated = true;
        renderDisplay();
      } catch {
        displayEl.textContent = 'Error';
        justEvaluated = true;
      }
    }

    function renderHistory() {
      if (!calcHistory.length) {
        historyList.innerHTML = `<div class="text-center text-xs text-slate-400 dark:text-slate-500 py-10"><i class="fa-regular fa-clock text-xl mb-2 block opacity-50"></i>No calculations yet</div>`;
        return;
      }
      historyList.innerHTML = calcHistory.map((item, idx) => `
        <button data-hist-idx="${idx}" class="w-full text-right p-2.5 rounded-xl bg-slate-50 hover:bg-indigo-50/70 dark:bg-slate-950/60 dark:hover:bg-indigo-500/10 border border-slate-200/70 dark:border-slate-800 transition-colors group">
          <div class="flex items-center justify-between text-[10px] text-slate-400 mb-0.5">
            <span>${item.time}</span>
            <span class="opacity-0 group-hover:opacity-100 text-indigo-500">Reuse</span>
          </div>
          <div class="font-mono text-xs text-slate-500 dark:text-slate-400 truncate">${item.expr} =</div>
          <div class="font-mono text-sm font-semibold text-slate-900 dark:text-white truncate">${item.result}</div>
        </button>
      `).join('');

      historyList.querySelectorAll('button[data-hist-idx]').forEach(btn => {
        btn.addEventListener('click', () => {
          const item = calcHistory[Number(btn.dataset.histIdx)];
          expr = item.result;
          lastResult = item.result;
          exprEl.textContent = item.expr + ' =';
          justEvaluated = false;
          renderDisplay();
        });
      });
    }

    // Mode switch
    document.getElementById('mode-std').addEventListener('click', (e) => {
      sciPanel.classList.add('hidden');
      angleIndicator.classList.add('hidden');
      e.target.className = 'px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-white dark:bg-slate-900 text-slate-900 dark:text-white shadow-sm';
      document.getElementById('mode-sci').className = 'px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white';
    });
    document.getElementById('mode-sci').addEventListener('click', (e) => {
      sciPanel.classList.remove('hidden');
      angleIndicator.classList.remove('hidden');
      e.target.className = 'px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all bg-white dark:bg-slate-900 text-slate-900 dark:text-white shadow-sm';
      document.getElementById('mode-std').className = 'px-3.5 py-1.5 rounded-lg text-xs font-semibold transition-all text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-white';
    });

    angleIndicator.addEventListener('click', () => {
      isDeg = !isDeg;
      angleIndicator.textContent = isDeg ? 'DEG' : 'RAD';
    });

    // Keypad clicks
    document.querySelectorAll('[data-val]').forEach(btn => {
      btn.addEventListener('click', () => {
        const val = btn.dataset.val;
        const isOp = ['+', '-', '*', '/', '%'].includes(val);
        if (justEvaluated && !isOp) expr = '';
        justEvaluated = false;
        expr += val;
        renderDisplay();
      });
    });

    document.querySelectorAll('[data-sci]').forEach(btn => {
      btn.addEventListener('click', () => {
        if (justEvaluated) expr = '';
        justEvaluated = false;
        expr += btn.dataset.sci;
        renderDisplay();
      });
    });

    document.querySelectorAll('[data-action]').forEach(btn => {
      btn.addEventListener('click', () => {
        const action = btn.dataset.action;
        if (action === 'clear') {
          expr = '';
          exprEl.textContent = '';
          justEvaluated = false;
          renderDisplay();
        } else if (action === 'backspace') {
          expr = expr.slice(0, -1);
          justEvaluated = false;
          renderDisplay();
        } else if (action === 'negate') {
          if (expr && !isNaN(Number(expr))) {
            expr = String(-Number(expr));
            renderDisplay();
          }
        } else if (action === 'equals') {
          calculate();
        }
      });
    });

    // Memory buttons
    document.querySelectorAll('[data-mem]').forEach(btn => {
      btn.addEventListener('click', () => {
        const current = parseFloat(displayEl.textContent) || 0;
        const m = btn.dataset.mem;
        if (m === 'MC') { memoryVal = 0; showToast('Memory cleared'); }
        else if (m === 'MR') { expr = String(memoryVal); justEvaluated = false; renderDisplay(); }
        else if (m === 'M+') { memoryVal += current; showToast('Added to memory'); }
        else if (m === 'M-') { memoryVal -= current; showToast('Subtracted from memory'); }
        updateMemUI();
      });
    });

    document.getElementById('calc-copy-btn').addEventListener('click', () => copyText(displayEl.textContent));
    document.getElementById('clear-history-btn').addEventListener('click', () => {
      calcHistory = [];
      store.set('calchub_history', calcHistory);
      renderHistory();
      showToast('History cleared');
    });

    document.getElementById('send-to-note-btn').addEventListener('click', () => {
      const val = displayEl.textContent;
      if (!val || val === 'Error') return;
      notes.unshift({
        id: Date.now(),
        title: 'Calculation',
        body: (exprEl.textContent ? exprEl.textContent + ' ' : '') + val,
        time: new Date().toLocaleDateString()
      });
      store.set('calchub_notes', notes);
      renderNotes();
      showToast('Saved to Quick Notes');
    });

    // Keyboard support (only when Calculator tab is active and not typing in an input)
    window.addEventListener('keydown', (e) => {
      if (activeTab !== 'calculator') return;
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement.tagName)) return;
      if (/^[0-9+\-*/().%]$/.test(e.key)) {
        const isOp = ['+', '-', '*', '/', '%'].includes(e.key);
        if (justEvaluated && !isOp) expr = '';
        justEvaluated = false;
        expr += e.key;
        renderDisplay();
      } else if (e.key === 'Enter' || e.key === '=') {
        e.preventDefault();
        calculate();
      } else if (e.key === 'Backspace') {
        expr = expr.slice(0, -1);
        renderDisplay();
      } else if (e.key === 'Escape') {
        expr = '';
        exprEl.textContent = '';
        renderDisplay();
      }
    });

    updateMemUI();
    renderHistory();

    // =========================================================================
    // 2. UNIT CONVERTER
    // =========================================================================
    const UNITS = {
      length: {
        base: 'm',
        items: {
          m: { name: 'Meter (m)', factor: 1 },
          km: { name: 'Kilometer (km)', factor: 1000 },
          cm: { name: 'Centimeter (cm)', factor: 0.01 },
          mm: { name: 'Millimeter (mm)', factor: 0.001 },
          mi: { name: 'Mile (mi)', factor: 1609.344 },
          yd: { name: 'Yard (yd)', factor: 0.9144 },
          ft: { name: 'Foot (ft)', factor: 0.3048 },
          in: { name: 'Inch (in)', factor: 0.0254 }
        }
      },
      weight: {
        base: 'kg',
        items: {
          kg: { name: 'Kilogram (kg)', factor: 1 },
          g: { name: 'Gram (g)', factor: 0.001 },
          mg: { name: 'Milligram (mg)', factor: 1e-6 },
          lb: { name: 'Pound (lb)', factor: 0.45359237 },
          oz: { name: 'Ounce (oz)', factor: 0.028349523125 },
          t: { name: 'Metric Ton (t)', factor: 1000 }
        }
      },
      temperature: {
        items: {
          c: { name: 'Celsius (°C)' },
          f: { name: 'Fahrenheit (°F)' },
          k: { name: 'Kelvin (K)' }
        }
      },
      data: {
        base: 'B',
        items: {
          B: { name: 'Byte (B)', factor: 1 },
          KB: { name: 'Kilobyte (KB)', factor: 1024 },
          MB: { name: 'Megabyte (MB)', factor: 1024 ** 2 },
          GB: { name: 'Gigabyte (GB)', factor: 1024 ** 3 },
          TB: { name: 'Terabyte (TB)', factor: 1024 ** 4 }
        }
      },
      area: {
        base: 'sqm',
        items: {
          sqm: { name: 'Square Meter (m²)', factor: 1 },
          sqkm: { name: 'Square Km (km²)', factor: 1e6 },
          sqft: { name: 'Square Foot (ft²)', factor: 0.092903 },
          acre: { name: 'Acre', factor: 4046.8564224 },
          ha: { name: 'Hectare (ha)', factor: 10000 }
        }
      }
    };

    let convCat = 'length';
    const convInput = document.getElementById('conv-input');
    const convOutput = document.getElementById('conv-output');
    const convFrom = document.getElementById('conv-from');
    const convTo = document.getElementById('conv-to');
    const convFormula = document.getElementById('conv-formula');

    function populateUnits(cat) {
      convCat = cat;
      const keys = Object.keys(UNITS[cat].items);
      const opts = keys.map(k => `<option value="${k}">${UNITS[cat].items[k].name}</option>`).join('');
      convFrom.innerHTML = opts;
      convTo.innerHTML = opts;
      if (keys.length > 1) convTo.value = keys[1];
      runConversion();
    }

    function runConversion() {
      const val = parseFloat(convInput.value);
      if (isNaN(val)) {
        convOutput.value = '';
        convFormula.textContent = '';
        return;
      }
      const from = convFrom.value;
      const to = convTo.value;
      let res = 0;

      if (convCat === 'temperature') {
        let c = val;
        if (from === 'f') c = (val - 32) * (5 / 9);
        else if (from === 'k') c = val - 273.15;
        if (to === 'c') res = c;
        else if (to === 'f') res = c * (9 / 5) + 32;
        else if (to === 'k') res = c + 273.15;
      } else {
        const f1 = UNITS[convCat].items[from].factor;
        const f2 = UNITS[convCat].items[to].factor;
        res = (val * f1) / f2;
      }

      const formatted = Math.abs(res) < 1e-6 && res !== 0 ? res.toExponential(4) : String(Math.round(res * 1e6) / 1e6);
      convOutput.value = formatted;
      convFormula.textContent = `${val} ${from} = ${formatted} ${to}`;
    }

    document.querySelectorAll('.conv-cat-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.conv-cat-btn').forEach(b => {
          b.className = 'conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 text-slate-600 dark:text-slate-300 hover:bg-slate-50 dark:hover:bg-slate-800';
        });
        btn.className = 'conv-cat-btn px-4 py-2 rounded-xl text-sm font-medium transition-all bg-indigo-600 text-white shadow-sm';
        populateUnits(btn.dataset.cat);
      });
    });

    convInput.addEventListener('input', runConversion);
    convFrom.addEventListener('change', runConversion);
    convTo.addEventListener('change', runConversion);
    document.getElementById('conv-swap').addEventListener('click', () => {
      const tmp = convFrom.value;
      convFrom.value = convTo.value;
      convTo.value = tmp;
      runConversion();
    });
    document.getElementById('conv-copy-btn').addEventListener('click', () => copyText(convOutput.value));
    populateUnits('length');

    // =========================================================================
    // 3. PERCENTAGE & FINANCE CALCULATORS
    // =========================================================================
    function updateFinance() {
      // % of X
      const p = parseFloat(document.getElementById('pct-p').value) || 0;
      const x = parseFloat(document.getElementById('pct-x').value) || 0;
      document.getElementById('pct-res').textContent = (Math.round((p / 100) * x * 10000) / 10000).toLocaleString();

      // % Change
      const f = parseFloat(document.getElementById('chg-from').value);
      const t = parseFloat(document.getElementById('chg-to').value);
      const chgEl = document.getElementById('chg-res');
      if (!isNaN(f) && !isNaN(t) && f !== 0) {
        const diff = ((t - f) / Math.abs(f)) * 100;
        chgEl.textContent = (diff >= 0 ? '+' : '') + diff.toFixed(2) + '%';
        chgEl.className = 'font-mono text-xl font-bold ' + (diff >= 0 ? 'text-emerald-600 dark:text-emerald-400' : 'text-rose-600 dark:text-rose-400');
      } else {
        chgEl.textContent = '—';
      }

      // Discount
      const price = parseFloat(document.getElementById('disc-price').value) || 0;
      const disc = parseFloat(document.getElementById('disc-pct').value) || 0;
      const saved = price * (disc / 100);
      document.getElementById('disc-saved').textContent = `(Save ${saved.toFixed(2)})`;
      document.getElementById('disc-res').textContent = (price - saved).toFixed(2);

      // EMI
      const P = parseFloat(document.getElementById('emi-p').value) || 0;
      const R = (parseFloat(document.getElementById('emi-r').value) || 0) / 12 / 100;
      const N = parseInt(document.getElementById('emi-n').value, 10) || 1;
      let emi = 0;
      if (R === 0) emi = P / N;
      else emi = (P * R * Math.pow(1 + R, N)) / (Math.pow(1 + R, N) - 1);
      const totalInt = emi * N - P;
      document.getElementById('emi-res').textContent = emi.toLocaleString(undefined, { minimumFractionDigits: 2, maximumFractionDigits: 2 });
      document.getElementById('emi-int').textContent = `(Total Int: ${Math.max(0, totalInt).toLocaleString(undefined, { maximumFractionDigits: 0 })})`;
    }

    ['pct-p', 'pct-x', 'chg-from', 'chg-to', 'disc-price', 'disc-pct', 'emi-p', 'emi-r', 'emi-n'].forEach(id => {
      document.getElementById(id).addEventListener('input', updateFinance);
    });
    document.querySelectorAll('.copy-btn').forEach(btn => {
      btn.addEventListener('click', () => copyText(document.getElementById(btn.dataset.copyTarget).textContent));
    });
    updateFinance();

    // =========================================================================
    // 4. QUICK NOTES / SCRATCHPAD
    // =========================================================================
    let notes = store.get('calchub_notes', [
      { id: 1, title: 'Sample Budget', body: 'Rent 12000 + Food 4500 + Internet 799 = 17299', time: 'Today' }
    ]);

    const notesGrid = document.getElementById('notes-grid');
    const notesBadge = document.getElementById('notes-badge');

    function renderNotes() {
      notesBadge.textContent = notes.length;
      if (!notes.length) {
        notesGrid.innerHTML = `<div class="col-span-full text-center py-12 bg-white dark:bg-slate-900 rounded-2xl border border-dashed border-slate-300 dark:border-slate-700 text-sm text-slate-400">No notes yet. Save a calculation note above or click <strong>+ Note</strong> in the calculator.</div>`;
        return;
      }
      notesGrid.innerHTML = notes.map(n => `
        <div class="bg-white dark:bg-slate-900 rounded-2xl border border-slate-200 dark:border-slate-800 shadow-sm p-4 flex flex-col justify-between gap-3">
          <div>
            <div class="flex items-start justify-between gap-2 mb-1">
              <h4 class="font-semibold text-sm text-slate-900 dark:text-white truncate">${n.title || 'Untitled Note'}</h4>
              <span class="text-[11px] text-slate-400 shrink-0">${n.time}</span>
            </div>
            <p class="text-sm text-slate-600 dark:text-slate-300 font-mono break-words">${n.body}</p>
          </div>
          <div class="flex items-center justify-end gap-1 pt-2 border-t border-slate-100 dark:border-slate-800">
            <button data-note-copy="${n.id}" class="p-1.5 rounded-lg text-xs text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800" title="Copy"><i class="fa-regular fa-copy"></i></button>
            <button data-note-del="${n.id}" class="p-1.5 rounded-lg text-xs text-rose-500 hover:bg-rose-50 dark:hover:bg-rose-500/15" title="Delete"><i class="fa-regular fa-trash-can"></i></button>
          </div>
        </div>
      `).join('');

      notesGrid.querySelectorAll('[data-note-copy]').forEach(b => {
        b.addEventListener('click', () => {
          const item = notes.find(n => n.id === Number(b.dataset.noteCopy));
          if (item) copyText(item.body);
        });
      });
      notesGrid.querySelectorAll('[data-note-del]').forEach(b => {
        b.addEventListener('click', () => {
          notes = notes.filter(n => n.id !== Number(b.dataset.noteDel));
          store.set('calchub_notes', notes);
          renderNotes();
          showToast('Note deleted');
        });
      });
    }

    document.getElementById('add-note-btn').addEventListener('click', () => {
      const titleEl = document.getElementById('note-title');
      const bodyEl = document.getElementById('note-body');
      const body = bodyEl.value.trim();
      if (!body) {
        showToast('Write a note first');
        return;
      }
      notes.unshift({
        id: Date.now(),
        title: titleEl.value.trim() || 'Note',
        body,
        time: new Date().toLocaleDateString()
      });
      store.set('calchub_notes', notes);
      titleEl.value = '';
      bodyEl.value = '';
      renderNotes();
      showToast('Note saved');
    });

    document.getElementById('clear-notes-btn').addEventListener('click', () => {
      notes = [];
      store.set('calchub_notes', notes);
      renderNotes();
      showToast('All notes cleared');
    });

    renderNotes();
  </script>
</body>
</html>
```