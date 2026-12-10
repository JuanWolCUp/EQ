[english_quest_2_1.html](https://github.com/user-attachments/files/36182045/english_quest_2_1.html)
<!DOCTYPE html>
<html lang="es" class="light">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ENGLISH QUEST 2.0 — Videojuego Educativo Interactivo</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@500;600;700;800;900&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            display: ['Fredoka', 'Nunito', 'sans-serif'],
            sans: ['Nunito', 'system-ui', 'sans-serif'],
          },
          colors: {
            quest: {
              green: '#58CC02',
              greenDark: '#46A302',
              greenLight: '#D7FFB8',
              blue: '#1CB0F6',
              blueDark: '#1485BD',
              yellow: '#FFC800',
              yellowDark: '#D9A700',
              orange: '#FF9600',
              orangeDark: '#CC7700',
              purple: '#CE82FF',
              purpleDark: '#9B4FD4',
              red: '#FF4B4B',
              redDark: '#C92A2A',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* =========================================================================
       VARIABLES Y ESTÉTICA ORIGINAL (DUOLINGO + LUMO + RELIEVE + TEMAS)
       ========================================================================= */
    :root {
      --bg-app: #F7F9FA;
      --bg-card: #FFFFFF;
      --bg-subtle: #EEF2F5;
      --text-main: #27303F;
      --text-muted: #64748B;
      --border-soft: #E2E8F0;
      --shadow-card: 0 6px 0 #E2E8F0, 0 12px 24px rgba(15, 23, 42, 0.06);
    }

    html.dark {
      --bg-app: #111827;
      --bg-card: #1E293B;
      --bg-subtle: #283548;
      --text-main: #F8FAFC;
      --text-muted: #94A3B8;
      --border-soft: #334155;
      --shadow-card: 0 6px 0 #0F172A, 0 12px 24px rgba(0, 0, 0, 0.35);
    }

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      min-height: 100vh;
      background-color: var(--bg-app);
      color: var(--text-main);
      font-family: 'Nunito', system-ui, sans-serif;
      transition: background-color 0.25s ease, color 0.25s ease;
      overflow-x: hidden;
    }

    .quest-card {
      background-color: var(--bg-card);
      border: 2px solid var(--border-soft);
      border-radius: 24px;
      box-shadow: var(--shadow-card);
      transition: transform 0.2s ease, background-color 0.25s ease, border-color 0.25s ease;
    }

    /* Botones con relieve táctil estilo videojuego */
    .btn-3d {
      border-radius: 18px;
      font-weight: 800;
      letter-spacing: 0.03em;
      transition: transform 0.12s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.15s ease, box-shadow 0.12s ease;
      cursor: pointer;
      user-select: none;
    }

    .btn-3d:hover:not(:disabled) {
      filter: brightness(1.04);
      transform: translateY(-2px);
    }

    .btn-3d:active:not(:disabled) {
      transform: translateY(4px);
    }

    .btn-3d:disabled {
      opacity: 0.45;
      cursor: not-allowed;
      transform: none;
    }

    .btn-green {
      background: linear-gradient(180deg, #65DC0A 0%, #58CC02 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #46A302;
    }
    .btn-green:active:not(:disabled) {
      box-shadow: 0 1px 0 #46A302;
    }

    .btn-blue {
      background: linear-gradient(180deg, #2BC0FF 0%, #1CB0F6 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #1485BD;
    }
    .btn-blue:active:not(:disabled) {
      box-shadow: 0 1px 0 #1485BD;
    }

    .btn-yellow {
      background: linear-gradient(180deg, #FFD426 0%, #FFC800 100%);
      color: #3B2800;
      box-shadow: 0 5px 0 #D9A700;
    }
    .btn-yellow:active:not(:disabled) {
      box-shadow: 0 1px 0 #D9A700;
    }

    .btn-orange {
      background: linear-gradient(180deg, #FFA726 0%, #FF9600 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #CC7700;
    }
    .btn-orange:active:not(:disabled) {
      box-shadow: 0 1px 0 #CC7700;
    }

    .btn-purple {
      background: linear-gradient(180deg, #D89BFF 0%, #CE82FF 100%);
      color: #FFFFFF;
      box-shadow: 0 5px 0 #9B4FD4;
    }
    .btn-purple:active:not(:disabled) {
      box-shadow: 0 1px 0 #9B4FD4;
    }

    .btn-neutral {
      background-color: var(--bg-card);
      color: var(--text-main);
      border: 2px solid var(--border-soft);
      box-shadow: 0 4px 0 var(--border-soft);
    }
    .btn-neutral:active:not(:disabled) {
      box-shadow: 0 1px 0 var(--border-soft);
    }

    /* Tarjetas de opción en el juego */
    .option-card {
      background-color: var(--bg-card);
      border: 2.5px solid var(--border-soft);
      border-bottom-width: 5px;
      border-radius: 18px;
      transition: transform 0.16s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.16s ease, background-color 0.2s ease, box-shadow 0.2s ease;
    }

    .option-card:hover:not(:disabled) {
      border-color: #1CB0F6;
      background-color: rgba(28, 176, 246, 0.06);
      transform: translateY(-2px);
    }

    .option-card.selected {
      border-color: #1CB0F6;
      background-color: rgba(28, 176, 246, 0.14);
      box-shadow: 0 0 0 3px rgba(28, 176, 246, 0.22);
      animation: optionBounce 0.28s cubic-bezier(0.34, 1.56, 0.64, 1);
    }

    .option-card.correct-state {
      border-color: #58CC02 !important;
      background-color: rgba(88, 204, 2, 0.16) !important;
      box-shadow: 0 0 22px rgba(88, 204, 2, 0.35);
    }

    .option-card.wrong-state {
      border-color: #FF4B4B !important;
      background-color: rgba(255, 75, 75, 0.16) !important;
      animation: shakeError 0.42s ease;
    }

    /* Animaciones clave */
    @keyframes optionBounce {
      0% { transform: scale(0.96); }
      55% { transform: scale(1.03); }
      100% { transform: scale(1); }
    }

    @keyframes shakeError {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-5px); }
      80% { transform: translateX(5px); }
    }

    @keyframes enterQuestion {
      0% {
        opacity: 0;
        transform: translateY(18px) scale(0.985);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }

    .animate-question-enter {
      animation: enterQuestion 0.32s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes lumoFloat {
      0%, 100% { transform: translateY(0px) rotate(0deg); }
      50% { transform: translateY(-7px) rotate(1.5deg); }
    }

    .lumo-idle {
      animation: lumoFloat 3.2s ease-in-out infinite;
    }

    @keyframes lumoCelebrate {
      0%, 100% { transform: translateY(0) scale(1) rotate(0deg); }
      25% { transform: translateY(-14px) scale(1.08) rotate(-6deg); }
      50% { transform: translateY(-4px) scale(1.05) rotate(6deg); }
      75% { transform: translateY(-12px) scale(1.07) rotate(-3deg); }
    }

    .lumo-happy {
      animation: lumoCelebrate 0.65s ease;
    }

    @keyframes lumoSad {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      30% { transform: translateY(4px) rotate(-5deg); }
      70% { transform: translateY(4px) rotate(5deg); }
    }

    .lumo-sad {
      animation: lumoSad 0.5s ease;
    }

    @keyframes xpPop {
      0% { opacity: 0; transform: translateY(10px) scale(0.75); }
      25% { opacity: 1; transform: translateY(-8px) scale(1.15); }
      80% { opacity: 1; transform: translateY(-22px) scale(1); }
      100% { opacity: 0; transform: translateY(-34px) scale(0.9); }
    }

    .xp-toast-anim {
      animation: xpPop 1.05s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    @keyframes streakBurst {
      0% { transform: scale(0.8); box-shadow: 0 0 0 0 rgba(255, 150, 0, 0.7); }
      50% { transform: scale(1.12); box-shadow: 0 0 25px 8px rgba(255, 150, 0, 0.35); }
      100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(255, 150, 0, 0); }
    }

    .streak-burst {
      animation: streakBurst 0.65s ease-out;
    }

    /* Confeti / partículas ligeras */
    .particle {
      position: fixed;
      pointer-events: none;
      z-index: 60;
      border-radius: 4px;
      animation: particleFall var(--dur, 1.1s) cubic-bezier(0.2, 0.8, 0.3, 1) forwards;
    }

    @keyframes particleFall {
      0% {
        opacity: 1;
        transform: translate(0, 0) rotate(0deg) scale(1);
      }
      100% {
        opacity: 0;
        transform: translate(var(--tx, 40px), var(--ty, 130px)) rotate(var(--rot, 240deg)) scale(0.5);
      }
    }

    /* Respetar prefers-reduced-motion */
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
      .particle {
        display: none !important;
      }
    }

    /* Slider personalizado para volumen */
    input[type="range"].quest-slider {
      accent-color: #58CC02;
      height: 8px;
      border-radius: 999px;
      cursor: pointer;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col justify-between selection:bg-quest-green/25">

  <!-- Contenedor flotante para animaciones de +XP y partículas -->
  <div id="fx-layer" class="fixed inset-0 pointer-events-none z-50 overflow-hidden" aria-hidden="true"></div>

  <!-- =======================================================================
       BARRA SUPERIOR GLOBAL / DE PARTIDA
       ======================================================================= -->
  <header id="app-header" class="w-full sticky top-0 z-30 border-b-2 border-[var(--border-soft)] bg-[var(--bg-card)]/95 backdrop-blur-md">
    <div class="max-w-5xl mx-auto px-4 py-3 flex items-center justify-between gap-2 sm:gap-4">

      <!-- Izquierda: Marca en menú o Botón Salir en partida -->
      <div class="flex items-center gap-2 sm:gap-3 min-w-0">
        <button id="btn-exit-game" type="button"
          class="hidden btn-3d btn-neutral px-3 py-2 text-sm flex items-center gap-1.5 shrink-0"
          aria-label="Salir al menú principal">
          <span aria-hidden="true">✕</span>
          <span class="hidden sm:inline">SALIR</span>
        </button>

        <div id="header-brand" class="flex items-center gap-2.5 cursor-pointer" onclick="UI.goToMenu()">
          <div class="w-10 h-10 rounded-2xl bg-quest-green flex items-center justify-center shadow-[0_4px_0_#46A302] shrink-0">
            <span class="font-display font-bold text-white text-xl leading-none">EQ</span>
          </div>
          <div class="leading-tight">
            <span class="font-display font-bold text-lg sm:text-xl tracking-tight text-[var(--text-main)] block">
              ENGLISH <span class="text-quest-green">QUEST</span>
            </span>
            <span class="text-[11px] font-extrabold uppercase tracking-wider text-quest-blue block">2.0 Edition</span>
          </div>
        </div>

        <!-- Progreso de partida (visible solo durante una partida) -->
        <div id="header-game-progress" class="hidden flex-1 max-w-xs sm:max-w-sm md:max-w-md flex items-center gap-2.5 ml-1">
          <div class="w-full h-4 rounded-full bg-[var(--bg-subtle)] overflow-hidden border border-[var(--border-soft)] p-0.5">
            <div id="progress-bar-fill"
              class="h-full rounded-full bg-gradient-to-r from-quest-green to-lime-400 transition-all duration-500 ease-out"
              style="width: 0%;"></div>
          </div>
          <span id="progress-counter-text" class="text-xs sm:text-sm font-black text-[var(--text-muted)] whitespace-nowrap">
            1/10
          </span>
        </div>
      </div>

      <!-- Derecha: Estadísticas rápidas + Audio + Tema -->
      <div class="flex items-center gap-1.5 sm:gap-2.5 shrink-0">
        <!-- Racha actual -->
        <div id="streak-pill"
          class="flex items-center gap-1 px-2.5 py-1.5 rounded-2xl bg-quest-orange/15 border border-quest-orange/40 text-quest-orange font-extrabold text-xs sm:text-sm"
          title="Racha de respuestas correctas">
          <span aria-hidden="true">🔥</span>
          <span id="hud-streak">0</span>
        </div>

        <!-- XP total / partida -->
        <div id="xp-pill"
          class="relative flex items-center gap-1 px-2.5 py-1.5 rounded-2xl bg-quest-yellow/20 border border-quest-yellow/50 text-amber-600 dark:text-quest-yellow font-extrabold text-xs sm:text-sm"
          title="Puntos de experiencia (XP)">
          <span aria-hidden="true">⚡</span>
          <span id="hud-xp">0</span>
          <span class="hidden md:inline text-[11px] opacity-80">XP</span>
        </div>

        <!-- Botón Configuración de Sonido -->
        <button id="btn-open-audio" type="button"
          class="btn-3d btn-neutral w-10 h-10 flex items-center justify-center text-lg"
          title="Configuración de sonidos" aria-label="Configuración de sonidos">
          <span id="header-sound-icon">🔊</span>
        </button>

        <!-- Botón Modo Claro / Oscuro -->
        <button id="btn-toggle-theme" type="button"
          class="btn-3d btn-neutral w-10 h-10 flex items-center justify-center text-lg"
          title="Cambiar tema claro u oscuro" aria-label="Cambiar tema claro u oscuro">
          <span id="header-theme-icon">🌙</span>
        </button>
      </div>
    </div>
  </header>

  <!-- =======================================================================
       CONTENIDO PRINCIPAL
       ======================================================================= -->
  <main class="flex-1 w-full max-w-4xl mx-auto px-4 py-6 sm:py-8 flex flex-col justify-center">

    <!-- ---------------------------------------------------------------------
         VISTA 1: MENÚ PRINCIPAL (LUMO + MODOS + PROGRESO + AUDIO)
         --------------------------------------------------------------------- -->
    <section id="view-menu" class="space-y-6">

      <!-- Tarjeta Hero con Lumo y Bienvenida -->
      <div class="quest-card p-5 sm:p-8 relative overflow-hidden">
        <div class="absolute -right-10 -top-10 w-44 h-44 rounded-full bg-quest-green/10 blur-2xl pointer-events-none"></div>
        <div class="absolute -left-10 -bottom-10 w-44 h-44 rounded-full bg-quest-blue/10 blur-2xl pointer-events-none"></div>

        <div class="flex flex-col md:flex-row items-center gap-6 relative z-10">
          <!-- Mascota Lumo SVG -->
          <div class="shrink-0 flex flex-col items-center">
            <div id="lumo-menu-avatar" class="lumo-idle w-32 h-32 sm:w-36 sm:h-36">
              <!-- Ilustración vectorial original de Lumo, el camaleón -->
              <svg viewBox="0 0 180 180" class="w-full h-full drop-shadow-md" role="img" aria-label="Lumo, el camaleón mascota de English Quest">
                <!-- Cola enroscada -->
                <path d="M128 124 C156 124, 164 96, 148 82 C136 72, 122 82, 128 94 C132 102, 142 98, 140 90"
                  fill="none" stroke="#46A302" stroke-width="11" stroke-linecap="round" />
                <!-- Patas -->
                <path d="M62 132 L54 152 L42 152 M54 152 L54 157 M54 152 L65 156"
                  fill="none" stroke="#3B8E00" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" />
                <path d="M106 132 L114 152 L102 152 M114 152 L114 157 M114 152 L126 155"
                  fill="none" stroke="#3B8E00" stroke-width="8" stroke-linecap="round" stroke-linejoin="round" />
                <!-- Cuerpo de Lumo -->
                <ellipse cx="90" cy="104" rx="44" ry="34" fill="#58CC02" />
                <!-- Franja amarilla lateral -->
                <path d="M56 106 Q90 122 124 104" fill="none" stroke="#FFC800" stroke-width="7" stroke-linecap="round" opacity="0.85" />
                <!-- Cresta dorsal de colores secundarios -->
                <polygon points="74,72 80,56 87,71" fill="#1CB0F6" />
                <polygon points="88,70 95,52 102,70" fill="#FFC800" />
                <polygon points="103,73 111,57 117,76" fill="#FF9600" />
                <!-- Cabeza -->
                <circle cx="62" cy="84" r="28" fill="#65DC0A" />
                <!-- Mejilla rosada/naranja -->
                <circle cx="52" cy="93" r="6" fill="#FF9600" opacity="0.45" />
                <!-- Ojo torreta giratorio izquierdo -->
                <circle cx="66" cy="74" r="13" fill="#FFFFFF" stroke="#3B8E00" stroke-width="3.5" />
                <circle cx="64" cy="74" r="6.5" fill="#1E293B" />
                <circle cx="62" cy="71" r="2.3" fill="#FFFFFF" />
                <!-- Sonrisa amigable -->
                <path d="M40 94 Q50 104 63 97" fill="none" stroke="#1E293B" stroke-width="3.5" stroke-linecap="round" />
                <!-- Pequeño distintivo EQ en el pecho -->
                <circle cx="88" cy="108" r="9" fill="#FFFFFF" opacity="0.9" />
                <text x="88" y="111.5" text-anchor="middle" font-size="8.5" font-weight="900" fill="#46A302" font-family="Nunito, sans-serif">EQ</text>
              </svg>
            </div>
            <span class="mt-1 px-3 py-0.5 rounded-full text-xs font-extrabold bg-quest-green/15 text-quest-greenDark dark:text-quest-green">
              LUMO • GUÍA
            </span>
          </div>

          <!-- Texto de bienvenida -->
          <div class="flex-1 text-center md:text-left space-y-2.5">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-quest-purple/15 text-quest-purpleDark dark:text-quest-purple text-xs font-extrabold uppercase tracking-wider">
              <span>🎮</span> Aventura interactiva de inglés
            </div>
            <h1 class="font-display text-3xl sm:text-4xl font-bold tracking-tight leading-tight">
              ¡Hola! Soy <span class="text-quest-green">Lumo</span>, ¿listo para subir de nivel?
            </h1>
            <p id="lumo-greeting-quote" class="text-[var(--text-muted)] font-semibold text-sm sm:text-base max-w-xl">
              Elige un modo de juego para responder de una pregunta a la vez, ganar XP, encender tu racha y dominar el inglés.
            </p>

            <!-- Selector de longitud de ronda -->
            <div class="pt-2 flex flex-wrap items-center justify-center md:justify-start gap-2">
              <span class="text-xs font-extrabold uppercase tracking-wider text-[var(--text-muted)] mr-1">
                Tipo de sesión:
              </span>
              <button id="mode-len-10" type="button" onclick="Game.setRoundMode('10')"
                class="btn-3d btn-green px-3.5 py-1.5 text-xs sm:text-sm">
                Ronda de 10 preguntas
              </button>
              <button id="mode-len-infinite" type="button" onclick="Game.setRoundMode('infinite')"
                class="btn-3d btn-neutral px-3.5 py-1.5 text-xs sm:text-sm">
                ♾️ Práctica Infinita
              </button>
            </div>

            <!-- Filtro opcional de categoría/tema -->
            <div class="pt-2 flex flex-col sm:flex-row items-center md:items-start justify-center md:justify-start gap-2">
              <label for="category-filter-select" class="text-xs font-extrabold uppercase tracking-wider text-[var(--text-muted)] shrink-0">
                Tema / Categoría:
              </label>
              <select id="category-filter-select" onchange="Game.setCategoryFilter(this.value)"
                class="w-full sm:w-auto max-w-full px-3.5 py-2 rounded-2xl bg-[var(--bg-subtle)] border-2 border-[var(--border-soft)] text-xs sm:text-sm font-extrabold text-[var(--text-main)] focus:outline-none focus:border-quest-blue transition-colors cursor-pointer">
                <option value="ALL">Todas las categorías del modo</option>
              </select>
            </div>
          </div>
        </div>
      </div>

      <!-- Dos grandes botones de modos: VERB TENSES y VOCABULARY -->
      <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
        <!-- Botón VERB TENSES -->
        <button id="btn-start-verb-tenses" type="button" onclick="Game.startMode('VERB_TENSES')"
          class="quest-card p-6 text-left group cursor-pointer hover:border-quest-blue transition-all">
          <div class="flex items-start justify-between gap-4">
            <div class="w-14 h-14 rounded-2xl bg-quest-blue flex items-center justify-center text-3xl shadow-[0_5px_0_#1485BD] group-hover:scale-105 transition-transform">
              ⏱️
            </div>
            <span class="px-3 py-1 rounded-full text-xs font-black uppercase bg-quest-blue/15 text-quest-blue">
              10 Tiempos y Modales
            </span>
          </div>
          <h2 class="font-display text-2xl font-bold mt-4 text-[var(--text-main)] group-hover:text-quest-blue transition-colors">
            VERB TENSES
          </h2>
          <p class="text-sm font-semibold text-[var(--text-muted)] mt-1.5 leading-relaxed">
            Present & Past Simple/Continuous, Present & Past Perfect, Future Simple, Be Going To, Passive Voice y Modal Verbs.
          </p>
          <div class="mt-4 inline-flex items-center gap-2 font-extrabold text-sm text-quest-blue">
            <span>Jugar Verb Tenses</span>
            <span aria-hidden="true">→</span>
          </div>
        </button>

        <!-- Botón VOCABULARY -->
        <button id="btn-start-vocabulary" type="button" onclick="Game.startMode('VOCABULARY')"
          class="quest-card p-6 text-left group cursor-pointer hover:border-quest-purple transition-all">
          <div class="flex items-start justify-between gap-4">
            <div class="w-14 h-14 rounded-2xl bg-quest-purple flex items-center justify-center text-3xl shadow-[0_5px_0_#9B4FD4] group-hover:scale-105 transition-transform">
              📚
            </div>
            <span class="px-3 py-1 rounded-full text-xs font-black uppercase bg-quest-purple/15 text-quest-purpleDark dark:text-quest-purple">
              7 Categorías
            </span>
          </div>
          <h2 class="font-display text-2xl font-bold mt-4 text-[var(--text-main)] group-hover:text-quest-purple transition-colors">
            VOCABULARY
          </h2>
          <p class="text-sm font-semibold text-[var(--text-muted)] mt-1.5 leading-relaxed">
            Technology, Technology Actions, School & Exams, Compound Adjectives, Adjectives + Prepositions, Verbs, Modal Verbs, Time Expressions y Verb Forms (V1/V2/V3).
          </p>
          <div class="mt-4 inline-flex items-center gap-2 font-extrabold text-sm text-quest-purpleDark dark:text-quest-purple">
            <span>Jugar Vocabulary</span>
            <span aria-hidden="true">→</span>
          </div>
        </button>
      </div>

      <!-- Resumen de categorías disponibles y progreso general -->
      <div class="quest-card p-5 sm:p-6 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h3 class="font-display text-lg sm:text-xl font-bold flex items-center gap-2">
              <span>🏆</span> Tu Progreso General
            </h3>
            <p class="text-xs sm:text-sm font-semibold text-[var(--text-muted)] mt-0.5">
              En PC podés usar teclas <kbd class="px-1.5 py-0.5 rounded bg-[var(--bg-subtle)] border border-[var(--border-soft)] font-black">1-4</kbd> o <kbd class="px-1.5 py-0.5 rounded bg-[var(--bg-subtle)] border border-[var(--border-soft)] font-black">A-D</kbd> y <kbd class="px-1.5 py-0.5 rounded bg-[var(--bg-subtle)] border border-[var(--border-soft)] font-black">Enter</kbd>.
            </p>
          </div>
          <div class="flex items-center gap-2 flex-wrap">
            <button type="button" onclick="UI.resetProgress()"
              class="btn-3d btn-neutral px-3 py-2 text-xs font-extrabold text-quest-red border-quest-red/30">
              🗑️ Reiniciar stats
            </button>
            <button type="button" onclick="AudioFX.openModal()"
              class="btn-3d btn-yellow px-3.5 py-2 text-xs sm:text-sm flex items-center gap-1.5">
              <span>🔊</span> Configurar Sonidos
            </button>
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4">
          <div class="p-3.5 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] text-center">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">XP Acumulados</div>
            <div id="stat-total-xp" class="font-display text-2xl sm:text-3xl font-bold text-amber-600 dark:text-quest-yellow mt-0.5">0</div>
          </div>
          <div class="p-3.5 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] text-center">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Mejor Racha</div>
            <div id="stat-best-streak" class="font-display text-2xl sm:text-3xl font-bold text-quest-orange mt-0.5">0</div>
          </div>
          <div class="p-3.5 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] text-center">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Precisión Global</div>
            <div id="stat-accuracy" class="font-display text-2xl sm:text-3xl font-bold text-quest-green mt-0.5">0%</div>
          </div>
          <div class="p-3.5 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] text-center">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Partidas / Resp.</div>
            <div id="stat-games-answered" class="font-display text-2xl sm:text-3xl font-bold text-quest-blue mt-0.5">0 / 0</div>
          </div>
        </div>
      </div>
    </section>

    <!-- ---------------------------------------------------------------------
         VISTA 2: PANTALLA DE JUEGO ACTIVO (UNA SOLA PREGUNTA CENTRAL)
         --------------------------------------------------------------------- -->
    <section id="view-game" class="hidden w-full max-w-3xl mx-auto">
      <div id="question-stage" class="quest-card p-5 sm:p-8 animate-question-enter">

        <!-- Cabecera interna de la pregunta: Modo, Categoría y Puntuación -->
        <div class="flex flex-wrap items-center justify-between gap-2 pb-4 mb-5 border-b-2 border-[var(--border-soft)]">
          <div class="flex flex-wrap items-center gap-2">
            <span id="q-mode-badge"
              class="px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-quest-blue/15 text-quest-blue">
              VERB TENSES
            </span>
            <span id="q-category-badge"
              class="px-3 py-1 rounded-full text-xs font-extrabold bg-[var(--bg-subtle)] text-[var(--text-main)] border border-[var(--border-soft)]">
              Present Simple
            </span>
            <span id="q-difficulty-badge"
              class="px-2.5 py-1 rounded-full text-xs font-extrabold bg-quest-yellow/20 text-amber-700 dark:text-quest-yellow">
              Medium
            </span>
          </div>

          <div class="flex items-center gap-3 text-xs sm:text-sm font-black">
            <span id="q-number-label" class="text-[var(--text-muted)]">Pregunta 1</span>
            <span class="px-2.5 py-1 rounded-xl bg-quest-green/15 text-quest-greenDark dark:text-quest-green">
              Puntuación: <span id="q-session-score">0</span>
            </span>
          </div>
        </div>

        <!-- Enunciado central + Ilustración/Emoji representativo si aplica -->
        <div class="mb-6 text-center sm:text-left">
          <div id="q-visual-banner" class="hidden mb-4 p-4 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] flex flex-col sm:flex-row items-center justify-center sm:justify-start gap-3 sm:gap-4 text-center sm:text-left">
            <span id="q-emoji" class="text-4xl sm:text-5xl select-none shrink-0" aria-hidden="true">💻</span>
            <div class="min-w-0">
              <div class="text-[11px] font-black uppercase tracking-wider text-[var(--text-muted)]">Palabra / Expresión clave</div>
              <div id="q-target-word" class="font-display text-xl sm:text-3xl font-bold text-[var(--text-main)] break-words"></div>
            </div>
          </div>

          <h2 id="q-prompt" class="font-display text-xl sm:text-2xl font-bold leading-snug text-[var(--text-main)] break-words">
            Cargando pregunta...
          </h2>
        </div>

        <!-- Cuatro opciones de respuesta (2 columnas en PC, 1 columna en móvil) -->
        <div id="q-options-grid" class="grid grid-cols-1 md:grid-cols-2 gap-3.5 sm:gap-4 mb-6" role="radiogroup" aria-label="Opciones de respuesta">
          <!-- Renderizado dinámicamente por JS -->
        </div>

        <!-- Zona de acción: COMPROBAR -> reemplazado por CONTINUAR tras comprobar -->
        <div id="action-bar" class="flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3 pt-2">
          <div id="selection-hint" class="text-xs sm:text-sm font-bold text-[var(--text-muted)] text-center sm:text-left">
            Selecciona una de las 4 opciones para continuar.
          </div>

          <button id="btn-check-answer" type="button" disabled onclick="Game.checkAnswer()"
            class="btn-3d btn-green px-7 py-3.5 text-base sm:text-lg w-full sm:w-auto">
            COMPROBAR
          </button>

          <button id="btn-continue-next" type="button" onclick="Game.nextQuestion()"
            class="hidden btn-3d btn-blue px-7 py-3.5 text-base sm:text-lg w-full sm:w-auto">
            CONTINUAR →
          </button>
        </div>

        <!-- Pantalla / Zona de Retroalimentación (aparece al comprobar) -->
        <div id="feedback-panel" class="hidden mt-6 p-4 sm:p-5 rounded-2xl border-2 transition-all">
          <div class="flex items-start gap-3.5">
            <div id="feedback-icon" class="w-11 h-11 rounded-2xl flex items-center justify-center text-2xl font-black shrink-0">
              ✓
            </div>
            <div class="flex-1 space-y-1">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <h3 id="feedback-title" class="font-display text-lg sm:text-xl font-bold"></h3>
                <span id="feedback-xp-badge" class="px-2.5 py-0.5 rounded-full text-xs font-black"></span>
              </div>
              <p id="feedback-explanation" class="text-sm sm:text-base font-semibold leading-relaxed opacity-95"></p>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- ---------------------------------------------------------------------
         VISTA 3: PANTALLA DE RESULTADOS (AL TERMINAR RONDA DE 10 PREGUNTAS)
         --------------------------------------------------------------------- -->
    <section id="view-results" class="hidden w-full max-w-2xl mx-auto">
      <div class="quest-card p-6 sm:p-8 text-center space-y-6 animate-question-enter">

        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-quest-yellow/20 text-amber-700 dark:text-quest-yellow text-xs sm:text-sm font-black uppercase tracking-wider">
          <span>🎉</span> ¡Ronda Completada!
        </div>

        <div class="flex flex-col items-center">
          <div id="lumo-results-avatar" class="lumo-happy w-28 h-28 sm:w-32 sm:h-32 mb-2">
            <!-- Lumo celebrando -->
            <svg viewBox="0 0 180 180" class="w-full h-full drop-shadow-md" role="img" aria-label="Lumo celebrando tu ronda">
              <path d="M128 124 C156 124, 164 96, 148 82 C136 72, 122 82, 128 94"
                fill="none" stroke="#46A302" stroke-width="11" stroke-linecap="round" />
              <ellipse cx="90" cy="104" rx="44" ry="34" fill="#58CC02" />
              <polygon points="74,72 80,54 87,71" fill="#1CB0F6" />
              <polygon points="88,70 95,50 102,70" fill="#FFC800" />
              <polygon points="103,73 111,55 117,76" fill="#FF9600" />
              <circle cx="62" cy="84" r="28" fill="#65DC0A" />
              <circle cx="66" cy="74" r="13" fill="#FFFFFF" stroke="#3B8E00" stroke-width="3.5" />
              <circle cx="65" cy="73" r="6.5" fill="#1E293B" />
              <circle cx="63" cy="70" r="2.3" fill="#FFFFFF" />
              <path d="M40 93 Q52 107 65 96" fill="none" stroke="#1E293B" stroke-width="3.5" stroke-linecap="round" />
              <!-- Estrellitas alrededor -->
              <text x="26" y="48" font-size="20">⭐</text>
              <text x="136" y="46" font-size="20">✨</text>
            </svg>
          </div>
          <h2 class="font-display text-3xl sm:text-4xl font-bold">¡Excelente trabajo!</h2>
          <p id="results-lumo-message" class="mt-2 text-sm sm:text-base font-bold text-[var(--text-muted)] max-w-lg"></p>
        </div>

        <!-- Métricas de la ronda -->
        <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 sm:gap-4 text-center">
          <div class="p-4 rounded-2xl bg-quest-yellow/15 border border-quest-yellow/40">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">XP Obtenidos</div>
            <div id="res-xp" class="font-display text-2xl sm:text-3xl font-bold text-amber-600 dark:text-quest-yellow mt-1">+0 XP</div>
          </div>
          <div class="p-4 rounded-2xl bg-quest-green/15 border border-quest-green/40">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Correctas</div>
            <div id="res-correct" class="font-display text-2xl sm:text-3xl font-bold text-quest-green mt-1">0</div>
          </div>
          <div class="p-4 rounded-2xl bg-quest-red/15 border border-quest-red/40">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Incorrectas</div>
            <div id="res-wrong" class="font-display text-2xl sm:text-3xl font-bold text-quest-red mt-1">0</div>
          </div>
          <div class="p-4 rounded-2xl bg-quest-blue/15 border border-quest-blue/40">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Precisión</div>
            <div id="res-accuracy" class="font-display text-2xl sm:text-3xl font-bold text-quest-blue mt-1">0%</div>
          </div>
          <div class="col-span-2 sm:col-span-2 p-4 rounded-2xl bg-quest-orange/15 border border-quest-orange/40">
            <div class="text-xs font-extrabold uppercase text-[var(--text-muted)]">Mejor Racha de la Ronda</div>
            <div id="res-streak" class="font-display text-2xl sm:text-3xl font-bold text-quest-orange mt-1">🔥 0</div>
          </div>
        </div>

        <!-- Botones requeridos en pantalla de resultados -->
        <div class="flex flex-col sm:flex-row items-stretch sm:items-center justify-center gap-3 pt-2">
          <button type="button" onclick="Game.replaySameMode()"
            class="btn-3d btn-green px-6 py-3.5 text-sm sm:text-base">
            ↻ VOLVER A JUGAR
          </button>
          <button type="button" onclick="Game.switchMode()"
            class="btn-3d btn-blue px-6 py-3.5 text-sm sm:text-base">
            ⇄ CAMBIAR DE MODO
          </button>
          <button type="button" onclick="UI.goToMenu()"
            class="btn-3d btn-neutral px-6 py-3.5 text-sm sm:text-base">
            🏠 VOLVER AL MENÚ
          </button>
        </div>
      </div>
    </section>

  </main>

  <!-- =======================================================================
       MODAL DE CONFIGURACIÓN DE SONIDOS (WEB AUDIO API)
       ======================================================================= -->
  <div id="audio-modal" class="hidden fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4" role="dialog" aria-modal="true" aria-labelledby="audio-modal-title">
    <div class="quest-card w-full max-w-md p-6 space-y-5 animate-question-enter">
      <div class="flex items-center justify-between">
        <h3 id="audio-modal-title" class="font-display text-2xl font-bold flex items-center gap-2">
          <span>🔊</span> Configuración de Sonidos
        </h3>
        <button type="button" onclick="AudioFX.closeModal()"
          class="btn-3d btn-neutral w-9 h-9 flex items-center justify-center text-sm" aria-label="Cerrar configuración de audio">
          ✕
        </button>
      </div>

      <!-- Activar / Desactivar sonidos -->
      <div class="flex items-center justify-between p-4 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)]">
        <div>
          <div class="font-extrabold text-sm sm:text-base">Efectos de sonido</div>
          <div class="text-xs font-semibold text-[var(--text-muted)]">Generados en tiempo real con Web Audio API</div>
        </div>
        <button id="btn-toggle-sound-enabled" type="button" onclick="AudioFX.toggleEnabled()"
          class="btn-3d btn-green px-4 py-2 text-xs sm:text-sm">
          ACTIVADO
        </button>
      </div>

      <!-- Control de volumen -->
      <div class="p-4 rounded-2xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] space-y-2.5">
        <div class="flex items-center justify-between">
          <label for="audio-volume-slider" class="font-extrabold text-sm sm:text-base">Volumen general</label>
          <span id="audio-volume-label" class="font-black text-sm text-quest-green">80%</span>
        </div>
        <input id="audio-volume-slider" type="range" min="0" max="100" value="80"
          oninput="AudioFX.setVolume(this.value)" class="w-full quest-slider" />
      </div>

      <!-- Probar los efectos -->
      <div class="space-y-2.5">
        <div class="text-xs font-black uppercase tracking-wider text-[var(--text-muted)]">Probar efectos de sonido</div>
        <div class="grid grid-cols-2 gap-2.5">
          <button type="button" onclick="AudioFX.playCorrect()" class="btn-3d btn-green py-2.5 px-3 text-xs">
            ✨ Correcta
          </button>
          <button type="button" onclick="AudioFX.playWrong()" class="btn-3d btn-neutral py-2.5 px-3 text-xs text-quest-red border-quest-red/40">
            ❌ Incorrecta
          </button>
          <button type="button" onclick="AudioFX.playStreak()" class="btn-3d btn-orange py-2.5 px-3 text-xs">
            🔥 Racha
          </button>
          <button type="button" onclick="AudioFX.playVictory()" class="btn-3d btn-purple py-2.5 px-3 text-xs">
            🏆 Victoria
          </button>
        </div>
      </div>

      <button type="button" onclick="AudioFX.closeModal()" class="btn-3d btn-blue w-full py-3 text-sm">
        GUARDAR Y LISTO
      </button>
    </div>
  </div>

  <!-- =======================================================================
       JAVA SCRIPT MODULAR (ES6+): BANCO, ESTADO, MOTOR, PUNTUACIÓN, AUDIO,
       ANIMACIONES, PERSISTENCIA Y RENDERIZADO
       ======================================================================= -->
  <script>
    /* =====================================================================
       1. BANCO DE PREGUNTAS ESTRUCTURADO (VERB TENSES + VOCABULARY)
       ===================================================================== */
    const QUESTION_BANK = [
      // ---------------- VERB TENSES (10 Categorías Requeridas) ----------------
      {
        id: 'vt-ps-1',
        mode: 'VERB_TENSES',
        category: 'Present Simple',
        difficulty: 'Easy',
        prompt: 'Lumo ___ his morning coffee every day at 7:30 AM.',
        options: ['drinks', 'drink', 'is drinking', 'drank'],
        correctIndex: 0,
        explanation: 'Con el sujeto en tercera persona singular ("Lumo" = he), el Present Simple añade "-s" al verbo ("drinks") para hábitos y rutinas diarias.',
        wrongExplanations: {
          1: '"Drink" sin -s se usa con I, you, we o they, no con tercera persona singular.',
          2: '"Is drinking" es Present Continuous (acción en este momento), no rutina diaria.',
          3: '"Drank" es Past Simple y expresa una acción pasada.'
        }
      },
      {
        id: 'vt-ps-2',
        mode: 'VERB_TENSES',
        category: 'Present Simple',
        difficulty: 'Medium',
        prompt: 'My sister ___ video games on weekdays because she studies hard.',
        options: ['doesn\'t play', 'don\'t play', 'isn\'t playing', 'didn\'t played'],
        correctIndex: 0,
        explanation: 'Para negar hábitos en Present Simple con tercera persona singular ("My sister"), se utiliza "doesn\'t + verbo base" ("doesn\'t play").',
        wrongExplanations: {
          1: '"Don\'t play" corresponde a I, you, we o they.',
          2: '"Isn\'t playing" indica que no está jugando ahora mismo, no su hábito entre semana.',
          3: '"Didn\'t played" es gramaticalmente incorrecto en inglés.'
        }
      },
      {
        id: 'vt-pc-1',
        mode: 'VERB_TENSES',
        category: 'Present Continuous',
        difficulty: 'Easy',
        prompt: 'Shh! The students ___ a listening test right now.',
        options: ['are taking', 'take', 'took', 'have taken'],
        correctIndex: 0,
        explanation: '"Right now" indica una acción en desarrollo en el momento de hablar, por lo que usamos Present Continuous: "are taking".',
        wrongExplanations: {
          1: '"Take" en Present Simple indica hábito general, no algo que ocurre en este instante.',
          2: '"Took" es Past Simple y sitúa la acción en el pasado.',
          3: '"Have taken" es Present Perfect y conecta el pasado con el presente.'
        }
      },
      {
        id: 'vt-pc-2',
        mode: 'VERB_TENSES',
        category: 'Present Continuous',
        difficulty: 'Medium',
        prompt: 'Look at Lumo! He ___ colors to match the green leaf.',
        options: ['is changing', 'changes', 'changed', 'was changing'],
        correctIndex: 0,
        explanation: '"Look!" señala algo que está sucediendo justo ahora frente a nosotros: "is changing".',
        wrongExplanations: {
          1: '"Changes" expresa una verdad general o hábito, no lo que hace en este preciso instante.',
          2: '"Changed" expresa un cambio ya terminado en el pasado.',
          3: '"Was changing" describe un proceso continuo en el pasado.'
        }
      },
      {
        id: 'vt-pas-1',
        mode: 'VERB_TENSES',
        category: 'Past Simple',
        difficulty: 'Easy',
        prompt: 'Yesterday afternoon, we ___ a huge dinosaur fossil at the museum.',
        options: ['found', 'find', 'have found', 'were finding'],
        correctIndex: 0,
        explanation: '"Yesterday afternoon" marca un momento terminado en el pasado. El pasado simple irregular de "find" es "found".',
        wrongExplanations: {
          1: '"Find" está en presente base y no concuerda con "Yesterday".',
          2: '"Have found" es Present Perfect (sin tiempo pasado específico cerrado).',
          3: '"Were finding" es Past Continuous y no se usa normalmente para este hallazgo puntual.'
        }
      },
      {
        id: 'vt-pas-2',
        mode: 'VERB_TENSES',
        category: 'Past Simple',
        difficulty: 'Medium',
        prompt: 'Why ___ you arrive late to the English workshop last Tuesday?',
        options: ['did', 'do', 'were', 'have'],
        correctIndex: 0,
        explanation: 'Para hacer preguntas en Past Simple con un verbo principal ("arrive"), usamos el auxiliar "did" ("Why did you arrive...?").',
        wrongExplanations: {
          1: '"Do" es auxiliar de presente, mientras que "last Tuesday" es pasado.',
          2: '"Were" es el verbo to be en pasado; no se combina con el verbo principal "arrive" así.',
          3: '"Have" es auxiliar de Present Perfect, no de pasado cerrado como "last Tuesday".'
        }
      },
      {
        id: 'vt-pac-1',
        mode: 'VERB_TENSES',
        category: 'Past Continuous',
        difficulty: 'Medium',
        prompt: 'While I ___ for my exam, the power went out.',
        options: ['was studying', 'were studying', 'am studying', 'had studied'],
        correctIndex: 0,
        explanation: '"Was studying" muestra la acción prolongada en el pasado que fue interrumpida por otra acción ("went out").',
        wrongExplanations: {
          1: '"were studying" no concuerda correctamente en esta oración.',
          2: '"Am studying" es presente y choca con "went out".',
          3: '"Had studied" es Past Perfect (anterior a otro evento pasado).'
        }
      },
      {
        id: 'vt-pac-2',
        mode: 'VERB_TENSES',
        category: 'Past Continuous',
        difficulty: 'Medium',
        prompt: 'At 9:00 PM last night, they ___ a movie together.',
        options: ['were watching', 'was watching', 'are watching', 'have watched'],
        correctIndex: 0,
        explanation: 'Un momento específico en el pasado ("At 9:00 PM last night") con acción en progreso pide Past Continuous: "were watching".',
        wrongExplanations: {
          1: '"was watching" no concuerda correctamente en esta oración.',
          2: '"Are watching" corresponde al presente.',
          3: '"Have watched" es Present Perfect.'
        }
      },
      {
        id: 'vt-pp-1',
        mode: 'VERB_TENSES',
        category: 'Present Perfect',
        difficulty: 'Medium',
        prompt: 'I ___ never ___ sushi before this trip to Tokyo.',
        options: ['have / eaten', 'did / eat', 'am / eating', 'had / ate'],
        correctIndex: 0,
        explanation: 'Las experiencias de vida hasta hoy con "never" usan Present Perfect: "have + participio pasado" ("have eaten").',
        wrongExplanations: {
          1: '"Did / eat" es Past Simple y no encaja con la experiencia acumulada hasta ahora.',
          2: '"Am / eating" indica acción en progreso en el presente.',
          3: '"Had / ate" mezcla auxiliar de Past Perfect con pasado simple en vez del participio "eaten".'
        }
      },
      {
        id: 'vt-pp-2',
        mode: 'VERB_TENSES',
        category: 'Present Perfect',
        difficulty: 'Hard',
        prompt: 'She ___ her homework already, so she can play now.',
        options: ['has finished', 'have finished', 'is finishing', 'was finishing'],
        correctIndex: 0,
        explanation: '"Already" y el resultado visible en el presente ("can play now") piden Present Perfect: "has finished".',
        wrongExplanations: {
          1: '"have finished" no concuerda correctamente en esta oración.',
          2: '"Is finishing" indica que está en medio de terminarlo ahora mismo.',
          3: '"Was finishing" es pasado continuo.'
        }
      },
      {
        id: 'vt-pap-1',
        mode: 'VERB_TENSES',
        category: 'Past Perfect',
        difficulty: 'Hard',
        prompt: 'When we arrived at the cinema, the film ___.',
        options: ['had already started', 'already starts', 'has started', 'was start'],
        correctIndex: 0,
        explanation: 'El inicio de la película ocurrió antes de nuestra llegada al cine (dos acciones en el pasado). Usamos Past Perfect: "had already started".',
        wrongExplanations: {
          1: '"Already starts" es presente y no ubica el evento antes de "arrived".',
          2: '"Has started" es Present Perfect, no anterioridad en el pasado.',
          3: '"Was start" es una forma gramatical incorrecta.'
        }
      },
      {
        id: 'vt-pap-2',
        mode: 'VERB_TENSES',
        category: 'Past Perfect',
        difficulty: 'Hard',
        prompt: 'He failed the quiz because he ___ the vocabulary list.',
        options: ['hadn\'t studied', 'not studying', 'hasn\'t studied', 'won\'t study'],
        correctIndex: 0,
        explanation: 'No haber estudiado ocurrió antes de reprobar el examen en el pasado: "hadn\'t studied" (Past Perfect negativo).',
        wrongExplanations: {
          1: '"not studying" no concuerda correctamente en esta oración.',
          2: '"Hasn\'t studied" es Present Perfect.',
          3: '"Won\'t study" es futuro.'
        }
      },
      {
        id: 'vt-fs-1',
        mode: 'VERB_TENSES',
        category: 'Future Simple',
        difficulty: 'Easy',
        prompt: 'Don\'t worry about the heavy box; I ___ it for you!',
        options: ['will carry', 'am going to carry', 'carried', 'carry'],
        correctIndex: 0,
        explanation: 'Las decisiones espontáneas y ofrecimientos de ayuda en el momento de hablar se expresan con "will" ("I will carry").',
        wrongExplanations: {
          1: '"Am going to carry" sugiere un plan previo, mientras que ofrecer ayuda al instante usa "will".',
          2: '"Carried" es pasado.',
          3: '"Carry" en presente simple no expresa una acción futura espontánea.'
        }
      },
      {
        id: 'vt-fs-2',
        mode: 'VERB_TENSES',
        category: 'Future Simple',
        difficulty: 'Medium',
        prompt: 'I think people ___ on Mars in the next century.',
        options: ['will live', 'lived', 'are living', 'have lived'],
        correctIndex: 0,
        explanation: 'Las predicciones basadas en opinión personal ("I think...") sobre el futuro usan "will + verbo base" ("will live").',
        wrongExplanations: {
          1: '"Lived" expresa pasado.',
          2: '"Are living" expresa presente continuo.',
          3: '"Have lived" expresa presente perfecto.'
        }
      },
      {
        id: 'vt-bgt-1',
        mode: 'VERB_TENSES',
        category: 'Be going to',
        difficulty: 'Easy',
        prompt: 'We bought tickets! We ___ to the concert on Saturday.',
        options: ['are going to go', 'will go', 'going to go', 'have gone'],
        correctIndex: 0,
        explanation: 'Ya existe un plan e intención previa ("bought tickets"), por lo que usamos "be going to": "are going to go".',
        wrongExplanations: {
          1: '"Will go" es más habitual para decisiones instantáneas o promesas sin plan previo.',
          2: '"going to go" no concuerda correctamente en esta oración.',
          3: '"Have gone" indica que ya se fueron.'
        }
      },
      {
        id: 'vt-bgt-2',
        mode: 'VERB_TENSES',
        category: 'Be going to',
        difficulty: 'Medium',
        prompt: 'Look at those dark storm clouds! It ___ rain soon.',
        options: ['is going to', 'will be', 'was going to', 'has been'],
        correctIndex: 0,
        explanation: 'Las predicciones respaldadas por evidencia visible en el presente ("dark storm clouds") usan "be going to" ("is going to").',
        wrongExplanations: {
          1: '"Will be" sin "to" no forma la estructura correcta con "rain".',
          2: '"Was going to" es una intención pasada que no se cumplió o quedó atrás.',
          3: '"Has been" es presente perfecto.'
        }
      },
      {
        id: 'vt-pv-1',
        mode: 'VERB_TENSES',
        category: 'Passive Voice',
        difficulty: 'Medium',
        prompt: 'The smartphone ___ by millions of people every day.',
        options: ['is used', 'uses', 'was using', 'has use'],
        correctIndex: 0,
        explanation: 'El sujeto ("The smartphone") recibe la acción en presente habitual. La voz pasiva en Present Simple es "is + participio" ("is used").',
        wrongExplanations: {
          1: '"Uses" en voz activa implicaría que el smartphone usa algo, lo cual no tiene sentido.',
          2: '"Was using" es pasado continuo activo.',
          3: '"Has use" es incorrecto; el participio de "use" es "used".'
        }
      },
      {
        id: 'vt-pv-2',
        mode: 'VERB_TENSES',
        category: 'Passive Voice',
        difficulty: 'Hard',
        prompt: 'The first computer program ___ by Ada Lovelace in the 1840s.',
        options: ['was written', 'wrote', 'is written', 'has wrote'],
        correctIndex: 0,
        explanation: 'En la década de 1840 el programa fue creado (acción recibida en el pasado). Voz pasiva en pasado: "was written".',
        wrongExplanations: {
          1: '"Wrote" es voz activa ("Ada Lovelace wrote...").',
          2: '"Is written" está en presente, no en el pasado de 1840.',
          3: '"Has wrote" es incorrecto en tiempo y participio.'
        }
      },
      {
        id: 'vt-mv-1',
        mode: 'VERB_TENSES',
        category: 'Modal Verbs',
        difficulty: 'Easy',
        prompt: 'You ___ wear a helmet when riding a bike for safety.',
        options: ['must', 'might not', 'musts', 'did'],
        correctIndex: 0,
        explanation: '"Must" expresa una fuerte recomendación u obligación de seguridad.',
        wrongExplanations: {
          1: '"Might not" expresa baja posibilidad, no seguridad.',
          2: '"musts" no concuerda correctamente en esta oración.',
          3: '"Did" es auxiliar de pasado, no un modal de obligación.'
        }
      },
      {
        id: 'vt-mv-2',
        mode: 'VERB_TENSES',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        prompt: '___ you help me solve this grammar riddle, please?',
        options: ['Could', 'Mustn\'t', 'Shouldn\'t', 'Were'],
        correctIndex: 0,
        explanation: '"Could" se usa para hacer peticiones educadas y amables ("Could you help me...?").',
        wrongExplanations: {
          1: '"Mustn\'t" expresa prohibición.',
          2: '"Shouldn\'t" expresa consejo negativo.',
          3: '"Were" es pasado del verbo to be, no una petición cortés.'
        }
      },

      // ---------------- VOCABULARY (7 Categorías Requeridas) ----------------
      // 1. Technology & Inventions
      {
        id: 'voc-ti-1',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Printing press',
        emoji: '🖨️',
        prompt: '¿Qué significa la expresión en inglés "Printing press"?',
        options: ['Imprenta', 'Micrófono', 'Panel solar', 'Pantalla táctil'],
        correctIndex: 0,
        explanation: '"Printing press" significa "imprenta", uno de los inventos clave para difundir libros y conocimiento.'
      },
      {
        id: 'voc-ti-2',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Artificial intelligence',
        emoji: '🤖',
        prompt: 'Selecciona la traducción correcta de "Artificial intelligence".',
        options: ['Inteligencia artificial', 'Realidad aumentada', 'Disco duro', 'Red inalámbrica'],
        correctIndex: 0,
        explanation: '"Artificial intelligence" (AI) se traduce como "inteligencia artificial".'
      },
      {
        id: 'voc-ti-3',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Microchip',
        emoji: ' microchip'.trim(),
        prompt: '¿Qué significa "Microchip" en español?',
        options: ['Microchip / Circuito integrado', 'Batería externa', 'Auriculares', 'Teclado mecánico'],
        correctIndex: 0,
        explanation: '"Microchip" se refiere al "microchip" o circuito integrado miniaturizado presente en dispositivos electrónicos.'
      },
      {
        id: 'voc-ti-4',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Touchscreen',
        emoji: '📱',
        prompt: '¿Cuál es la traducción correcta de "Touchscreen"?',
        options: ['Pantalla táctil', 'Cable de red', 'Altavoz portátil', 'Memoria USB'],
        correctIndex: 0,
        explanation: '"Touchscreen" significa "pantalla táctil", una interfaz que responde al tacto directo del dedo o un lápiz óptico.'
      },
      {
        id: 'voc-ti-5',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Hard',
        targetWord: '3D printer',
        emoji: '🧊',
        prompt: '¿Qué significa la expresión "3D printer"?',
        options: ['Impresora 3D', 'Escáner de mano', 'Proyector láser', 'Router inalámbrico'],
        correctIndex: 0,
        explanation: '"3D printer" significa "impresora 3D", un dispositivo capaz de crear objetos tridimensionales capa por capa.'
      },
      {
        id: 'voc-ti-6',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Hard drive',
        emoji: '💽',
        prompt: '¿Qué significa "Hard drive" en español?',
        options: ['Disco duro', 'Cámara web', 'Alfombrilla para mouse', 'Puerto USB'],
        correctIndex: 0,
        explanation: '"Hard drive" significa "disco duro", el componente de almacenamiento de datos de una computadora.'
      },
      {
        id: 'voc-ti-7',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Headset / Headphones',
        emoji: '🎧',
        prompt: '¿Qué significan "Headset" y "Headphones"?',
        options: ['Auriculares (con micrófono / en general)', 'Tarjeta de memoria', 'Heladera con congelador', 'Impresora'],
        correctIndex: 0,
        explanation: '"Headphones" significa "auriculares" y "headset" suele referirse a auriculares con micrófono integrado.'
      },
      {
        id: 'voc-ti-8',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Flash drive / Pendrive',
        emoji: '🔌',
        prompt: '¿Cuál es la traducción de "Flash drive / Pendrive"?',
        options: ['Memoria USB', 'Monitor / Pantalla', 'Escáner', 'Tableta'],
        correctIndex: 0,
        explanation: '"Flash drive" o "pendrive" significa "memoria USB" portátil.'
      },
      {
        id: 'voc-ti-9',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Keyboard / Monitor / Mouse mat',
        emoji: '⌨️',
        prompt: 'Selecciona la traducción correcta para "Keyboard", "Monitor" y "Mouse mat".',
        options: ['Teclado / Monitor o pantalla / Alfombrilla para mouse', 'Altavoz / Cable USB / Cámara', 'Tableta / E-reader / Bluetooth', 'Electrodoméstico / Menú / Idioma'],
        correctIndex: 0,
        explanation: '"Keyboard" es teclado, "monitor" (o screen) es monitor/pantalla y "mouse mat" es alfombrilla para mouse.'
      },
      {
        id: 'voc-ti-10',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Printer / Scanner / Speaker',
        emoji: '🖨️',
        prompt: '¿Qué significan "Printer", "Scanner" y "Speaker"?',
        options: ['Impresora / Escáner / Altavoz', 'Cámara web / Puerto USB / Memoria card', 'Fridge-freezer / Frozen food / Novel', 'Low temperature / Cable / Menu'],
        correctIndex: 0,
        explanation: '"Printer" es impresora, "scanner" es escáner y "speaker" es altavoz.'
      },
      {
        id: 'voc-ti-11',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Tablet / USB cable / USB port',
        emoji: '📲',
        prompt: '¿Cuál es el significado de "Tablet", "USB cable" y "USB port"?',
        options: ['Tableta / Cable USB / Puerto USB', 'Disco duro / Auriculares / Ratón', 'E-reader / Bluetooth / Cámara', 'Tarjeta de memoria / Electrodoméstico / Novela'],
        correctIndex: 0,
        explanation: '"Tablet" es tableta, "USB cable" es cable USB y "USB port" es puerto USB.'
      },
      {
        id: 'voc-ti-12',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Webcam / E-reader / Bluetooth',
        emoji: '📷',
        prompt: '¿Qué significan "Webcam", "E-reader" y "Bluetooth"?',
        options: ['Cámara web / Lector de libros electrónicos / Bluetooth', 'Heladera con congelador / Comida congelada / Baja temperatura', 'Teclado / Monitor / Escáner', 'Impresora / Altavoz / Memoria USB'],
        correctIndex: 0,
        explanation: '"Webcam" es cámara web, "e-reader" es lector de libros electrónicos y "bluetooth" es tecnología de conexión inalámbrica de corto alcance.'
      },
      {
        id: 'voc-ti-13',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Camera / Memory card / Appliance',
        emoji: '📸',
        prompt: 'Selecciona la traducción correcta de "Camera", "Memory card" y "Appliance".',
        options: ['Cámara / Tarjeta de memoria / Electrodoméstico', 'Menú / Idioma / Novela', 'Cable / Puerto USB / Ratón', 'Baja temperatura / Comida congelada / Heladera'],
        correctIndex: 0,
        explanation: '"Camera" es cámara, "memory card" es tarjeta de memoria y "appliance" es electrodoméstico.'
      },
      {
        id: 'voc-ti-14',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Fridge-freezer / Frozen food / Low temperature',
        emoji: '🧊',
        prompt: '¿Qué significan "Fridge-freezer", "Frozen food" y "Low temperature"?',
        options: ['Heladera con congelador / Comida congelada / Baja temperatura', 'Cable / Menú / Idioma', 'Novela / Tableta / Escáner', 'Disco duro / Altavoz / Webcam'],
        correctIndex: 0,
        explanation: '"Fridge-freezer" es heladera con congelador, "frozen food" es comida congelada y "low temperature" es baja temperatura.'
      },
      {
        id: 'voc-ti-15',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Cable / Menu / Language / Novel',
        emoji: '📖',
        prompt: '¿Cuál es el significado de "Cable", "Menu", "Language" y "Novel"?',
        options: ['Cable / Menú / Idioma / Novela', 'Electrodoméstico / Escáner / Impresora / Ratón', 'Beca / Horario / Trimestre / Nota', 'Atractivo / Zurdo / Diestro / Famoso'],
        correctIndex: 0,
        explanation: '"Cable" es cable, "menu" es menú, "language" es idioma y "novel" es novela.'
      },

      // 2. Technology Actions
      {
        id: 'voc-ta-1',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Download',
        emoji: '⬇️',
        prompt: '¿Cuál es la traducción de "Download"?',
        options: ['Descargar', 'Subir / Cargar', 'Borrar', 'Reiniciar'],
        correctIndex: 0,
        explanation: '"Download" significa "descargar" un archivo o aplicación desde internet hacia tu dispositivo.'
      },
      {
        id: 'voc-ta-2',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Upload',
        emoji: '⬆️',
        prompt: '¿Qué significa el verbo "Upload"?',
        options: ['Subir / Cargar', 'Imprimir', 'Conectar', 'Apagar'],
        correctIndex: 0,
        explanation: '"Upload" significa "subir" o cargar archivos desde tu dispositivo hacia la red o una plataforma.'
      },
      {
        id: 'voc-ta-3',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Medium',
        targetWord: 'Back up',
        emoji: '💾',
        prompt: '¿Qué significa "Back up" en el contexto tecnológico?',
        options: ['Hacer copia de seguridad', 'Cerrar sesión', 'Ampliar pantalla', 'Silenciar'],
        correctIndex: 0,
        explanation: '"Back up" significa "hacer una copia de seguridad" de tus datos o archivos.'
      },
      {
        id: 'voc-ta-4',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Scroll down',
        emoji: '🖱️',
        prompt: '¿Qué acción indica "Scroll down" en una pantalla o web?',
        options: ['Desplazarse hacia abajo', 'Hacer doble clic', 'Pegar texto', 'Bloquear el equipo'],
        correctIndex: 0,
        explanation: '"Scroll down" significa "desplazarse hacia abajo" en una página, documento o feed.'
      },
      {
        id: 'voc-ta-5',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Medium',
        targetWord: 'Log in / Sign in',
        emoji: '🔐',
        prompt: '¿Qué significa "Log in / Sign in"?',
        options: ['Iniciar sesión', 'Desinstalar', 'Compartir enlace', 'Cambiar idioma'],
        correctIndex: 0,
        explanation: '"Log in" o "sign in" significa "iniciar sesión" en una cuenta o plataforma.'
      },
      {
        id: 'voc-ta-6',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Connect / Unplug / Plug in',
        emoji: '🔌',
        prompt: '¿Qué significan "Connect", "Unplug" y "Plug in"?',
        options: ['Conectar / Desenchufar / Enchufar', 'Imprimir / Escanear / Seleccionar', 'Encender / Apagar / Recargar', 'Usar / Mostrar / Copiar'],
        correctIndex: 0,
        explanation: '"Connect" es conectar, "unplug" es desenchufar y "plug in" es enchufar.'
      },
      {
        id: 'voc-ta-7',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Recharge / Select / Print / Scan',
        emoji: '🔋',
        prompt: 'Selecciona la traducción correcta para "Recharge", "Select", "Print" y "Scan".',
        options: ['Recargar / Seleccionar / Imprimir / Escanear', 'Enchufar / Desenchufar / Conectar / Apagar', 'Mostrar / Usar / Copiar / Borrar', 'Subir / Descargar / Reiniciar / Bloquear'],
        correctIndex: 0,
        explanation: '"Recharge" es recargar, "select" es seleccionar, "print" es imprimir y "scan" es escanear.'
      },
      {
        id: 'voc-ta-8',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Turn on / Turn off / Use / Show',
        emoji: '💡',
        prompt: '¿Qué significan "Turn on", "Turn off", "Use" y "Show"?',
        options: ['Encender / Apagar / Usar / Mostrar', 'Escanear / Imprimir / Recargar / Conectar', 'Desenchufar / Enchufar / Seleccionar / Guardar', 'Aprobar / Repetir / Entregar / Cancelar'],
        correctIndex: 0,
        explanation: '"Turn on" es encender, "turn off" es apagar, "use" es usar y "show" es mostrar.'
      },

      // 3. School
      {
        id: 'voc-sc-1',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Easy',
        targetWord: 'Timetable / Schedule',
        emoji: '🗓️',
        prompt: '¿Qué significa "Timetable / Schedule" en el ámbito escolar?',
        options: ['Horario escolar', 'Biblioteca', 'Mochila', 'Calificación'],
        correctIndex: 0,
        explanation: '"Timetable" (inglés británico) y "schedule" (inglés americano) significan "horario".'
      },
      {
        id: 'voc-sc-2',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Assignment',
        emoji: '📝',
        prompt: 'Selecciona la traducción correcta de "Assignment".',
        options: ['Tarea / Asignación', 'Pizarra', 'Recreo', 'Compañero de clase'],
        correctIndex: 0,
        explanation: '"Assignment" significa "tarea" o trabajo asignado por un profesor.'
      },
      {
        id: 'voc-sc-3',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Headteacher / Principal',
        emoji: '🏫',
        prompt: '¿Qué significa "Headteacher / Principal"?',
        options: ['Director/a de escuela', 'Conserje', 'Bibliotecario/a', 'Alumno/a nuevo/a'],
        correctIndex: 0,
        explanation: '"Headteacher" y "principal" se refieren al "director o directora" de una institución educativa.'
      },
      {
        id: 'voc-sc-4',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Easy',
        targetWord: 'Grade / Mark',
        emoji: '💯',
        prompt: '¿Qué significa "Grade / Mark" en la escuela?',
        options: ['Nota / Calificación', 'Aula de música', 'Uniforme escolar', 'Campana'],
        correctIndex: 0,
        explanation: '"Grade" y "mark" significan "nota" o calificación obtenida en una tarea o examen.'
      },
      {
        id: 'voc-sc-5',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Break time / Recess',
        emoji: '🔔',
        prompt: '¿Qué significa "Break time / Recess"?',
        options: ['Recreo / Descanso', 'Examen final', 'Laboratorio', 'Dictado'],
        correctIndex: 0,
        explanation: '"Break time" y "recess" se refieren al "recreo" o tiempo de descanso entre clases.'
      },
      {
        id: 'voc-sc-6',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Coursework / Scholarship / Term',
        emoji: '🎓',
        prompt: '¿Qué significan "Coursework", "Scholarship" y "Term"?',
        options: ['Trabajo escolar / Beca / Trimestre o período escolar', 'Nota / Ensayo / Materia', 'Aprobar / Volver a rendir / Examen', 'Director/a / Horario / Tarea'],
        correctIndex: 0,
        explanation: '"Coursework" es trabajo escolar, "scholarship" es beca y "term" es trimestre o período escolar.'
      },
      {
        id: 'voc-sc-7',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Pass / Retake / Essay / Exam',
        emoji: '📄',
        prompt: 'Selecciona la traducción correcta para "Pass", "Retake", "Essay" y "Exam".',
        options: ['Aprobar / Volver a rendir / Ensayo / Examen', 'Beca / Trimestre / Horario / Materia', 'Logro académico / Prueba de matemática / Presentación', 'Trabajo de media jornada / Jornada completa'],
        correctIndex: 0,
        explanation: '"Pass" es aprobar, "retake" es volver a rendir, "essay" es ensayo y "exam" es examen.'
      },
      {
        id: 'voc-sc-8',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Presentation / Subject / Maths test',
        emoji: '🧮',
        prompt: '¿Qué significan "Presentation", "Subject" y "Maths test"?',
        options: ['Presentación / Materia / Prueba de matemática', 'Aprobar / Ensayo / Beca', 'Examen teórico de conducir / Trabajo de media jornada', 'Trimestre / Horario / Nota'],
        correctIndex: 0,
        explanation: '"Presentation" es presentación, "subject" es materia y "maths test" es prueba de matemática.'
      },
      {
        id: 'voc-sc-9',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Hard',
        targetWord: 'Academic achievement / Driving theory exam',
        emoji: '🚗',
        prompt: '¿Qué significan "Academic achievement" y "Driving theory exam"?',
        options: ['Logro académico / Examen teórico de conducir', 'Trabajo de jornada completa / Media jornada', 'Ensayo / Presentación', 'Nota / Materia'],
        correctIndex: 0,
        explanation: '"Academic achievement" es logro académico y "driving theory exam" es examen teórico de conducir.'
      },
      {
        id: 'voc-sc-10',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Part-time job / Full-time job',
        emoji: '💼',
        prompt: '¿Cuál es la traducción de "Part-time job" y "Full-time job"?',
        options: ['Trabajo de media jornada / Trabajo de jornada completa', 'Beca / Logro académico', 'Examen teórico de conducir / Prueba de matemática', 'Trimestre / Trabajo escolar'],
        correctIndex: 0,
        explanation: '"Part-time job" es trabajo de media jornada y "full-time job" es trabajo de jornada completa.'
      },

      // 4. Compound Adjectives
      {
        id: 'voc-ca-1',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Well-known',
        emoji: '🌟',
        prompt: '¿Qué significa el adjetivo compuesto "Well-known"?',
        options: ['Muy conocido / Famoso', 'Mal humorado', 'De corta duración', 'Difícil de leer'],
        correctIndex: 0,
        explanation: '"Well-known" significa "muy conocido" o célebre.'
      },
      {
        id: 'voc-ca-2',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Hard-working',
        emoji: '💪',
        prompt: 'Selecciona la traducción correcta de "Hard-working".',
        options: ['Trabajador/a / Esforzado/a', 'Perezoso/a', 'Despistado/a', 'Tímido/a'],
        correctIndex: 0,
        explanation: '"Hard-working" describe a alguien "trabajador" o esforzado.'
      },
      {
        id: 'voc-ca-3',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Hard',
        targetWord: 'Time-saving',
        emoji: '⚡',
        prompt: '¿Qué significa "Time-saving"?',
        options: ['Que ahorra tiempo', 'Que consume energía', 'De larga distancia', 'Hecho a mano'],
        correctIndex: 0,
        explanation: '"Time-saving" significa "que ahorra tiempo" o agiliza una tarea.'
      },
      {
        id: 'voc-ca-4',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Bright-eyed',
        emoji: '👀',
        prompt: '¿Qué significa el adjetivo compuesto "Bright-eyed"?',
        options: ['De ojos brillantes / Entusiasta', 'Muy cansado/a', 'De mal gusto', 'Con poca luz'],
        correctIndex: 0,
        explanation: '"Bright-eyed" significa "de ojos brillantes" y suele asociarse con ilusión, alerta o entusiasmo.'
      },
      {
        id: 'voc-ca-5',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Hard',
        targetWord: 'Eco-friendly',
        emoji: '🌱',
        prompt: '¿Qué significa "Eco-friendly"?',
        options: ['Ecológico / Respetuoso con el medio ambiente', 'Costoso / Lujoso', 'Ruidoso / Molesto', 'Antiguo / Obsoleto'],
        correctIndex: 0,
        explanation: '"Eco-friendly" significa "ecológico" o amigable con el medio ambiente.'
      },
      {
        id: 'voc-ca-6',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Well-organised / Good-looking',
        emoji: '✨',
        prompt: '¿Qué significan "Well-organised" y "Good-looking"?',
        options: ['Bien organizado / Atractivo', 'Zurdo / Diestro', 'De media jornada / De jornada completa', 'Mal pagado / Bien pagado'],
        correctIndex: 0,
        explanation: '"Well-organised" significa bien organizado y "good-looking" significa atractivo.'
      },
      {
        id: 'voc-ca-7',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Left-handed / Right-handed',
        emoji: '✋',
        prompt: 'Selecciona la traducción correcta de "Left-handed" y "Right-handed".',
        options: ['Zurdo / Diestro', 'De ojos verdes / De ojos azules', 'Relajado o tranquilo / Adinerado', 'Bien educado / Recargando'],
        correctIndex: 0,
        explanation: '"Left-handed" significa zurdo y "right-handed" significa diestro.'
      },
      {
        id: 'voc-ca-8',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Part-time / Full-time',
        emoji: '🕒',
        prompt: '¿Qué significan "Part-time" y "Full-time"?',
        options: ['De media jornada / De jornada completa', 'Bien organizado / Atractivo', 'Mal pagado / Bien pagado', 'Famoso o conocido / Adinerado'],
        correctIndex: 0,
        explanation: '"Part-time" significa de media jornada y "full-time" significa de jornada completa.'
      },
      {
        id: 'voc-ca-9',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Green-eyed / Blue-eyed',
        emoji: '👁️',
        prompt: '¿Cuál es la traducción de "Green-eyed" y "Blue-eyed"?',
        options: ['De ojos verdes / De ojos azules', 'Zurdo / Diestro', 'Bien educado / Atractivo', 'Relajado / Mal pagado'],
        correctIndex: 0,
        explanation: '"Green-eyed" significa de ojos verdes y "blue-eyed" significa de ojos azules.'
      },
      {
        id: 'voc-ca-10',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Badly-paid / Well-paid',
        emoji: '💵',
        prompt: '¿Qué significan "Badly-paid" y "Well-paid"?',
        options: ['Mal pagado / Bien pagado', 'Adinerado / Famoso', 'Bien organizado / De ojos verdes', 'De jornada completa / Zurdo'],
        correctIndex: 0,
        explanation: '"Badly-paid" significa mal pagado y "well-paid" significa bien pagado.'
      },
      {
        id: 'voc-ca-11',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Easy-going / Well-off / Well-behaved',
        emoji: '😌',
        prompt: '¿Qué significan "Easy-going", "Well-off" y "Well-behaved"?',
        options: ['Relajado o tranquilo / Adinerado / Bien educado', 'Zurdo / Diestro / De ojos azules', 'Mal pagado / Bien pagado / Atractivo', 'Famoso / De media jornada / Recargando'],
        correctIndex: 0,
        explanation: '"Easy-going" es relajado/tranquilo, "well-off" es adinerado y "well-behaved" es bien educado.'
      },

      // 5. Adjectives + Prepositions
      {
        id: 'voc-ap-1',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Easy',
        targetWord: 'Good at',
        emoji: '🎯',
        prompt: '¿Qué significa la combinación "Good at"?',
        options: ['Bueno/a en (una habilidad)', 'Preocupado/a por', 'Cansado/a de', 'Orgulloso/a de'],
        correctIndex: 0,
        explanation: '"Good at" significa ser "bueno en" algo (ej. "good at English").'
      },
      {
        id: 'voc-ap-2',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Interested in',
        emoji: '🔍',
        prompt: 'Selecciona la traducción correcta de "Interested in".',
        options: ['Interesado/a en', 'Asustado/a de', 'Celoso/a de', 'Harto/a de'],
        correctIndex: 0,
        explanation: '"Interested in" significa "interesado en" un tema o actividad.'
      },
      {
        id: 'voc-ap-3',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Afraid of',
        emoji: '🦎',
        prompt: '¿Qué significa "Afraid of"?',
        options: ['Tener miedo de / Asustado de', 'Amable con', 'Enfadado con', 'Listo para'],
        correctIndex: 0,
        explanation: '"Afraid of" significa "tener miedo de" o estar asustado ante algo.'
      },
      {
        id: 'voc-ap-4',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Proud of',
        emoji: '🏆',
        prompt: '¿Qué significa "Proud of"?',
        options: ['Orgulloso/a de', 'Cansado/a de', 'Enfadado/a con', 'Sorprendido/a por'],
        correctIndex: 0,
        explanation: '"Proud of" significa "orgulloso de" alguien o de un logro.'
      },
      {
        id: 'voc-ap-5',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Keen on',
        emoji: '🤩',
        prompt: '¿Qué significa la expresión "Keen on"?',
        options: ['Entusiasmado/a con / Aficionado/a a', 'Preocupado/a por', 'Culpable de', 'Lejos de'],
        correctIndex: 0,
        explanation: '"Keen on" significa tener afición o estar "entusiasmado con" algo.'
      },
      {
        id: 'voc-ap-6',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Aware of / Different from',
        emoji: '🧠',
        prompt: '¿Qué significan "Aware of" y "Different from"?',
        options: ['Ser consciente de / Diferente de', 'Estar aburrido de / Cansado de', 'Satisfecho con / Preparado para', 'Responsable de / Similar a'],
        correctIndex: 0,
        explanation: '"Aware of" significa ser consciente de y "different from" significa diferente de.'
      },
      {
        id: 'voc-ap-7',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Bored with / Bored of / Tired of',
        emoji: '🥱',
        prompt: 'Selecciona la traducción correcta de "Bored with", "Bored of" y "Tired of".',
        options: ['Estar aburrido de / Estar aburrido de / Cansado de', 'Ser consciente de / Diferente de / Similar a', 'Satisfecho con / Preparado para / Responsable de', 'Tener miedo de / Interesado en / Orgulloso de'],
        correctIndex: 0,
        explanation: '"Bored with" y "bored of" significan estar aburrido de, mientras que "tired of" significa cansado de.'
      },
      {
        id: 'voc-ap-8',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Pleased with / Ready for / Responsible for / Similar to',
        emoji: '✅',
        prompt: '¿Qué significan "Pleased with", "Ready for", "Responsible for" y "Similar to"?',
        options: ['Satisfecho con / Preparado para / Responsable de / Similar a', 'Cansado de / Ser consciente de / Diferente de', 'Tener miedo de / Estar aburrido de', 'Interesado en / Aficionado a'],
        correctIndex: 0,
        explanation: '"Pleased with" es satisfecho con, "ready for" es preparado para, "responsible for" es responsable de y "similar to" es similar a.'
      },

      // 6. Verbs
      {
        id: 'voc-vb-1',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Easy',
        targetWord: 'Improve',
        emoji: '📈',
        prompt: '¿Cuál es el significado del verbo "Improve"?',
        options: ['Mejorar', 'Olvidar', 'Construir', 'Prestar'],
        correctIndex: 0,
        explanation: '"Improve" significa "mejorar" o progresar.'
      },
      {
        id: 'voc-vb-2',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Achieve',
        emoji: '🏅',
        prompt: '¿Qué significa el verbo "Achieve"?',
        options: ['Lograr / Conseguir', 'Perder', 'Esconder', 'Dudar'],
        correctIndex: 0,
        explanation: '"Achieve" significa "lograr" o alcanzar una meta u objetivo.'
      },
      {
        id: 'voc-vb-3',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Discover',
        emoji: '🧭',
        prompt: 'Selecciona la traducción correcta de "Discover".',
        options: ['Descubrir', 'Destruir', 'Compartir', 'Ahorrar'],
        correctIndex: 0,
        explanation: '"Discover" significa "descubrir" algo nuevo o encontrar por primera vez.'
      },
      {
        id: 'voc-vb-4',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Easy',
        targetWord: 'Encourage',
        emoji: '📣',
        prompt: '¿Qué significa el verbo "Encourage"?',
        options: ['Animar / Alentar', 'Prohibir', 'Retrasar', 'Ignorar'],
        correctIndex: 0,
        explanation: '"Encourage" significa "animar" o dar confianza y apoyo a alguien.'
      },
      {
        id: 'voc-vb-5',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Require',
        emoji: '📌',
        prompt: '¿Cuál es la traducción correcta de "Require"?',
        options: ['Requerir / Necesitar', 'Evitar', 'Adivinar', 'Rechazar'],
        correctIndex: 0,
        explanation: '"Require" significa "requerir" o necesitar algo como condición o requisito.'
      },
      {
        id: 'voc-vb-6',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Easy',
        targetWord: 'Prepare / Announce / Break / Design',
        emoji: '🛠️',
        prompt: '¿Qué significan "Prepare", "Announce", "Break" y "Design"?',
        options: ['Preparar / Anunciar / Romper / Diseñar', 'Limpiar / Caminar / Lanzar / Llegar', 'Traer / Explorar / Abrochar / Cerrar con llave', 'Publicar / Permitir / Fabricar / Rescatar'],
        correctIndex: 0,
        explanation: '"Prepare" es preparar, "announce" es anunciar, "break" es romper y "design" es diseñar.'
      },
      {
        id: 'voc-vb-7',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Inspect / Clean / Walk / Launch / Arrive',
        emoji: '🚀',
        prompt: 'Selecciona la traducción correcta de "Inspect", "Clean", "Walk", "Launch" y "Arrive".',
        options: ['Inspeccionar / Limpiar / Caminar / Lanzar / Llegar', 'Regar / Entregar / Decorar / Cancelar', 'Insertar / Recargar / Desenchufar / Seleccionar', 'Preparar / Anunciar / Romper / Diseñar'],
        correctIndex: 0,
        explanation: '"Inspect" es inspeccionar, "clean" es limpiar, "walk" es caminar, "launch" es lanzar y "arrive" es llegar.'
      },
      {
        id: 'voc-vb-8',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Lock / Bring / Explore / Fasten',
        emoji: '🔒',
        prompt: '¿Qué significan "Lock", "Bring", "Explore" y "Fasten"?',
        options: ['Cerrar con llave / Traer / Explorar / Abrochar', 'Regar / Entregar / Decorar / Cancelar', 'Publicar / Permitir / Fabricar / Rescatar', 'Rechazar o bajar el volumen / Insertar'],
        correctIndex: 0,
        explanation: '"Lock" es cerrar con llave, "bring" es traer, "explore" es explorar y "fasten" es abrochar.'
      },
      {
        id: 'voc-vb-9',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Insert / Publish / Permit / Manufacture / Rescue',
        emoji: '🏭',
        prompt: '¿Qué significan "Insert", "Publish", "Permit", "Manufacture" y "Rescue"?',
        options: ['Insertar / Publicar / Permitir / Fabricar / Rescatar', 'Limpiar / Caminar / Lanzar / Llegar', 'Regar / Entregar / Decorar / Cancelar', 'Preparar / Traer / Explorar / Abrochar'],
        correctIndex: 0,
        explanation: '"Insert" es insertar, "publish" es publicar, "permit" es permitir, "manufacture" es fabricar y "rescue" es rescatar.'
      },
      {
        id: 'voc-vb-10',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Water / Deliver / Decorate / Cancel / Turn down',
        emoji: '🌿',
        prompt: '¿Cuál es el significado de "Water", "Deliver", "Decorate", "Cancel" y "Turn down"?',
        options: ['Regar / Entregar / Decorar / Cancelar / Rechazar o bajar el volumen', 'Anunciar / Romper / Diseñar / Inspeccionar', 'Conectar / Desenchufar / Recargar / Imprimir', 'Aprobar / Repetir / Estudiar / Aprender'],
        correctIndex: 0,
        explanation: '"Water" es regar, "deliver" es entregar, "decorate" es decorar, "cancel" es cancelar y "turn down" es rechazar o bajar el volumen.'
      },

      // 7. Modal Verbs
      {
        id: 'voc-mv-1',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Easy',
        targetWord: 'Should',
        emoji: '💡',
        prompt: '¿Qué expresa o significa principalmente el verbo modal "Should"?',
        options: ['Debería (consejo o recomendación)', 'Pudo (capacidad pasada)', 'Fue capaz de', 'Necesitó'],
        correctIndex: 0,
        explanation: '"Should" se traduce comúnmente como "debería" y se usa para dar consejos o recomendaciones.'
      },
      {
        id: 'voc-mv-2',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        targetWord: 'Might',
        emoji: '🎲',
        prompt: '¿Qué expresa el verbo modal "Might"?',
        options: ['Posibilidad / Quizá o podría', 'Obligación estricta', 'Prohibición total', 'Ceremonia pasada'],
        correctIndex: 0,
        explanation: '"Might" expresa "posibilidad" ("puede que" / "podría").'
      },
      {
        id: 'voc-mv-3',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Easy',
        targetWord: 'Must',
        emoji: '⚖️',
        prompt: '¿Qué expresa principalmente el verbo modal "Must"?',
        options: ['Obligación o deducción fuerte', 'Duda leve', 'Invitación casual', 'Costumbre antigua'],
        correctIndex: 0,
        explanation: '"Must" expresa "obligación" o una conclusión lógica muy probable.'
      },
      {
        id: 'voc-mv-4',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        targetWord: 'Could',
        emoji: '🗝️',
        prompt: '¿Cuál es un uso clave del verbo modal "Could"?',
        options: ['Capacidad pasada, posibilidad o petición educada', 'Prohibición absoluta', 'Futuro garantizado', 'Negación de permiso'],
        correctIndex: 0,
        explanation: '"Could" se usa para hablar de habilidad en el pasado, posibilidad o pedir algo con cortesía.'
      },
      {
        id: 'voc-mv-5',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        targetWord: 'May / Ought to',
        emoji: '🧭',
        prompt: '¿Qué significan los verbos modales "May" y "Ought to"?',
        options: ['Puede que / Debería', 'No tener que / Haría', 'Futuro / Capacidad pasada', 'Prohibición / Certeza pasada'],
        correctIndex: 0,
        explanation: '"May" expresa posibilidad ("puede que") y "ought to" significa "debería" (recomendación o deber moral).'
      },
      {
        id: 'voc-mv-6',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        targetWord: 'Have to / Don’t have to / Mustn’t',
        emoji: '🚫',
        prompt: 'Selecciona la traducción correcta de "Have to", "Don’t have to" y "Mustn’t".',
        options: ['Tener que / No tener que / No deber o estar prohibido', 'Podría / Haría / Futuro', 'Puede que / Debería / Poder', 'Ayer / Hoy en día / Todavía'],
        correctIndex: 0,
        explanation: '"Have to" es tener que, "don’t have to" es no tener que (sin obligación) y "mustn’t" es no deber o estar prohibido.'
      },
      {
        id: 'voc-mv-7',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Easy',
        targetWord: 'Can / Would / Will',
        emoji: '🔮',
        prompt: '¿Qué significan "Can", "Would" y "Will"?',
        options: ['Poder / Haría / Hará o futuro', 'Tener que / No tener que / Prohibido', 'Debería / Puede que / Podría', 'Ayer / Hace / Desde'],
        correctIndex: 0,
        explanation: '"Can" significa poder, "would" forma el condicional ("haría") y "will" expresa futuro ("hará").'
      },

      // 8. Time Expressions (Expresiones de tiempo)
      {
        id: 'voc-te-1',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Easy',
        targetWord: 'Yesterday / Last week / Last year / Ago',
        emoji: '⏳',
        prompt: '¿Qué significan "Yesterday", "Last week", "Last year" y "Ago"?',
        options: ['Ayer / La semana pasada / El año pasado / Hace', 'Desde / Durante / Ya / Todavía', 'Hoy en día / Mientras / Cuando / Después', 'Justo o acabar de / Recientemente / Antes'],
        correctIndex: 0,
        explanation: '"Yesterday" es ayer, "last week" es la semana pasada, "last year" es el año pasado y "ago" es hace.'
      },
      {
        id: 'voc-te-2',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Medium',
        targetWord: 'Since / For / Already / Yet',
        emoji: '🕒',
        prompt: 'Selecciona la traducción correcta de "Since", "For", "Already" y "Yet".',
        options: ['Desde / Durante / Ya / Todavía o ya', 'Ayer / Hace / Hoy en día / Mientras', 'Cuando / Tan pronto como / Antes / Después', 'Justo / Recientemente / El año pasado'],
        correctIndex: 0,
        explanation: '"Since" significa desde (punto de inicio), "for" durante (duración), "already" ya y "yet" todavía o ya (en preguntas/negaciones).'
      },
      {
        id: 'voc-te-3',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Medium',
        targetWord: 'Just / Recently / Nowadays',
        emoji: '📰',
        prompt: '¿Qué significan "Just", "Recently" y "Nowadays"?',
        options: ['Justo o acabar de / Recientemente / Hoy en día', 'Ayer / Mañana / Hace', 'Desde / Durante / Todavía', 'Antes / Después / Cuando'],
        correctIndex: 0,
        explanation: '"Just" indica justo/acabar de, "recently" es recientemente y "nowadays" es hoy en día.'
      },
      {
        id: 'voc-te-4',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Medium',
        targetWord: 'While / When / As soon as / Before / After',
        emoji: '🔀',
        prompt: '¿Cuál es la traducción de "While", "When", "As soon as", "Before" y "After"?',
        options: ['Mientras / Cuando / Tan pronto como / Antes / Después', 'Ya / Todavía / Recientemente / Hoy en día', 'Ayer / La semana pasada / El año pasado / Hace', 'Desde / Durante / Justo'],
        correctIndex: 0,
        explanation: '"While" es mientras, "when" es cuando, "as soon as" es tan pronto como, "before" es antes y "after" es después.'
      },

      // 9. Verb Forms (V1, V2, V3)
      {
        id: 'voc-vf-1',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Easy',
        targetWord: 'Be — Was/Were — Been',
        emoji: '🔤',
        prompt: '¿Qué significa y cómo se completan las formas V1, V2 y V3 de "Be / Was-Were / Been"?',
        options: ['Ser / Estar (V1: be, V2: was/were, V3: been)', 'Empezar (V1: begin, V2: began, V3: begun)', 'Romper (V1: break, V2: broke, V3: broken)', 'Traer (V1: bring, V2: brought, V3: brought)'],
        correctIndex: 0,
        explanation: 'V1 es "be", V2 es "was/were" y V3 es "been", con el significado de ser o estar.'
      },
      {
        id: 'voc-vf-2',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Become / Begin / Break / Bring',
        emoji: '🧩',
        prompt: 'Selecciona la serie correcta de V1, V2 y V3 para "Become", "Begin", "Break" y "Bring".',
        options: ['Become-became-become / Begin-began-begun / Break-broke-broken / Bring-brought-brought', 'Buy-bought-bought / Build-built-built / Choose-chose-chosen', 'Come-came-come / Do-did-done / Drink-drank-drunk', 'Eat-ate-eaten / Find-found-found / Forget-forgot-forgotten'],
        correctIndex: 0,
        explanation: 'Become (became, become = convertirse), Begin (began, begun = empezar), Break (broke, broken = romper), Bring (brought, brought = traer).'
      },
      {
        id: 'voc-vf-3',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Buy / Build / Choose / Come',
        emoji: '🏗️',
        prompt: '¿Cuáles son las formas V1, V2 y V3 de "Buy", "Build", "Choose" y "Come"?',
        options: ['Buy-bought-bought / Build-built-built / Choose-chose-chosen / Come-came-come', 'Get-got-got / Give-gave-given / Go-went-gone', 'Know-knew-known / Leave-left-left / Make-made-made', 'Pay-paid-paid / Read-read-read / Run-ran-run'],
        correctIndex: 0,
        explanation: 'Buy (bought, bought = comprar), Build (built, built = construir), Choose (chose, chosen = elegir), Come (came, come = venir).'
      },
      {
        id: 'voc-vf-4',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Easy',
        targetWord: 'Do / Drink / Drive / Eat',
        emoji: '🍽️',
        prompt: 'Selecciona las formas V1, V2 y V3 correctas de "Do", "Drink", "Drive" y "Eat".',
        options: ['Do-did-done / Drink-drank-drunk / Drive-drove-driven / Eat-ate-eaten', 'Find-found-found / Forget-forgot-forgotten / Get-got-got', 'Say-said-said / See-saw-seen / Sell-sold-sold', 'Speak-spoke-spoken / Take-took-taken / Teach-taught-taught'],
        correctIndex: 0,
        explanation: 'Do (did, done = hacer), Drink (drank, drunk = beber), Drive (drove, driven = conducir), Eat (ate, eaten = comer).'
      },
      {
        id: 'voc-vf-5',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Find / Forget / Get / Give / Go',
        emoji: '🗺️',
        prompt: '¿Qué formas V1, V2 y V3 corresponden a "Find", "Forget", "Get", "Give" y "Go"?',
        options: ['Find-found-found / Forget-forgot-forgotten / Get-got-got / Give-gave-given / Go-went-gone', 'Have-had-had / Know-knew-known / Leave-left-left', 'Send-sent-sent / Tell-told-told / Think-thought-thought', 'Write-wrote-written / Read-read-read / Run-ran-run'],
        correctIndex: 0,
        explanation: 'Find (found, found = encontrar), Forget (forgot, forgotten = olvidar), Get (got, got = obtener), Give (gave, given = dar), Go (went, gone = ir).'
      },
      {
        id: 'voc-vf-6',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Have / Know / Leave / Make / Meet',
        emoji: '🤝',
        prompt: 'Selecciona V1, V2 y V3 para "Have", "Know", "Leave", "Make" y "Meet".',
        options: ['Have-had-had / Know-knew-known / Leave-left-left / Make-made-made / Meet-met-met', 'Pay-paid-paid / Read-read-read / Run-ran-run', 'Say-said-said / See-saw-seen / Sell-sold-sold', 'Break-broke-broken / Bring-brought-brought / Buy-bought-bought'],
        correctIndex: 0,
        explanation: 'Have (had, had = tener), Know (knew, known = saber), Leave (left, left = salir/dejar), Make (made, made = hacer), Meet (met, met = conocer).'
      },
      {
        id: 'voc-vf-7',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Pay / Read / Run / Say / See / Sell',
        emoji: '🏃',
        prompt: '¿Cuáles son las formas V1, V2 y V3 de "Pay", "Read", "Run", "Say", "See" y "Sell"?',
        options: ['Pay-paid-paid / Read-read-read / Run-ran-run / Say-said-said / See-saw-seen / Sell-sold-sold', 'Send-sent-sent / Speak-spoke-spoken / Take-took-taken', 'Teach-taught-taught / Tell-told-told / Think-thought-thought / Write-wrote-written', 'Be-was/were-been / Do-did-done / Go-went-gone'],
        correctIndex: 0,
        explanation: 'Pay (paid, paid = pagar), Read (read, read = leer), Run (ran, run = correr), Say (said, said = decir), See (saw, seen = ver), Sell (sold, sold = vender).'
      },
      {
        id: 'voc-vf-8',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Send / Speak / Take / Teach / Tell / Think / Write',
        emoji: '✍️',
        prompt: 'Selecciona V1, V2 y V3 para "Send", "Speak", "Take", "Teach", "Tell", "Think" y "Write".',
        options: ['Send-sent-sent / Speak-spoke-spoken / Take-took-taken / Teach-taught-taught / Tell-told-told / Think-thought-thought / Write-wrote-written', 'Choose-chose-chosen / Come-came-come / Drink-drank-drunk', 'Drive-drove-driven / Eat-ate-eaten / Find-found-found', 'Forget-forgot-forgotten / Get-got-got / Give-gave-given'],
        correctIndex: 0,
        explanation: 'Send (sent, sent = enviar), Speak (spoke, spoken = hablar), Take (took, taken = tomar), Teach (taught, taught = enseñar), Tell (told, told = contar), Think (thought, thought = pensar), Write (wrote, written = escribir).'
      },
      {
        id: 'voc-vf-9',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Easy',
        targetWord: 'Passive Voice (BE + V3) & Present Perfect (HAVE/HAS + V3)',
        emoji: '📌',
        prompt: '¿Qué estructura gramatical clave usa V3 en Passive Voice y en Present Perfect?',
        options: ['Passive Voice: BE + V3 / Present Perfect: HAVE o HAS + V3', 'Passive Voice: V1 + ing / Present Perfect: V2 + ed', 'Passive Voice: WILL + V1 / Present Perfect: HAD + V1', 'Passive Voice: DO + V3 / Present Perfect: WAS + V3'],
        correctIndex: 0,
        explanation: 'Para Passive Voice se utiliza BE + V3 y para Present Perfect se utiliza HAVE/HAS + V3.'
      },

      // ---------------- NUEVAS ACTIVIDADES DE VOCABULARY (+32) ----------------
      // 1. Tecnología y Acciones Tecnológicas
      {
        id: 'voc-ext-01',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Flash drive / Pendrive',
        emoji: '💾',
        prompt: 'Necesitas guardar un archivo de la escuela y llevarlo en el bolsillo. ¿Qué dispositivo usas?',
        options: ['Flash drive / Pendrive (Memoria USB)', 'Fridge-freezer (Heladera con congelador)', 'Mouse mat (Alfombrilla para mouse)', 'Low temperature (Baja temperatura)'],
        correctIndex: 0,
        explanation: '"Flash drive" o "pendrive" significa "memoria USB", ideal para transportar archivos.'
      },
      {
        id: 'voc-ext-02',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Unplug',
        emoji: '🔌',
        prompt: 'Cuando empieza una tormenta eléctrica, ¿qué acción haces con el cargador de la pared?',
        options: ['Unplug (Desenchufar)', 'Recharge (Recargar)', 'Print (Imprimir)', 'Scan (Escanear)'],
        correctIndex: 0,
        explanation: '"Unplug" significa "desenchufar" un cable o dispositivo de la corriente eléctrica.'
      },
      {
        id: 'voc-ext-03',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Plug in',
        emoji: '🔋',
        prompt: 'La batería de tu tableta está por agotarse. ¿Qué debes hacer con el cable?',
        options: ['Plug in (Enchufar)', 'Turn off (Apagar)', 'Select (Seleccionar)', 'Unplug (Desenchufar)'],
        correctIndex: 0,
        explanation: '"Plug in" significa "enchufar" un dispositivo para conectarlo a la energía.'
      },
      {
        id: 'voc-ext-04',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Medium',
        targetWord: 'Back up',
        emoji: '🛡️',
        prompt: 'Antes de actualizar el sistema de tu computadora, ¿qué acción preventiva conviene realizar?',
        options: ['Back up (Hacer una copia de seguridad)', 'Scan (Escanear)', 'Turn off (Apagar)', 'Show (Mostrar)'],
        correctIndex: 0,
        explanation: '"Back up" significa "hacer una copia de seguridad" para proteger tus archivos importantes.'
      },
      {
        id: 'voc-ext-05',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Easy',
        targetWord: 'Headset',
        emoji: '🎙️',
        prompt: 'Vas a participar en una videollamada grupal y necesitas escuchar y hablar. ¿Qué eliges?',
        options: ['Headset (Auriculares con micrófono)', 'Memory card (Tarjeta de memoria)', 'Novel (Novela)', 'Appliance (Electrodoméstico)'],
        correctIndex: 0,
        explanation: '"Headset" se refiere a "auriculares con micrófono", muy útiles para hablar y escuchar en llamadas o juegos.'
      },
      {
        id: 'voc-ext-06',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'E-reader',
        emoji: '📖',
        prompt: '¿Qué dispositivo está diseñado especialmente para leer libros digitales cómodamente?',
        options: ['E-reader (Lector de libros electrónicos)', 'Printer (Impresora)', 'Webcam (Cámara web)', 'USB port (Puerto USB)'],
        correctIndex: 0,
        explanation: '"E-reader" significa "lector de libros electrónicos".'
      },
      {
        id: 'voc-ext-07',
        mode: 'VOCABULARY',
        category: 'Technology & Inventions',
        difficulty: 'Medium',
        targetWord: 'Fridge-freezer / Frozen food',
        emoji: '🧊',
        prompt: '¿Dónde guardas "frozen food" para mantenerla a "low temperature"?',
        options: ['Fridge-freezer (Heladera con congelador)', 'USB port (Puerto USB)', 'Mouse mat (Alfombrilla para mouse)', 'Speaker (Altavoz)'],
        correctIndex: 0,
        explanation: '"Frozen food" es comida congelada y "fridge-freezer" es la heladera con congelador donde se conserva a baja temperatura.'
      },
      {
        id: 'voc-ext-08',
        mode: 'VOCABULARY',
        category: 'Technology Actions',
        difficulty: 'Easy',
        targetWord: 'Recharge / Turn on / Turn off',
        emoji: '⚡',
        prompt: 'Si un dispositivo está sin batería y apagado, ¿qué acciones combinadas necesitas?',
        options: ['Recharge y Turn on (Recargar y Encender)', 'Scan y Print (Escanear e Imprimir)', 'Unplug y Select (Desenchufar y Seleccionar)', 'Show y Use (Mostrar y Usar)'],
        correctIndex: 0,
        explanation: '"Recharge" significa recargar y "turn on" significa encender.'
      },

      // 2. Educación, Exámenes y Trabajo
      {
        id: 'voc-ext-09',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Retake',
        emoji: '🔁',
        prompt: 'Si no alcanzaste la nota mínima en un examen y te dan otra oportunidad, ¿qué vas a hacer?',
        options: ['Retake (Volver a rendir)', 'Deliver (Entregar)', 'Decorate (Decorar)', 'Cancel (Cancelar)'],
        correctIndex: 0,
        explanation: '"Retake" significa "volver a rendir" un examen o prueba.'
      },
      {
        id: 'voc-ext-10',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Scholarship',
        emoji: '🎓',
        prompt: 'Recibiste ayuda económica por tu rendimiento para estudiar en la universidad. ¿Qué obtuviste?',
        options: ['Scholarship (Beca)', 'Timetable (Horario)', 'Coursework (Trabajo escolar)', 'Grade (Nota / Calificación)'],
        correctIndex: 0,
        explanation: '"Scholarship" significa "beca".'
      },
      {
        id: 'voc-ext-11',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Easy',
        targetWord: 'Timetable & Term',
        emoji: '📅',
        prompt: 'Al inicio del período escolar revisas qué materias tenés cada día. ¿Qué consultás?',
        options: ['Timetable (Horario) del Term (Trimestre / Período escolar)', 'Driving theory exam (Examen teórico de conducir)', 'Full-time job (Trabajo de jornada completa)', 'Academic achievement (Logro académico)'],
        correctIndex: 0,
        explanation: '"Timetable" es horario y "term" es trimestre o período escolar.'
      },
      {
        id: 'voc-ext-12',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Driving theory exam',
        emoji: '🚦',
        prompt: 'Antes de hacer la práctica de manejo, tenés que aprobar las normas de tránsito. ¿Qué prueba es?',
        options: ['Driving theory exam (Examen teórico de conducir)', 'Maths test (Prueba de matemática)', 'Presentation (Presentación)', 'Assignment (Tarea / Trabajo)'],
        correctIndex: 0,
        explanation: '"Driving theory exam" significa "examen teórico de conducir".'
      },
      {
        id: 'voc-ext-13',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Medium',
        targetWord: 'Part-time job vs Full-time job',
        emoji: '⏰',
        prompt: 'Trabajás solo unas horas por la tarde para poder estudiar. ¿Cómo se llama ese tipo de empleo?',
        options: ['Part-time job (Trabajo de media jornada)', 'Full-time job (Trabajo de jornada completa)', 'Academic achievement (Logro académico)', 'Coursework (Trabajo escolar)'],
        correctIndex: 0,
        explanation: '"Part-time job" es trabajo de media jornada y "full-time job" es trabajo de jornada completa.'
      },
      {
        id: 'voc-ext-14',
        mode: 'VOCABULARY',
        category: 'School',
        difficulty: 'Easy',
        targetWord: 'Essay / Assignment / Coursework',
        emoji: '✍️',
        prompt: '¿Cuál de estas opciones corresponde a un texto argumentativo escrito para clase?',
        options: ['Essay (Ensayo)', 'Grade (Nota / Calificación)', 'Scholarship (Beca)', 'Timetable (Horario)'],
        correctIndex: 0,
        explanation: '"Essay" significa "ensayo", mientras que "assignment" es tarea/trabajo y "coursework" es trabajo escolar.'
      },

      // 3. Compound Adjectives
      {
        id: 'voc-ext-15',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Left-handed / Right-handed',
        emoji: '✏️',
        prompt: 'Si escribís principalmente con la mano izquierda, ¿qué adjetivo compuesto te describe?',
        options: ['Left-handed (Zurdo)', 'Right-handed (Diestro)', 'Well-off (Adinerado)', 'Easy-going (Relajado / Tranquilo)'],
        correctIndex: 0,
        explanation: '"Left-handed" significa "zurdo" y "right-handed" significa "diestro".'
      },
      {
        id: 'voc-ext-16',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Easy-going',
        emoji: '😎',
        prompt: '¿Cómo es una persona "easy-going"?',
        options: ['Relajada y tranquila', 'De ojos verdes', 'Mal pagada', 'Bien organizada'],
        correctIndex: 0,
        explanation: '"Easy-going" significa "relajado" o "tranquilo", fácil de tratar y sin estresarse fácilmente.'
      },
      {
        id: 'voc-ext-17',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Well-off',
        emoji: '💎',
        prompt: '¿Qué significa el adjetivo compuesto "well-off"?',
        options: ['Adinerado / Con buena posición económica', 'Zurdo', 'Cansado de estudiar', 'De ojos azules'],
        correctIndex: 0,
        explanation: '"Well-off" significa "adinerado" o con buena situación económica.'
      },
      {
        id: 'voc-ext-18',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Easy',
        targetWord: 'Green-eyed / Blue-eyed',
        emoji: '👀',
        prompt: 'Completa la traducción: "green-eyed" y "blue-eyed" describen el color de ojos como...',
        options: ['De ojos verdes / De ojos azules', 'Bien pagado / Mal pagado', 'Atractivo / Bien educado', 'De media jornada / De jornada completa'],
        correctIndex: 0,
        explanation: '"Green-eyed" es de ojos verdes y "blue-eyed" es de ojos azules.'
      },
      {
        id: 'voc-ext-19',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Medium',
        targetWord: 'Well-paid vs Badly-paid',
        emoji: '💰',
        prompt: 'Si un empleo tiene un salario muy alto, se describe como...',
        options: ['Well-paid (Bien pagado)', 'Badly-paid (Mal pagado)', 'Well-behaved (Bien educado)', 'Good-looking (Atractivo)'],
        correctIndex: 0,
        explanation: '"Well-paid" significa "bien pagado" y "badly-paid" significa "mal pagado".'
      },
      {
        id: 'voc-ext-20',
        mode: 'VOCABULARY',
        category: 'Compound Adjectives',
        difficulty: 'Easy',
        targetWord: 'Well-organised / Well-behaved / Good-looking',
        emoji: '🌟',
        prompt: 'Si un alumno tiene carpeta prolija y respeta todas las normas, es...',
        options: ['Well-organised y Well-behaved (Bien organizado y Bien educado)', 'Left-handed y Blue-eyed', 'Badly-paid y Frozen food', 'Driving theory exam'],
        correctIndex: 0,
        explanation: '"Well-organised" es bien organizado y "well-behaved" es bien educado.'
      },

      // 4. Adjectives + Prepositions
      {
        id: 'voc-ext-21',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Aware of',
        emoji: '💡',
        prompt: 'Si sabés perfectamente los riesgos de compartir contraseñas, sos...',
        options: ['Aware of (Consciente de)', 'Bored with (Aburrido de)', 'Similar to (Similar a)', 'Pleased with (Satisfecho con)'],
        correctIndex: 0,
        explanation: '"Aware of" significa "ser consciente de" algo.'
      },
      {
        id: 'voc-ext-22',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Easy',
        targetWord: 'Different from / Similar to',
        emoji: '⚖️',
        prompt: '¿Qué significan "different from" y "similar to"?',
        options: ['Diferente de / Similar a', 'Responsable de / Preparado para', 'Cansado de / Tener miedo de', 'Interesado en / Satisfecho con'],
        correctIndex: 0,
        explanation: '"Different from" es diferente de y "similar to" es similar a.'
      },
      {
        id: 'voc-ext-23',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Pleased with / Ready for',
        emoji: '😊',
        prompt: 'Terminaste de repasar y te sentís listo para la prueba y contento con tu estudio. ¿Qué expresiones encajan?',
        options: ['Ready for (Preparado para) y Pleased with (Satisfecho con)', 'Afraid of (Tener miedo de) y Tired of (Cansado de)', 'Bored of (Aburrido de) y Different from (Diferente de)', 'Aware of y Similar to'],
        correctIndex: 0,
        explanation: '"Ready for" significa preparado para y "pleased with" significa satisfecho con.'
      },
      {
        id: 'voc-ext-24',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Medium',
        targetWord: 'Responsible for',
        emoji: '📋',
        prompt: 'Te asignaron organizar la presentación del grupo. ¿Qué expresión indica tu rol?',
        options: ['Responsible for (Responsable de)', 'Bored with (Aburrido de)', 'Afraid of (Tener miedo de)', 'Tired of (Cansado de)'],
        correctIndex: 0,
        explanation: '"Responsible for" significa "responsable de" una tarea o función.'
      },
      {
        id: 'voc-ext-25',
        mode: 'VOCABULARY',
        category: 'Adjectives + Prepositions',
        difficulty: 'Easy',
        targetWord: 'Bored with / Bored of / Tired of',
        emoji: '😴',
        prompt: '¿Qué significan "bored with", "bored of" y "tired of"?',
        options: ['Estar aburrido de / Estar aburrido de / Cansado de', 'Ser consciente de / Diferente de / Similar a', 'Satisfecho con / Preparado para / Responsable de', 'Tener miedo de / Interesado en'],
        correctIndex: 0,
        explanation: '"Bored with" y "bored of" significan estar aburrido de, y "tired of" significa cansado de.'
      },

      // 5. Verbs & Modal Verbs
      {
        id: 'voc-ext-26',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Turn down',
        emoji: '🔉',
        prompt: 'La música está muy alta o querés rechazar una invitación. ¿Qué phrasal verb se usa?',
        options: ['Turn down (Rechazar / Bajar el volumen)', 'Fasten (Abrochar)', 'Lock (Cerrar con llave)', 'Water (Regar)'],
        correctIndex: 0,
        explanation: '"Turn down" significa "rechazar" o "bajar el volumen".'
      },
      {
        id: 'voc-ext-27',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Fasten / Lock / Water',
        emoji: '🚗',
        prompt: 'Antes de arrancar el auto, ¿qué acción hacés con el cinturón de seguridad?',
        options: ['Fasten (Abrochar)', 'Deliver (Entregar)', 'Cancel (Cancelar)', 'Inspect (Inspeccionar)'],
        correctIndex: 0,
        explanation: '"Fasten" significa "abrochar" (por ejemplo, el cinturón de seguridad).'
      },
      {
        id: 'voc-ext-28',
        mode: 'VOCABULARY',
        category: 'Verbs',
        difficulty: 'Medium',
        targetWord: 'Manufacture / Rescue / Deliver',
        emoji: '📦',
        prompt: '¿Qué significan "manufacture", "rescue" y "deliver"?',
        options: ['Fabricar / Rescatar / Entregar', 'Preparar / Anunciar / Romper', 'Limpiar / Caminar / Lanzar', 'Decorar / Cancelar / Regar'],
        correctIndex: 0,
        explanation: '"Manufacture" es fabricar, "rescue" es rescatar y "deliver" es entregar.'
      },
      {
        id: 'voc-ext-29',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Medium',
        targetWord: 'Don’t have to vs Mustn’t',
        emoji: '🛑',
        prompt: '¿Cuál es la diferencia clave entre "don’t have to" y "mustn’t"?',
        options: ['Don’t have to = No tener que (no es obligatorio) / Mustn’t = Prohibido', 'Don’t have to = Prohibido / Mustn’t = Poder', 'Don’t have to = Futuro / Mustn’t = Debería', 'Don’t have to = Podría / Mustn’t = Haría'],
        correctIndex: 0,
        explanation: '"Don’t have to" indica ausencia de obligación ("no tener que"), mientras que "mustn’t" indica prohibición ("no deber / estar prohibido").'
      },
      {
        id: 'voc-ext-30',
        mode: 'VOCABULARY',
        category: 'Modal Verbs',
        difficulty: 'Easy',
        targetWord: 'Ought to / May / Might',
        emoji: '🤔',
        prompt: '¿Qué significan "ought to", "may" y "might"?',
        options: ['Debería / Puede que / Podría', 'Tener que / No tener que / Prohibido', 'Poder / Haría / Futuro', 'Ayer / Hoy en día / Desde'],
        correctIndex: 0,
        explanation: '"Ought to" significa "debería", "may" es "puede que" y "might" es "podría".'
      },

      // 6. Time Expressions & Verb Forms (V1, V2, V3)
      {
        id: 'voc-ext-31',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Medium',
        targetWord: 'Since vs For & Already / Yet / Just',
        emoji: '⏳',
        prompt: '¿Qué expresión de tiempo se usa para indicar "justo / acabar de" o "recientemente"?',
        options: ['Just / Recently', 'Yesterday / Ago', 'While / Before', 'When / After'],
        correctIndex: 0,
        explanation: '"Just" significa "justo / acabar de" y "recently" significa "recientemente".'
      },
      {
        id: 'voc-ext-32',
        mode: 'VOCABULARY',
        category: 'Time Expressions',
        difficulty: 'Medium',
        targetWord: 'As soon as / Nowadays / While',
        emoji: '⚡',
        prompt: '¿Qué significan "as soon as" y "nowadays"?',
        options: ['Tan pronto como / Hoy en día', 'Ayer / Hace', 'Desde / Durante', 'Todavía / Ya'],
        correctIndex: 0,
        explanation: '"As soon as" significa "tan pronto como" y "nowadays" significa "hoy en día".'
      },
      {
        id: 'voc-ext-33',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Write — Wrote — Written & Speak — Spoke — Spoken',
        emoji: '📝',
        prompt: 'Selecciona el V3 (participio pasado) correcto de "write" y "speak".',
        options: ['Written / Spoken', 'Wrote / Spoke', 'Writed / Speaked', 'Writing / Speaking'],
        correctIndex: 0,
        explanation: 'Las formas son: write - wrote - written (escribir) y speak - spoke - spoken (hablar).'
      },
      {
        id: 'voc-ext-34',
        mode: 'VOCABULARY',
        category: 'Verb Forms (V1, V2, V3)',
        difficulty: 'Medium',
        targetWord: 'Go — Went — Gone & See — Saw — Seen',
        emoji: '👀',
        prompt: '¿Cuáles son las formas V2 (pasado simple) y V3 (participio pasado) de "go" y "see"?',
        options: ['V2: went, seen / V3: gone, seen', 'V2: went, saw / V3: gone, seen', 'V2: goed, seed / V3: gone, seen', 'V2: gone, seen / V3: went, saw'],
        correctIndex: 1,
        explanation: 'Go -> went (V2) -> gone (V3) [ir]; See -> saw (V2) -> seen (V3) [ver].'
      }
    ];

    /* =====================================================================
       2. PERSISTENCIA (localStorage)
       ===================================================================== */
    const STORAGE_KEY = 'english_quest_2_save_v1';

    const DEFAULT_SAVE = {
      theme: 'light',
      totalXP: 0,
      bestStreak: 0,
      totalAnswered: 0,
      totalCorrect: 0,
      gamesPlayed: 0,
      roundMode: '10', // '10' | 'infinite'
      selectedCategory: 'ALL',
      categories: {},
      history: [],
      record: 0,
      audio: {
        enabled: true,
        volume: 0.8
      }
    };

    const Persistence = {
      load() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return structuredClone(DEFAULT_SAVE);
          const parsed = JSON.parse(raw);
          return {
            ...structuredClone(DEFAULT_SAVE),
            ...parsed,
            audio: {
              ...DEFAULT_SAVE.audio,
              ...(parsed.audio || {})
            }
          };
        } catch (err) {
          console.warn('Error cargando localStorage:', err);
          try { localStorage.setItem(STORAGE_KEY + '_backup', localStorage.getItem(STORAGE_KEY)); } catch (e) {}
          return structuredClone(DEFAULT_SAVE);
        }
      },
      save(data) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
        } catch (err) {
          console.warn('Error guardando en localStorage:', err);
        }
      }
    };

    /* =====================================================================
       3. SISTEMA DE AUDIO CON WEB AUDIO API (LLAMATIVO Y SIN ARCHIVOS)
       ===================================================================== */
    const AudioFX = {
      ctx: null,
      settings: { enabled: true, volume: 0.8 },

      initSettings(audioSettings) {
        this.settings = {
          enabled: Boolean(audioSettings.enabled),
          volume: typeof audioSettings.volume === 'number' ? audioSettings.volume : 0.8
        };
        this.syncUI();
      },

      ensureContext() {
        if (!this.settings.enabled) return null;
        try {
          const AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return null;
          if (!this.ctx) {
            this.ctx = new AudioCtx();
          }
          if (this.ctx.state === 'suspended') {
            this.ctx.resume();
          }
          return this.ctx;
        } catch (e) {
          return null;
        }
      },

      tone(freq, startOffset, duration, type = 'triangle', gainPeak = 0.28, slideToFreq = null) {
        const ctx = this.ensureContext();
        if (!ctx) return;

        const now = ctx.currentTime + startOffset;
        const osc = ctx.createOscillator();
        const gain = ctx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideToFreq) {
          osc.frequency.exponentialRampToValueAtTime(slideToFreq, now + duration);
        }

        const vol = Math.max(0.0001, gainPeak * this.settings.volume);
        gain.gain.setValueAtTime(0.0001, now);
        gain.gain.exponentialRampToValueAtTime(vol, now + 0.015);
        gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

        osc.connect(gain);
        gain.connect(ctx.destination);

        osc.start(now);
        osc.stop(now + duration + 0.02);
      },

      // Sonido brillante y potente con notas ascendentes de celebración
      playCorrect() {
        const notes = [523.25, 659.25, 783.99, 1046.5]; // C5, E5, G5, C6
        notes.forEach((n, idx) => {
          this.tone(n, idx * 0.075, 0.22, 'triangle', 0.34);
          this.tone(n * 1.5, idx * 0.075 + 0.02, 0.14, 'sine', 0.14);
        });
      },

      // Sonido grave y claro sin resultar molesto
      playWrong() {
        this.tone(220, 0, 0.18, 'sawtooth', 0.22, 165);
        this.tone(165, 0.16, 0.25, 'triangle', 0.26, 125);
      },

      // Clic al seleccionar opción
      playSelect() {
        this.tone(580, 0, 0.07, 'sine', 0.22, 720);
      },

      // Sonido al presionar comprobar
      playCheck() {
        this.tone(440, 0, 0.08, 'triangle', 0.24);
        this.tone(587.33, 0.06, 0.1, 'triangle', 0.24);
      },

      // Sonido al continuar
      playContinue() {
        this.tone(659.25, 0, 0.08, 'sine', 0.22);
        this.tone(880, 0.06, 0.12, 'sine', 0.24);
      },

      // Sonido especial al ganar XP
      playXP() {
        this.tone(880, 0, 0.11, 'sine', 0.25);
        this.tone(1174.66, 0.08, 0.16, 'triangle', 0.28);
      },

      // Celebración de racha
      playStreak() {
        const fanfare = [587.33, 739.99, 880, 1174.66];
        fanfare.forEach((f, i) => {
          this.tone(f, i * 0.065, 0.2, 'square', 0.16);
        });
      },

      playLevelUp() {
        [392, 523.25, 659.25, 783.99].forEach((f, i) => this.tone(f, i * 0.1, 0.25, 'triangle', 0.3));
      },

      playReward() {
        [1318.5, 1568, 2093].forEach((f, i) => this.tone(f, i * 0.08, 0.3, 'sine', 0.2));
      },

      // Victoria al completar ronda
      playVictory() {
        const melody = [
          { f: 523.25, t: 0, d: 0.14 },
          { f: 659.25, t: 0.13, d: 0.14 },
          { f: 783.99, t: 0.26, d: 0.14 },
          { f: 1046.5, t: 0.40, d: 0.35 },
          { f: 783.99, t: 0.62, d: 0.14 },
          { f: 1046.5, t: 0.76, d: 0.45 }
        ];
        melody.forEach(item => {
          this.tone(item.f, item.t, item.d, 'triangle', 0.34);
        });
      },

      toggleEnabled() {
        this.settings.enabled = !this.settings.enabled;
        this.syncUI();
        Persistence.save({ ...State.saveData, audio: { ...this.settings } });
        State.saveData.audio = { ...this.settings };
        if (this.settings.enabled) {
          this.playContinue();
        }
      },

      setVolume(val) {
        const num = Math.max(0, Math.min(100, Number(val) || 0));
        this.settings.volume = num / 100;
        this.syncUI();
        State.saveData.audio = { ...this.settings };
        Persistence.save(State.saveData);
      },

      syncUI() {
        const icon = document.getElementById('header-sound-icon');
        const btn = document.getElementById('btn-toggle-sound-enabled');
        const slider = document.getElementById('audio-volume-slider');
        const label = document.getElementById('audio-volume-label');
        const pct = Math.round(this.settings.volume * 100);

        if (icon) {
          icon.textContent = !this.settings.enabled ? '🔇' : (pct < 40 ? '🔉' : '🔊');
        }
        if (btn) {
          if (this.settings.enabled) {
            btn.textContent = 'ACTIVADO';
            btn.className = 'btn-3d btn-green px-4 py-2 text-xs sm:text-sm';
          } else {
            btn.textContent = 'DESACTIVADO';
            btn.className = 'btn-3d btn-neutral px-4 py-2 text-xs sm:text-sm text-quest-red';
          }
        }
        if (slider) slider.value = pct;
        if (label) label.textContent = `${pct}%`;
      },

      openModal() {
        this.playSelect();
        document.getElementById('audio-modal')?.classList.remove('hidden');
      },

      closeModal() {
        this.playContinue();
        document.getElementById('audio-modal')?.classList.add('hidden');
      }
    };

    /* =====================================================================
       4. ANIMACIONES Y EFECTOS VISUALES
       ===================================================================== */
    const FX = {
      prefersReducedMotion() {
        return window.matchMedia && window.matchMedia('(prefers-reduced-motion: reduce)').matches;
      },

      spawnXPFloat(amount, anchorEl) {
        if (this.prefersReducedMotion()) return;
        const layer = document.getElementById('fx-layer');
        if (!layer) return;

        const rect = anchorEl ? anchorEl.getBoundingClientRect() : { left: window.innerWidth / 2, top: 80 };
        const el = document.createElement('div');
        el.className = 'xp-toast-anim font-display font-bold text-xl sm:text-2xl text-amber-500 drop-shadow-[0_2px_6px_rgba(0,0,0,0.25)]';
        el.textContent = `+${amount} XP ⚡`;
        el.style.left = `${Math.min(window.innerWidth - 110, Math.max(20, rect.left))}px`;
        el.style.top = `${Math.max(20, rect.top)}px`;

        layer.appendChild(el);
        setTimeout(() => el.remove(), 1100);
      },

      spawnConfetti(count = 24, originX = window.innerWidth / 2, originY = window.innerHeight / 2) {
        if (this.prefersReducedMotion()) return;
        const layer = document.getElementById('fx-layer');
        if (!layer) return;

        const palette = ['#58CC02', '#1CB0F6', '#FFC800', '#FF9600', '#CE82FF'];

        for (let i = 0; i < count; i++) {
          const p = document.createElement('div');
          p.className = 'particle';
          const size = 8 + Math.random() * 8;
          const tx = (Math.random() - 0.5) * 280;
          const ty = -40 + Math.random() * 220;
          const rot = (Math.random() - 0.5) * 540;
          const dur = (0.85 + Math.random() * 0.55).toFixed(2) + 's';

          p.style.width = `${size}px`;
          p.style.height = `${size * 0.75}px`;
          p.style.backgroundColor = palette[i % palette.length];
          p.style.left = `${originX}px`;
          p.style.top = `${originY}px`;
          p.style.setProperty('--tx', `${tx}px`);
          p.style.setProperty('--ty', `${ty}px`);
          p.style.setProperty('--rot', `${rot}deg`);
          p.style.setProperty('--dur', dur);

          layer.appendChild(p);
          setTimeout(() => p.remove(), 1450);
        }
      },

      pulseStreak() {
        const pill = document.getElementById('streak-pill');
        if (!pill) return;
        pill.classList.remove('streak-burst');
        void pill.offsetWidth;
        pill.classList.add('streak-burst');
      }
    };

    /* =====================================================================
       5. ESTADO GLOBAL Y MOTOR DE SELECCIÓN DE PREGUNTAS
       ===================================================================== */
    const State = {
      saveData: Persistence.load(),
      session: {
        active: false,
        mode: null,          // 'VERB_TENSES' | 'VOCABULARY'
        roundMode: '10',     // '10' | 'infinite'
        roundLimit: 10,
        deck: [],            // Cola mezclada de preguntas no repetidas en el ciclo actual
        usedIdsInSession: new Set(),
        currentQuestion: null,
        currentOptionsOrder: [], // Mapea índice visual -> texto/índice original
        selectedOptionIndex: null,
        isChecked: false,
        questionIndex: 0,    // 0-based dentro de la partida
        scoreXP: 0,
        correctCount: 0,
        wrongCount: 0,
        streak: 0,
        bestStreak: 0
      }
    };

    const CONTENT_CORRECTIONS = [{"id": "vt-pap-2", "original": "didn\\'t study", "nuevo": "not studying", "motivo": "«didn't study» también es correcta."}, {"id": "vt-pp-2", "original": "finished", "nuevo": "have finished", "motivo": "«finished already» es válido en inglés americano."}, {"id": "vt-pac-1", "original": "studied", "nuevo": "were studying", "motivo": "«While I studied» también es aceptable."}, {"id": "vt-pac-2", "original": "watched", "nuevo": "was watching", "motivo": "«they watched» también es gramatical."}, {"id": "vt-bgt-1", "original": "went", "nuevo": "going to go", "motivo": "«went» era posible si el sábado ya había pasado."}, {"id": "vt-mv-1", "original": "used to", "nuevo": "musts", "motivo": "«You used to wear a helmet» es gramatical."}, {"id": "voc-ext-02", "original": "Cuando termina una tormenta…", "nuevo": "Cuando empieza una tormenta…", "motivo": "Al terminar la tormenta no corresponde desenchufar."}];

    const Progress = {
      level() { return Math.floor(State.saveData.totalXP / 100) + 1; },
      saveSession() {
        const s = State.session, total = s.correctCount + s.wrongCount;
        if (!total || s.saved) return;
        s.saved = true;
        const d = State.saveData;
        d.record = Math.max(d.record, s.scoreXP);
        d.history = [{ date: new Date().toLocaleDateString('es-AR'), mode: s.mode === 'VERB_TENSES' ? 'Tiempos verbales' : 'Vocabulario',
          correct: s.correctCount, total, xp: s.scoreXP }, ...d.history].slice(0, 20);
        Persistence.save(d);
      },
      render() {
        let box = document.getElementById('progress-panel');
        if (!box) {
          box = document.createElement('div');
          box.id = 'progress-panel';
          box.className = 'p-4 rounded-2xl border border-[var(--border-soft)] bg-[var(--bg-subtle)] text-sm font-bold';
          document.getElementById('view-menu').appendChild(box);
        }
        const d = State.saveData;
        const rows = Object.entries(d.categories).map(([name, c]) =>
          `<li class="flex justify-between gap-3"><span>${name}</span><span>${c.correct}/${c.answered} (${Math.round(c.correct / c.answered * 100)}%)</span></li>`).join('');
        const past = d.history.map(h => `<li class="flex justify-between gap-3"><span>${h.date} · ${h.mode}</span><span>${h.correct}/${h.total} · ${h.xp} XP</span></li>`).join('');
        box.innerHTML = `<p>Nivel ${this.level()} · ${d.totalXP % 100}/100 XP · Récord por sesión: ${d.record} XP</p>
          <progress class="w-full" max="100" value="${d.totalXP % 100}"></progress>
          <details class="mt-2"><summary class="cursor-pointer">Progreso por categoría</summary><ul>${rows || '<li>Responde una pregunta para verlo.</li>'}</ul></details>
          <details class="mt-2"><summary class="cursor-pointer">Historial</summary><ul>${past || '<li>Termina una sesión para verlo.</li>'}</ul></details>`;
      },
      toast(text) {
        const el = document.createElement('div');
        el.setAttribute('role', 'status');
        el.textContent = text;
        el.style.cssText = 'position:fixed;left:1rem;right:1rem;bottom:1rem;z-index:60;padding:12px;border-radius:12px;background:#1E293B;color:#fff;text-align:center';
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 4000);
      }
    };

    const QuestionEngine = {
      shuffle(array) {
        const copy = [...array];
        for (let i = copy.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [copy[i], copy[j]] = [copy[j], copy[i]];
        }
        return copy;
      },

      // Construye una nueva baraja mezclada y sin duplicados internos
      buildDeckForMode(mode) {
        const selectedCat = State.session.selectedCategory || State.saveData.selectedCategory || 'ALL';
        let pool = QUESTION_BANK.filter(q => q.mode === mode);
        if (selectedCat && selectedCat !== 'ALL') {
          const filtered = pool.filter(q => q.category === selectedCat);
          if (filtered.length > 0) {
            pool = filtered;
          }
        }
        // Asegurar que cada pregunta tenga opciones únicas sin repetirse
        const sanitized = pool.map(q => {
          const uniqueOptions = Array.from(new Set(q.options));
          const correctText = q.options[q.correctIndex];
          const shuffledTexts = this.shuffle(uniqueOptions);
          const wrong = {};
          shuffledTexts.forEach((text, i) => {
            const original = q.wrongExplanations && q.wrongExplanations[q.options.indexOf(text)];
            if (original) wrong[i] = original;
          });
          const newCorrectIndex = shuffledTexts.indexOf(correctText);
          return {
            ...q,
            options: shuffledTexts,
            correctIndex: newCorrectIndex,
            wrongExplanations: wrong
          };
        });
        return this.shuffle(sanitized);
      },

      drawNextQuestion() {
        const s = State.session;
        if (!s.deck || s.deck.length === 0) {
          // Si se agota el banco (en modo infinito o ronda larga), remezcla automáticamente
          s.deck = this.buildDeckForMode(s.mode);
        }

        // Preferir preguntas que aún no hayan salido en la sesión si quedan disponibles
        let candidateIdx = s.deck.findIndex(q => !s.usedIdsInSession.has(q.id));
        if (candidateIdx === -1) {
          // Todas las del modo ya se usaron: reiniciar registro de usadas y tomar del mazo recién mezclado
          s.usedIdsInSession.clear();
          s.deck = this.buildDeckForMode(s.mode);
          candidateIdx = s.deck.findIndex(q => q.id !== s.currentQuestion?.id);
          if (candidateIdx < 0) candidateIdx = 0;
        }

        const [question] = s.deck.splice(candidateIdx, 1);
        s.usedIdsInSession.add(question.id);
        s.currentQuestion = question;
        s.selectedOptionIndex = null;
        s.isChecked = false;
        return question;
      }
    };

    /* =====================================================================
       6. SISTEMA DE PUNTUACIÓN Y FLUJO DE PARTIDA
       ===================================================================== */
    const Game = {
      XP_PER_CORRECT: 10,

      setRoundMode(modeType) {
        AudioFX.playSelect();
        State.session.roundMode = modeType;
        State.saveData.roundMode = modeType;
        Persistence.save(State.saveData);
        UI.updateRoundModeButtons();
      },

      setCategoryFilter(catValue) {
        AudioFX.playSelect();
        const normalized = catValue || 'ALL';
        State.session.selectedCategory = normalized;
        State.saveData.selectedCategory = normalized;
        Persistence.save(State.saveData);
      },

      startMode(mode) {
        Progress.saveSession();
        AudioFX.playContinue();
        const roundMode = State.session.roundMode || State.saveData.roundMode || '10';
        const selectedCategory = State.session.selectedCategory || State.saveData.selectedCategory || 'ALL';

        // Si la categoría seleccionada no pertenece al modo elegido, volver a 'ALL'
        const validCategories = new Set(QUESTION_BANK.filter(q => q.mode === mode).map(q => q.category));
        const effectiveCategory = validCategories.has(selectedCategory) ? selectedCategory : 'ALL';
        State.session.selectedCategory = effectiveCategory;

        State.session = {
          active: true,
          mode,
          roundMode,
          selectedCategory: effectiveCategory,
          roundLimit: roundMode === '10' ? 10 : Infinity,
          deck: QuestionEngine.buildDeckForMode(mode),
          usedIdsInSession: new Set(),
          currentQuestion: null,
          selectedOptionIndex: null,
          isChecked: false,
          questionIndex: 0,
          scoreXP: 0,
          correctCount: 0,
          wrongCount: 0,
          streak: 0,
          bestStreak: 0
        };

        State.saveData.gamesPlayed += 1;
        Persistence.save(State.saveData);

        QuestionEngine.drawNextQuestion();
        UI.showView('game');
        UI.renderQuestion();
        UI.updateHUD();
      },

      selectOption(optionIdx) {
        const s = State.session;
        if (!s.active || s.isChecked || !s.currentQuestion?.options[optionIdx]) return;
        AudioFX.playSelect();
        s.selectedOptionIndex = optionIdx;
        UI.renderOptionSelection();
      },

      checkAnswer() {
        const s = State.session;
        const q = s.currentQuestion;
        if (!s.active || s.isChecked || s.selectedOptionIndex === null || !q) return;

        AudioFX.playCheck();
        s.isChecked = true;

        const isCorrect = s.selectedOptionIndex === q.correctIndex;
        State.saveData.totalAnswered += 1;

        const xpBadge = document.getElementById('xp-pill');
        const key = `${q.mode === 'VERB_TENSES' ? 'Tiempos' : 'Vocabulario'} · ${q.category}`;
        const cat = State.saveData.categories[key] ||= { answered: 0, correct: 0 };
        cat.answered += 1;
        if (isCorrect) cat.correct += 1;
        const oldLevel = Progress.level();

        if (isCorrect) {
          s.correctCount += 1;
          s.streak += 1;
          if (s.streak > s.bestStreak) s.bestStreak = s.streak;

          s.scoreXP += this.XP_PER_CORRECT;
          State.saveData.totalXP += this.XP_PER_CORRECT;
          State.saveData.totalCorrect += 1;
          if (s.streak > State.saveData.bestStreak) {
            State.saveData.bestStreak = s.streak;
          }

          setTimeout(() => AudioFX.playCorrect(), 90);
          setTimeout(() => AudioFX.playXP(), 260);
          FX.spawnXPFloat(this.XP_PER_CORRECT, xpBadge);
          FX.spawnConfetti(18, window.innerWidth * 0.5, window.innerHeight * 0.55);

          if (s.streak > 0 && s.streak % 3 === 0) {
            setTimeout(() => AudioFX.playStreak(), 420);
            FX.pulseStreak();
            FX.spawnConfetti(28, window.innerWidth * 0.5, window.innerHeight * 0.35);
          }
        } else {
          s.wrongCount += 1;
          s.streak = 0;
          setTimeout(() => AudioFX.playWrong(), 90);
        }

        if (Progress.level() > oldLevel) setTimeout(() => {
          AudioFX.playLevelUp(); FX.spawnConfetti(36);
          setTimeout(() => AudioFX.playReward(), 500);
        }, 600);
        Persistence.save(State.saveData);
        UI.renderFeedback(isCorrect, q);
        UI.updateHUD();
      },

      nextQuestion() {
        const s = State.session;
        if (!s.active || !s.isChecked) return;
        AudioFX.playContinue();

        s.questionIndex += 1;

        // Verificar si terminó ronda de 10 preguntas
        if (s.roundMode === '10' && s.questionIndex >= s.roundLimit) {
          this.finishRound();
          return;
        }

        QuestionEngine.drawNextQuestion();
        UI.renderQuestion();
        UI.updateHUD();
      },

      finishRound() {
        Progress.saveSession();
        State.session.active = false;
        setTimeout(() => AudioFX.playVictory(), 120);
        FX.spawnConfetti(42, window.innerWidth * 0.5, window.innerHeight * 0.35);
        UI.showView('results');
        UI.renderResults();
        UI.updateHUD();
      },

      replaySameMode() {
        const currentMode = State.session.mode || 'VERB_TENSES';
        this.startMode(currentMode);
      },

      switchMode() {
        AudioFX.playSelect();
        const nextMode = State.session.mode === 'VERB_TENSES' ? 'VOCABULARY' : 'VERB_TENSES';
        this.startMode(nextMode);
      }
    };

    /* =====================================================================
       7. RENDERIZADO DE INTERFAZ Y TEMA (CLARO / OSCURO)
       ===================================================================== */
    const UI = {
      applyTheme(theme) {
        const root = document.documentElement;
        const icon = document.getElementById('header-theme-icon');
        if (theme === 'dark') {
          root.classList.add('dark');
          root.classList.remove('light');
          if (icon) icon.textContent = '☀️';
        } else {
          root.classList.add('light');
          root.classList.remove('dark');
          if (icon) icon.textContent = '🌙';
        }
        State.saveData.theme = theme;
        Persistence.save(State.saveData);
      },

      toggleTheme() {
        AudioFX.playSelect();
        const next = State.saveData.theme === 'dark' ? 'light' : 'dark';
        this.applyTheme(next);
      },

      showView(viewName) {
        const menuEl = document.getElementById('view-menu');
        const gameEl = document.getElementById('view-game');
        const resEl = document.getElementById('view-results');

        const brandEl = document.getElementById('header-brand');
        const exitBtn = document.getElementById('btn-exit-game');
        const progEl = document.getElementById('header-game-progress');

        menuEl.classList.add('hidden');
        gameEl.classList.add('hidden');
        resEl.classList.add('hidden');

        if (viewName === 'menu') {
          menuEl.classList.remove('hidden');
          brandEl.classList.remove('hidden');
          exitBtn.classList.add('hidden');
          progEl.classList.add('hidden');
          this.populateCategoryFilter();
          this.renderMenuStats();
          Progress.render();
          this.updateRoundModeButtons();
        } else if (viewName === 'game') {
          gameEl.classList.remove('hidden');
          menuEl.classList.add('hidden');
          brandEl.classList.add('hidden');
          exitBtn.classList.remove('hidden');
          progEl.classList.remove('hidden');
        } else if (viewName === 'results') {
          resEl.classList.remove('hidden');
          menuEl.classList.add('hidden');
          brandEl.classList.remove('hidden');
          exitBtn.classList.add('hidden');
          progEl.classList.add('hidden');
        }
      },

      goToMenu() {
        Progress.saveSession();
        AudioFX.playSelect();
        State.session.active = false;
        this.showView('menu');
        this.updateHUD();
      },

      populateCategoryFilter() {
        const select = document.getElementById('category-filter-select');
        if (!select) return;

        const vtCats = Array.from(new Set(QUESTION_BANK.filter(q => q.mode === 'VERB_TENSES').map(q => q.category)));
        const vocCats = Array.from(new Set(QUESTION_BANK.filter(q => q.mode === 'VOCABULARY').map(q => q.category)));
        const savedCat = State.saveData.selectedCategory || 'ALL';

        select.innerHTML = `<option value="ALL">Todas las categorías del modo</option>`;

        const grpVT = document.createElement('optgroup');
        grpVT.label = 'Verb Tenses';
        vtCats.forEach(c => {
          const opt = document.createElement('option');
          opt.value = c;
          opt.textContent = `⏱️ ${c}`;
          grpVT.appendChild(opt);
        });

        const grpVoc = document.createElement('optgroup');
        grpVoc.label = 'Vocabulary';
        vocCats.forEach(c => {
          const opt = document.createElement('option');
          opt.value = c;
          opt.textContent = `📚 ${c}`;
          grpVoc.appendChild(opt);
        });

        select.appendChild(grpVT);
        select.appendChild(grpVoc);
        select.value = Array.from(select.options).some(o => o.value === savedCat) ? savedCat : 'ALL';
      },

      resetProgress() {
        if (Date.now() - (this.resetAsked || 0) > 4000) {
          this.resetAsked = Date.now();
          Progress.toast('Pulsa otra vez para borrar todas las estadísticas.');
          return;
        }
        AudioFX.playWrong();
        const currentTheme = State.saveData.theme;
        const currentAudio = { ...State.saveData.audio };
        const currentRoundMode = State.saveData.roundMode;

        State.saveData = {
          ...structuredClone(DEFAULT_SAVE),
          theme: currentTheme,
          audio: currentAudio,
          roundMode: currentRoundMode
        };
        Persistence.save(State.saveData);
        this.renderMenuStats();
        Progress.render();
        this.updateHUD();
      },

      updateRoundModeButtons() {
        const current = State.session.roundMode || State.saveData.roundMode || '10';
        const btn10 = document.getElementById('mode-len-10');
        const btnInf = document.getElementById('mode-len-infinite');
        if (!btn10 || !btnInf) return;

        if (current === '10') {
          btn10.className = 'btn-3d btn-green px-3.5 py-1.5 text-xs sm:text-sm';
          btnInf.className = 'btn-3d btn-neutral px-3.5 py-1.5 text-xs sm:text-sm';
        } else {
          btn10.className = 'btn-3d btn-neutral px-3.5 py-1.5 text-xs sm:text-sm';
          btnInf.className = 'btn-3d btn-purple px-3.5 py-1.5 text-xs sm:text-sm';
        }
      },

      updateHUD() {
        const s = State.session;
        const hudStreak = document.getElementById('hud-streak');
        const hudXP = document.getElementById('hud-xp');
        const barFill = document.getElementById('progress-bar-fill');
        const progText = document.getElementById('progress-counter-text');

        if (hudStreak) {
          hudStreak.textContent = s.active ? s.streak : State.saveData.bestStreak;
        }
        if (hudXP) {
          hudXP.textContent = State.saveData.totalXP;
        }

        if (s.active && barFill && progText) {
          const currentNum = s.questionIndex + 1;
          if (s.roundMode === '10') {
            const pct = Math.round(((s.questionIndex + (s.isChecked ? 1 : 0)) / 10) * 100);
            barFill.style.width = `${Math.min(100, pct)}%`;
            progText.textContent = `${currentNum}/10`;
          } else {
            // Modo infinito: barra dinámica cíclica
            const cyclePct = ((currentNum - 1) % 10 + (s.isChecked ? 1 : 0)) * 10;
            barFill.style.width = `${Math.max(10, cyclePct)}%`;
            progText.textContent = `#${currentNum} ♾️`;
          }
        }
      },

      renderMenuStats() {
        const d = State.saveData;
        const acc = d.totalAnswered > 0 ? Math.round((d.totalCorrect / d.totalAnswered) * 100) : 0;

        document.getElementById('stat-total-xp').textContent = d.totalXP;
        document.getElementById('stat-best-streak').textContent = d.bestStreak;
        document.getElementById('stat-accuracy').textContent = `${acc}%`;
        document.getElementById('stat-games-answered').textContent = `${d.gamesPlayed} / ${d.totalAnswered}`;
      },

      renderQuestion() {
        const s = State.session;
        const q = s.currentQuestion;
        if (!q) return;

        const stage = document.getElementById('question-stage');
        stage.classList.remove('animate-question-enter');
        void stage.offsetWidth;
        stage.classList.add('animate-question-enter');

        // Badges de cabecera de pregunta
        const modeBadge = document.getElementById('q-mode-badge');
        if (q.mode === 'VERB_TENSES') {
          modeBadge.textContent = 'VERB TENSES';
          modeBadge.className = 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-quest-blue/15 text-quest-blue';
        } else {
          modeBadge.textContent = 'VOCABULARY';
          modeBadge.className = 'px-3 py-1 rounded-full text-xs font-black uppercase tracking-wider bg-quest-purple/15 text-quest-purpleDark dark:text-quest-purple';
        }

        document.getElementById('q-category-badge').textContent = q.category;
        document.getElementById('q-difficulty-badge').textContent = q.difficulty;
        document.getElementById('q-number-label').textContent = `Pregunta ${s.questionIndex + 1}`;
        document.getElementById('q-session-score').textContent = `${s.scoreXP} XP`;

        // Banner visual opcional para vocabulario con emoji/palabra
        const visualBanner = document.getElementById('q-visual-banner');
        if (q.mode === 'VOCABULARY' && q.targetWord && !/^voc-(ext-|vf-1$|vf-9$)/.test(q.id)) {
          visualBanner.classList.remove('hidden');
          document.getElementById('q-emoji').textContent = q.emoji || '📘';
          document.getElementById('q-target-word').textContent = q.targetWord;
        } else {
          visualBanner.classList.add('hidden');
        }

        // Enunciado
        document.getElementById('q-prompt').textContent = q.prompt;

        // Opciones (4 botones)
        const grid = document.getElementById('q-options-grid');
        grid.innerHTML = '';
        const letters = ['A', 'B', 'C', 'D'];

        q.options.forEach((optText, idx) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.id = `option-btn-${idx}`;
          btn.className = 'option-card p-4 sm:p-4.5 flex items-center gap-3.5 text-left w-full cursor-pointer';
          btn.setAttribute('role', 'radio');
          btn.setAttribute('aria-checked', 'false');
          btn.onclick = () => Game.selectOption(idx);

          btn.innerHTML = `
            <span class="w-8 h-8 rounded-xl bg-[var(--bg-subtle)] border border-[var(--border-soft)] flex items-center justify-center font-black text-sm shrink-0">
              ${letters[idx]}
            </span>
            <span class="font-bold text-base sm:text-lg leading-snug text-[var(--text-main)]">${optText}</span>
          `;
          grid.appendChild(btn);
        });

        // Resetear botones de acción y feedback
        const btnCheck = document.getElementById('btn-check-answer');
        const btnContinue = document.getElementById('btn-continue-next');
        const hint = document.getElementById('selection-hint');
        const feedback = document.getElementById('feedback-panel');

        btnCheck.classList.remove('hidden');
        btnCheck.disabled = true;
        btnContinue.classList.add('hidden');
        hint.classList.remove('hidden');
        hint.textContent = 'Selecciona una de las 4 opciones para continuar.';
        feedback.classList.add('hidden');
      },

      renderOptionSelection() {
        const s = State.session;
        const q = s.currentQuestion;
        if (!q) return;

        q.options.forEach((_, idx) => {
          const btn = document.getElementById(`option-btn-${idx}`);
          if (!btn) return;
          const isSelected = idx === s.selectedOptionIndex;
          btn.classList.toggle('selected', isSelected);
          btn.setAttribute('aria-checked', String(isSelected));
        });

        const btnCheck = document.getElementById('btn-check-answer');
        const hint = document.getElementById('selection-hint');
        btnCheck.disabled = s.selectedOptionIndex === null;
        if (s.selectedOptionIndex !== null) {
          hint.textContent = '¡Listo! Presiona COMPROBAR para revisar tu respuesta.';
        }
      },

      renderFeedback(isCorrect, q) {
        const s = State.session;
        const selectedIdx = s.selectedOptionIndex;

        // Bloquear opciones y resaltar correcta / incorrecta
        q.options.forEach((_, idx) => {
          const btn = document.getElementById(`option-btn-${idx}`);
          if (!btn) return;
          btn.disabled = true;
          btn.classList.remove('selected');

          if (idx === q.correctIndex) {
            btn.classList.add('correct-state');
          } else if (idx === selectedIdx && !isCorrect) {
            btn.classList.add('wrong-state');
          }
        });

        // Reemplazar COMPROBAR por CONTINUAR
        document.getElementById('btn-check-answer').classList.add('hidden');
        document.getElementById('selection-hint').classList.add('hidden');
        const btnContinue = document.getElementById('btn-continue-next');
        btnContinue.classList.remove('hidden');
        btnContinue.focus();

        // Construir explicación detallada
        const panel = document.getElementById('feedback-panel');
        const icon = document.getElementById('feedback-icon');
        const title = document.getElementById('feedback-title');
        const xpBadge = document.getElementById('feedback-xp-badge');
        const expText = document.getElementById('feedback-explanation');

        panel.classList.remove('hidden');

        if (isCorrect) {
          panel.className = 'mt-6 p-4 sm:p-5 rounded-2xl border-2 bg-quest-green/12 border-quest-green text-[var(--text-main)] animate-question-enter';
          icon.className = 'w-11 h-11 rounded-2xl bg-quest-green text-white flex items-center justify-center text-2xl font-black shrink-0 shadow-[0_3px_0_#46A302]';
          icon.textContent = '✓';
          title.textContent = s.streak >= 3 ? `¡Increíble! Racha de ${s.streak} 🔥` : '¡Muy bien! Respuesta correcta';
          title.className = 'font-display text-lg sm:text-xl font-bold text-quest-greenDark dark:text-quest-green';
          xpBadge.textContent = `+${Game.XP_PER_CORRECT} XP`;
          xpBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-quest-green text-white';
          expText.textContent = q.explanation;
        } else {
          panel.className = 'mt-6 p-4 sm:p-5 rounded-2xl border-2 bg-quest-red/12 border-quest-red text-[var(--text-main)] animate-question-enter';
          icon.className = 'w-11 h-11 rounded-2xl bg-quest-red text-white flex items-center justify-center text-2xl font-black shrink-0 shadow-[0_3px_0_#C92A2A]';
          icon.textContent = '✕';
          title.textContent = 'No exactamente... ¡Vamos a revisarlo!';
          title.className = 'font-display text-lg sm:text-xl font-bold text-quest-red';
          xpBadge.textContent = '+0 XP';
          xpBadge.className = 'px-2.5 py-0.5 rounded-full text-xs font-black bg-quest-red/20 text-quest-red';

          const specificWrong = q.wrongExplanations && q.wrongExplanations[selectedIdx]
            ? `Tu opción "${q.options[selectedIdx]}": ${q.wrongExplanations[selectedIdx]} `
            : `Elegiste "${q.options[selectedIdx]}", pero la respuesta correcta es "${q.options[q.correctIndex]}". `;
          expText.textContent = `${specificWrong}${q.explanation}`;
        }
      },

      renderResults() {
        const s = State.session;
        const total = s.correctCount + s.wrongCount;
        const acc = total > 0 ? Math.round((s.correctCount / total) * 100) : 0;

        document.getElementById('res-xp').textContent = `+${s.scoreXP} XP`;
        document.getElementById('res-correct').textContent = s.correctCount;
        document.getElementById('res-wrong').textContent = s.wrongCount;
        document.getElementById('res-accuracy').textContent = `${acc}%`;
        document.getElementById('res-streak').textContent = `🔥 ${s.bestStreak}`;

        let msg = '¡Lumo está orgulloso de tu esfuerzo! Cada pregunta te acerca a dominar el inglés.';
        if (acc >= 90) {
          msg = '¡Eres un genio del idioma! Lumo te da una ovación de pie por tu precisión sobresaliente.';
        } else if (acc >= 70) {
          msg = '¡Gran desempeño! Vas por un camino excelente; sigue practicando para alcanzar el 100%.';
        } else if (acc >= 40) {
          msg = '¡Buen intento! Leer las explicaciones de cada error te ayudará a subir rápido.';
        }
        document.getElementById('results-lumo-message').textContent = msg;
      }
    };

    /* Efectos visuales extra: no bloquean clics y respetan "reducir movimiento" */
    const Sparkle = {
      animate(el, frames, options) {
        if (el && !FX.prefersReducedMotion()) el.animate(frames, options);
      },
      temp(css, text, frames, ms) {
        if (FX.prefersReducedMotion()) return;
        const el = document.createElement('div');
        el.setAttribute('aria-hidden', 'true');
        el.style.cssText = 'position:fixed;pointer-events:none;z-index:55;' + css;
        el.textContent = text;
        document.body.appendChild(el);
        el.animate(frames, { duration: ms, easing: 'ease-out', fill: 'both' }).onfinish = () => el.remove();
      },
      burst(x, y, icons, count) {
        for (let i = 0; i < count; i++) {
          const a = Math.PI * 2 * i / count, r = 70 + Math.random() * 90;
          this.temp(`left:${x}px;top:${y}px;font-size:${18 + Math.random() * 16}px`, icons[i % icons.length], [
            { transform: 'translate(-50%,-50%) scale(.3)', opacity: 1 },
            { transform: `translate(${Math.cos(a) * r}px,${Math.sin(a) * r}px) scale(1.2) rotate(180deg)`, opacity: 0 }], 900);
        }
      },
      flash(color) {
        this.temp(`inset:0;box-shadow:inset 0 0 90px 25px ${color}`, '', [{ opacity: 0 }, { opacity: .8 }, { opacity: 0 }], 650);
      },
      banner(text) {
        this.temp('left:50%;top:22%;white-space:nowrap;padding:12px 24px;border-radius:999px;background:#FFC800;color:#3b2f00;font:800 1.3rem Fredoka,sans-serif;box-shadow:0 5px 0 #D9A700', text, [
          { transform: 'translateX(-50%) scale(.3)', opacity: 0 },
          { transform: 'translateX(-50%) scale(1.1)', opacity: 1, offset: .2 },
          { transform: 'translateX(-50%) scale(1)', opacity: 1, offset: .8 },
          { transform: 'translate(-50%,-30px)', opacity: 0 }], 1700);
      }
    };

    const wrap = (obj, name, after) => {
      const original = obj[name];
      obj[name] = function (...args) {
        const result = original.apply(this, args);
        after(...args);
        return result;
      };
    };

    wrap(UI, 'renderQuestion', () => document.querySelectorAll('#q-options-grid button').forEach((b, i) =>
      Sparkle.animate(b, [{ transform: 'scale(.85)', opacity: .3 }, { transform: 'scale(1)', opacity: 1 }],
        { duration: 220, delay: i * 35, easing: 'cubic-bezier(.3,1.6,.5,1)' })));

    wrap(Game, 'selectOption', i => Sparkle.animate(document.getElementById(`option-btn-${i}`),
      [{ transform: 'scale(1)' }, { transform: 'scale(1.05)' }, { transform: 'scale(1)' }], { duration: 220 }));

    wrap(UI, 'renderFeedback', (ok, q) => {
      Sparkle.flash(ok ? '#58CC02' : '#FF4B4B');
      const box = document.getElementById(`option-btn-${q.correctIndex}`)?.getBoundingClientRect();
      if (ok && box) Sparkle.burst(box.left + box.width / 2, box.top + box.height / 2, ['⭐', '✨', '💚'], 12);
      if (ok && State.session.streak % 3 === 0) Sparkle.banner(`🔥 ¡Racha de ${State.session.streak}!`);
      Sparkle.animate(document.getElementById('hud-xp'), [{ transform: 'scale(1)' }, { transform: `scale(${ok ? 1.6 : 1})` }, { transform: 'scale(1)' }], { duration: 450 });
    });

    wrap(AudioFX, 'playLevelUp', () => Sparkle.banner(`🏆 ¡Nivel ${Progress.level()}!`));

    wrap(Game, 'finishRound', () => [0, 350, 700].forEach((wait, i) => setTimeout(() =>
      Sparkle.burst(window.innerWidth * [.25, .75, .5][i], window.innerHeight * .3, ['🎉', '⭐', '✨', '🎊'], 16), wait)));

    /* =====================================================================
       8. INICIALIZACIÓN DE LA APLICACIÓN
       ===================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      UI.applyTheme(State.saveData.theme || 'light');
      AudioFX.initSettings(State.saveData.audio);
      State.session.roundMode = State.saveData.roundMode || '10';

      document.getElementById('btn-toggle-theme')?.addEventListener('click', () => UI.toggleTheme());
      document.getElementById('btn-open-audio')?.addEventListener('click', () => AudioFX.openModal());
      document.getElementById('btn-exit-game')?.addEventListener('click', () => UI.goToMenu());

      // Cerrar modal de audio al hacer clic en el fondo oscuro
      document.getElementById('audio-modal')?.addEventListener('click', (e) => {
        if (e.target.id === 'audio-modal') {
          AudioFX.closeModal();
        }
      });

      UI.showView('menu');
      UI.updateHUD();

      // Atajos de teclado cómodos para PC sin interferir en selects ni modales
      window.addEventListener('keydown', (e) => {
        if (e.repeat || e.ctrlKey || e.metaKey || e.altKey) return;
        const audioModalOpen = !document.getElementById('audio-modal')?.classList.contains('hidden');
        if (audioModalOpen) {
          if (e.key === 'Escape') AudioFX.closeModal();
          return;
        }
        if (!State.session.active) return;

        const keyMap = { '1': 0, '2': 1, '3': 2, '4': 3, 'a': 0, 'b': 1, 'c': 2, 'd': 3 };
        const lower = e.key.toLowerCase();

        if (!State.session.isChecked && Object.prototype.hasOwnProperty.call(keyMap, lower)) {
          e.preventDefault();
          Game.selectOption(keyMap[lower]);
        } else if (e.key === 'Enter') {
          if (!State.session.isChecked && State.session.selectedOptionIndex !== null) {
            e.preventDefault();
            Game.checkAnswer();
          } else if (State.session.isChecked) {
            e.preventDefault();
            Game.nextQuestion();
          }
        }
      });
    });
  </script>
</body>
</html>
