[index.html](https://github.com/user-attachments/files/36383765/index.html)
[losyandex_main (4).html](https://github.com/user-attachments/files/36383767/losyandex_main.4.html)[losyash_characters_video.html](https://github.com/user-attachments/files/36383773/losyash_characters_video.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ваш Лосяш — Полная версия (Персонажи и Видео)</title>
<style>
:root{--bg:#f4f6fb;--card:#ffffff;--text:#1e2229;--sub:#68707e;--accent:#ff0000;--yellow:#ffcc00;--border:#e2e6ef;--msg-user:#fff3bf;--msg-ai:#f1f4fa}
body.dark{--bg:#13161c;--card:#1c2029;--text:#eef1f6;--sub:#9aa3b2;--border:#2c3240;--msg-user:#3a3214;--msg-ai:#252a36}
*{box-sizing:border-box;margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,sans-serif}
body{background:var(--bg);color:var(--text);min-height:100vh;display:flex;flex-direction:column}
header{background:var(--card);border-bottom:1px solid var(--border);padding:10px 16px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:10px;position:sticky;top:0;z-index:20}
.brand{display:flex;align-items:center;gap:10px}
.logo-svg{width:40px;height:40px;flex-shrink:0;display:inline-flex}
.logo-custom{width:40px;height:40px;border-radius:50%;background:var(--accent);display:none;align-items:center;justify-content:center;color:#fff;font-weight:900;font-size:20px;flex-shrink:0}
.title-wrap{display:flex;flex-direction:column}
.char-head{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.char-name{font-weight:800;font-size:17px}
.char-slogan{font-size:12px;background:var(--yellow);color:#111;padding:2px 8px;border-radius:12px;font-weight:700}
.char-sub{font-size:12px;color:var(--sub)}
.tabs{display:flex;gap:6px;flex-wrap:wrap;align-items:center}
.back-btn{background:var(--yellow);color:#111;border:none;padding:7px 13px;border-radius:10px;cursor:pointer;font-weight:800;font-size:13px;display:inline-flex;align-items:center;gap:5px}
.tab-btn{border:1px solid var(--border);background:var(--bg);color:var(--text);padding:7px 12px;border-radius:10px;cursor:pointer;font-weight:600;font-size:13px}
.tab-btn.active{background:var(--accent);color:#fff;border-color:var(--accent)}
main{max-width:960px;width:100%;margin:14px auto;padding:0 12px;flex:1;display:flex;flex-direction:column}
.panel{display:none;background:var(--card);border:1px solid var(--border);border-radius:16px;padding:16px;flex:1}
.panel.active{display:flex;flex-direction:column}
.chat-box{flex:1;min-height:360px;max-height:58vh;overflow-y:auto;display:flex;flex-direction:column;gap:10px;padding:8px;border:1px solid var(--border);border-radius:12px;margin-bottom:10px}
.msg{max-width:82%;padding:10px 14px;border-radius:14px;line-height:1.45;font-size:14px;white-space:pre-wrap}
.msg.user{align-self:flex-end;background:var(--msg-user);color:#111}
.msg.ai{align-self:flex-start;background:var(--msg-ai)}
.msg-meta{font-size:11px;font-weight:700;color:var(--sub);margin-bottom:4px;display:flex;align-items:center;gap:6px}
.msg-slogan{background:var(--yellow);color:#111;padding:1px 6px;border-radius:8px;font-size:10px}
.input-row{display:flex;gap:8px;flex-wrap:wrap}
input,textarea,select{background:var(--bg);color:var(--text);border:1px solid var(--border);border-radius:10px;padding:9px 12px;font-size:14px;outline:none}
.btn{background:var(--accent);color:#fff;border:none;border-radius:10px;padding:9px 15px;font-weight:700;cursor:pointer;font-size:14px}
.btn.sec{background:var(--bg);color:var(--text);border:1px solid var(--border)}
.btn.yel{background:var(--yellow);color:#111}
.grid2{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
.field{display:flex;flex-direction:column;gap:4px;margin-bottom:10px}
.field label{font-size:12px;font-weight:700;color:var(--sub)}
.presets{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
.chip{padding:6px 10px;border-radius:20px;border:1px solid var(--border);background:var(--bg);color:var(--text);cursor:pointer;font-size:12px;font-weight:600}
.settings-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:10px;max-height:62vh;overflow-y:auto;padding-right:4px}
.set-item{background:var(--bg);border:1px solid var(--border);border-radius:10px;padding:10px;display:flex;flex-direction:column;gap:6px}
.set-item label{font-size:12px;font-weight:700}
canvas{width:100%;max-width:640px;border-radius:12px;border:1px solid var(--border);background:#0b1020;margin:10px auto;display:block}
.video-controls{display:flex;align-items:center;justify-content:center;gap:10px;flex-wrap:wrap;margin-top:8px}
.badge{font-size:12px;padding:4px 10px;border-radius:12px;background:var(--bg);border:1px solid var(--border);font-weight:600}
.modal-bg{display:none;position:fixed;inset:0;background:rgba(0,0,0,0.58);z-index:100;align-items:center;justify-content:center;padding:16px}
.modal-bg.open{display:flex}
.modal-box{background:var(--card);color:var(--text);border:1px solid var(--border);border-radius:18px;max-width:410px;width:100%;padding:20px;text-align:center}
.modal-actions{display:flex;gap:12px;justify-content:center;margin-top:16px}
.btn-yes{background:#28a745;color:#fff;border:none;border-radius:10px;padding:10px 26px;font-weight:800;font-size:15px;cursor:pointer}
.btn-no{background:var(--bg);color:var(--text);border:1px solid var(--border);border-radius:10px;padding:10px 26px;font-weight:800;font-size:15px;cursor:pointer}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo-svg" id="hdrSvg"><svg viewBox="0 0 100 100" width="100%" height="100%" style="display:block"><circle cx="50" cy="50" r="48" fill="#ff0000"/><circle cx="50" cy="60" r="23" fill="#ffffff"/><path d="M40,42 C38,34 34,33 30,35 C25,37 22,33 23,27 C24,22 28,20 31,23 C33,25 33,28 35,28 C37,28 36,21 40,21 C44,21 43,28 45,29 C47,29 48,24 51,26 C53,28 51,35 46,38 L44,43 Z" fill="#ffffff"/><path d="M60,42 C62,34 66,33 70,35 C75,37 78,33 77,27 C76,22 72,20 69,23 C67,25 67,28 65,28 C63,28 64,21 60,21 C56,21 57,28 55,29 C53,29 52,24 49,26 C47,28 49,35 54,38 L56,43 Z" fill="#ffffff"/></svg></div>
    <div class="logo-custom" id="hdrAvatar">🦌</div>
    <div class="title-wrap">
      <div class="char-head">
        <span class="char-name" id="hdrName">Ваш Лосяш</span>
        <span class="char-slogan" id="hdrSlogan">Феноменально!</span>
      </div>
      <div class="char-sub" id="hdrInfo">Модель: Классический Лосяш • Интеллект: Авто • Режим: Чат</div>
    </div>
  </div>
  <div class="tabs">
    <button type="button" class="back-btn" id="backLosBtn">← Вернуться в Лосяндекс</button>
    <button type="button" class="tab-btn active" data-tab="chat">💬 Чат / Аудио</button>
    <button type="button" class="tab-btn" data-tab="chars">🎭 Персонажи</button>
    <button type="button" class="tab-btn" data-tab="video">🎬 Видео (4–30с)</button>
    <button type="button" class="tab-btn" data-tab="settings">⚙️ Настройки (24)</button>
  </div>
</header>

<main>
  <section id="tab-chat" class="panel active">
    <div class="presets">
      <button type="button" class="chip" data-ask="Кто ты такой?">👋 Кто ты?</button>
      <button type="button" class="chip" data-ask="Расскажи научный факт">🔬 Научный факт</button>
      <button type="button" class="chip" data-ask="Что такое чёрная дыра?">🌌 Википедия</button>
      <button type="button" class="chip" data-ask="Нарисуй: космический корабль над Ромашковой долиной">🎨 Нарисовать картинку</button>
      <button type="button" class="chip" id="clearChatBtn">🗑️ Очистить</button>
    </div>
    <div class="chat-box" id="chatBox"></div>
    <div class="input-row" id="textInputRow">
      <input type="text" id="userInput" style="flex:1;min-width:200px" placeholder="Спросите что-нибудь или напишите: Нарисуй: ...">
      <button type="button" class="btn sec" id="voiceBtn">🎙️</button>
      <button type="button" class="btn" id="sendBtn">Отправить</button>
    </div>
    <div class="input-row" id="audioInputRow" style="display:none;justify-content:center;padding:8px">
      <button type="button" class="btn yel" id="bigVoiceBtn" style="font-size:16px;padding:12px 24px">🎙️ Нажмите и говорите с персонажем</button>
      <button type="button" class="btn sec" id="stopTtsBtn">⏹️ Стоп озвучка</button>
    </div>
  </section>

  <section id="tab-chars" class="panel">
    <h3 style="margin-bottom:8px">🎭 Конструктор персонажей</h3>
    <div class="presets">
      <button type="button" class="chip" data-preset="losyash">🦌 Лосяш (значок)</button>
      <button type="button" class="chip" data-preset="krosh">🐰 Крош</button>
      <button type="button" class="chip" data-preset="pin">🐧 Пин</button>
      <button type="button" class="chip" data-preset="nyusha">🐷 Нюша</button>
      <button type="button" class="chip" data-preset="kopatych">🐻 Копатыч</button>
      <button type="button" class="chip" data-preset="sovunya">🦉 Совунья</button>
    </div>
    <div class="grid2">
      <div>
        <div class="field"><label>Имя персонажа</label><input id="cName" value="Ваш Лосяш"></div>
        <div class="field"><label>Слоган персонажа (отображается рядом с именем)</label><input id="cSlogan" value="Феноменально!"></div>
        <div class="field"><label>Приветствие персонажа</label><input id="cGreet" value="Приветствую вас, друг мой! Какие научные тайны мы сегодня исследуем?"></div>
        <div class="field"><label>Характер и поведение</label><textarea id="cChar" rows="3">Учёный-астроном из Ромашковой долины, интеллигентный, любит научные термины и бабочек.</textarea></div>
      </div>
      <div>
        <div class="field"><label>Аватар (оставьте 🦌 для фирменного значка или введите эмодзи)</label><input id="cAvatar" value="🦌" maxlength="4"></div>
        <div class="field"><label>Манера речи</label>
          <select id="cSpeech">
            <option value="sci">Интеллигентная / научная</option>
            <option value="fun">Весёлая и энергичная</option>
            <option value="tech">С акцентом изобретателя</option>
            <option value="wise">Мудрая и спокойная</option>
          </select>
        </div>
        <div class="field"><label>Стиль ответов</label>
          <select id="cStyle">
            <option value="balanced">Сбалансированный</option>
            <option value="short">Краткий и по делу</option>
            <option value="detailed">Подробный рассказ</option>
          </select>
        </div>
        <div class="field"><label>Цвет акцента персонажа</label><input type="color" id="cColor" value="#ff0000" style="height:40px;padding:2px"></div>
        <div class="field"><label>Другие характеристики (интересы, возраст, особенности)</label><textarea id="cExtra" rows="2">Обожает космос, шахматы, бутерброды и метеорологию.</textarea></div>
      </div>
    </div>
    <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:8px">
      <button type="button" class="btn" id="saveCharBtn">✅ Применить и сохранить персонажа</button>
      <button type="button" class="btn sec" id="addCharListBtn">💾 Добавить в список моих персонажей</button>
    </div>
    <div id="savedCharsList" class="presets" style="margin-top:12px"></div>
  </section>

  <section id="tab-video" class="panel">
    <h3 style="margin-bottom:8px">🎬 Генератор видео (от 4 до 30 секунд)</h3>
    <div class="input-row" style="margin-bottom:10px">
      <input type="text" id="vPrompt" style="flex:1;min-width:220px" placeholder="Опишите, что будет в видео..." value="Ночной космос, звёзды и полёт ракеты над Ромашковой долиной">
      <button type="button" class="btn sec" id="voiceVideoBtn">🎙️ Сказать</button>
      <button type="button" class="btn" id="genVideoBtn">▶️ Создать видео</button>
    </div>
    <div class="grid2">
      <div class="field">
        <label>Длительность видео: <span id="vDurVal" style="color:var(--accent)">10</span> сек. (от 4 до 30 сек)</label>
        <input type="range" id="vDur" min="4" max="30" value="10">
      </div>
      <div class="field">
        <label>Стиль видео</label>
        <select id="vStyle">
          <option value="cartoon">Мультфильм «Смешарики»</option>
          <option value="space">Космос и звёзды</option>
          <option value="cyber">Киберпанк / Неон</option>
          <option value="nature">Природа и закат</option>
          <option value="retro">Ретро-киноплёнка</option>
        </select>
      </div>
      <div class="field">
        <label>Формат экрана</label>
        <select id="vRatio">
          <option value="16:9">16:9 (Широкий экран)</option>
          <option value="9:16">9:16 (Вертикальный / Shorts)</option>
          <option value="1:1">1:1 (Квадрат)</option>
        </select>
      </div>
      <div class="field">
        <label>Камера и движение</label>
        <select id="vCam">
          <option value="pan">Плавный полёт камеры</option>
          <option value="zoom">Приближение (Зум)</option>
          <option value="dynamic">Динамичный экшн</option>
        </select>
      </div>
      <div class="field">
        <label>Частота кадров (FPS) и скорость</label>
        <select id="vFps">
          <option value="60">60 FPS (Максимальная плавность)</option>
          <option value="30">30 FPS (Стандарт)</option>
          <option value="24">24 FPS (Кино)</option>
        </select>
      </div>
      <div class="field">
        <label>Дополнительные эффекты</label>
        <select id="vFx">
          <option value="subs_music">Субтитры + космический звук</option>
          <option value="subs">Только субтитры сюжета</option>
          <option value="clean">Чистый кадр без текста</option>
        </select>
      </div>
    </div>
    <canvas id="videoCanvas" width="640" height="360"></canvas>
    <div class="video-controls">
      <span class="badge" id="vTimer">00:00 / 00:10</span>
      <button type="button" class="btn sec" id="toggleVideoBtn">⏯️ Пауза / Старт</button>
      <button type="button" class="btn sec" id="restartVideoBtn">🔄 Сначала</button>
      <button type="button" class="btn yel" id="dlFrameBtn">📸 Скачать кадр PNG</button>
    </div>
  </section>

  <section id="tab-settings" class="panel">
    <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:10px;flex-wrap:wrap;gap:8px">
      <h3>⚙️ Настройки Вашего Лосяша (24 параметра)</h3>
      <button type="button" class="btn sec" id="resetSetBtn">Сбросить</button>
    </div>
    <div class="settings-grid" id="settingsGrid"></div>
  </section>
</main>

<div class="modal-bg" id="backModal">
  <div class="modal-box">
    <div class="logo-svg" style="margin:0 auto 10px"><svg viewBox="0 0 100 100" width="100%" height="100%" style="display:block"><circle cx="50" cy="50" r="48" fill="#ff0000"/><circle cx="50" cy="60" r="23" fill="#ffffff"/><path d="M40,42 C38,34 34,33 30,35 C25,37 22,33 23,27 C24,22 28,20 31,23 C33,25 33,28 35,28 C37,28 36,21 40,21 C44,21 43,28 45,29 C47,29 48,24 51,26 C53,28 51,35 46,38 L44,43 Z" fill="#ffffff"/><path d="M60,42 C62,34 66,33 70,35 C75,37 78,33 77,27 C76,22 72,20 69,23 C67,25 67,28 65,28 C63,28 64,21 60,21 C56,21 57,28 55,29 C53,29 52,24 49,26 C47,28 49,35 54,38 L56,43 Z" fill="#ffffff"/></svg></div>
    <h3>Вернуться в Лосяндекс?</h3>
    <p style="font-size:13px;color:var(--sub);margin-top:8px">Вы перейдёте обратно на главный портал <b>Лосяндекс ID</b> (файл <code>losyandex_main.html</code>).</p>
    <div class="modal-actions">
      <button type="button" class="btn-yes" id="backYesBtn">Да</button>
      <button type="button" class="btn-no" id="backNoBtn">Нет</button>
    </div>
  </div>
</div>

<script>

var SETTINGS_DEF = [
  {id:'intel', label:'1. Режим интеллекта', type:'select', opts:[['auto','Авто (обычный)'],['expert','Эксперт (в 2 раза умнее)']], def:'auto'},
  {id:'comm', label:'2. Режим общения', type:'select', opts:[['chat','Чат (текст)'],['audio','Аудио (голос)']], def:'chat'},
  {id:'model', label:'3. Версия нейросети', type:'select', opts:[['classic','Классический Ваш Лосяш'],['ai','Ваш Лосяш AI'],['gpt','Ваш Лосяш GPT']], def:'classic'},
  {id:'theme', label:'4. Тема оформления', type:'select', opts:[['light','Светлая'],['dark','Тёмная']], def:'light'},
  {id:'tts', label:'5. Озвучивать ответы вслух', type:'select', opts:[['off','Выключено'],['on','Включено']], def:'off'},
  {id:'voiceRate', label:'6. Скорость голоса', type:'select', opts:[['0.85','Медленно'],['1','Нормально'],['1.25','Быстро']], def:'1'},
  {id:'voicePitch', label:'7. Тембр голоса', type:'select', opts:[['0.8','Низкий'],['1','Обычный'],['1.25','Высокий']], def:'1'},
  {id:'userName', label:'8. Как к вам обращаться', type:'text', def:'Друг'},
  {id:'wiki', label:'9. Поиск фактов в Википедии', type:'select', opts:[['on','Включен'],['off','Только база знаний']], def:'on'},
  {id:'steps', label:'10. Пошаговый разбор в Эксперте', type:'select', opts:[['on','Да'],['off','Нет']], def:'on'},
  {id:'summary', label:'11. Научный вывод в конце', type:'select', opts:[['on','Добавлять'],['off','Не добавлять']], def:'on'},
  {id:'humor', label:'12. Уровень юмора', type:'select', opts:[['med','Средний'],['high','Высокий'],['low','Серьёзный']], def:'med'},
  {id:'quotes', label:'13. Цитаты из Смешариков', type:'select', opts:[['on','Использовать'],['off','Без цитат']], def:'on'},
  {id:'imgStyle', label:'14. Стиль генерации картинок', type:'select', opts:[['cartoon','Мультфильм'],['photo','Фотореализм'],['anime','Аниме'],['space','Космос']], def:'cartoon'},
  {id:'imgSize', label:'15. Формат картинок', type:'select', opts:[['1024/1024','1:1 Квадрат'],['1280/720','16:9 Широкий']], def:'1024/1024'},
  {id:'memory', label:'16. Память контекста беседы', type:'select', opts:[['on','Запоминать тему'],['off','Каждый вопрос заново']], def:'on'},
  {id:'saveHist', label:'17. Сохранять историю чата', type:'select', opts:[['on','Да'],['off','Нет']], def:'on'},
  {id:'showTime', label:'18. Показывать время сообщений', type:'select', opts:[['on','Да'],['off','Нет']], def:'on'},
  {id:'showSlogan', label:'19. Показывать слоган в сообщениях', type:'select', opts:[['on','Да'],['off','Нет']], def:'on'},
  {id:'fontSize', label:'20. Размер текста чата', type:'select', opts:[['14px','Обычный'],['16px','Крупный'],['13px','Компактный']], def:'14px'},
  {id:'creativity', label:'21. Креативность GPT', type:'select', opts:[['high','Высокая'],['norm','Умеренная']], def:'high'},
  {id:'factCheck', label:'22. Проверка точности AI', type:'select', opts:[['on','Строгая'],['off','Свободная']], def:'on'},
  {id:'autoGreet', label:'23. Приветствие при открытии', type:'select', opts:[['on','Да'],['off','Нет']], def:'on'},
  {id:'enterSend', label:'24. Отправка по клавише Enter', type:'select', opts:[['on','Да'],['off','Только кнопкой']], def:'on'}
];

var cfg = {};
var charData = {
  name:'Ваш Лосяш', slogan:'Феноменально!',
  greet:'Приветствую вас, друг мой! Какие научные тайны мы сегодня исследуем?',
  char:'Учёный-астроном из Ромашковой долины, интеллигентный, любит научные термины и бабочек.',
  avatar:'🦌', speech:'sci', style:'balanced', color:'#ff0000',
  extra:'Обожает космос, шахматы, бутерброды и метеорологию.'
};
var savedChars = [];
var lastTopic = '';

var PRESETS = {
  losyash:{name:'Ваш Лосяш',slogan:'Феноменально!',greet:'Приветствую вас, друг мой! Готов к научным открытиям!',char:'Учёный-астроном из Ромашковой долины, интеллигентный и любознательный.',avatar:'🦌',speech:'sci',style:'balanced',color:'#ff0000',extra:'Любит астрономию, шахматы и бутерброды.'},
  krosh:{name:'Крош',slogan:'Ёлки-иголки!',greet:'Привет! Ну что, какие приключения придумаем сегодня?',char:'Непоседливый, весёлый и смелый кролик, обожает морковку и активные игры.',avatar:'🐰',speech:'fun',style:'short',color:'#00aaff',extra:'Никогда не сидит на месте, лучший друг Ёжика.'},
  pin:{name:'Пин',slogan:'О, майн готт!',greet:'Гутен таг! Моя техника готова к любым испытаниям!',char:'Гениальный изобретатель-пингвин, говорит с немецким акцентом, чинит роботов и Шаролёт.',avatar:'🐧',speech:'tech',style:'detailed',color:'#222222',extra:'Создатель Биби, обожает чертежи и моторы.'},
  nyusha:{name:'Нюша',slogan:'Само совершенство!',greet:'Приветик! Правда, я сегодня выгляжу просто потрясающе?',char:'Модница и мечтательница, любит красоту, сладости и романтические истории.',avatar:'🐷',speech:'fun',style:'balanced',color:'#ff4da6',extra:'Следит за модой и любит комплименты.'},
  kopatych:{name:'Копатыч',slogan:'Укуси меня пчела!',greet:'Здорово, сосед! Заходи на чай с душистым мёдом!',char:'Добрый и хозяйственный медведь-огородник, ценит труд, природу и порядок.',avatar:'🐻',speech:'wise',style:'balanced',color:'#c96a1b',extra:'Выращивает лучшие овощи и держит пасеку.'},
  sovunya:{name:'Совунья',slogan:'Физкульт-привет!',greet:'Здравствуй, дорогой! Не забыл сделать утреннюю зарядку?',char:'Мудрая сова-врач и спортсменка, даёт полезные советы по здоровью и рецептам.',avatar:'🦉',speech:'wise',style:'detailed',color:'#7b4dff',extra:'Мастер спорта и хранительница аптечки.'}
};

function safeGet(k){try{return localStorage.getItem(k)}catch(e){return null}}
function safeSet(k,v){try{localStorage.setItem(k,v)}catch(e){}}

function openTab(name){
  var panels = document.querySelectorAll('.panel');
  for(var i=0;i<panels.length;i++) panels[i].classList.remove('active');
  var btns = document.querySelectorAll('.tab-btn');
  for(var j=0;j<btns.length;j++) btns[j].classList.remove('active');
  var p = document.getElementById('tab-'+name);
  var b = document.querySelector('.tab-btn[data-tab="'+name+'"]');
  if(p) p.classList.add('active');
  if(b) b.classList.add('active');
}

function renderSettings(){
  var g = document.getElementById('settingsGrid');
  g.innerHTML = SETTINGS_DEF.map(function(s){
    if(s.type==='select'){
      var opts = s.opts.map(function(o){return '<option value="'+o[0]+'" '+(cfg[s.id]===o[0]?'selected':'')+'>'+o[1]+'</option>'}).join('');
      return '<div class="set-item"><label>'+s.label+'</label><select data-sid="'+s.id+'">'+opts+'</select></div>';
    }
    return '<div class="set-item"><label>'+s.label+'</label><input data-sid="'+s.id+'" value="'+(cfg[s.id]||'')+'"></div>';
  }).join('');
  var els = g.querySelectorAll('select,input');
  for(var i=0;i<els.length;i++){
    els[i].addEventListener('change', function(){
      cfg[this.getAttribute('data-sid')] = this.value;
      safeSet('losyash_v3_cfg', JSON.stringify(cfg));
      applyAll();
    });
  }
}

function applyAll(){
  document.body.classList.toggle('dark', cfg.theme==='dark');
  document.documentElement.style.setProperty('--accent', charData.color || '#ff0000');
  var isDefaultLos = (charData.avatar === '🦌' && charData.name.toLowerCase().indexOf('лосяш') !== -1);
  document.getElementById('hdrSvg').style.display = isDefaultLos ? 'inline-flex' : 'none';
  document.getElementById('hdrAvatar').style.display = isDefaultLos ? 'none' : 'flex';
  document.getElementById('hdrAvatar').textContent = charData.avatar || '🦌';
  document.getElementById('hdrName').textContent = charData.name;
  document.getElementById('hdrSlogan').textContent = charData.slogan;
  document.getElementById('hdrSlogan').style.display = charData.slogan ? 'inline-block' : 'none';
  var mMap = {classic:'Классический Лосяш', ai:'Ваш Лосяш AI', gpt:'Ваш Лосяш GPT'};
  var iMap = {auto:'Авто', expert:'Эксперт x2'};
  var cMap = {chat:'Чат', audio:'Аудио'};
  document.getElementById('hdrInfo').textContent = 'Модель: '+mMap[cfg.model]+' • Интеллект: '+iMap[cfg.intel]+' • Режим: '+cMap[cfg.comm];
  document.getElementById('textInputRow').style.display = cfg.comm==='chat' ? 'flex' : 'none';
  document.getElementById('audioInputRow').style.display = cfg.comm==='audio' ? 'flex' : 'none';
  document.getElementById('chatBox').style.fontSize = cfg.fontSize || '14px';
}

function loadCharForm(){
  document.getElementById('cName').value = charData.name;
  document.getElementById('cSlogan').value = charData.slogan;
  document.getElementById('cGreet').value = charData.greet;
  document.getElementById('cChar').value = charData.char;
  document.getElementById('cAvatar').value = charData.avatar;
  document.getElementById('cSpeech').value = charData.speech;
  document.getElementById('cStyle').value = charData.style;
  document.getElementById('cColor').value = charData.color;
  document.getElementById('cExtra').value = charData.extra;
}

function saveCharacter(silent){
  charData = {
    name: document.getElementById('cName').value.trim() || 'Ваш Лосяш',
    slogan: document.getElementById('cSlogan').value.trim(),
    greet: document.getElementById('cGreet').value.trim() || 'Привет!',
    char: document.getElementById('cChar').value.trim(),
    avatar: document.getElementById('cAvatar').value.trim() || '🦌',
    speech: document.getElementById('cSpeech').value,
    style: document.getElementById('cStyle').value,
    color: document.getElementById('cColor').value,
    extra: document.getElementById('cExtra').value.trim()
  };
  safeSet('losyash_v3_char', JSON.stringify(charData));
  applyAll();
  if(!silent){
    openTab('chat');
    addMsg('ai', charData.greet);
  }
}

function renderSavedChars(){
  var box = document.getElementById('savedCharsList');
  box.innerHTML = savedChars.map(function(c,i){return '<button type="button" class="chip" data-schar="'+i+'">'+c.avatar+' '+c.name+' ('+c.slogan+')</button>'}).join('');
  var btns = box.querySelectorAll('[data-schar]');
  for(var i=0;i<btns.length;i++){
    btns[i].addEventListener('click', function(){
      var idx = parseInt(this.getAttribute('data-schar'));
      Object.assign(charData, savedChars[idx]);
      loadCharForm();
      saveCharacter(false);
    });
  }
}

function esc(s){return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;')}

function addMsg(role, text, imgUrl){
  var box = document.getElementById('chatBox');
  var div = document.createElement('div');
  div.className = 'msg ' + role;
  var now = cfg.showTime==='on' ? ' • ' + new Date().toLocaleTimeString().slice(0,5) : '';
  if(role==='ai'){
    var sl = (cfg.showSlogan==='on' && charData.slogan) ? '<span class="msg-slogan">'+esc(charData.slogan)+'</span>' : '';
    div.innerHTML = '<div class="msg-meta">'+esc(charData.avatar)+' '+esc(charData.name)+' '+sl+now+'</div><div>'+esc(text)+'</div>';
    if(imgUrl){
      var im = document.createElement('img');
      im.src = imgUrl;
      im.style.cssText = 'max-width:100%;border-radius:10px;margin-top:8px;display:block';
      div.appendChild(im);
    }
    if(cfg.tts==='on' || cfg.comm==='audio') speak(text);
  } else {
    div.innerHTML = '<div class="msg-meta">'+esc(cfg.userName||'Вы')+now+'</div><div>'+esc(text)+'</div>';
  }
  box.appendChild(div);
  box.scrollTop = box.scrollHeight;
  if(cfg.saveHist==='on') safeSet('losyash_v3_hist', box.innerHTML);
}

function sendMsg(){
  var inp = document.getElementById('userInput');
  var q = inp.value.trim();
  if(!q) return;
  inp.value = '';
  addMsg('user', q);
  var low = q.toLowerCase();

  if(/^(нарисуй|сгенерируй картинку|картинка)[:\s]/i.test(q)){
    var prompt = q.replace(/^(нарисуй|сгенерируй картинку|картинка)[:\s]*/i,'');
    var url = 'https://image.pollinations.ai/prompt/'+encodeURIComponent(prompt + ', ' + cfg.imgStyle + ' style')+'?width='+cfg.imgSize.split('/')[0]+'&height='+cfg.imgSize.split('/')[1]+'&nologo=true';
    addMsg('ai', 'Готово, '+cfg.userName+'! Вот изображение по запросу «'+prompt+'»:', url);
    return;
  }

  buildReply(q, low).then(function(ans){ addMsg('ai', ans); });
}

function buildReply(q, low){
  var u = cfg.userName || 'Друг';
  var speechPrefix = ({
    sci: cfg.quotes==='on' ? 'Феноменально! ' : '',
    fun: 'Ух ты! ',
    tech: 'О, майн готт! ',
    wise: 'Послушай мудрый совет, ' + u + '. '
  })[charData.speech] || '';

  if(/(кто ты|как тебя зовут|расскажи о себе|твой характер)/.test(low)){
    return Promise.resolve(speechPrefix+'Я — '+charData.name+' («'+charData.slogan+'»). '+charData.char+' Мои особенности: '+charData.extra);
  }
  if(/(привет|здравствуй|хай|добрый день)/.test(low)) return Promise.resolve(charData.greet);
  if(/факт/.test(low)){
    var facts = [
      'Свет от Солнца долетает до Земли примерно за 8 минут и 20 секунд.',
      'На Венере сутки длиннее, чем венерианский год!',
      'Бабочки пробуют пищу лапками, потому что там находятся их вкусовые рецепторы.',
      'В космосе полная тишина, так как там нет воздуха для передачи звуковых волн.'
    ];
    return Promise.resolve(speechPrefix + facts[Math.floor(Math.random()*facts.length)]);
  }

  var query = (/^(подробнее|ещё|дальше)$/.test(low) && lastTopic) ? lastTopic : (lastTopic = q);
  var finish = function(wikiText){
    var body = wikiText || ('Интересный вопрос про «'+query+'», '+u+'! С точки зрения моего опыта ('+charData.char+'), это заслуживает внимательного изучения.');
    if(cfg.model==='gpt' && cfg.creativity==='high'){
      body += '\n\n💡 Идея от '+charData.name+' GPT: можно взглянуть на тему «'+query+'» творчески и придумать целый эксперимент или историю в Ромашковой долине!';
    } else if(cfg.model==='ai' && cfg.factCheck==='on'){
      body = '📊 Аналитический ответ ('+charData.name+' AI):\n' + body;
    }
    if(cfg.intel==='expert'){
      if(cfg.steps==='on') body += '\n\n🔍 Экспертный разбор (уровень x2):\n1. Суть вопроса: «'+query+'».\n2. Ключевой механизм: явление связано с фундаментальными закономерностями природы и логики.\n3. Практика: эти знания помогают глубже понимать устройство мира.';
      if(cfg.summary==='on') body += '\n\n📌 Научный вывод: тема «'+query+'» полностью подтверждена и структурирована.';
    }
    return speechPrefix + body;
  };

  if(cfg.wiki!=='on') return Promise.resolve(finish(''));

  return fetch('https://ru.wikipedia.org/w/api.php?action=query&list=search&srsearch='+encodeURIComponent(query)+'&format=json&origin=*')
    .then(function(r){return r.json();})
    .then(function(sData){
      if(sData.query && sData.query.search && sData.query.search.length){
        var title = sData.query.search[0].title;
        var limit = cfg.intel==='expert' ? 950 : 380;
        return fetch('https://ru.wikipedia.org/w/api.php?action=query&prop=extracts&exintro&explaintext&exchars='+limit+'&titles='+encodeURIComponent(title)+'&format=json&origin=*')
          .then(function(r2){return r2.json();})
          .then(function(eData){
            var pages = eData.query.pages;
            var pid = Object.keys(pages)[0];
            return finish((pages[pid] && pages[pid].extract) ? pages[pid].extract.trim() : '');
          });
      }
      return finish('');
    })
    .catch(function(){ return finish(''); });
}

function speak(text){
  if(!window.speechSynthesis) return;
  speechSynthesis.cancel();
  var u = new SpeechSynthesisUtterance(text.replace(/[#*📊🔍📌💡]/g,''));
  u.lang = 'ru-RU';
  u.rate = parseFloat(cfg.voiceRate||'1');
  u.pitch = parseFloat(cfg.voicePitch||'1');
  speechSynthesis.speak(u);
}

function startVoice(targetId){
  var SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if(!SR){ alert('Голосовой ввод поддерживается в Яндекс Браузере.'); return; }
  var r = new SR();
  r.lang = 'ru-RU';
  r.onresult = function(e){
    document.getElementById(targetId).value = e.results[0][0].transcript;
    if(targetId==='userInput') sendMsg();
  };
  r.start();
}

var vAnim = null, vPlaying = false, vStart = 0, vDuration = 10, vParticles = [];
function initParticles(){
  vParticles = [];
  for(var i=0;i<70;i++) vParticles.push({x:Math.random(),y:Math.random(),r:1+Math.random()*3,sp:0.15+Math.random()*0.6});
}
function renderFrame(t, dur){
  var cvs = document.getElementById('videoCanvas');
  var ctx = cvs.getContext('2d');
  var w = cvs.width, h = cvs.height;
  var style = document.getElementById('vStyle').value;
  var cam = document.getElementById('vCam').value;
  var fx = document.getElementById('vFx').value;
  var prompt = document.getElementById('vPrompt').value || 'Ромашкова долина';
  var prog = t / dur;
  document.getElementById('vTimer').textContent = '00:'+String(Math.floor(t)).padStart(2,'0')+' / 00:'+String(dur).padStart(2,'0');

  var grd = ctx.createLinearGradient(0,0,0,h);
  if(style==='space'){grd.addColorStop(0,'#050818');grd.addColorStop(1,'#182454');}
  else if(style==='cyber'){grd.addColorStop(0,'#16082b');grd.addColorStop(1,'#ff007f');}
  else if(style==='nature'){grd.addColorStop(0,'#ff7e5f');grd.addColorStop(1,'#feb47b');}
  else if(style==='retro'){grd.addColorStop(0,'#3b2f2f');grd.addColorStop(1,'#8c6d46');}
  else {grd.addColorStop(0,'#4facfe');grd.addColorStop(1,'#a8edea');}
  ctx.fillStyle = grd;
  ctx.fillRect(0,0,w,h);

  ctx.save();
  if(cam==='zoom'){
    var sc = 1 + prog*0.25;
    ctx.translate(w/2,h/2); ctx.scale(sc,sc); ctx.translate(-w/2,-h/2);
  }
  ctx.fillStyle = style==='cartoon' ? 'rgba(255,255,255,0.75)' : '#fff';
  for(var i=0;i<vParticles.length;i++){
    var p = vParticles[i];
    var px = ((p.x + t*p.sp*0.15)%1)*w;
    var py = ((p.y + Math.sin(t+p.x*5)*0.03)%1)*h*0.75;
    ctx.beginPath(); ctx.arc(px,py,p.r,0,Math.PI*2); ctx.fill();
  }
  var sunX = cam==='pan' ? w*(0.2 + prog*0.6) : w*0.75;
  var sunY = h*0.25 + Math.sin(t*1.5)*10;
  ctx.fillStyle = style==='space' ? '#ffd166' : '#ffdd00';
  ctx.beginPath(); ctx.arc(sunX, sunY, 34, 0, Math.PI*2); ctx.fill();

  ctx.fillStyle = style==='space' ? '#132a46' : (style==='cyber' ? '#0d1b2a' : '#43aa8b');
  ctx.beginPath(); ctx.moveTo(0,h);
  for(var x=0;x<=w;x+=20){
    var offset = cam==='pan' ? t*40 : 0;
    ctx.lineTo(x, h*0.72 + Math.sin((x+offset)*0.012)*22);
  }
  ctx.lineTo(w,h); ctx.fill();

  var rx = w*(0.15 + prog*0.7);
  var ry = h*0.48 + Math.sin(t*3)*18;
  ctx.font = '38px sans-serif';
  ctx.fillText(style==='space'?'🚀':'🎈', rx, ry);
  ctx.restore();

  if(fx!=='clean'){
    ctx.fillStyle = 'rgba(0,0,0,0.55)';
    ctx.fillRect(16, h-54, w-32, 38);
    ctx.fillStyle = '#fff';
    ctx.font = 'bold 14px sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText(charData.name+': '+prompt.slice(0,58), w/2, h-30);
    ctx.textAlign = 'left';
  }
}
function loopVideo(now){
  if(!vPlaying) return;
  if(!now) now = performance.now();
  var elapsed = (now - vStart)/1000;
  if(elapsed >= vDuration){ renderFrame(vDuration, vDuration); vPlaying = false; return; }
  renderFrame(elapsed, vDuration);
  vAnim = requestAnimationFrame(loopVideo);
}

for(var s=0;s<SETTINGS_DEF.length;s++) cfg[SETTINGS_DEF[s].id]=SETTINGS_DEF[s].def;
var sc = safeGet('losyash_v3_cfg');
if(sc){try{Object.assign(cfg,JSON.parse(sc))}catch(e){}}
var sch = safeGet('losyash_v3_char');
if(sch){try{Object.assign(charData,JSON.parse(sch))}catch(e){}}
var scl = safeGet('losyash_v3_chars_list');
if(scl){try{savedChars=JSON.parse(scl)}catch(e){}}
renderSettings();
loadCharForm();
applyAll();
renderSavedChars();
var hist = cfg.saveHist==='on' ? safeGet('losyash_v3_hist') : null;
if(hist) document.getElementById('chatBox').innerHTML = hist;
else if(cfg.autoGreet==='on') addMsg('ai', charData.greet);
initParticles(); renderFrame(0, 10);

document.getElementById('backLosBtn').addEventListener('click', function(){ document.getElementById('backModal').classList.add('open'); });
document.getElementById('backNoBtn').addEventListener('click', function(){ document.getElementById('backModal').classList.remove('open'); });
document.getElementById('backYesBtn').addEventListener('click', function(){ window.location.href = 'losyandex_main.html'; });

var tBtns = document.querySelectorAll('.tab-btn');
for(var i=0;i<tBtns.length;i++){
  tBtns[i].addEventListener('click', function(){ openTab(this.getAttribute('data-tab')); });
}

var aBtns = document.querySelectorAll('[data-ask]');
for(var j=0;j<aBtns.length;j++){
  aBtns[j].addEventListener('click', function(){
    document.getElementById('userInput').value = this.getAttribute('data-ask');
    sendMsg();
  });
}

document.getElementById('clearChatBtn').addEventListener('click', function(){
  document.getElementById('chatBox').innerHTML = '';
  safeSet('losyash_v3_hist', '');
  addMsg('ai', charData.greet);
});

document.getElementById('sendBtn').addEventListener('click', sendMsg);
document.getElementById('userInput').addEventListener('keydown', function(e){ if(e.key==='Enter' && cfg.enterSend==='on') sendMsg(); });
document.getElementById('voiceBtn').addEventListener('click', function(){ startVoice('userInput'); });
document.getElementById('bigVoiceBtn').addEventListener('click', function(){ startVoice('userInput'); });
document.getElementById('stopTtsBtn').addEventListener('click', function(){ if(window.speechSynthesis) speechSynthesis.cancel(); });

var pBtns = document.querySelectorAll('[data-preset]');
for(var k=0;k<pBtns.length;k++){
  pBtns[k].addEventListener('click', function(){
    Object.assign(charData, PRESETS[this.getAttribute('data-preset')]);
    loadCharForm();
    saveCharacter(true);
  });
}
document.getElementById('saveCharBtn').addEventListener('click', function(){ saveCharacter(false); });
document.getElementById('addCharListBtn').addEventListener('click', function(){
  saveCharacter(true);
  savedChars.push(Object.assign({}, charData));
  safeSet('losyash_v3_chars_list', JSON.stringify(savedChars));
  renderSavedChars();
});

document.getElementById('vDur').addEventListener('input', function(){ document.getElementById('vDurVal').textContent = this.value; });
document.getElementById('voiceVideoBtn').addEventListener('click', function(){ startVoice('vPrompt'); });
document.getElementById('genVideoBtn').addEventListener('click', function(){
  vDuration = Math.min(30, Math.max(4, parseInt(document.getElementById('vDur').value)||10));
  var ratio = document.getElementById('vRatio').value;
  var cvs = document.getElementById('videoCanvas');
  if(ratio==='16:9'){cvs.width=640;cvs.height=360;}
  else if(ratio==='9:16'){cvs.width=320;cvs.height=520;}
  else {cvs.width=440;cvs.height=440;}
  initParticles();
  vStart = performance.now();
  vPlaying = true;
  if(vAnim) cancelAnimationFrame(vAnim);
  loopVideo();
});
document.getElementById('toggleVideoBtn').addEventListener('click', function(){
  if(vPlaying) vPlaying = false;
  else { vStart = performance.now(); vPlaying = true; loopVideo(); }
});
document.getElementById('restartVideoBtn').addEventListener('click', function(){
  vStart = performance.now(); vPlaying = true; loopVideo();
});
document.getElementById('dlFrameBtn').addEventListener('click', function(){
  var a = document.createElement('a');
  a.download = 'losyash_video_frame.png';
  a.href = document.getElementById('videoCanvas').toDataURL('image/png');
  a.click();
});

document.getElementById('resetSetBtn').addEventListener('click', function(){
  for(var m=0;m<SETTINGS_DEF.length;m++) cfg[SETTINGS_DEF[m].id]=SETTINGS_DEF[m].def;
  safeSet('losyash_v3_cfg', JSON.stringify(cfg));
  renderSettings();
  applyAll();
});

</script>
</body>
</html>
