[losyash_characters_video (5).html](https://github.com/user-attachments/files/36499838/losyash_characters_video.5.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ваш Лосяш — Чат и Инструменты</title>
<style>
  :root {
    --bg: #f6f7f9;
    --card: #ffffff;
    --text: #1b1f24;
    --sub: #6c7582;
    --accent: #ff0000;
    --yellow: #ffcc00;
    --border: #e5e8ec;
    --rad: 16px;
  }
  body.dark {
    --bg: #12151b;
    --card: #1c2029;
    --text: #eef2f7;
    --sub: #9aa4b2;
    --border: #2b3240;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
  body { background: var(--bg); color: var(--text); min-height: 100vh; display: flex; flex-direction: column; }

  /* Top Navigation Bar */
  .topbar {
    background: var(--card);
    border-bottom: 1px solid var(--border);
    padding: 12px 20px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    position: sticky;
    top: 0;
    z-index: 50;
  }
  .brand { display: flex; align-items: center; gap: 10px; font-weight: 900; font-size: 20px; }
  .brand span { color: var(--accent); }
  .logo-badge {
    width: 36px; height: 36px; border-radius: 50%; background: #000;
    display: inline-flex; align-items: center; justify-content: center; overflow: hidden;
  }

  /* Main Mode Switcher (Чат / Инструменты) */
  .mode-switch {
    display: inline-flex;
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 24px;
    padding: 4px;
    gap: 4px;
  }
  .mode-btn {
    border: none;
    background: transparent;
    color: var(--text);
    padding: 8px 20px;
    border-radius: 20px;
    font-weight: 800;
    font-size: 14px;
    cursor: pointer;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    transition: all 0.15s;
  }
  .mode-btn.active {
    background: var(--accent);
    color: #fff;
    box-shadow: 0 2px 8px rgba(255, 0, 0, 0.25);
  }
  .mode-btn.tools-active {
    background: var(--yellow);
    color: #111;
    box-shadow: 0 2px 8px rgba(255, 204, 0, 0.35);
  }

  .top-actions { display: flex; align-items: center; gap: 8px; }
  .btn-back {
    background: var(--bg);
    border: 1px solid var(--border);
    color: var(--text);
    padding: 8px 14px;
    border-radius: 18px;
    font-size: 13px;
    font-weight: 700;
    text-decoration: none;
    cursor: pointer;
  }
  .btn-back:hover { border-color: var(--accent); }

  /* Containers */
  .container { max-width: 1040px; width: 100%; margin: 18px auto; padding: 0 16px; flex: 1; }
  .view-section { display: none; }
  .view-section.active { display: block; }

  /* Chat View */
  .chat-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--rad);
    overflow: hidden;
    display: flex;
    flex-direction: column;
    height: calc(100vh - 115px);
    min-height: 460px;
  }
  .chat-header {
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 8px;
  }
  .char-pill {
    display: inline-flex; align-items: center; gap: 8px;
    background: var(--bg); border: 1px solid var(--border);
    padding: 6px 12px; border-radius: 20px; font-weight: 700; font-size: 13px;
  }
  .chat-messages {
    flex: 1;
    padding: 16px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
  .msg {
    max-width: 78%;
    padding: 12px 16px;
    border-radius: 16px;
    font-size: 14px;
    line-height: 1.45;
  }
  .msg.bot {
    background: var(--bg);
    border: 1px solid var(--border);
    align-self: flex-start;
    border-bottom-left-radius: 4px;
  }
  .msg.user {
    background: var(--accent);
    color: #fff;
    align-self: flex-end;
    border-bottom-right-radius: 4px;
  }
  .msg-sender { font-size: 11px; font-weight: 800; opacity: 0.75; margin-bottom: 4px; }
  .chat-input-row {
    padding: 12px;
    border-top: 1px solid var(--border);
    display: flex;
    gap: 8px;
  }
  .chat-input-row input {
    flex: 1;
    padding: 12px 16px;
    border-radius: 20px;
    border: 1px solid var(--border);
    background: var(--bg);
    color: var(--text);
    font-size: 14px;
    outline: none;
  }
  .btn-primary {
    background: var(--accent);
    color: #fff;
    border: none;
    padding: 10px 20px;
    border-radius: 20px;
    font-weight: 800;
    font-size: 14px;
    cursor: pointer;
  }
  .btn-yellow {
    background: var(--yellow);
    color: #111;
    border: none;
    padding: 10px 18px;
    border-radius: 18px;
    font-weight: 800;
    font-size: 13px;
    cursor: pointer;
  }

  /* Tools Menu Layout (Rich Tool Hub) */
  .tools-hub-header {
    margin-bottom: 16px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
  }
  .tools-hub-header h2 { font-size: 22px; font-weight: 900; }
  .tools-grid-menu {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(185px, 1fr));
    gap: 12px;
    margin-bottom: 20px;
  }
  .tool-tile {
    background: var(--card);
    border: 2px solid var(--border);
    border-radius: var(--rad);
    padding: 16px;
    cursor: pointer;
    text-align: left;
    transition: transform 0.12s, border-color 0.15s, box-shadow 0.15s;
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .tool-tile:hover {
    transform: translateY(-2px);
    border-color: var(--yellow);
    box-shadow: 0 6px 18px rgba(0,0,0,0.06);
  }
  .tool-tile.selected {
    border-color: var(--accent);
    background: linear-gradient(180deg, rgba(255,0,0,0.04) 0%, var(--card) 100%);
  }
  .tool-tile-icon {
    width: 42px; height: 42px; border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 22px; margin-bottom: 4px;
  }
  .tool-tile-title { font-weight: 800; font-size: 15px; color: var(--text); }
  .tool-tile-desc { font-size: 12px; color: var(--sub); line-height: 1.35; }

  /* Tool Workspace Panel */
  .tool-workspace {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--rad);
    padding: 20px;
  }
  .tool-pane { display: none; }
  .tool-pane.active { display: block; }
  .pane-title { font-size: 18px; font-weight: 900; margin-bottom: 14px; display: flex; align-items: center; gap: 8px; }

  .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(210px, 1fr)); gap: 12px; margin-bottom: 14px; }
  .field label { display: block; font-size: 12px; font-weight: 700; color: var(--sub); margin-bottom: 5px; }
  .field input, .field select, .field textarea {
    width: 100%; padding: 10px 12px; border-radius: 12px;
    border: 1px solid var(--border); background: var(--bg); color: var(--text); font-size: 14px;
  }
  .field textarea { resize: vertical; min-height: 76px; }

  /* Characters Grid */
  .chars-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 10px; margin-bottom: 16px; }
  .char-box {
    border: 1px solid var(--border); border-radius: 14px; padding: 12px; background: var(--bg);
    display: flex; flex-direction: column; gap: 6px;
  }
  .char-box-top { display: flex; align-items: center; gap: 8px; }
  .char-ava { width: 34px; height: 34px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 18px; color: #fff; font-weight: 800; }
  .char-slogan { font-size: 11px; color: var(--sub); font-weight: 600; }

  /* Canvas & Preview */
  .preview-box {
    margin-top: 14px;
    background: var(--bg);
    border: 1px dashed var(--border);
    border-radius: 14px;
    padding: 14px;
    text-align: center;
  }
  canvas { max-width: 100%; border-radius: 12px; background: #111; }
  .controls-bar { display: flex; gap: 8px; justify-content: center; flex-wrap: wrap; margin-top: 10px; }
</style>
</head>
<body>

<header class="topbar">
  <div class="brand">
    <div class="logo-badge">
      <svg viewBox="0 0 100 100" width="36" height="36">
        <rect width="100" height="100" fill="#000"/>
        <circle cx="50" cy="50" r="44" fill="#ff0000"/>
        <circle cx="50" cy="60" r="23" fill="#fff"/>
        <path d="M42 42 C38 35,34 36,30 33 C25 29,25 20,30 18 C34 17,36 22,36 26 C37 22,40 20,43 22 C45 24,44 28,43 30 C45 28,48 29,48 33 C48 37,46 40,45 42 Z" fill="#fff"/>
        <path d="M58 42 C62 35,66 36,70 33 C75 29,75 20,70 18 C66 17,64 22,64 26 C63 22,60 20,57 22 C55 24,56 28,57 30 C55 28,52 29,52 33 C52 37,54 40,55 42 Z" fill="#fff"/>
      </svg>
    </div>
    <div>Ваш <span>Лосяш</span></div>
  </div>

  <!-- Переключатель Чат / Инструменты -->
  <div class="mode-switch" role="tablist">
    <button class="mode-btn active" id="modeChatBtn" onclick="switchMainMode('chat')">💬 Чат</button>
    <button class="mode-btn" id="modeToolsBtn" onclick="switchMainMode('tools')">🧰 Инструменты</button>
  </div>

  <div class="top-actions">
    <button class="btn-back" onclick="toggleTheme()" title="Сменить тему">🌓</button>
    <a class="btn-back" href="index.html">← В Лосяндекс</a>
  </div>
</header>

<main class="container">
  <!-- РЕЖИМ 1: ЧАТ -->
  <section id="chatView" class="view-section active">
    <div class="chat-card">
      <div class="chat-header">
        <div class="char-pill" id="activeCharBanner">🦌 Лосяш • Феноменально!</div>
        <div style="display:flex; gap:6px; flex-wrap:wrap;">
          <button class="btn-back" onclick="switchMainMode('tools'); openTool('characters');">🎭 Сменить персонажа</button>
          <button class="btn-back" onclick="clearChat()">🗑️ Очистить</button>
        </div>
      </div>
      <div class="chat-messages" id="chatMessages"></div>
      <div class="chat-input-row">
        <input type="text" id="chatInput" placeholder="Спросите что-нибудь у Лосяша или выбранного героя..." onkeydown="if(event.key==='Enter') sendChat()">
        <button class="btn-primary" onclick="sendChat()">Отправить</button>
      </div>
    </div>
  </section>

  <!-- РЕЖИМ 2: МЕНЮ ИНСТРУМЕНТОВ -->
  <section id="toolsView" class="view-section">
    <div class="tools-hub-header">
      <h2>🧰 Меню инструментов Лосяндекса</h2>
      <span style="font-size:13px; color:var(--sub);">Выберите нужный инструмент ниже</span>
    </div>

    <!-- Карточки-плитки меню инструментов -->
    <div class="tools-grid-menu">
      <button class="tool-tile selected" id="tile-characters" onclick="openTool('characters')">
        <div class="tool-tile-icon" style="background:#ffe8e8;">🎭</div>
        <div class="tool-tile-title">Персонажи</div>
        <div class="tool-tile-desc">Герои Ромашковой долины и конструктор своих персонажей со слоганом</div>
      </button>

      <button class="tool-tile" id="tile-images" onclick="openTool('images')">
        <div class="tool-tile-icon" style="background:#fff4cc;">🎨</div>
        <div class="tool-tile-title">Рисование картинок</div>
        <div class="tool-tile-desc">Генерация иллюстраций по описанию в стилях мультфильма, 3D и фото</div>
      </button>

      <button class="tool-tile" id="tile-video" onclick="openTool('video')">
        <div class="tool-tile-icon" style="background:#e6f2ff;">🎬</div>
        <div class="tool-tile-title">Видео (1с – 1 мин)</div>
        <div class="tool-tile-desc">Создание роликов длительностью от 1 до 60 секунд с субтитрами</div>
      </button>

      <button class="tool-tile" id="tile-translator" onclick="openTool('translator')">
        <div class="tool-tile-icon" style="background:#e8f8ee;">🌐</div>
        <div class="tool-tile-title">Переводчик</div>
        <div class="tool-tile-desc">Мгновенный перевод фраз между русским, английским, немецким и др.</div>
      </button>

      <button class="tool-tile" id="tile-games" onclick="openTool('games')">
        <div class="tool-tile-icon" style="background:#f3e8ff;">🎮</div>
        <div class="tool-tile-title">Создатель игр</div>
        <div class="tool-tile-desc">Опишите сюжет игры — и она сразу создастся и запустится</div>
      </button>
    </div>

    <!-- Рабочая область выбранного инструмента -->
    <div class="tool-workspace">
      <!-- 1. ПЕРСОНАЖИ -->
      <div class="tool-pane active" id="pane-characters">
        <div class="pane-title">🎭 Персонажи и конструктор героев</div>
        <div class="chars-list" id="charsList"></div>
        <hr style="border:none; border-top:1px solid var(--border); margin:16px 0;">
        <h4 style="margin-bottom:10px;">➕ Создать своего персонажа</h4>
        <div class="form-grid">
          <div class="field"><label>Имя персонажа</label><input id="cName" placeholder="Например: Железная Няня"></div>
          <div class="field"><label>Слоган (рядом с именем)</label><input id="cSlogan" placeholder="Например: БИП-БИП! ПОРЯДОК!"></div>
          <div class="field"><label>Аватар (эмодзи)</label><input id="cAva" value="🤖" maxlength="4"></div>
          <div class="field"><label>Цвет акцента</label><input type="color" id="cColor" value="#ff5500" style="height:40px; padding:4px;"></div>
        </div>
        <div class="form-grid">
          <div class="field"><label>Приветствие в чате</label><input id="cGreet" placeholder="Привет! Чем займёмся в долине?"></div>
          <div class="field"><label>Характер и манера речи</label><input id="cStyle" placeholder="Умный, весёлый, говорит научными фактами"></div>
        </div>
        <button class="btn-primary" onclick="createCharacter()">Создать и выбрать для чата</button>
      </div>

      <!-- 2. КАРТИНКИ -->
      <div class="tool-pane" id="pane-images">
        <div class="pane-title">🎨 Лос.Картинки — генератор изображений</div>
        <div class="form-grid">
          <div class="field" style="grid-column: 1 / -1;">
            <label>Что нарисовать?</label>
            <input id="imgPrompt" placeholder="Например: Лосяш смотрит в телескоп на звёздное небо в Ромашковой долине">
          </div>
          <div class="field">
            <label>Стиль рисунка</label>
            <select id="imgStyle">
              <option value="cartoon">Мультфильм Смешарики</option>
              <option value="3d">3D-рендер</option>
              <option value="photo">Фотореализм</option>
              <option value="anime">Аниме</option>
            </select>
          </div>
          <div class="field">
            <label>Формат</label>
            <select id="imgRatio">
              <option value="1:1">Квадрат (1:1)</option>
              <option value="16:9">Широкий (16:9)</option>
              <option value="9:16">Вертикальный (9:16)</option>
            </select>
          </div>
        </div>
        <button class="btn-yellow" onclick="generateImage()">✨ Нарисовать картинку</button>
        <div class="preview-box" id="imgResultBox">
          <canvas id="imgCanvas" width="520" height="320"></canvas>
          <div class="controls-bar">
            <button class="btn-back" onclick="downloadCanvas('imgCanvas', 'losyash_art.png')">⬇️ Скачать картинку</button>
          </div>
        </div>
      </div>

      <!-- 3. ВИДЕО (1с - 60с) -->
      <div class="tool-pane" id="pane-video">
        <div class="pane-title">🎬 Генератор видео (от 1 секунды до 1 минуты)</div>
        <div class="form-grid">
          <div class="field" style="grid-column: 1 / -1;">
            <label>Сюжет видео</label>
            <input id="vidPrompt" placeholder="Например: Пин запускает Шаролёт в космос мимо кометы">
          </div>
          <div class="field">
            <label>Длительность: <strong id="vidSecLabel">10 сек</strong> (от 1 до 60 сек)</label>
            <input type="range" id="vidSec" min="1" max="60" value="10" oninput="document.getElementById('vidSecLabel').textContent = this.value + ' сек'">
          </div>
          <div class="field">
            <label>Сцена / Фон</label>
            <select id="vidTheme">
              <option value="meadow">Ромашковая долина</option>
              <option value="space">Космос и звёзды</option>
              <option value="sea">Морской берег</option>
            </select>
          </div>
        </div>
        <button class="btn-primary" onclick="startVideo()">▶️ Создать и запустить видео</button>
        <div class="preview-box">
          <canvas id="vidCanvas" width="560" height="315"></canvas>
          <div class="controls-bar">
            <button class="btn-back" onclick="stopVideo()">⏹️ Стоп</button>
            <button class="btn-back" onclick="downloadCanvas('vidCanvas', 'losyash_video_frame.png')">📸 Скачать кадр</button>
          </div>
        </div>
      </div>

      <!-- 4. ПЕРЕВОДЧИК -->
      <div class="tool-pane" id="pane-translator">
        <div class="pane-title">🌐 Лос.Переводчик</div>
        <div class="form-grid">
          <div class="field">
            <label>Исходный язык</label>
            <select id="trFrom">
              <option value="ru">Русский</option>
              <option value="en">Английский</option>
              <option value="de">Немецкий (язык Пина)</option>
            </select>
          </div>
          <div class="field">
            <label>На какой язык перевести</label>
            <select id="trTo">
              <option value="en">Английский</option>
              <option value="ru">Русский</option>
              <option value="de">Немецкий (язык Пина)</option>
              <option value="smesh">Смешариковский</option>
            </select>
          </div>
        </div>
        <div class="form-grid">
          <div class="field">
            <label>Введите текст</label>
            <textarea id="trInput" placeholder="Введите слово или фразу для перевода..."></textarea>
          </div>
          <div class="field">
            <label>Перевод</label>
            <textarea id="trOutput" readonly placeholder="Здесь появится перевод..."></textarea>
          </div>
        </div>
        <button class="btn-yellow" onclick="runTranslate()">🔄 Перевести</button>
      </div>

      <!-- 5. СОЗДАТЕЛЬ ИГР -->
      <div class="tool-pane" id="pane-games">
        <div class="pane-title">🎮 Создатель игр по описанию</div>
        <div class="form-grid">
          <div class="field" style="grid-column: 1 / -1;">
            <label>Опишите вашу игру (что собирать или от чего уворачиваться)</label>
            <input id="gamePrompt" placeholder="Например: Копатыч собирает мёд и уворачивается от пчёл / Крош собирает морковки">
          </div>
          <div class="field">
            <label>Жанр игры</label>
            <select id="gameMode">
              <option value="catch">Ловить падающие предметы</option>
              <option value="runner">Прыгать через препятствия</option>
            </select>
          </div>
        </div>
        <button class="btn-primary" onclick="buildAndStartGame()">🚀 Создать и запустить игру</button>
        <div class="preview-box">
          <div style="margin-bottom:8px; font-weight:800;" id="gameStatus">Опишите игру выше и нажмите «Создать и запустить игру»</div>
          <canvas id="gameCanvas" width="520" height="300"></canvas>
          <div class="controls-bar">
            <button class="btn-back" onclick="movePlayer(-35)">⬅️ Влево</button>
            <button class="btn-yellow" onclick="jumpPlayer()">⬆️ Прыжок</button>
            <button class="btn-back" onclick="movePlayer(35)">➡️ Вправо</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</main>

<script>
  // Тема
  function toggleTheme() {
    document.body.classList.toggle('dark');
  }

  // Главный переключатель: Чат или Инструменты
  function switchMainMode(mode) {
    const chatBtn = document.getElementById('modeChatBtn');
    const toolsBtn = document.getElementById('modeToolsBtn');
    const chatView = document.getElementById('chatView');
    const toolsView = document.getElementById('toolsView');

    chatBtn.classList.remove('active');
    toolsBtn.classList.remove('tools-active');
    chatView.classList.remove('active');
    toolsView.classList.remove('active');

    if (mode === 'chat') {
      chatBtn.classList.add('active');
      chatView.classList.add('active');
    } else {
      toolsBtn.classList.add('tools-active');
      toolsView.classList.add('active');
    }
  }

  // Переключение вкладок внутри меню инструментов
  function openTool(toolId) {
    document.querySelectorAll('.tool-tile').forEach(t => t.classList.remove('selected'));
    document.querySelectorAll('.tool-pane').forEach(p => p.classList.remove('active'));
    const tile = document.getElementById('tile-' + toolId);
    const pane = document.getElementById('pane-' + toolId);
    if (tile) tile.classList.add('selected');
    if (pane) pane.classList.add('active');
  }

  // --- 1. ПЕРСОНАЖИ И ЧАТ ---
  let characters = [
    { id: 'losyash', name: 'Лосяш', slogan: 'Феноменально!', ava: '🦌', color: '#e67e22', greet: 'Феноменально! Приветствую вас, друг мой! О какой науке или тайне космоса побеседуем?', style: 'научный' },
    { id: 'krosh', name: 'Крош', slogan: 'Ёлки-иголки!', ava: '🐰', color: '#00a8ff', greet: 'Ёлки-иголки! Привет! Погнали искать приключения!', style: 'весёлый' },
    { id: 'pin', name: 'Пин', slogan: 'О, майн гот!', ava: '🐧', color: '#2f3640', greet: 'Гутен таг! Моя техника работать на сто процентов! Что будем конструировать?', style: 'инженерный' },
    { id: 'nyusha', name: 'Нюша', slogan: 'Красота спасёт мир!', ava: '🐷', color: '#ff6b81', greet: 'Приветик! Надеюсь, у тебя сегодня просто восхитительное настроение!', style: 'романтичный' },
    { id: 'kopatych', name: 'Копатыч', slogan: 'Укуси меня пчела!', ava: '🐻', color: '#8c5a2b', greet: 'Здорово, сосед! Заходи на чаёк с мёдом, обсудим дела огородные!', style: 'хозяйственный' }
  ];
  let activeChar = characters[0];

  function renderCharacters() {
    const list = document.getElementById('charsList');
    list.innerHTML = '';
    characters.forEach(c => {
      const div = document.createElement('div');
      div.className = 'char-box';
      div.innerHTML = `
        <div class="char-box-top">
          <div class="char-ava" style="background:${c.color}">${c.ava}</div>
          <div>
            <div style="font-weight:800; font-size:14px;">${c.name}</div>
            <div class="char-slogan">${c.slogan}</div>
          </div>
        </div>
        <button class="btn-back" style="margin-top:4px; width:100%;" onclick="selectCharacter('${c.id}')">💬 Выбрать для чата</button>
      `;
      list.appendChild(div);
    });
  }

  function selectCharacter(id) {
    const found = characters.find(c => c.id === id);
    if (!found) return;
    activeChar = found;
    document.getElementById('activeCharBanner').textContent = `${activeChar.ava} ${activeChar.name} • ${activeChar.slogan}`;
    switchMainMode('chat');
    addMessage('bot', activeChar.greet);
  }

  function createCharacter() {
    const name = document.getElementById('cName').value.trim();
    if (!name) return alert('Введите имя персонажа!');
    const slogan = document.getElementById('cSlogan').value.trim() || 'Вперёд к открытиям!';
    const ava = document.getElementById('cAva').value.trim() || '⭐';
    const color = document.getElementById('cColor').value;
    const greet = document.getElementById('cGreet').value.trim() || `Привет! Я ${name}. Рад знакомству!`;
    const style = document.getElementById('cStyle').value.trim() || 'дружелюбный';
    const newChar = { id: 'custom_' + Date.now(), name, slogan, ava, color, greet, style };
    characters.push(newChar);
    renderCharacters();
    selectCharacter(newChar.id);
  }

  function addMessage(sender, text) {
    const box = document.getElementById('chatMessages');
    const div = document.createElement('div');
    div.className = 'msg ' + sender;
    div.innerHTML = `<div class="msg-sender">${sender === 'user' ? 'Вы' : activeChar.ava + ' ' + activeChar.name}</div><div>${text}</div>`;
    box.appendChild(div);
    box.scrollTop = box.scrollHeight;
  }

  function clearChat() {
    document.getElementById('chatMessages').innerHTML = '';
    addMessage('bot', activeChar.greet);
  }

  function sendChat() {
    const inp = document.getElementById('chatInput');
    const txt = inp.value.trim();
    if (!txt) return;
    addMessage('user', txt);
    inp.value = '';
    setTimeout(() => {
      const replies = [
        `${activeChar.slogan} По поводу «${txt}» скажу так: это заслуживает самого внимательного изучения в Ромашковой долине!`,
        `Интересная мысль насчёт «${txt}»! Если подойти к делу с умом и энтузиазмом, всё обязательно получится.`,
        `Отличный вопрос! В моём (${activeChar.style}) стиле ответ простой: главное — не бояться экспериментировать!`
      ];
      addMessage('bot', replies[Math.floor(Math.random() * replies.length)]);
    }, 350);
  }

  // --- 2. РИСОВАНИЕ КАРТИНОК ---
  function generateImage() {
    const prompt = document.getElementById('imgPrompt').value.trim() || 'Ромашковая долина на закате';
    const style = document.getElementById('imgStyle').value;
    const ratio = document.getElementById('imgRatio').value;
    const cvs = document.getElementById('imgCanvas');
    if (ratio === '16:9') { cvs.width = 560; cvs.height = 315; }
    else if (ratio === '9:16') { cvs.width = 300; cvs.height = 480; }
    else { cvs.width = 400; cvs.height = 400; }

    const ctx = cvs.getContext('2d');
    const grad = ctx.createLinearGradient(0, 0, cvs.width, cvs.height);
    if (style === 'cartoon') { grad.addColorStop(0, '#56ccf2'); grad.addColorStop(1, '#2f80ed'); }
    else if (style === '3d') { grad.addColorStop(0, '#8e2de2'); grad.addColorStop(1, '#4a00e0'); }
    else if (style === 'anime') { grad.addColorStop(0, '#ff9a9e'); grad.addColorStop(1, '#fecfef'); }
    else { grad.addColorStop(0, '#11998e'); grad.addColorStop(1, '#38ef7d'); }

    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, cvs.width, cvs.height);

    // Холмы и солнце
    ctx.fillStyle = '#ffcc00';
    ctx.beginPath();
    ctx.arc(cvs.width * 0.78, cvs.height * 0.24, 42, 0, Math.PI * 2);
    ctx.fill();

    ctx.fillStyle = '#27ae60';
    ctx.beginPath();
    ctx.ellipse(cvs.width * 0.5, cvs.height * 0.95, cvs.width * 0.7, cvs.height * 0.35, 0, 0, Math.PI * 2);
    ctx.fill();

    // Подпись запроса
    ctx.fillStyle = 'rgba(0,0,0,0.55)';
    ctx.fillRect(14, cvs.height - 54, cvs.width - 28, 40);
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 14px sans-serif';
    ctx.fillText('🎨 ' + prompt.slice(0, 46), 24, cvs.height - 29);
  }

  function downloadCanvas(id, filename) {
    const a = document.createElement('a');
    a.download = filename;
    a.href = document.getElementById(id).toDataURL('image/png');
    a.click();
  }

  // --- 3. ВИДЕО (1с - 60с) ---
  let vidTimer = null;
  function stopVideo() {
    if (vidTimer) cancelAnimationFrame(vidTimer);
    vidTimer = null;
  }

  function startVideo() {
    stopVideo();
    const prompt = document.getElementById('vidPrompt').value.trim() || 'Приключения в Ромашковой долине';
    const dur = parseInt(document.getElementById('vidSec').value, 10) || 10;
    const theme = document.getElementById('vidTheme').value;
    const cvs = document.getElementById('vidCanvas');
    const ctx = cvs.getContext('2d');
    const start = performance.now();

    function frame(now) {
      const elapsed = (now - start) / 1000;
      if (elapsed >= dur) {
        stopVideo();
        return;
      }
      ctx.fillStyle = theme === 'space' ? '#0b0f19' : (theme === 'sea' ? '#1e90ff' : '#7bed9f');
      ctx.fillRect(0, 0, cvs.width, cvs.height);

      // Движущийся шарик-персонаж
      const x = ((elapsed * 110) % (cvs.width + 60)) - 30;
      const y = cvs.height * 0.5 + Math.sin(elapsed * 4) * 35;
      ctx.fillStyle = '#ff0000';
      ctx.beginPath();
      ctx.arc(x, y, 28, 0, Math.PI * 2);
      ctx.fill();

      // Таймер и субтитры
      ctx.fillStyle = 'rgba(0,0,0,0.65)';
      ctx.fillRect(0, cvs.height - 44, cvs.width, 44);
      ctx.fillStyle = '#fff';
      ctx.font = 'bold 14px sans-serif';
      ctx.fillText(`🎬 ${prompt.slice(0, 42)} | ${elapsed.toFixed(1)}с / ${dur}с`, 16, cvs.height - 17);

      vidTimer = requestAnimationFrame(frame);
    }
    vidTimer = requestAnimationFrame(frame);
  }

  // --- 4. ПЕРЕВОДЧИК ---
  const dict = {
    'привет': { en: 'Hello', de: 'Guten Tag', smesh: 'Ёлки-иголки, привет!' },
    'спасибо': { en: 'Thank you', de: 'Danke schön', smesh: 'Феноменально благодарю!' },
    'лосяш': { en: 'Losyash', de: 'Herr Losjasch', smesh: 'Великий учёный Лосяш' },
    'лес': { en: 'Forest', de: 'Wald', smesh: 'Ромашковая долина' },
    'игра': { en: 'Game', de: 'Spiel', smesh: 'Весёлая забава' }
  };

  function runTranslate() {
    const raw = document.getElementById('trInput').value.trim();
    const to = document.getElementById('trTo').value;
    if (!raw) return;
    const low = raw.toLowerCase();
    if (dict[low] && dict[low][to]) {
      document.getElementById('trOutput').value = dict[low][to];
      return;
    }
    const prefix = to === 'en' ? '[EN] ' : (to === 'de' ? '[DE] ' : (to === 'smesh' ? '🦌 ' : '[RU] '));
    document.getElementById('trOutput').value = prefix + raw + (to === 'smesh' ? ' — феноменально!' : '');
  }

  // --- 5. СОЗДАТЕЛЬ ИГР ПО ОПИСАНИЮ ---
  let gameLoopId = null;
  let player = { x: 240, y: 245, vy: 0, w: 36, h: 36 };
  let items = [];
  let score = 0;
  let gameMode = 'catch';

  function movePlayer(dx) {
    player.x = Math.max(10, Math.min(474, player.x + dx));
  }
  function jumpPlayer() {
    if (player.y >= 244) player.vy = -11;
  }

  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowLeft') movePlayer(-25);
    if (e.key === 'ArrowRight') movePlayer(25);
    if (e.key === 'ArrowUp' || e.key === ' ') jumpPlayer();
  });

  function buildAndStartGame() {
    if (gameLoopId) cancelAnimationFrame(gameLoopId);
    const desc = document.getElementById('gamePrompt').value.trim() || 'Сбор звёзд в долине';
    gameMode = document.getElementById('gameMode').value;
    score = 0;
    items = [];
    player = { x: 240, y: 245, vy: 0, w: 36, h: 36 };
    document.getElementById('gameStatus').textContent = `🎮 Игра: «${desc}» | Очки: 0`;

    const cvs = document.getElementById('gameCanvas');
    const ctx = cvs.getContext('2d');

    function tick() {
      ctx.fillStyle = '#182232';
      ctx.fillRect(0, 0, cvs.width, cvs.height);

      // Земля
      ctx.fillStyle = '#2ecc71';
      ctx.fillRect(0, 280, cvs.width, 20);

      // Физика игрока
      player.y += player.vy;
      if (player.y < 245) player.vy += 0.6;
      else { player.y = 245; player.vy = 0; }

      // Игрок
      ctx.fillStyle = '#ff0000';
      ctx.beginPath();
      ctx.arc(player.x + 18, player.y + 18, 18, 0, Math.PI * 2);
      ctx.fill();

      // Генерация объектов
      if (Math.random() < 0.035) {
        if (gameMode === 'catch') {
          items.push({ x: Math.random() * 480 + 10, y: 0, vx: 0, vy: 3.2 });
        } else {
          items.push({ x: 520, y: 256, vx: -4.2, vy: 0 });
        }
      }

      ctx.fillStyle = '#ffcc00';
      for (let i = items.length - 1; i >= 0; i--) {
        const it = items[i];
        it.x += it.vx;
        it.y += it.vy;
        ctx.beginPath();
        ctx.arc(it.x, it.y, 11, 0, Math.PI * 2);
        ctx.fill();

        const hit = Math.abs((player.x + 18) - it.x) < 26 && Math.abs((player.y + 18) - it.y) < 26;
        if (hit) {
          if (gameMode === 'catch') {
            score += 10;
            items.splice(i, 1);
            document.getElementById('gameStatus').textContent = `🎮 Игра: «${desc}» | Очки: ${score}`;
          } else {
            score = 0;
            items = [];
            document.getElementById('gameStatus').textContent = `💥 Столкновение! Очки сброшены: 0`;
            break;
          }
        } else if (it.y > 310 || it.x < -20) {
          if (gameMode === 'runner') {
            score += 5;
            document.getElementById('gameStatus').textContent = `🎮 Игра: «${desc}» | Очки: ${score}`;
          }
          items.splice(i, 1);
        }
      }

      gameLoopId = requestAnimationFrame(tick);
    }
    gameLoopId = requestAnimationFrame(tick);
  }

  // Инициализация
  renderCharacters();
  addMessage('bot', activeChar.greet);
  generateImage();
</script>
</body>
</html>
