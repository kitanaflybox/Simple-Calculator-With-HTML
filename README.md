# Simple-Calculator-With-HTML
Calculator in HTML with Some Movie Player
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Turtle Calculator</title>
  <!-- Load Tailwind CSS for responsive layout and modern styling -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Load Inter font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
  <style>
    /* Base typography and smooth button interactions */
    body {
      font-family: 'Inter', sans-serif;
    }
    .calc-btn {
      transition: transform 0.08s ease, background-color 0.15s ease, box-shadow 0.15s ease;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }
    .calc-btn:active {
      transform: scale(0.94);
    }
    /* Custom scrollbar for long expressions inside the display */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="min-h-screen w-full bg-gradient-to-br from-emerald-50 via-teal-50 to-green-100 flex items-center justify-center p-4">

  <!-- Main Calculator Card -->
  <main class="w-full max-w-xs sm:max-w-sm bg-white/90 backdrop-blur-md rounded-3xl shadow-2xl border border-emerald-200/80 p-5 sm:p-6">

    <!-- Header with Turtle Icon -->
    <header class="flex items-center justify-between mb-4">
      <div class="flex items-center gap-2.5">
        <div class="w-11 h-11 rounded-2xl bg-emerald-100 border border-emerald-200 flex items-center justify-center shadow-sm text-2xl" aria-hidden="true">
          🐢
        </div>
        <div>
          <h1 class="text-base font-bold text-emerald-950 leading-tight">Turtle Calc</h1>
          <p class="text-xs font-medium text-emerald-600/90">Slow &amp; steady math</p>
        </div>
      </div>
      <!-- Keyboard indicator badge -->
      <span class="text-[11px] font-semibold uppercase tracking-wide px-2.5 py-1 rounded-full bg-emerald-50 text-emerald-700 border border-emerald-200">
        KB Ready
      </span>
    </header>

    <!-- Display Screen -->
    <section class="w-full bg-emerald-950 rounded-2xl p-4 mb-5 shadow-inner border border-emerald-900">
      <!-- Previous expression / active operator line -->
      <div
        id="expression-display"
        class="text-right text-emerald-300/80 text-sm font-medium h-5 overflow-x-auto no-scrollbar whitespace-nowrap"
        aria-live="polite"
      ></div>
      <!-- Main current value line -->
      <div
        id="main-display"
        class="text-right text-white text-3xl sm:text-4xl font-semibold tracking-tight mt-1 overflow-x-auto no-scrollbar whitespace-nowrap"
        aria-live="polite"
      >0</div>
    </section>

    <!-- Keypad Grid -->
    <section class="grid grid-cols-4 gap-2.5 sm:gap-3" role="group" aria-label="Calculator keypad">
      <!-- Row 1: Clear, Backspace, Decimal/Operator layout -->
      <button
        type="button"
        data-action="clear"
        class="calc-btn col-span-2 h-14 rounded-2xl bg-rose-50 hover:bg-rose-100 text-rose-700 font-semibold text-lg border border-rose-200/70 shadow-sm cursor-pointer"
        aria-label="Clear all"
      >C</button>
      <button
        type="button"
        data-action="backspace"
        class="calc-btn h-14 rounded-2xl bg-emerald-50 hover:bg-emerald-100 text-emerald-800 font-semibold text-xl border border-emerald-200/70 shadow-sm cursor-pointer"
        aria-label="Backspace"
      >⌫</button>
      <button
        type="button"
        data-operator="÷"
        class="calc-btn h-14 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-2xl shadow-sm cursor-pointer"
        aria-label="Divide"
      >÷</button>

      <!-- Row 2: 7 8 9 × -->
      <button type="button" data-number="7" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">7</button>
      <button type="button" data-number="8" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">8</button>
      <button type="button" data-number="9" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">9</button>
      <button
        type="button"
        data-operator="×"
        class="calc-btn h-14 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-2xl shadow-sm cursor-pointer"
        aria-label="Multiply"
      >×</button>

      <!-- Row 3: 4 5 6 - -->
      <button type="button" data-number="4" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">4</button>
      <button type="button" data-number="5" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">5</button>
      <button type="button" data-number="6" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">6</button>
      <button
        type="button"
        data-operator="-"
        class="calc-btn h-14 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-2xl shadow-sm cursor-pointer"
        aria-label="Subtract"
      >−</button>

      <!-- Row 4: 1 2 3 + -->
      <button type="button" data-number="1" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">1</button>
      <button type="button" data-number="2" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">2</button>
      <button type="button" data-number="3" class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">3</button>
      <button
        type="button"
        data-operator="+"
        class="calc-btn h-14 rounded-2xl bg-emerald-600 hover:bg-emerald-500 text-white font-semibold text-2xl shadow-sm cursor-pointer"
        aria-label="Add"
      >+</button>

      <!-- Row 5: 0 . = -->
      <button type="button" data-number="0" class="calc-btn col-span-2 h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-xl border border-slate-200/80 shadow-sm cursor-pointer">0</button>
      <button
        type="button"
        data-action="decimal"
        class="calc-btn h-14 rounded-2xl bg-slate-50 hover:bg-emerald-50 text-slate-800 font-semibold text-2xl border border-slate-200/80 shadow-sm cursor-pointer"
        aria-label="Decimal point"
      >.</button>
      <button
        type="button"
        data-action="equals"
        class="calc-btn h-14 rounded-2xl bg-teal-600 hover:bg-teal-500 text-white font-bold text-2xl shadow-md shadow-teal-600/20 cursor-pointer"
        aria-label="Equals"
      >=</button>
    </section>

    <!-- Subtle Footer Note -->
    <footer class="mt-4 text-center text-xs text-emerald-700/75">
      Tip: Use your keyboard numbers, <code class="px-1 py-0.5 bg-emerald-100/80 rounded">Enter</code>, <code class="px-1 py-0.5 bg-emerald-100/80 rounded">Backspace</code>, or <code class="px-1 py-0.5 bg-emerald-100/80 rounded">Esc</code>
    </footer>
  </main>

  <script>
    /**
     * Turtle Calculator Controller
     * Manages calculator state, arithmetic precision, display updates,
     * and both pointer (click/tap) and keyboard events.
     */
    (function () {
      const mainDisplay = document.getElementById('main-display');
      const expressionDisplay = document.getElementById('expression-display');

      // Core calculator state
      let currentValue = '0';
      let previousValue = null;
      let activeOperator = null;
      let shouldResetDisplay = false;
      let lastResultWasError = false;

      /**
       * Formats a numeric string for clean display without floating-point noise.
       * @param {number} num - Raw computed number
       * @returns {string}
       */
      function formatNumber(num) {
        if (!Number.isFinite(num)) {
          return 'Error';
        }
        // Prevent floating-point artifacts like 0.1 + 0.2 = 0.30000000000000004
        const rounded = Math.round(num * 1e10) / 1e10;
        const asString = String(rounded);
        if (asString.length > 14) {
          return rounded.toExponential(6).replace(/\.?0+e/, 'e');
        }
        return asString;
      }

      /**
       * Updates the calculator screen elements based on current state.
       */
      function updateDisplay() {
        mainDisplay.textContent = currentValue;
        if (previousValue !== null && activeOperator !== null) {
          expressionDisplay.textContent = `${previousValue} ${activeOperator}`;
        } else {
          expressionDisplay.textContent = '';
        }
      }

      /**
       * Resets all calculator state back to initial defaults.
       */
      function clearAll() {
        currentValue = '0';
        previousValue = null;
        activeOperator = null;
        shouldResetDisplay = false;
        lastResultWasError = false;
        updateDisplay();
      }

      /**
       * Handles digit input (0-9).
       * @param {string} digit
       */
      function inputDigit(digit) {
        if (lastResultWasError) {
          clearAll();
        }
        if (shouldResetDisplay) {
          currentValue = digit;
          shouldResetDisplay = false;
        } else {
          if (currentValue.length >= 15) return;
          currentValue = currentValue === '0' ? digit : currentValue + digit;
        }
        updateDisplay();
      }

      /**
       * Handles decimal point input, preventing multiple dots in one number.
       */
      function inputDecimal() {
        if (lastResultWasError) {
          clearAll();
        }
        if (shouldResetDisplay) {
          currentValue = '0.';
          shouldResetDisplay = false;
        } else if (!currentValue.includes('.')) {
          currentValue += '.';
        }
        updateDisplay();
      }

      /**
       * Removes the last character from the current display value.
       */
      function handleBackspace() {
        if (lastResultWasError) {
          clearAll();
          return;
        }
        if (shouldResetDisplay) {
          return;
        }
        if (currentValue.length <= 1 || (currentValue.length === 2 && currentValue.startsWith('-'))) {
          currentValue = '0';
        } else {
          currentValue = currentValue.slice(0, -1);
        }
        updateDisplay();
      }

      /**
       * Performs the selected binary arithmetic operation.
       * @param {number} a
       * @param {number} b
       * @param {string} operator
       * @returns {number|string}
       */
      function compute(a, b, operator) {
        try {
          switch (operator) {
            case '+': return a + b;
            case '-': return a - b;
            case '×': return a * b;
            case '÷':
              if (b === 0) return 'Cannot ÷ 0';
              return a / b;
            default: return b;
          }
        } catch (err) {
          return 'Error';
        }
      }

      /**
       * Handles operator button clicks (+, -, ×, ÷).
       * Supports chaining operations like 5 + 3 × 2.
       * @param {string} nextOperator
       */
      function chooseOperator(nextOperator) {
        if (lastResultWasError) {
          clearAll();
          return;
        }
        const inputVal = parseFloat(currentValue);

        if (previousValue === null) {
          previousValue = currentValue;
        } else if (!shouldResetDisplay && activeOperator) {
          const result = compute(parseFloat(previousValue), inputVal, activeOperator);
          if (typeof result === 'string') {
            currentValue = result;
            previousValue = null;
            activeOperator = null;
            lastResultWasError = true;
            updateDisplay();
            return;
          }
          const formatted = formatNumber(result);
          currentValue = formatted;
          previousValue = formatted;
        }

        activeOperator = nextOperator;
        shouldResetDisplay = true;
        updateDisplay();
      }

      /**
       * Evaluates the pending operation when "=" or Enter is pressed.
       */
      function evaluate() {
        if (lastResultWasError || activeOperator === null || previousValue === null) {
          return;
        }

        const a = parseFloat(previousValue);
        const b = parseFloat(currentValue);
        const completedExpression = `${previousValue} ${activeOperator} ${currentValue} =`;
        const result = compute(a, b, activeOperator);

        if (typeof result === 'string') {
          currentValue = result;
          lastResultWasError = true;
        } else {
          currentValue = formatNumber(result);
        }

        previousValue = null;
        activeOperator = null;
        shouldResetDisplay = true;
        mainDisplay.textContent = currentValue;
        expressionDisplay.textContent = completedExpression;
      }

      // Wire up click / touch events for all keypad buttons
      document.querySelectorAll('.calc-btn').forEach((button) => {
        button.addEventListener('click', () => {
          const { number, operator, action } = button.dataset;
          if (number !== undefined) {
            inputDigit(number);
          } else if (operator !== undefined) {
            chooseOperator(operator);
          } else if (action === 'decimal') {
            inputDecimal();
          } else if (action === 'clear') {
            clearAll();
          } else if (action === 'backspace') {
            handleBackspace();
          } else if (action === 'equals') {
            evaluate();
          }
        });
      });

      // Wire up keyboard support
      document.addEventListener('keydown', (event) => {
        const key = event.key;

        if (key >= '0' && key <= '9') {
          inputDigit(key);
        } else if (key === '.' || key === ',') {
          inputDecimal();
        } else if (key === '+') {
          chooseOperator('+');
        } else if (key === '-') {
          chooseOperator('-');
        } else if (key === '*' || key.toLowerCase() === 'x') {
          chooseOperator('×');
        } else if (key === '/') {
          event.preventDefault();
          chooseOperator('÷');
        } else if (key === 'Enter' || key === '=') {
          event.preventDefault();
          evaluate();
        } else if (key === 'Backspace') {
          handleBackspace();
        } else if (key === 'Escape' || key.toLowerCase() === 'c') {
          clearAll();
        }
      });

      // Initialize screen
      updateDisplay();
    })();
  </script>
</body>
</html>
