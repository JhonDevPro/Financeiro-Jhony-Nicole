<!DOCTYPE html>
<html lang="pt-BR" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f172a" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="Finanças J&N" />
  <link id="faviconLink" rel="icon" type="image/svg+xml" href="" />
  <link id="appleTouchIconLink" rel="apple-touch-icon" href="" />
  <title>Finanças Jhony & Nicole — Controle Mensal e Anual</title>

  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js via CDN (com fallback automático em caso de ausência de rede) -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <!-- Ícones Lucide via CDN (com fallback em SVG embutido) -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
          colors: {
            brand: {
              dark: '#090d16',
              surface: '#111827',
              card: '#161f33',
              border: '#25314d',
              accent: '#6366f1',
              jhony: '#38bdf8',
              nicole: '#f472b6',
              success: '#10b981',
              warning: '#f59e0b',
              danger: '#ef4444'
            }
          }
        }
      }
    };
  </script>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

    :root {
      color-scheme: dark;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: #090d16;
      color: #f8fafc;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }

    /* Scrollbar discreta para tabelas e listas */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 9999px;
    }

    /* Esconde setas de input number em navegadores modernos */
    input[type=number]::-webkit-inner-spin-button,
    input[type=number]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }
    input[type=number] {
      -moz-appearance: textfield;
    }

    .glass-header {
      background: rgba(15, 23, 42, 0.88);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }

    .safe-bottom {
      padding-bottom: max(1rem, env(safe-area-inset-bottom));
    }

    .tab-active {
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.22), rgba(56, 189, 248, 0.12));
      border-color: rgba(99, 102, 241, 0.55);
      color: #ffffff;
    }
  </style>
</head>
<body class="min-h-screen bg-[#090d16] text-slate-100 antialiased selection:bg-indigo-500/30 selection:text-indigo-200">

  <!-- Toast / Notificação Flutuante (substitui alert()) -->
  <div id="toastContainer" class="fixed top-4 right-4 left-4 sm:left-auto sm:w-96 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Cabeçalho Fixo Mobile-First -->
  <header class="sticky top-0 z-30 glass-header border-b border-slate-800/80">
    <div class="max-w-6xl mx-auto px-3 sm:px-6 py-3">
      <div class="flex items-center justify-between gap-2">
        <!-- Marca + PWA badge -->
        <div class="flex items-center gap-2.5 min-w-0">
          <div id="headerAppIconBox" class="w-10 h-10 rounded-2xl bg-white border border-slate-700/70 flex items-center justify-center shadow-lg shadow-emerald-500/15 shrink-0 overflow-hidden p-0.5">
            <img id="headerAppIconImg" alt="Ícone Finanças Jhony & Nicole" class="w-full h-full object-contain rounded-xl" />
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <h1 class="text-base sm:text-lg font-bold tracking-tight text-white truncate">Finanças Jhony & Nicole</h1>
              <span id="pwaStatusBadge" class="hidden sm:inline-flex items-center gap-1 px-2 py-0.5 text-[11px] font-medium rounded-full bg-emerald-500/15 text-emerald-300 border border-emerald-500/30">
                PWA Ready
              </span>
            </div>
            <p class="text-xs text-slate-400 truncate">Controle mensal, histórico anual e divisão familiar</p>
          </div>
        </div>

        <!-- Ações rápidas no topo -->
        <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
          <button id="btnInstallPwa" type="button" class="hidden items-center gap-1.5 px-3 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 active:scale-[0.98] text-white text-xs font-semibold shadow-md shadow-indigo-600/25 transition">
            <i data-lucide="download" class="w-3.5 h-3.5"></i>
            <span>Instalar App</span>
          </button>

          <button id="btnOpenNewDebt" type="button" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-[0.98] text-white text-xs font-semibold shadow-md shadow-emerald-600/20 transition">
            <i data-lucide="plus" class="w-4 h-4"></i>
            <span class="hidden xs:inline sm:inline">Nova Conta</span>
          </button>

          <button id="btnOpenSettings" type="button" title="Backup, Restaurar e Guia PWA" class="p-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-300 hover:text-white border border-slate-700/80 transition">
            <i data-lucide="settings" class="w-4 h-4"></i>
          </button>
        </div>
      </div>

      <!-- Barra Seletora de Mês/Ano + Filtro de Responsável -->
      <div class="mt-3 flex flex-wrap items-center justify-between gap-2 pt-2.5 border-t border-slate-800/60">
        <!-- Navegação Mês/Ano -->
        <div class="flex items-center gap-1.5 bg-slate-900/90 border border-slate-800 rounded-2xl p-1">
          <button id="btnPrevMonth" type="button" aria-label="Mês anterior" class="p-2 rounded-xl hover:bg-slate-800 text-slate-300 hover:text-white transition">
            <i data-lucide="chevron-left" class="w-4 h-4"></i>
          </button>
          <div class="px-2.5 flex items-center gap-2">
            <input id="monthPicker" type="month" class="bg-transparent text-sm font-semibold text-white focus:outline-none cursor-pointer" />
          </div>
          <button id="btnNextMonth" type="button" aria-label="Próximo mês" class="p-2 rounded-xl hover:bg-slate-800 text-slate-300 hover:text-white transition">
            <i data-lucide="chevron-right" class="w-4 h-4"></i>
          </button>
          <button id="btnCurrentMonth" type="button" class="px-2.5 py-1.5 rounded-xl text-xs font-medium text-indigo-300 hover:bg-indigo-500/15 transition">
            Hoje
          </button>
        </div>

        <!-- Filtro Rápido por Responsável -->
        <div class="flex items-center gap-1 bg-slate-900/90 border border-slate-800 rounded-2xl p-1 text-xs font-semibold">
          <button data-owner-filter="ALL" class="owner-filter-btn px-3 py-1.5 rounded-xl bg-indigo-600 text-white transition">Todos</button>
          <button data-owner-filter="Jhony" class="owner-filter-btn px-3 py-1.5 rounded-xl text-sky-300 hover:bg-sky-500/15 transition">Jhony</button>
          <button data-owner-filter="Nicole" class="owner-filter-btn px-3 py-1.5 rounded-xl text-pink-300 hover:bg-pink-500/15 transition">Nicole</button>
        </div>
      </div>
    </div>
  </header>

  <!-- Navegação por Abas (Desktop + Mobile) -->
  <nav class="max-w-6xl mx-auto px-3 sm:px-6 pt-3">
    <div class="grid grid-cols-4 gap-1.5 sm:gap-2 bg-slate-900/80 p-1.5 rounded-2xl border border-slate-800/90">
      <button data-tab="checklist" class="nav-tab-btn tab-active flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2 px-2 rounded-xl border border-transparent text-xs sm:text-sm font-semibold transition">
        <i data-lucide="check-square" class="w-4 h-4"></i>
        <span>Pagamentos</span>
      </button>
      <button data-tab="dashboard" class="nav-tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2 px-2 rounded-xl border border-transparent text-slate-400 hover:text-slate-200 text-xs sm:text-sm font-semibold transition">
        <i data-lucide="layout-dashboard" class="w-4 h-4"></i>
        <span>Dashboard</span>
      </button>
      <button data-tab="categories" class="nav-tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2 px-2 rounded-xl border border-transparent text-slate-400 hover:text-slate-200 text-xs sm:text-sm font-semibold transition">
        <i data-lucide="layers" class="w-4 h-4"></i>
        <span>Por Tipo / Ano</span>
      </button>
      <button data-tab="closed" class="nav-tab-btn flex flex-col sm:flex-row items-center justify-center gap-1 sm:gap-2 py-2 px-2 rounded-xl border border-transparent text-slate-400 hover:text-slate-200 text-xs sm:text-sm font-semibold transition">
        <i data-lucide="archive" class="w-4 h-4"></i>
        <span>Encerradas</span>
      </button>
    </div>
  </nav>

  <!-- Conteúdo Principal -->
  <main class="max-w-6xl mx-auto px-3 sm:px-6 py-4 safe-bottom space-y-5">

    <!-- Faixa Resumo Instantâneo do Mês Selecionado -->
    <section id="quickSummaryStrip" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></section>

    <!-- ABA 1: CHECKLIST DE PAGAMENTOS DO MÊS -->
    <section id="tab-checklist" class="tab-panel space-y-4">
      <!-- Barra de Busca, Filtro de Status e Ordenação -->
      <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-3 sm:p-4 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
        <div class="relative flex-1">
          <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
          <input id="searchDebtsInput" type="text" placeholder="Buscar conta (ex: Nubank, Enel, Nicole, Moto)..." class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-slate-900/90 border border-slate-700/80 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-500 transition" />
        </div>

        <div class="flex items-center gap-1.5 overflow-x-auto pb-0.5 sm:pb-0">
          <button data-status-filter="ALL" class="status-filter-btn px-3 py-2 rounded-xl bg-slate-800 text-white text-xs font-semibold whitespace-nowrap border border-slate-600 transition">Todas</button>
          <button data-status-filter="PENDING" class="status-filter-btn px-3 py-2 rounded-xl bg-slate-900 text-amber-300 hover:bg-amber-500/10 text-xs font-semibold whitespace-nowrap border border-slate-800 transition">Pendentes</button>
          <button data-status-filter="PAID" class="status-filter-btn px-3 py-2 rounded-xl bg-slate-900 text-emerald-300 hover:bg-emerald-500/10 text-xs font-semibold whitespace-nowrap border border-slate-800 transition">Pagas</button>
        </div>
      </div>

      <!-- Lista de Contas do Mês -->
      <div id="debtsListContainer" class="space-y-2.5"></div>
    </section>

    <!-- ABA 2: DASHBOARD INTERATIVO (MENSAL, ANUAL, JHONY VS NICOLE) -->
    <section id="tab-dashboard" class="tab-panel hidden space-y-5">
      <!-- Cards Comparativos Jhony vs Nicole (Mês + Acumulado Anual) -->
      <div id="coupleComparisonGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

      <!-- Gráficos -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-4">
        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-sm sm:text-base font-bold text-white">Gastos por Tipo no Mês</h2>
              <p class="text-xs text-slate-400">Distribuição do valor pago no mês selecionado</p>
            </div>
            <span id="chartMonthLabel" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-indigo-500/15 text-indigo-300"></span>
          </div>
          <div class="relative h-64 w-full flex items-center justify-center">
            <canvas id="chartMonthByCategory"></canvas>
            <div id="fallbackMonthChart" class="hidden w-full space-y-2.5"></div>
          </div>
        </div>

        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5">
          <div class="flex items-center justify-between mb-3">
            <div>
              <h2 class="text-sm sm:text-base font-bold text-white">Evolução Mensal no Ano</h2>
              <p class="text-xs text-slate-400">Comparativo Jhony vs. Nicole mês a mês</p>
            </div>
            <span id="chartYearLabel" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-sky-500/15 text-sky-300"></span>
          </div>
          <div class="relative h-64 w-full flex items-center justify-center">
            <canvas id="chartYearEvolution"></canvas>
            <div id="fallbackYearChart" class="hidden w-full space-y-2.5"></div>
          </div>
        </div>
      </div>

      <!-- Detalhamento de Prazos e Parcelas Ativas -->
      <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5">
        <div class="flex items-center justify-between mb-3">
          <div>
            <h2 class="text-sm sm:text-base font-bold text-white">Contas com Prazo Definido</h2>
            <p class="text-xs text-slate-400">Acompanhamento de parcelas e previsão de término</p>
          </div>
          <span class="text-xs text-slate-400">Opcional ao cadastrar</span>
        </div>
        <div id="installmentsOverviewContainer" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
      </div>
    </section>

    <!-- ABA 3: POR TIPO DE DÍVIDA / ACUMULADO ANUAL -->
    <section id="tab-categories" class="tab-panel hidden space-y-4">
      <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <h2 class="text-base sm:text-lg font-bold text-white">Gastos por Tipo de Dívida (Mês e Acumulado Anual)</h2>
          <p class="text-xs sm:text-sm text-slate-400">Veja exatamente quanto saiu com Cartão de Crédito, Contas da Casa, Educação e demais categorias no ano.</p>
        </div>
        <div class="flex items-center gap-2 bg-slate-900 border border-slate-700 rounded-xl px-3 py-2 self-start sm:self-auto">
          <i data-lucide="calendar" class="w-4 h-4 text-indigo-400"></i>
          <label for="yearSelect" class="text-xs text-slate-400">Ano:</label>
          <select id="yearSelect" class="bg-transparent text-sm font-bold text-white focus:outline-none cursor-pointer"></select>
        </div>
      </div>

      <div id="categoriesAnnualGrid" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ABA 4: CONTAS ENCERRADAS / FECHADAS -->
    <section id="tab-closed" class="tab-panel hidden space-y-4">
      <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5">
        <h2 class="text-base sm:text-lg font-bold text-white">Contas Encerradas / Quitadas</h2>
        <p class="text-xs sm:text-sm text-slate-400 mt-0.5">
          Contas fechadas permanecem no histórico dos meses em que foram pagas, mas não aparecem mais como pendentes nos meses posteriores ao encerramento. Você pode reabrir quando quiser.
        </p>
      </div>
      <div id="closedDebtsContainer" class="space-y-2.5"></div>
    </section>
  </main>

  <!-- MODAL: CRIAR / EDITAR DÍVIDA -->
  <div id="debtModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-3 sm:p-4 overflow-y-auto">
    <div class="bg-[#161f33] border border-[#25314d] rounded-3xl w-full max-w-lg p-5 sm:p-6 shadow-2xl my-auto">
      <div class="flex items-center justify-between pb-3 border-b border-slate-800">
        <div>
          <h3 id="debtModalTitle" class="text-lg font-bold text-white">Nova Conta / Dívida</h3>
          <p class="text-xs text-slate-400">Adicione despesas fixas, cartões, financiamentos ou parcelas</p>
        </div>
        <button id="btnCloseDebtModal" type="button" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <form id="debtForm" class="mt-4 space-y-4">
        <input type="hidden" id="debtEditId" />

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Nome da Conta / Dívida *</label>
          <input id="debtName" type="text" required placeholder="Ex: Cartão Nubank, Academia, Financiamento..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">Tipo / Categoria *</label>
            <select id="debtCategory" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500"></select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">Responsável pelo Pagamento *</label>
            <div class="grid grid-cols-2 gap-1.5 bg-slate-900 p-1 rounded-xl border border-slate-700">
              <button type="button" data-owner-choice="Jhony" class="owner-choice-btn py-2 rounded-lg text-xs font-bold bg-sky-500/20 text-sky-300 border border-sky-500/40 transition">Jhony</button>
              <button type="button" data-owner-choice="Nicole" class="owner-choice-btn py-2 rounded-lg text-xs font-bold text-slate-400 hover:text-pink-300 transition">Nicole</button>
            </div>
            <input type="hidden" id="debtOwner" value="Jhony" />
          </div>
        </div>

        <!-- Campo opcional para criar nova categoria na hora -->
        <div id="newCategoryBox" class="hidden bg-slate-900/90 border border-indigo-500/30 rounded-xl p-3 space-y-2">
          <label class="block text-xs font-semibold text-indigo-300">Nome da Nova Categoria</label>
          <div class="flex gap-2">
            <input id="newCategoryName" type="text" placeholder="Ex: Saúde, Lazer, Seguro..." class="flex-1 px-3 py-2 rounded-lg bg-slate-950 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
            <button id="btnConfirmNewCategory" type="button" class="px-3.5 py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 text-xs font-semibold text-white">Adicionar</button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">Valor Padrão / Estimado (R$)</label>
            <input id="debtDefaultAmount" type="number" step="0.01" min="0" placeholder="0,00 (opcional)" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
            <p class="text-[11px] text-slate-400 mt-1">Se deixar em branco ou 0, você preenche na hora de pagar.</p>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1.5">Mês de Início</label>
            <input id="debtStartMonth" type="month" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
          </div>
        </div>

        <!-- Seção Opcional de Prazo -->
        <div class="bg-slate-900/70 border border-slate-800 rounded-2xl p-3.5 space-y-3">
          <div class="flex items-center justify-between">
            <div>
              <span class="text-xs font-bold text-white">Prazo de Pagamento (Opcional)</span>
              <p class="text-[11px] text-slate-400">Informe total de parcelas ou mês final previsto</p>
            </div>
            <label class="inline-flex items-center gap-2 cursor-pointer">
              <input id="debtHasDeadline" type="checkbox" class="w-4 h-4 rounded accent-indigo-500" />
              <span class="text-xs font-medium text-slate-300">Definir prazo</span>
            </label>
          </div>

          <div id="deadlineFields" class="hidden grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Total de Parcelas / Meses</label>
              <input id="debtInstallments" type="number" min="1" max="360" placeholder="Ex: 12, 24, 48..." class="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Mês/Ano Final Previsto</label>
              <input id="debtEndMonth" type="month" class="w-full px-3 py-2 rounded-xl bg-slate-950 border border-slate-700 text-sm text-white focus:outline-none focus:border-indigo-500" />
            </div>
          </div>
        </div>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button id="btnCancelDebtModal" type="button" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-slate-300">Cancelar</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs font-bold text-white shadow-lg shadow-indigo-600/25">Salvar Conta</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: FECHAR CONTA / ENCERRAR DÍVIDA -->
  <div id="closeDebtModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="bg-[#161f33] border border-[#25314d] rounded-3xl w-full max-w-md p-5 sm:p-6 shadow-2xl">
      <div class="flex items-center justify-between pb-3 border-b border-slate-800">
        <div class="flex items-center gap-2">
          <div class="w-9 h-9 rounded-xl bg-amber-500/15 text-amber-300 flex items-center justify-center">
            <i data-lucide="archive" class="w-4 h-4"></i>
          </div>
          <div>
            <h3 class="text-base font-bold text-white">Encerrar / Fechar Conta</h3>
            <p id="closeDebtSubtitle" class="text-xs text-slate-400"></p>
          </div>
        </div>
        <button id="btnCloseCloseDebtModal" type="button" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <form id="closeDebtForm" class="mt-4 space-y-4">
        <input type="hidden" id="closeDebtTargetId" />

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Encerrar a partir de qual mês/ano?</label>
          <input id="closeDebtMonth" type="month" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-amber-500" />
          <p class="text-[11px] text-slate-400 mt-1.5">
            A conta não aparecerá mais para pagamento a partir deste mês. Os meses anteriores ficam preservados no histórico.
          </p>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-300 mb-1.5">Motivo / Observação (Opcional)</label>
          <input id="closeDebtReason" type="text" placeholder="Ex: Quitada antecipadamente, cancelada, acabou o prazo..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-700 text-sm text-white focus:outline-none focus:border-amber-500" />
        </div>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button id="btnCancelCloseDebt" type="button" class="px-4 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-xs font-semibold text-slate-300">Cancelar</button>
          <button type="submit" class="px-4 py-2.5 rounded-xl bg-amber-600 hover:bg-amber-500 text-xs font-bold text-white">Confirmar Encerramento</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: CONFIGURAÇÕES, BACKUP JSON E INSTALAÇÃO PWA -->
  <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-3 sm:p-4 overflow-y-auto">
    <div class="bg-[#161f33] border border-[#25314d] rounded-3xl w-full max-w-xl p-5 sm:p-6 shadow-2xl my-auto space-y-5">
      <div class="flex items-center justify-between pb-3 border-b border-slate-800">
        <div>
          <h3 class="text-lg font-bold text-white">Backup, Dados e Como Instalar no Celular</h3>
          <p class="text-xs text-slate-400">Salve seus dados em arquivo JSON ou instale como aplicativo (PWA)</p>
        </div>
        <button id="btnCloseSettingsModal" type="button" class="p-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-300">
          <i data-lucide="x" class="w-4 h-4"></i>
        </button>
      </div>

      <!-- Backup & Restauração JSON -->
      <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-4 space-y-3">
        <div class="flex items-center gap-2 text-sm font-bold text-white">
          <i data-lucide="database" class="w-4 h-4 text-emerald-400"></i>
          <span>Backup e Restauração (Arquivo JSON)</span>
        </div>
        <p class="text-xs text-slate-400 leading-relaxed">
          Seus lançamentos são salvos automaticamente neste navegador. Exporte um backup JSON periodicamente ou ao trocar de telefone para nunca perder o histórico.
        </p>
        <div class="flex flex-wrap gap-2 pt-1">
          <button id="btnExportJson" type="button" class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-xs font-bold text-white transition">
            <i data-lucide="download" class="w-4 h-4"></i>
            <span>Exportar Backup (.json)</span>
          </button>

          <label class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs font-bold text-white cursor-pointer transition">
            <i data-lucide="upload" class="w-4 h-4"></i>
            <span>Importar Backup (.json)</span>
            <input id="inputImportJson" type="file" accept=".json,application/json" class="hidden" />
          </label>

          <button id="btnResetDemoData" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 text-xs font-semibold transition ml-auto">
            <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
            <span>Restaurar Padrão Inicial</span>
          </button>
        </div>
      </div>

      <!-- Guia Rápido PWA / Tela Inicial -->
      <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-4 space-y-2.5">
        <div class="flex items-center justify-between gap-3">
          <div class="flex items-center gap-2 text-sm font-bold text-white">
            <i data-lucide="smartphone" class="w-4 h-4 text-sky-400"></i>
            <span>Como Usar Como Aplicativo no Celular (PWA)</span>
          </div>
          <div class="flex items-center gap-2 bg-slate-950/90 border border-slate-700/80 rounded-xl px-2.5 py-1.5 shrink-0">
            <img id="pwaPreviewIconImg" alt="Prévia do ícone do app" class="w-7 h-7 rounded-lg bg-white p-0.5 object-contain" />
            <span class="text-[11px] font-semibold text-emerald-300">Ícone PWA Ativo</span>
          </div>
        </div>
        <ul class="text-xs text-slate-300 space-y-2 leading-relaxed list-disc pl-4">
          <li><strong>Android (Chrome):</strong> Hospede este arquivo HTML em qualquer servidor/HTTPS (ou GitHub Pages / Vercel / Netlify) e toque nos <strong>3 pontinhos (⋮) → "Adicionar à tela inicial"</strong> ou "Instalar aplicativo". O Service Worker e o Manifest são registrados automaticamente em memória.</li>
          <li><strong>iPhone (Safari):</strong> Abra a página no Safari, toque no botão <strong>Compartilhar</strong> (quadrado com seta para cima) e escolha <strong>"Adicionar à Tela de Início"</strong>.</li>
          <li><strong>Uso local direto no arquivo:</strong> Mesmo abrindo o arquivo diretamente no celular, tudo funciona e salva no <code>localStorage</code> do navegador. Para instalação PWA completa com ícone na tela inicial e cache offline automático, recomenda-se abrir via link HTTPS.</li>
        </ul>
      </div>
    </div>
  </div>

  <script>
    /**
     * =========================================================================
     * SISTEMA DE CONTROLE FINANCEIRO FAMILIAR — JHONY & NICOLE
     * Arquivo único autocontido com:
     * - Dados iniciais baseados nas anotações enviadas
     * - Persistência automática mês a mês em localStorage
     * - Dashboard completo (mensal, anual, Jhony vs. Nicole, por categoria)
     * - Criação de novas contas, categorias personalizadas, prazos opcionais
     * - Encerramento/fechamento de contas com preservação de histórico
     * - Exportação/Importação JSON + PWA Manifest e Service Worker in-memory
     * =========================================================================
     */

    const STORAGE_KEY = 'financas_jn_v1_state';

    // Cores e ícones padrão por categoria
    const CATEGORY_META = {
      'Cartão de Crédito': { color: '#8b5cf6', badgeBg: 'bg-violet-500/15 text-violet-300 border-violet-500/30' },
      'Cartão / Parcelado': { color: '#ec4899', badgeBg: 'bg-pink-500/15 text-pink-300 border-pink-500/30' },
      'Contas da Casa': { color: '#06b6d4', badgeBg: 'bg-cyan-500/15 text-cyan-300 border-cyan-500/30' },
      'Contas da Casa / Internet': { color: '#0ea5e9', badgeBg: 'bg-sky-500/15 text-sky-300 border-sky-500/30' },
      'Educação': { color: '#f59e0b', badgeBg: 'bg-amber-500/15 text-amber-300 border-amber-500/30' },
      'Transporte / Financiamento': { color: '#10b981', badgeBg: 'bg-emerald-500/15 text-emerald-300 border-emerald-500/30' },
      'Impostos / Moradia': { color: '#f97316', badgeBg: 'bg-orange-500/15 text-orange-300 border-orange-500/30' },
      'Telefonia': { color: '#6366f1', badgeBg: 'bg-indigo-500/15 text-indigo-300 border-indigo-500/30' }
    };

    // Contas iniciais conforme imagens enviadas pelo usuário
    function createInitialDebts() {
      const baseStart = '2025-09';
      return [
        {
          id: 'debt-pos-graduacao',
          name: 'Pós Graduação',
          category: 'Educação',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null, // opcional
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-faculdade-nicole',
          name: 'Faculdade Nicole',
          category: 'Educação',
          owner: 'Nicole',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-iptu',
          name: 'IPTU',
          category: 'Impostos / Moradia',
          owner: 'Jhony',
          defaultAmount: 103.40,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-cartao-nubank',
          name: 'Cartão nubank',
          category: 'Cartão de Crédito',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-moto',
          name: 'Moto',
          category: 'Transporte / Financiamento',
          owner: 'Jhony',
          defaultAmount: 254.00,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-credito-shopee',
          name: 'Crédito Shopee',
          category: 'Cartão / Parcelado',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-cartao-bv',
          name: 'Cartão BV',
          category: 'Cartão de Crédito',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-enel',
          name: 'Enel',
          category: 'Contas da Casa',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-fiber-vox',
          name: 'Fiber vox',
          category: 'Contas da Casa / Internet',
          owner: 'Jhony',
          defaultAmount: 150.00,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-cartao-nubank-nicole',
          name: 'Cartão nubank Nicole',
          category: 'Cartão de Crédito',
          owner: 'Nicole',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-claro-jhony',
          name: 'Claro chip Jhony',
          category: 'Telefonia',
          owner: 'Jhony',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        },
        {
          id: 'debt-claro-nicole',
          name: 'Claro chip Nicole',
          category: 'Telefonia',
          owner: 'Nicole',
          defaultAmount: 0,
          startMonth: baseStart,
          deadline: null,
          closedMonth: null,
          closeReason: ''
        }
      ];
    }

    function getCurrentYearMonth() {
      const now = new Date();
      const y = now.getFullYear();
      const m = String(now.getMonth() + 1).padStart(2, '0');
      return `${y}-${m}`;
    }

    function createDefaultState() {
      const currentYM = getCurrentYearMonth();
      return {
        selectedMonth: currentYM,
        selectedYear: currentYM.split('-')[0],
        ownerFilter: 'ALL',
        statusFilter: 'ALL',
        searchQuery: '',
        activeTab: 'checklist',
        categories: Object.keys(CATEGORY_META),
        customCategoryColors: {},
        debts: createInitialDebts(),
        // Estrutura: payments[yearMonth][debtId] = { paid: boolean, amount: number, paidAt: string|null }
        payments: {}
      };
    }

    let state = loadState();
    let monthChartInstance = null;
    let yearChartInstance = null;
    let deferredPwaPrompt = null;

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        const fallback = createDefaultState();
        return {
          ...fallback,
          ...parsed,
          categories: Array.isArray(parsed.categories) && parsed.categories.length > 0
            ? Array.from(new Set([...fallback.categories, ...parsed.categories]))
            : fallback.categories,
          debts: Array.isArray(parsed.debts) ? parsed.debts : fallback.debts,
          payments: parsed.payments && typeof parsed.payments === 'object' ? parsed.payments : {}
        };
      } catch (err) {
        console.error('Erro ao carregar dados do localStorage:', err);
        return createDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (err) {
        console.error('Erro ao salvar no localStorage:', err);
        showToast('Atenção: não foi possível salvar no armazenamento local.', 'error');
      }
    }

    // =========================================================================
    // UTILITÁRIOS DE DATA, MOEDA E CÁLCULO DE PRAZOS
    // =========================================================================

    function formatBRL(value) {
      const num = Number(value) || 0;
      return num.toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function formatMonthLabel(ym) {
      if (!ym || !/^\d{4}-\d{2}$/.test(ym)) return ym || '';
      const [y, m] = ym.split('-').map(Number);
      const date = new Date(y, m - 1, 1);
      const formatted = date.toLocaleDateString('pt-BR', { month: 'long', year: 'numeric' });
      return formatted.charAt(0).toUpperCase() + formatted.slice(1);
    }

    function shiftYearMonth(ym, deltaMonths) {
      const [y, m] = ym.split('-').map(Number);
      const d = new Date(y, (m - 1) + deltaMonths, 1);
      return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
    }

    function monthDiff(startYM, targetYM) {
      if (!startYM || !targetYM) return 0;
      const [sy, sm] = startYM.split('-').map(Number);
      const [ty, tm] = targetYM.split('-').map(Number);
      return (ty - sy) * 12 + (tm - sm);
    }

    function getCategoryMeta(cat) {
      if (CATEGORY_META[cat]) return CATEGORY_META[cat];
      if (!state.customCategoryColors[cat]) {
        const palette = ['#14b8a6', '#a855f7', '#eab308', '#ef4444', '#3b82f6'];
        const idx = Object.keys(state.customCategoryColors).length % palette.length;
        state.customCategoryColors[cat] = palette[idx];
      }
      return {
        color: state.customCategoryColors[cat],
        badgeBg: 'bg-slate-700/60 text-slate-200 border-slate-600'
      };
    }

    // Verifica se uma conta deve aparecer no mês selecionado
    function isDebtActiveInMonth(debt, ym) {
      if (debt.startMonth && ym < debt.startMonth) return false;
      if (debt.closedMonth && ym >= debt.closedMonth) return false;
      if (debt.deadline?.endMonth && ym > debt.deadline.endMonth) return false;
      return true;
    }

    // Retorna registro de pagamento de uma conta em determinado mês
    function getPaymentEntry(ym, debt) {
      const monthMap = state.payments[ym] || {};
      const existing = monthMap[debt.id];
      if (existing) {
        return {
          paid: Boolean(existing.paid),
          amount: existing.amount !== undefined && existing.amount !== null ? Number(existing.amount) : (Number(debt.defaultAmount) || 0),
          paidAt: existing.paidAt || null
        };
      }
      return {
        paid: false,
        amount: Number(debt.defaultAmount) || 0,
        paidAt: null
      };
    }

    function setPaymentEntry(ym, debtId, entry) {
      if (!state.payments[ym]) state.payments[ym] = {};
      state.payments[ym][debtId] = {
        paid: Boolean(entry.paid),
        amount: Math.max(0, Number(entry.amount) || 0),
        paidAt: entry.paid ? (entry.paidAt || new Date().toISOString()) : null
      };
      saveState();
    }

    // Calcula informação textual de prazo (parcela atual / restante / término)
    function getDeadlineInfo(debt, ym) {
      if (!debt.deadline) return null;
      const total = Number(debt.deadline.installments) || null;
      const endYM = debt.deadline.endMonth || null;
      const elapsedFromStart = debt.startMonth ? monthDiff(debt.startMonth, ym) + 1 : null;

      let currentParcel = null;
      let remainingMonths = null;

      if (total && elapsedFromStart && elapsedFromStart >= 1) {
        currentParcel = Math.min(elapsedFromStart, total);
        remainingMonths = Math.max(0, total - elapsedFromStart);
      } else if (endYM) {
        remainingMonths = Math.max(0, monthDiff(ym, endYM));
      }

      return {
        total,
        endYM,
        currentParcel,
        remainingMonths
      };
    }

    // =========================================================================
    // NOTIFICAÇÕES TOAST
    // =========================================================================
    function showToast(message, type = 'success') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const styles = {
        success: 'bg-emerald-950/95 border-emerald-500/40 text-emerald-200',
        info: 'bg-indigo-950/95 border-indigo-500/40 text-indigo-200',
        error: 'bg-rose-950/95 border-rose-500/40 text-rose-200'
      };
      toast.className = `pointer-events-auto px-4 py-3 rounded-2xl border shadow-xl text-xs sm:text-sm font-medium flex items-center justify-between gap-3 transition-all duration-300 ${styles[type] || styles.info}`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span>`;
      container.appendChild(toast);

      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(-6px)';
        setTimeout(() => toast.remove(), 250);
      }, 2800);
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // =========================================================================
    // CÁLCULOS DE DASHBOARD (MÊS, ANO, RESPONSÁVEIS E CATEGORIAS)
    // =========================================================================
    function computeMonthMetrics(ym, ownerFilter = 'ALL') {
      const activeDebts = state.debts.filter(d => {
        if (!isDebtActiveInMonth(d, ym)) return false;
        if (ownerFilter !== 'ALL' && d.owner !== ownerFilter) return false;
        return true;
      });

      // Também inclui contas que foram marcadas como pagas naquele mês mesmo que encerradas depois
      const paidInMonthDebts = state.debts.filter(d => {
        if (ownerFilter !== 'ALL' && d.owner !== ownerFilter) return false;
        const entry = getPaymentEntry(ym, d);
        return entry.paid && !activeDebts.some(a => a.id === d.id);
      });

      const relevantDebts = [...activeDebts, ...paidInMonthDebts];

      let totalPaid = 0;
      let totalExpected = 0;
      let paidCount = 0;
      let jhonyPaid = 0;
      let nicolePaid = 0;
      let jhonyExpected = 0;
      let nicoleExpected = 0;
      const byCategoryPaid = {};

      relevantDebts.forEach(debt => {
        const entry = getPaymentEntry(ym, debt);
        const amount = Number(entry.amount) || 0;
        totalExpected += amount;

        if (debt.owner === 'Jhony') jhonyExpected += amount;
        if (debt.owner === 'Nicole') nicoleExpected += amount;

        if (entry.paid) {
          totalPaid += amount;
          paidCount += 1;
          if (debt.owner === 'Jhony') jhonyPaid += amount;
          if (debt.owner === 'Nicole') nicolePaid += amount;
          byCategoryPaid[debt.category] = (byCategoryPaid[debt.category] || 0) + amount;
        }
      });

      const totalPending = Math.max(0, totalExpected - totalPaid);

      return {
        relevantDebts,
        totalPaid,
        totalPending,
        totalExpected,
        paidCount,
        totalCount: relevantDebts.length,
        jhonyPaid,
        nicolePaid,
        jhonyExpected,
        nicoleExpected,
        byCategoryPaid
      };
    }

    function computeYearMetrics(yearStr) {
      const months = Array.from({ length: 12 }, (_, idx) => `${yearStr}-${String(idx + 1).padStart(2, '0')}`);
      let yearTotalPaid = 0;
      let yearJhonyPaid = 0;
      let yearNicolePaid = 0;
      const yearByCategory = {};
      const monthlySeries = months.map(ym => {
        let jhony = 0;
        let nicole = 0;
        let total = 0;

        state.debts.forEach(debt => {
          const entry = getPaymentEntry(ym, debt);
          if (entry.paid) {
            const val = Number(entry.amount) || 0;
            total += val;
            yearTotalPaid += val;
            if (debt.owner === 'Jhony') {
              jhony += val;
              yearJhonyPaid += val;
            } else if (debt.owner === 'Nicole') {
              nicole += val;
              yearNicolePaid += val;
            }
            yearByCategory[debt.category] = (yearByCategory[debt.category] || 0) + val;
          }
        });

        return {
          ym,
          shortLabel: new Date(Number(yearStr), Number(ym.split('-')[1]) - 1, 1)
            .toLocaleDateString('pt-BR', { month: 'short' })
            .replace('.', ''),
          jhony,
          nicole,
          total
        };
      });

      return {
        yearStr,
        yearTotalPaid,
        yearJhonyPaid,
        yearNicolePaid,
        yearByCategory,
        monthlySeries
      };
    }

    // =========================================================================
    // RENDERIZAÇÃO DA INTERFACE
    // =========================================================================
    function renderAll() {
      // Sincroniza controles de data
      document.getElementById('monthPicker').value = state.selectedMonth;
      const currentYM = state.selectedMonth;
      const currentYear = currentYM.split('-')[0];
      if (!state.selectedYear) state.selectedYear = currentYear;

      populateYearSelect(currentYear);
      updateOwnerFilterButtons();
      updateStatusFilterButtons();
      updateActiveTabUI();

      renderQuickSummaryStrip();
      renderChecklistTab();
      renderDashboardTab();
      renderCategoriesAnnualTab();
      renderClosedDebtsTab();

      if (window.lucide && typeof window.lucide.createIcons === 'function') {
        window.lucide.createIcons();
      }
    }

    function populateYearSelect(defaultYear) {
      const select = document.getElementById('yearSelect');
      const yearsSet = new Set([defaultYear, '2025', '2026', '2027']);
      Object.keys(state.payments || {}).forEach(ym => {
        if (/^\d{4}-\d{2}$/.test(ym)) yearsSet.add(ym.split('-')[0]);
      });
      state.debts.forEach(d => {
        if (d.startMonth) yearsSet.add(d.startMonth.split('-')[0]);
        if (d.deadline?.endMonth) yearsSet.add(d.deadline.endMonth.split('-')[0]);
      });

      const sortedYears = Array.from(yearsSet).sort();
      if (!sortedYears.includes(state.selectedYear)) {
        state.selectedYear = sortedYears.includes(defaultYear) ? defaultYear : sortedYears[sortedYears.length - 1];
      }

      select.innerHTML = sortedYears.map(y =>
        `<option value="${y}" ${y === state.selectedYear ? 'selected' : ''}>${y}</option>`
      ).join('');
    }

    function updateOwnerFilterButtons() {
      document.querySelectorAll('.owner-filter-btn').forEach(btn => {
        const f = btn.dataset.ownerFilter;
        const active = f === state.ownerFilter;
        btn.className = 'owner-filter-btn px-3 py-1.5 rounded-xl text-xs font-semibold transition ' + (
          active
            ? (f === 'Jhony'
                ? 'bg-sky-500 text-slate-950 font-bold shadow'
                : f === 'Nicole'
                ? 'bg-pink-500 text-slate-950 font-bold shadow'
                : 'bg-indigo-600 text-white shadow')
            : (f === 'Jhony'
                ? 'text-sky-300 hover:bg-sky-500/15'
                : f === 'Nicole'
                ? 'text-pink-300 hover:bg-pink-500/15'
                : 'text-slate-300 hover:bg-slate-800')
        );
      });
    }

    function updateStatusFilterButtons() {
      document.querySelectorAll('.status-filter-btn').forEach(btn => {
        const f = btn.dataset.statusFilter;
        const active = f === state.statusFilter;
        btn.className = 'status-filter-btn px-3 py-2 rounded-xl text-xs font-semibold whitespace-nowrap border transition ' + (
          active
            ? 'bg-indigo-600 text-white border-indigo-500 shadow'
            : 'bg-slate-900 text-slate-300 hover:bg-slate-800 border-slate-800'
        );
      });
    }

    function updateActiveTabUI() {
      document.querySelectorAll('.nav-tab-btn').forEach(btn => {
        const isCurrent = btn.dataset.tab === state.activeTab;
        btn.classList.toggle('tab-active', isCurrent);
        btn.classList.toggle('text-slate-400', !isCurrent);
      });

      document.querySelectorAll('.tab-panel').forEach(panel => {
        panel.classList.toggle('hidden', panel.id !== `tab-${state.activeTab}`);
      });
    }

    function renderQuickSummaryStrip() {
      const m = computeMonthMetrics(state.selectedMonth, state.ownerFilter);
      const pctPaid = m.totalCount > 0 ? Math.round((m.paidCount / m.totalCount) * 100) : 0;

      document.getElementById('quickSummaryStrip').innerHTML = `
        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-3.5 sm:p-4">
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span>Total Pago no Mês</span>
            <span class="px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-300 font-semibold">${m.paidCount}/${m.totalCount} (${pctPaid}%)</span>
          </div>
          <div class="mt-1.5 text-lg sm:text-2xl font-extrabold text-emerald-400">${formatBRL(m.totalPaid)}</div>
          <div class="mt-2 h-1.5 w-full bg-slate-800 rounded-full overflow-hidden">
            <div class="h-full bg-emerald-400 rounded-full transition-all duration-300" style="width:${pctPaid}%"></div>
          </div>
        </div>

        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-3.5 sm:p-4">
          <div class="flex items-center justify-between text-xs text-slate-400">
            <span>Previsto / Pendente</span>
            <span class="text-amber-300 font-semibold">Mês</span>
          </div>
          <div class="mt-1.5 text-lg sm:text-2xl font-extrabold text-amber-300">${formatBRL(m.totalPending)}</div>
          <p class="mt-1.5 text-[11px] text-slate-400 truncate">Total mapeado: ${formatBRL(m.totalExpected)}</p>
        </div>

        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-3.5 sm:p-4">
          <div class="flex items-center justify-between text-xs">
            <span class="font-semibold text-sky-300">Jhony (Pago)</span>
            <span class="text-slate-400 text-[11px]">No mês</span>
          </div>
          <div class="mt-1.5 text-lg sm:text-2xl font-extrabold text-white">${formatBRL(m.jhonyPaid)}</div>
          <p class="mt-1.5 text-[11px] text-slate-400 truncate">Previsto: ${formatBRL(m.jhonyExpected)}</p>
        </div>

        <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-3.5 sm:p-4">
          <div class="flex items-center justify-between text-xs">
            <span class="font-semibold text-pink-300">Nicole (Pago)</span>
            <span class="text-slate-400 text-[11px]">No mês</span>
          </div>
          <div class="mt-1.5 text-lg sm:text-2xl font-extrabold text-white">${formatBRL(m.nicolePaid)}</div>
          <p class="mt-1.5 text-[11px] text-slate-400 truncate">Previsto: ${formatBRL(m.nicoleExpected)}</p>
        </div>
      `;
    }

    function renderChecklistTab() {
      const m = computeMonthMetrics(state.selectedMonth, state.ownerFilter);
      const q = (state.searchQuery || '').trim().toLowerCase();

      const filtered = m.relevantDebts.filter(debt => {
        const entry = getPaymentEntry(state.selectedMonth, debt);
        if (state.statusFilter === 'PAID' && !entry.paid) return false;
        if (state.statusFilter === 'PENDING' && entry.paid) return false;
        if (q) {
          const haystack = `${debt.name} ${debt.category} ${debt.owner}`.toLowerCase();
          if (!haystack.includes(q)) return false;
        }
        return true;
      });

      const container = document.getElementById('debtsListContainer');

      if (filtered.length === 0) {
        container.innerHTML = `
          <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-8 text-center space-y-3">
            <p class="text-sm font-semibold text-slate-300">Nenhuma conta encontrada para este filtro em ${escapeHtml(formatMonthLabel(state.selectedMonth))}.</p>
            <button type="button" onclick="openNewDebtModal()" class="inline-flex items-center gap-1.5 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-xs font-bold text-white">
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span>Adicionar Nova Conta</span>
            </button>
          </div>
        `;
        return;
      }

      container.innerHTML = filtered.map(debt => {
        const entry = getPaymentEntry(state.selectedMonth, debt);
        const catMeta = getCategoryMeta(debt.category);
        const isJhony = debt.owner === 'Jhony';
        const deadlineInfo = getDeadlineInfo(debt, state.selectedMonth);

        let deadlineBadge = '';
        if (deadlineInfo) {
          const parts = [];
          if (deadlineInfo.currentParcel && deadlineInfo.total) {
            parts.push(`Parcela ${deadlineInfo.currentParcel}/${deadlineInfo.total}`);
          } else if (deadlineInfo.total) {
            parts.push(`${deadlineInfo.total}x`);
          }
          if (deadlineInfo.endYM) {
            parts.push(`Até ${formatMonthLabel(deadlineInfo.endYM)}`);
          }
          if (parts.length > 0) {
            deadlineBadge = `<span class="px-2 py-0.5 rounded-full text-[11px] font-medium bg-amber-500/15 text-amber-300 border border-amber-500/30">${escapeHtml(parts.join(' • '))}</span>`;
          }
        }

        return `
          <div class="debt-card group rounded-2xl border transition-all ${
            entry.paid
              ? 'bg-emerald-950/20 border-emerald-500/35'
              : 'bg-[#161f33] border-[#25314d] hover:border-slate-600'
          } p-3.5 sm:p-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <!-- Lado esquerdo: Checkbox + Nome + Badges -->
              <div class="flex items-start gap-3 min-w-0 flex-1">
                <button
                  type="button"
                  data-toggle-paid="${escapeHtml(debt.id)}"
                  aria-label="Marcar ${escapeHtml(debt.name)} como ${entry.paid ? 'não paga' : 'paga'}"
                  class="mt-0.5 w-7 h-7 sm:w-6 sm:h-6 rounded-xl flex items-center justify-center border-2 shrink-0 transition cursor-pointer ${
                    entry.paid
                      ? 'bg-emerald-500 border-emerald-500 text-slate-950 shadow-md shadow-emerald-500/25'
                      : 'border-slate-500 hover:border-emerald-400 bg-slate-900/70 text-transparent'
                  }"
                >
                  <i data-lucide="check" class="w-4 h-4 stroke-[3]"></i>
                </button>

                <div class="min-w-0 flex-1">
                  <div class="flex flex-wrap items-center gap-1.5 sm:gap-2">
                    <span class="font-bold text-sm sm:text-base ${entry.paid ? 'line-through text-emerald-200/80' : 'text-white'}">
                      ${escapeHtml(debt.name)}
                    </span>

                    <!-- Responsável clicável para alternar rápido entre Jhony e Nicole -->
                    <button
                      type="button"
                      data-cycle-owner="${escapeHtml(debt.id)}"
                      title="Toque para alternar responsável (Jhony / Nicole)"
                      class="px-2 py-0.5 rounded-full text-[11px] font-bold border transition cursor-pointer ${
                        isJhony
                          ? 'bg-sky-500/15 text-sky-300 border-sky-500/30 hover:bg-sky-500/25'
                          : 'bg-pink-500/15 text-pink-300 border-pink-500/30 hover:bg-pink-500/25'
                      }"
                    >
                      ${escapeHtml(debt.owner)}
                    </button>

                    <span class="px-2 py-0.5 rounded-full text-[11px] font-medium border ${catMeta.badgeBg}">
                      ${escapeHtml(debt.category)}
                    </span>

                    ${deadlineBadge}
                  </div>

                  <div class="mt-1 flex flex-wrap items-center gap-2 text-[11px] text-slate-400">
                    <span>${entry.paid ? 'Pago no mês' : 'Aguardando pagamento'}</span>
                    ${Number(debt.defaultAmount) > 0 ? `<span>• Padrão: ${formatBRL(debt.defaultAmount)}</span>` : ''}
                  </div>
                </div>
              </div>

              <!-- Lado direito: Campo de Valor + Ações (Editar / Fechar Conta) -->
              <div class="flex items-center justify-between sm:justify-end gap-2 pl-10 sm:pl-0">
                <div class="relative flex items-center bg-slate-900/95 border ${
                  entry.paid ? 'border-emerald-500/40' : 'border-slate-700 focus-within:border-indigo-500'
                } rounded-xl px-2.5 py-1.5 w-36 sm:w-40">
                  <span class="text-xs font-bold text-slate-400 mr-1.5">R$</span>
                  <input
                    type="number"
                    step="0.01"
                    min="0"
                    data-amount-input="${escapeHtml(debt.id)}"
                    value="${entry.amount > 0 ? entry.amount : ''}"
                    placeholder="0,00"
                    class="w-full bg-transparent text-sm font-bold text-white focus:outline-none"
                  />
                </div>

                <button
                  type="button"
                  data-edit-debt="${escapeHtml(debt.id)}"
                  title="Editar conta"
                  class="p-2 rounded-xl bg-slate-800/90 hover:bg-slate-700 text-slate-300 hover:text-white border border-slate-700/70 transition"
                >
                  <i data-lucide="pencil" class="w-4 h-4"></i>
                </button>

                <button
                  type="button"
                  data-close-debt="${escapeHtml(debt.id)}"
                  title="Fechar / Encerrar esta conta"
                  class="p-2 rounded-xl bg-slate-800/90 hover:bg-amber-500/20 text-slate-300 hover:text-amber-300 border border-slate-700/70 hover:border-amber-500/40 transition"
                >
                  <i data-lucide="archive" class="w-4 h-4"></i>
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderDashboardTab() {
      const m = computeMonthMetrics(state.selectedMonth, 'ALL');
      const yearStr = state.selectedMonth.split('-')[0];
      const y = computeYearMetrics(yearStr);

      const jhonyMonthPct = m.totalPaid > 0 ? Math.round((m.jhonyPaid / m.totalPaid) * 100) : 0;
      const nicoleMonthPct = m.totalPaid > 0 ? Math.round((m.nicolePaid / m.totalPaid) * 100) : 0;

      const jhonyYearPct = y.yearTotalPaid > 0 ? Math.round((y.yearJhonyPaid / y.yearTotalPaid) * 100) : 0;
      const nicoleYearPct = y.yearTotalPaid > 0 ? Math.round((y.yearNicolePaid / y.yearTotalPaid) * 100) : 0;

      document.getElementById('coupleComparisonGrid').innerHTML = `
        <!-- Card Jhony -->
        <div class="bg-[#161f33] border border-sky-500/30 rounded-2xl p-4 sm:p-5 space-y-3">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-sky-500/20 text-sky-300 flex items-center justify-center font-extrabold text-sm">J</div>
              <div>
                <h3 class="text-base font-bold text-white">Gastos do Jhony</h3>
                <p class="text-xs text-slate-400">Pagamentos sob responsabilidade do Jhony</p>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-bold bg-sky-500/15 text-sky-300">${jhonyMonthPct}% no mês</span>
          </div>

          <div class="grid grid-cols-2 gap-3 pt-1">
            <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
              <span class="text-[11px] text-slate-400 block">Pago em ${escapeHtml(formatMonthLabel(state.selectedMonth))}</span>
              <span class="text-lg sm:text-xl font-extrabold text-sky-300">${formatBRL(m.jhonyPaid)}</span>
            </div>
            <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
              <span class="text-[11px] text-slate-400 block">Acumulado ${escapeHtml(yearStr)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-white">${formatBRL(y.yearJhonyPaid)}</span>
            </div>
          </div>
          <div class="text-[11px] text-slate-400">Participação anual do Jhony: <strong class="text-sky-300">${jhonyYearPct}%</strong> do total pago em ${escapeHtml(yearStr)}.</div>
        </div>

        <!-- Card Nicole -->
        <div class="bg-[#161f33] border border-pink-500/30 rounded-2xl p-4 sm:p-5 space-y-3">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <div class="w-9 h-9 rounded-xl bg-pink-500/20 text-pink-300 flex items-center justify-center font-extrabold text-sm">N</div>
              <div>
                <h3 class="text-base font-bold text-white">Gastos da Nicole</h3>
                <p class="text-xs text-slate-400">Pagamentos sob responsabilidade da Nicole</p>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-full text-xs font-bold bg-pink-500/15 text-pink-300">${nicoleMonthPct}% no mês</span>
          </div>

          <div class="grid grid-cols-2 gap-3 pt-1">
            <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
              <span class="text-[11px] text-slate-400 block">Pago em ${escapeHtml(formatMonthLabel(state.selectedMonth))}</span>
              <span class="text-lg sm:text-xl font-extrabold text-pink-300">${formatBRL(m.nicolePaid)}</span>
            </div>
            <div class="bg-slate-900/80 rounded-xl p-3 border border-slate-800">
              <span class="text-[11px] text-slate-400 block">Acumulado ${escapeHtml(yearStr)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-white">${formatBRL(y.yearNicolePaid)}</span>
            </div>
          </div>
          <div class="text-[11px] text-slate-400">Participação anual da Nicole: <strong class="text-pink-300">${nicoleYearPct}%</strong> do total pago em ${escapeHtml(yearStr)}.</div>
        </div>
      `;

      document.getElementById('chartMonthLabel').textContent = formatMonthLabel(state.selectedMonth);
      document.getElementById('chartYearLabel').textContent = `Ano ${yearStr}`;

      renderCharts(m, y);
      renderInstallmentsOverview();
    }

    function renderCharts(monthMetrics, yearMetrics) {
      const catEntries = Object.entries(monthMetrics.byCategoryPaid).sort((a, b) => b[1] - a[1]);
      const monthCanvas = document.getElementById('chartMonthByCategory');
      const monthFallback = document.getElementById('fallbackMonthChart');

      const yearCanvas = document.getElementById('chartYearEvolution');
      const yearFallback = document.getElementById('fallbackYearChart');

      if (typeof Chart === 'undefined') {
        // Fallback visual sem Chart.js caso offline
        monthCanvas.classList.add('hidden');
        monthFallback.classList.remove('hidden');
        const maxCat = Math.max(1, ...catEntries.map(([, v]) => v));
        monthFallback.innerHTML = catEntries.length
          ? catEntries.map(([cat, val]) => `
              <div class="space-y-1">
                <div class="flex justify-between text-xs"><span class="text-slate-300 font-medium">${escapeHtml(cat)}</span><span class="font-bold text-white">${formatBRL(val)}</span></div>
                <div class="h-2 bg-slate-800 rounded-full overflow-hidden"><div class="h-full bg-indigo-500 rounded-full" style="width:${Math.round((val / maxCat) * 100)}%"></div></div>
              </div>
            `).join('')
          : `<p class="text-xs text-slate-400 text-center py-8">Nenhum pagamento registrado neste mês ainda.</p>`;

        yearCanvas.classList.add('hidden');
        yearFallback.classList.remove('hidden');
        const maxM = Math.max(1, ...yearMetrics.monthlySeries.map(item => item.total));
        yearFallback.innerHTML = yearMetrics.monthlySeries.map(item => `
          <div class="flex items-center gap-2 text-xs">
            <span class="w-9 text-slate-400 uppercase font-semibold">${escapeHtml(item.shortLabel)}</span>
            <div class="flex-1 h-2 bg-slate-800 rounded-full overflow-hidden">
              <div class="h-full bg-sky-400 rounded-full" style="width:${Math.round((item.total / maxM) * 100)}%"></div>
            </div>
            <span class="w-20 text-right font-semibold text-slate-200">${formatBRL(item.total)}</span>
          </div>
        `).join('');
        return;
      }

      monthCanvas.classList.remove('hidden');
      monthFallback.classList.add('hidden');
      yearCanvas.classList.remove('hidden');
      yearFallback.classList.add('hidden');

      if (monthChartInstance) monthChartInstance.destroy();
      if (yearChartInstance) yearChartInstance.destroy();

      const labelsCat = catEntries.length > 0 ? catEntries.map(([k]) => k) : ['Sem pagamentos'];
      const dataCat = catEntries.length > 0 ? catEntries.map(([, v]) => v) : [0];
      const colorsCat = catEntries.length > 0
        ? catEntries.map(([k]) => getCategoryMeta(k).color)
        : ['#334155'];

      monthChartInstance = new Chart(monthCanvas, {
        type: 'doughnut',
        data: {
          labels: labelsCat,
          datasets: [{
            data: dataCat,
            backgroundColor: colorsCat,
            borderColor: '#161f33',
            borderWidth: 2
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          cutout: '62%',
          plugins: {
            legend: {
              position: 'bottom',
              labels: { color: '#cbd5e1', boxWidth: 12, padding: 12, font: { size: 11 } }
            },
            tooltip: {
              callbacks: {
                label: ctx => ` ${ctx.label}: ${formatBRL(ctx.parsed)}`
              }
            }
          }
        }
      });

      yearChartInstance = new Chart(yearCanvas, {
        type: 'bar',
        data: {
          labels: yearMetrics.monthlySeries.map(mItem => mItem.shortLabel.toUpperCase()),
          datasets: [
            {
              label: 'Jhony',
              data: yearMetrics.monthlySeries.map(mItem => mItem.jhony),
              backgroundColor: '#38bdf8',
              borderRadius: 6
            },
            {
              label: 'Nicole',
              data: yearMetrics.monthlySeries.map(mItem => mItem.nicole),
              backgroundColor: '#f472b6',
              borderRadius: 6
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          scales: {
            x: {
              stacked: true,
              grid: { display: false },
              ticks: { color: '#94a3b8', font: { size: 11 } }
            },
            y: {
              stacked: true,
              grid: { color: 'rgba(148, 163, 184, 0.1)' },
              ticks: {
                color: '#94a3b8',
                font: { size: 11 },
                callback: val => 'R$ ' + Number(val).toLocaleString('pt-BR')
              }
            }
          },
          plugins: {
            legend: {
              labels: { color: '#cbd5e1', boxWidth: 12, font: { size: 11 } }
            },
            tooltip: {
              callbacks: {
                label: ctx => ` ${ctx.dataset.label}: ${formatBRL(ctx.parsed.y)}`
              }
            }
          }
        }
      });
    }

    function renderInstallmentsOverview() {
      const container = document.getElementById('installmentsOverviewContainer');
      const withDeadline = state.debts.filter(d => !d.closedMonth && d.deadline && (d.deadline.installments || d.deadline.endMonth));

      if (withDeadline.length === 0) {
        container.innerHTML = `
          <div class="col-span-full text-xs text-slate-400 bg-slate-900/60 border border-slate-800 rounded-xl p-4 flex items-center justify-between gap-2">
            <span>Nenhuma conta com prazo definido ainda. Ao criar ou editar uma conta, você pode informar parcelas ou mês final (opcional).</span>
          </div>
        `;
        return;
      }

      container.innerHTML = withDeadline.map(debt => {
        const info = getDeadlineInfo(debt, state.selectedMonth);
        return `
          <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3.5 flex items-center justify-between gap-3">
            <div>
              <div class="font-bold text-sm text-white">${escapeHtml(debt.name)}</div>
              <div class="text-xs text-slate-400 mt-0.5">
                Responsável: <span class="${debt.owner === 'Jhony' ? 'text-sky-300' : 'text-pink-300'} font-semibold">${escapeHtml(debt.owner)}</span>
                ${info.endYM ? ` • Fim previsto: <strong class="text-slate-200">${escapeHtml(formatMonthLabel(info.endYM))}</strong>` : ''}
              </div>
            </div>
            <div class="text-right shrink-0">
              ${info.currentParcel && info.total
                ? `<div class="text-xs font-extrabold text-amber-300">Parcela ${info.currentParcel}/${info.total}</div>`
                : info.total
                ? `<div class="text-xs font-extrabold text-amber-300">${info.total} parcelas</div>`
                : ''}
              ${info.remainingMonths !== null
                ? `<div class="text-[11px] text-slate-400">${info.remainingMonths} ${info.remainingMonths === 1 ? 'mês restante' : 'meses restantes'}</div>`
                : ''}
            </div>
          </div>
        `;
      }).join('');
    }

    function renderCategoriesAnnualTab() {
      const yearStr = state.selectedYear || state.selectedMonth.split('-')[0];
      const monthMetrics = computeMonthMetrics(state.selectedMonth, state.ownerFilter);
      const yearMetrics = computeYearMetrics(yearStr);

      // Filtra o acumulado anual se o usuário estiver filtrando Jhony ou Nicole
      const filteredYearByCategory = {};
      if (state.ownerFilter === 'ALL') {
        Object.assign(filteredYearByCategory, yearMetrics.yearByCategory);
      } else {
        const months = Array.from({ length: 12 }, (_, idx) => `${yearStr}-${String(idx + 1).padStart(2, '0')}`);
        months.forEach(ym => {
          state.debts.forEach(debt => {
            if (debt.owner !== state.ownerFilter) return;
            const entry = getPaymentEntry(ym, debt);
            if (entry.paid) {
              filteredYearByCategory[debt.category] = (filteredYearByCategory[debt.category] || 0) + (Number(entry.amount) || 0);
            }
          });
        });
      }

      const allCats = Array.from(new Set([
        ...state.categories,
        ...Object.keys(monthMetrics.byCategoryPaid),
        ...Object.keys(filteredYearByCategory)
      ]));

      const maxYearCat = Math.max(1, ...allCats.map(c => filteredYearByCategory[c] || 0));

      document.getElementById('categoriesAnnualGrid').innerHTML = allCats.map(cat => {
        const meta = getCategoryMeta(cat);
        const monthVal = monthMetrics.byCategoryPaid[cat] || 0;
        const yearVal = filteredYearByCategory[cat] || 0;
        const barWidth = Math.round((yearVal / maxYearCat) * 100);

        return `
          <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-4 sm:p-5 space-y-3">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2.5 min-w-0">
                <span class="w-3.5 h-3.5 rounded-full shrink-0" style="background:${meta.color}"></span>
                <h3 class="text-sm sm:text-base font-bold text-white truncate">${escapeHtml(cat)}</h3>
              </div>
              <span class="text-[11px] px-2 py-0.5 rounded-full border ${meta.badgeBg} font-medium shrink-0">
                ${state.ownerFilter === 'ALL' ? 'Casal' : escapeHtml(state.ownerFilter)}
              </span>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                <span class="text-[11px] text-slate-400 block">Pago em ${escapeHtml(formatMonthLabel(state.selectedMonth))}</span>
                <span class="text-base sm:text-lg font-extrabold text-emerald-400">${formatBRL(monthVal)}</span>
              </div>
              <div class="bg-slate-900/80 border border-slate-800 rounded-xl p-3">
                <span class="text-[11px] text-slate-400 block">Acumulado Ano ${escapeHtml(yearStr)}</span>
                <span class="text-base sm:text-lg font-extrabold text-indigo-300">${formatBRL(yearVal)}</span>
              </div>
            </div>

            <div class="h-1.5 bg-slate-800 rounded-full overflow-hidden">
              <div class="h-full rounded-full transition-all duration-300" style="width:${barWidth}%; background:${meta.color}"></div>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderClosedDebtsTab() {
      const closedList = state.debts.filter(d => Boolean(d.closedMonth));
      const container = document.getElementById('closedDebtsContainer');

      if (closedList.length === 0) {
        container.innerHTML = `
          <div class="bg-[#161f33] border border-[#25314d] rounded-2xl p-8 text-center">
            <p class="text-sm font-semibold text-slate-300">Nenhuma conta encerrada até o momento.</p>
            <p class="text-xs text-slate-400 mt-1">Quando uma dívida acabar ou for quitada, clique no ícone de arquivo (fechar conta) para encerrá-la a partir de um mês específico.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = closedList.map(debt => {
        const meta = getCategoryMeta(debt.category);
        return `
          <div class="bg-[#161f33] border border-slate-700/80 rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
            <div>
              <div class="flex flex-wrap items-center gap-2">
                <span class="font-bold text-base text-slate-200">${escapeHtml(debt.name)}</span>
                <span class="px-2 py-0.5 rounded-full text-[11px] font-bold ${
                  debt.owner === 'Jhony' ? 'bg-sky-500/15 text-sky-300' : 'bg-pink-500/15 text-pink-300'
                }">${escapeHtml(debt.owner)}</span>
                <span class="px-2 py-0.5 rounded-full text-[11px] border ${meta.badgeBg}">${escapeHtml(debt.category)}</span>
                <span class="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30">
                  Encerrada em ${escapeHtml(formatMonthLabel(debt.closedMonth))}
                </span>
              </div>
              ${debt.closeReason ? `<p class="text-xs text-slate-400 mt-1">Motivo: ${escapeHtml(debt.closeReason)}</p>` : ''}
            </div>

            <button
              type="button"
              data-reopen-debt="${escapeHtml(debt.id)}"
              class="inline-flex items-center justify-center gap-1.5 px-3.5 py-2 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/35 text-indigo-300 border border-indigo-500/30 text-xs font-bold transition self-start sm:self-auto"
            >
              <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
              <span>Reabrir Conta</span>
            </button>
          </div>
        `;
      }).join('');
    }

    // =========================================================================
    // MODAIS: CRIAR/EDITAR DÍVIDA E FECHAR CONTA
    // =========================================================================
    function openNewDebtModal(editDebtId = null) {
      const modal = document.getElementById('debtModal');
      const form = document.getElementById('debtForm');
      form.reset();
      document.getElementById('newCategoryBox').classList.add('hidden');
      document.getElementById('deadlineFields').classList.add('hidden');
      document.getElementById('debtHasDeadline').checked = false;

      // Preenche categorias + opção criar nova
      const catSelect = document.getElementById('debtCategory');
      catSelect.innerHTML = [
        ...state.categories.map(c => `<option value="${escapeHtml(c)}">${escapeHtml(c)}</option>`),
        `<option value="__NEW__">+ Criar nova categoria...</option>`
      ].join('');

      if (editDebtId) {
        const debt = state.debts.find(d => d.id === editDebtId);
        if (!debt) return;
        document.getElementById('debtModalTitle').textContent = 'Editar Conta / Dívida';
        document.getElementById('debtEditId').value = debt.id;
        document.getElementById('debtName').value = debt.name;
        catSelect.value = debt.category;
        setOwnerChoiceUI(debt.owner);
        document.getElementById('debtDefaultAmount').value = debt.defaultAmount > 0 ? debt.defaultAmount : '';
        document.getElementById('debtStartMonth').value = debt.startMonth || state.selectedMonth;

        if (debt.deadline && (debt.deadline.installments || debt.deadline.endMonth)) {
          document.getElementById('debtHasDeadline').checked = true;
          document.getElementById('deadlineFields').classList.remove('hidden');
          document.getElementById('debtInstallments').value = debt.deadline.installments || '';
          document.getElementById('debtEndMonth').value = debt.deadline.endMonth || '';
        }
      } else {
        document.getElementById('debtModalTitle').textContent = 'Nova Conta / Dívida';
        document.getElementById('debtEditId').value = '';
        setOwnerChoiceUI(state.ownerFilter === 'Nicole' ? 'Nicole' : 'Jhony');
        document.getElementById('debtStartMonth').value = state.selectedMonth;
      }

      modal.classList.remove('hidden');
      modal.classList.add('flex');
      if (window.lucide) window.lucide.createIcons();
    }

    function closeDebtModal() {
      const modal = document.getElementById('debtModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function setOwnerChoiceUI(owner) {
      document.getElementById('debtOwner').value = owner;
      document.querySelectorAll('.owner-choice-btn').forEach(btn => {
        const chosen = btn.dataset.ownerChoice === owner;
        if (btn.dataset.ownerChoice === 'Jhony') {
          btn.className = 'owner-choice-btn py-2 rounded-lg text-xs font-bold transition ' + (
            chosen
              ? 'bg-sky-500/25 text-sky-200 border border-sky-400/50'
              : 'text-slate-400 hover:text-sky-300'
          );
        } else {
          btn.className = 'owner-choice-btn py-2 rounded-lg text-xs font-bold transition ' + (
            chosen
              ? 'bg-pink-500/25 text-pink-200 border border-pink-400/50'
              : 'text-slate-400 hover:text-pink-300'
          );
        }
      });
    }

    function openCloseDebtModal(debtId) {
      const debt = state.debts.find(d => d.id === debtId);
      if (!debt) return;
      document.getElementById('closeDebtTargetId').value = debt.id;
      document.getElementById('closeDebtSubtitle').textContent = `${debt.name} (${debt.owner})`;
      // Sugere o próximo mês caso já esteja no mês atual, ou o mês selecionado
      document.getElementById('closeDebtMonth').value = debt.closedMonth || shiftYearMonth(state.selectedMonth, 1);
      document.getElementById('closeDebtReason').value = debt.closeReason || '';

      const modal = document.getElementById('closeDebtModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      if (window.lucide) window.lucide.createIcons();
    }

    function closeCloseDebtModal() {
      const modal = document.getElementById('closeDebtModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // =========================================================================
    // BACKUP / RESTAURAÇÃO JSON + PWA IN-MEMORY
    // =========================================================================
    function exportJsonBackup() {
      const payload = {
        app: 'FinancasJhonyNicole',
        exportedAt: new Date().toISOString(),
        data: state
      };
      const blob = new Blob([JSON.stringify(payload, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      const stamp = new Date().toISOString().slice(0, 10);
      a.href = url;
      a.download = `backup-financas-jhony-nicole-${stamp}.json`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
      showToast('Backup JSON exportado com sucesso!', 'success');
    }

    function importJsonBackup(file) {
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || ''));
          const incoming = parsed.data && typeof parsed.data === 'object' ? parsed.data : parsed;
          if (!Array.isArray(incoming.debts) || typeof incoming.payments !== 'object') {
            throw new Error('Formato de backup inválido.');
          }
          const base = createDefaultState();
          state = {
            ...base,
            ...incoming,
            categories: Array.isArray(incoming.categories) && incoming.categories.length > 0
              ? Array.from(new Set([...base.categories, ...incoming.categories]))
              : base.categories
          };
          saveState();
          renderAll();
          showToast('Backup restaurado com sucesso!', 'success');
        } catch (err) {
          console.error(err);
          showToast('Não foi possível ler o arquivo JSON selecionado.', 'error');
        }
      };
      reader.readAsText(file);
    }

    function setupPwaInMemory() {
      // Gera ícone SVG de alta definição baseado na imagem enviada (prancheta verde, folha com gráfico e moedas '$')
      const appIconSvg = `
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 512 512">
          <rect width="512" height="512" rx="112" fill="#ffffff"/>
          <g transform="translate(256, 258) rotate(-14) translate(-256, -258)">
            <!-- Sombra suave da prancheta -->
            <rect x="136" y="102" width="248" height="326" rx="28" fill="#15803d" opacity="0.22"/>
            <!-- Corpo da prancheta verde vibrante -->
            <rect x="130" y="92" width="248" height="326" rx="26" fill="#76d61c" stroke="#5bb30d" stroke-width="6"/>
            <!-- Clipe cinza superior -->
            <rect x="206" y="72" width="96" height="36" rx="10" fill="#cbd5e1" stroke="#94a3b8" stroke-width="4"/>
            <circle cx="254" cy="86" r="7" fill="#64748b"/>
            <!-- Folha branca inclinada/sobreposta -->
            <rect x="158" y="128" width="194" height="266" rx="14" fill="#ffffff" stroke="#e2e8f0" stroke-width="4"/>
            <!-- Linhas de checklist -->
            <rect x="180" y="156" width="28" height="28" rx="5" fill="#cbd5e1"/>
            <rect x="220" y="160" width="104" height="10" rx="5" fill="#cbd5e1"/>
            <rect x="220" y="176" width="76" height="8" rx="4" fill="#e2e8f0"/>

            <rect x="180" y="200" width="28" height="28" rx="5" fill="#cbd5e1"/>
            <rect x="220" y="204" width="104" height="10" rx="5" fill="#cbd5e1"/>
            <rect x="220" y="220" width="84" height="8" rx="4" fill="#e2e8f0"/>

            <!-- Gráfico de crescimento com seta -->
            <path d="M180 342 L180 304 L210 282 L236 296 L274 260 L274 342 Z" fill="#94a3b8" opacity="0.55"/>
            <path d="M182 274 L234 252 L266 236" fill="none" stroke="#64748b" stroke-width="8" stroke-linecap="round" stroke-linejoin="round"/>
            <polygon points="282,228 258,226 270,248" fill="#64748b"/>

            <!-- Barrinhas coloridas ao lado do gráfico -->
            <rect x="288" y="256" width="14" height="14" rx="3" fill="#ec4899"/>
            <rect x="308" y="259" width="32" height="8" rx="4" fill="#cbd5e1"/>

            <rect x="288" y="280" width="14" height="14" rx="3" fill="#84cc16"/>
            <rect x="308" y="283" width="32" height="8" rx="4" fill="#cbd5e1"/>

            <rect x="288" y="304" width="14" height="14" rx="3" fill="#16a34a"/>
            <rect x="308" y="307" width="32" height="8" rx="4" fill="#cbd5e1"/>
          </g>

          <!-- Moeda dourada esquerda -->
          <g transform="translate(96, 266)">
            <ellipse cx="0" cy="4" rx="54" ry="54" fill="#ca8a04"/>
            <circle cx="0" cy="0" r="52" fill="#facc15" stroke="#eab308" stroke-width="6"/>
            <circle cx="0" cy="0" r="41" fill="none" stroke="#fef08a" stroke-width="3" opacity="0.75"/>
            <text x="0" y="19" text-anchor="middle" fill="#eab308" font-family="Inter, Arial, sans-serif" font-size="56" font-weight="900">$</text>
          </g>

          <!-- Moeda dourada direita -->
          <g transform="translate(422, 188)">
            <ellipse cx="0" cy="4" rx="52" ry="52" fill="#ca8a04"/>
            <circle cx="0" cy="0" r="50" fill="#facc15" stroke="#eab308" stroke-width="6"/>
            <circle cx="0" cy="0" r="39" fill="none" stroke="#fef08a" stroke-width="3" opacity="0.75"/>
            <text x="0" y="18" text-anchor="middle" fill="#eab308" font-family="Inter, Arial, sans-serif" font-size="54" font-weight="900">$</text>
          </g>
        </svg>
      `.trim();

      const svgDataUrl = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(appIconSvg);

      // Aplica no favicon, apple-touch-icon e prévias visuais
      const faviconEl = document.getElementById('faviconLink');
      const appleIconEl = document.getElementById('appleTouchIconLink');
      const headerIconImg = document.getElementById('headerAppIconImg');
      const previewIconImg = document.getElementById('pwaPreviewIconImg');

      if (faviconEl) faviconEl.href = svgDataUrl;
      if (appleIconEl) appleIconEl.href = svgDataUrl;
      if (headerIconImg) headerIconImg.src = svgDataUrl;
      if (previewIconImg) previewIconImg.src = svgDataUrl;

      // Gera Web App Manifest dinamicamente via Blob URL
      try {
        const manifest = {
          name: 'Controle Financeiro — Jhony & Nicole',
          short_name: 'Finanças J&N',
          description: 'Controle mensal e anual de despesas fixas e dívidas do casal Jhony e Nicole.',
          start_url: './',
          display: 'standalone',
          background_color: '#ffffff',
          theme_color: '#76d61c',
          lang: 'pt-BR',
          icons: [
            {
              src: svgDataUrl,
              sizes: '192x192',
              type: 'image/svg+xml',
              purpose: 'any'
            },
            {
              src: svgDataUrl,
              sizes: '512x512',
              type: 'image/svg+xml',
              purpose: 'any maskable'
            }
          ]
        };
        const blob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
        const manifestUrl = URL.createObjectURL(blob);
        const link = document.createElement('link');
        link.rel = 'manifest';
        link.href = manifestUrl;
        document.head.appendChild(link);
      } catch (e) {
        // Ignora caso ambiente restrinja blob manifest
      }

      // Registra Service Worker in-memory quando servido por HTTP/HTTPS
      if ('serviceWorker' in navigator && (location.protocol === 'https:' || location.hostname === 'localhost' || location.hostname === '127.0.0.1')) {
        const swCode = `
          const CACHE_NAME = 'financas-jn-cache-v1';
          self.addEventListener('install', event => {
            self.skipWaiting();
          });
          self.addEventListener('activate', event => {
            event.waitUntil(self.clients.claim());
          });
          self.addEventListener('fetch', event => {
            if (event.request.method !== 'GET') return;
            event.respondWith(
              fetch(event.request).then(resp => {
                const clone = resp.clone();
                caches.open(CACHE_NAME).then(cache => cache.put(event.request, clone)).catch(() => {});
                return resp;
              }).catch(() => caches.match(event.request))
            );
          });
        `;
        try {
          const swBlob = new Blob([swCode], { type: 'application/javascript' });
          const swUrl = URL.createObjectURL(swBlob);
          navigator.serviceWorker.register(swUrl).catch(() => {});
        } catch (e) {
          // Ignora se bloqueado pela origem
        }
      }

      window.addEventListener('beforeinstallprompt', e => {
        e.preventDefault();
        deferredPwaPrompt = e;
        const installBtn = document.getElementById('btnInstallPwa');
        if (installBtn) {
          installBtn.classList.remove('hidden');
          installBtn.classList.add('inline-flex');
        }
      });
    }

    // =========================================================================
    // EVENT LISTENERS GLOBAIS
    // =========================================================================
    function bindEvents() {
      // Seletor de mês/ano
      document.getElementById('monthPicker').addEventListener('change', e => {
        if (!e.target.value) return;
        state.selectedMonth = e.target.value;
        state.selectedYear = e.target.value.split('-')[0];
        saveState();
        renderAll();
      });

      document.getElementById('btnPrevMonth').addEventListener('click', () => {
        state.selectedMonth = shiftYearMonth(state.selectedMonth, -1);
        state.selectedYear = state.selectedMonth.split('-')[0];
        saveState();
        renderAll();
      });

      document.getElementById('btnNextMonth').addEventListener('click', () => {
        state.selectedMonth = shiftYearMonth(state.selectedMonth, 1);
        state.selectedYear = state.selectedMonth.split('-')[0];
        saveState();
        renderAll();
      });

      document.getElementById('btnCurrentMonth').addEventListener('click', () => {
        const nowYM = getCurrentYearMonth();
        state.selectedMonth = nowYM;
        state.selectedYear = nowYM.split('-')[0];
        saveState();
        renderAll();
        showToast(`Voltou para ${formatMonthLabel(nowYM)}`, 'info');
      });

      // Filtro de responsável (Todos / Jhony / Nicole)
      document.querySelectorAll('.owner-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.ownerFilter = btn.dataset.ownerFilter;
          saveState();
          renderAll();
        });
      });

      // Filtro de status (Todas / Pendentes / Pagas)
      document.querySelectorAll('.status-filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.statusFilter = btn.dataset.statusFilter;
          saveState();
          renderAll();
        });
      });

      // Busca
      document.getElementById('searchDebtsInput').addEventListener('input', e => {
        state.searchQuery = e.target.value;
        renderChecklistTab();
        if (window.lucide) window.lucide.createIcons();
      });

      // Abas de navegação
      document.querySelectorAll('.nav-tab-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.activeTab = btn.dataset.tab;
          saveState();
          renderAll();
        });
      });

      // Seletor de ano na aba "Por Tipo / Ano"
      document.getElementById('yearSelect').addEventListener('change', e => {
        state.selectedYear = e.target.value;
        saveState();
        renderCategoriesAnnualTab();
      });

      // Delegação de eventos na lista de contas
      const listContainer = document.getElementById('debtsListContainer');
      listContainer.addEventListener('click', e => {
        const toggleBtn = e.target.closest('[data-toggle-paid]');
        if (toggleBtn) {
          const debtId = toggleBtn.dataset.togglePaid;
          const debt = state.debts.find(d => d.id === debtId);
          if (!debt) return;
          const currentEntry = getPaymentEntry(state.selectedMonth, debt);
          const inputEl = listContainer.querySelector(`[data-amount-input="${debtId}"]`);
          const currentAmount = inputEl ? (parseFloat(inputEl.value) || 0) : currentEntry.amount;
          const nextPaid = !currentEntry.paid;

          setPaymentEntry(state.selectedMonth, debtId, {
            paid: nextPaid,
            amount: currentAmount,
            paidAt: nextPaid ? new Date().toISOString() : null
          });
          renderAll();
          showToast(
            nextPaid
              ? `${debt.name} marcada como PAGA (${formatBRL(currentAmount)})`
              : `${debt.name} marcada como pendente`,
            nextPaid ? 'success' : 'info'
          );
          return;
        }

        const cycleOwnerBtn = e.target.closest('[data-cycle-owner]');
        if (cycleOwnerBtn) {
          const debtId = cycleOwnerBtn.dataset.cycleOwner;
          const debt = state.debts.find(d => d.id === debtId);
          if (!debt) return;
          debt.owner = debt.owner === 'Jhony' ? 'Nicole' : 'Jhony';
          saveState();
          renderAll();
          showToast(`${debt.name} agora é de responsabilidade de ${debt.owner}`, 'info');
          return;
        }

        const editBtn = e.target.closest('[data-edit-debt]');
        if (editBtn) {
          openNewDebtModal(editBtn.dataset.editDebt);
          return;
        }

        const closeBtn = e.target.closest('[data-close-debt]');
        if (closeBtn) {
          openCloseDebtModal(closeBtn.dataset.closeDebt);
        }
      });

      // Atualização automática de valor digitado no mês
      listContainer.addEventListener('input', e => {
        const amountInput = e.target.closest('[data-amount-input]');
        if (!amountInput) return;
        const debtId = amountInput.dataset.amountInput;
        const debt = state.debts.find(d => d.id === debtId);
        if (!debt) return;
        const entry = getPaymentEntry(state.selectedMonth, debt);
        const newAmount = Math.max(0, parseFloat(amountInput.value) || 0);

        setPaymentEntry(state.selectedMonth, debtId, {
          paid: entry.paid,
          amount: newAmount,
          paidAt: entry.paidAt
        });
        renderQuickSummaryStrip();
      });

      // Reabrir conta encerrada
      document.getElementById('closedDebtsContainer').addEventListener('click', e => {
        const reopenBtn = e.target.closest('[data-reopen-debt]');
        if (!reopenBtn) return;
        const debt = state.debts.find(d => d.id === reopenBtn.dataset.reopenDebt);
        if (!debt) return;
        debt.closedMonth = null;
        debt.closeReason = '';
        saveState();
        renderAll();
        showToast(`${debt.name} foi reaberta!`, 'success');
      });

      // Modal Nova/Editar Conta
      document.getElementById('btnOpenNewDebt').addEventListener('click', () => openNewDebtModal(null));
      document.getElementById('btnCloseDebtModal').addEventListener('click', closeDebtModal);
      document.getElementById('btnCancelDebtModal').addEventListener('click', closeDebtModal);

      document.querySelectorAll('.owner-choice-btn').forEach(btn => {
        btn.addEventListener('click', () => setOwnerChoiceUI(btn.dataset.ownerChoice));
      });

      document.getElementById('debtCategory').addEventListener('change', e => {
        const box = document.getElementById('newCategoryBox');
        if (e.target.value === '__NEW__') {
          box.classList.remove('hidden');
          document.getElementById('newCategoryName').focus();
        } else {
          box.classList.add('hidden');
        }
      });

      document.getElementById('btnConfirmNewCategory').addEventListener('click', () => {
        const nameInput = document.getElementById('newCategoryName');
        const newCat = nameInput.value.trim();
        if (!newCat) {
          showToast('Digite o nome da nova categoria.', 'error');
          return;
        }
        if (!state.categories.includes(newCat)) {
          state.categories.push(newCat);
          getCategoryMeta(newCat);
          saveState();
        }
        const select = document.getElementById('debtCategory');
        const optionExists = Array.from(select.options).some(o => o.value === newCat);
        if (!optionExists) {
          const opt = document.createElement('option');
          opt.value = newCat;
          opt.textContent = newCat;
          select.insertBefore(opt, select.lastElementChild);
        }
        select.value = newCat;
        nameInput.value = '';
        document.getElementById('newCategoryBox').classList.add('hidden');
        showToast(`Categoria "${newCat}" adicionada!`, 'success');
      });

      document.getElementById('debtHasDeadline').addEventListener('change', e => {
        document.getElementById('deadlineFields').classList.toggle('hidden', !e.target.checked);
      });

      // Calcula mês final automaticamente quando preenche parcelas + mês de início
      document.getElementById('debtInstallments').addEventListener('input', e => {
        const parcels = parseInt(e.target.value, 10);
        const startYM = document.getElementById('debtStartMonth').value || state.selectedMonth;
        if (parcels > 0 && startYM) {
          document.getElementById('debtEndMonth').value = shiftYearMonth(startYM, parcels - 1);
        }
      });

      document.getElementById('debtForm').addEventListener('submit', e => {
        e.preventDefault();
        const editId = document.getElementById('debtEditId').value;
        const name = document.getElementById('debtName').value.trim();
        let category = document.getElementById('debtCategory').value;
        if (category === '__NEW__') {
          const typed = document.getElementById('newCategoryName').value.trim();
          category = typed || 'Outras Despesas';
          if (!state.categories.includes(category)) state.categories.push(category);
        }
        const owner = document.getElementById('debtOwner').value || 'Jhony';
        const defaultAmount = Math.max(0, parseFloat(document.getElementById('debtDefaultAmount').value) || 0);
        const startMonth = document.getElementById('debtStartMonth').value || state.selectedMonth;

        const hasDeadline = document.getElementById('debtHasDeadline').checked;
        let deadline = null;
        if (hasDeadline) {
          const installments = parseInt(document.getElementById('debtInstallments').value, 10) || null;
          const endMonth = document.getElementById('debtEndMonth').value || null;
          if (installments || endMonth) {
            deadline = { installments, endMonth };
          }
        }

        if (!name) {
          showToast('Informe o nome da conta.', 'error');
          return;
        }

        if (editId) {
          const idx = state.debts.findIndex(d => d.id === editId);
          if (idx !== -1) {
            state.debts[idx] = {
              ...state.debts[idx],
              name,
              category,
              owner,
              defaultAmount,
              startMonth,
              deadline
            };
          }
          showToast(`Conta "${name}" atualizada!`, 'success');
        } else {
          const newDebt = {
            id: 'debt-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
            name,
            category,
            owner,
            defaultAmount,
            startMonth,
            deadline,
            closedMonth: null,
            closeReason: ''
          };
          state.debts.push(newDebt);
          showToast(`Conta "${name}" adicionada!`, 'success');
        }

        saveState();
        closeDebtModal();
        renderAll();
      });

      // Modal Fechar Conta
      document.getElementById('btnCloseCloseDebtModal').addEventListener('click', closeCloseDebtModal);
      document.getElementById('btnCancelCloseDebt').addEventListener('click', closeCloseDebtModal);

      document.getElementById('closeDebtForm').addEventListener('submit', e => {
        e.preventDefault();
        const debtId = document.getElementById('closeDebtTargetId').value;
        const closeMonth = document.getElementById('closeDebtMonth').value;
        const reason = document.getElementById('closeDebtReason').value.trim();

        const debt = state.debts.find(d => d.id === debtId);
        if (!debt || !closeMonth) return;

        debt.closedMonth = closeMonth;
        debt.closeReason = reason;
        saveState();
        closeCloseDebtModal();
        renderAll();
        showToast(`"${debt.name}" encerrada a partir de ${formatMonthLabel(closeMonth)}.`, 'info');
      });

      // Modal Configurações / Backup / PWA
      document.getElementById('btnOpenSettings').addEventListener('click', () => {
        const m = document.getElementById('settingsModal');
        m.classList.remove('hidden');
        m.classList.add('flex');
        if (window.lucide) window.lucide.createIcons();
      });

      document.getElementById('btnCloseSettingsModal').addEventListener('click', () => {
        const m = document.getElementById('settingsModal');
        m.classList.add('hidden');
        m.classList.remove('flex');
      });

      document.getElementById('btnExportJson').addEventListener('click', exportJsonBackup);

      document.getElementById('inputImportJson').addEventListener('change', e => {
        const file = e.target.files?.[0];
        if (file) importJsonBackup(file);
        e.target.value = '';
      });

      document.getElementById('btnResetDemoData').addEventListener('click', () => {
        state = createDefaultState();
        saveState();
        renderAll();
        showToast('Dados restaurados para a lista inicial das anotações!', 'info');
      });

      document.getElementById('btnInstallPwa').addEventListener('click', async () => {
        if (!deferredPwaPrompt) return;
        deferredPwaPrompt.prompt();
        const choice = await deferredPwaPrompt.userChoice;
        if (choice.outcome === 'accepted') {
          showToast('Aplicativo instalado na tela inicial!', 'success');
        }
        deferredPwaPrompt = null;
        document.getElementById('btnInstallPwa').classList.add('hidden');
      });
    }

    // Inicialização
    window.addEventListener('DOMContentLoaded', () => {
      setupPwaInMemory();
      bindEvents();
      renderAll();
    });
  </script>
</body>
</html>
