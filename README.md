<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Макс Воронков · 07.07.1999 · цифровой след</title>
<style>
  :root {
    --md-primary: #FF6B6B;
    --md-on-primary: #2B0A0A;
    --md-primary-container: #3A1416;
    --md-on-primary-container: #FFDAD6;

    --md-secondary-container: #2E1A1B;
    --md-on-secondary-container: #F2D7D5;

    --md-tertiary-container: #4A1E20;
    --md-on-tertiary-container: #FFD8D2;

    --md-surface: #0E0E10;
    --md-surface-dim: #08080A;
    --md-surface-container-lowest: #08080A;
    --md-surface-container-low: #141416;
    --md-surface-container: #1A1A1D;
    --md-surface-container-high: #222226;
    --md-surface-container-highest: #2B2B30;

    --md-on-surface: #EDEDED;
    --md-on-surface-variant: #B8B3B3;
    --md-outline: #7A7272;
    --md-outline-variant: #3A3535;

    --md-radius-xs: 8px;
    --md-radius-sm: 12px;
    --md-radius-md: 16px;
    --md-radius-lg: 24px;
    --md-radius-xl: 28px;
    --md-radius-full: 999px;

    --md-elev-1: 0 1px 2px rgba(0,0,0,.5), 0 1px 3px rgba(211,47,47,.08);
    --md-elev-2: 0 2px 8px rgba(0,0,0,.6), 0 2px 6px rgba(211,47,47,.12);
    --md-elev-3: 0 6px 16px rgba(0,0,0,.7), 0 4px 8px rgba(211,47,47,.15);

    --md-font: "Roboto", "Segoe UI", system-ui, -apple-system, sans-serif;
    --md-mono: "Roboto Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  }

  @page { size: A4 portrait; margin: 12mm; }
  * { box-sizing: border-box; }

  html, body {
    margin: 0;
    padding: 0;
    background: var(--md-surface);
    color: var(--md-on-surface);
    font-family: var(--md-font);
    font-size: 14px;
    line-height: 1.5;
    -webkit-font-smoothing: antialiased;
  }

  body { padding: 24px 16px 48px; }
  .wrap { max-width: 920px; margin: 0 auto; }

  /* === Header === */
  .header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 16px;
    padding: 24px 28px;
    margin-bottom: 20px;
    background: linear-gradient(135deg, var(--md-primary-container), #2A0F10);
    color: var(--md-on-primary-container);
    border-radius: var(--md-radius-xl);
    box-shadow: var(--md-elev-2);
    position: relative;
    overflow: hidden;
  }
  .header::after {
    content: "";
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at 85% 15%, rgba(255,107,107,.18), transparent 55%);
    pointer-events: none;
  }

  h1 {
    margin: 0;
    font-size: 24px;
    font-weight: 500;
    letter-spacing: .1px;
    line-height: 1.25;
    color: #FFF;
  }

  .subtitle {
    margin-top: 6px;
    font-size: 13px;
    color: var(--md-on-primary-container);
    opacity: .8;
  }

  .avatar {
    flex: 0 0 auto;
    width: 56px;
    height: 56px;
    border-radius: var(--md-radius-full);
    background: var(--md-primary);
    color: var(--md-on-primary);
    display: grid;
    place-items: center;
    font-size: 20px;
    font-weight: 700;
    box-shadow: 0 0 0 4px rgba(255,107,107,.18), var(--md-elev-2);
    z-index: 1;
  }

  /* === Section titles === */
  .section-title {
    display: flex;
    align-items: center;
    gap: 10px;
    margin: 28px 0 12px;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: .8px;
    text-transform: uppercase;
    color: var(--md-primary);
  }
  .section-title::before {
    content: "";
    width: 8px;
    height: 8px;
    border-radius: var(--md-radius-full);
    background: var(--md-primary);
    box-shadow: 0 0 10px rgba(255,107,107,.6);
    flex: 0 0 auto;
  }

  /* === Cards === */
  .stack { display: flex; flex-direction: column; gap: 12px; }

  .card {
    background: var(--md-surface-container-low);
    border-radius: var(--md-radius-lg);
    padding: 16px 20px;
    box-shadow: var(--md-elev-1);
    border: 1px solid rgba(255,107,107,.06);
    transition: box-shadow .2s ease, background .2s ease, border-color .2s ease;
    break-inside: avoid;
  }
  .card:hover {
    box-shadow: var(--md-elev-2);
    background: var(--md-surface-container);
    border-color: rgba(255,107,107,.18);
  }

  .card-title {
    font-size: 13px;
    font-weight: 500;
    color: var(--md-primary);
    margin-bottom: 6px;
    letter-spacing: .1px;
  }

  .card-body {
    font-size: 13.5px;
    color: var(--md-on-surface-variant);
    word-break: break-word;
  }

  .mono {
    font-family: var(--md-mono);
    color: #FFF;
    font-size: 13px;
    letter-spacing: -.1px;
  }

  .small { font-size: 11.5px; color: var(--md-outline); }

  /* === Chips === */
  .tags { margin-top: 10px; display: flex; flex-wrap: wrap; gap: 6px; }

  .tag-item {
    font-size: 11px;
    font-weight: 500;
    color: var(--md-on-secondary-container);
    background: var(--md-secondary-container);
    padding: 5px 12px;
    border-radius: var(--md-radius-full);
    line-height: 1.2;
    white-space: nowrap;
    border: 1px solid rgba(255,107,107,.10);
  }

  .tag-item.accent {
    background: var(--md-primary);
    color: var(--md-on-primary);
    border-color: transparent;
    box-shadow: 0 0 12px rgba(255,107,107,.35);
  }

  .tag-item.warn {
    background: var(--md-tertiary-container);
    color: var(--md-on-tertiary-container);
    border-color: rgba(255,107,107,.25);
  }

  /* === Divider === */
  .divider {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--md-outline-variant), transparent);
    margin: 32px 0 16px;
  }

  /* === Footer === */
  .footer {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    font-size: 12px;
    color: var(--md-outline);
    padding: 16px 4px 0;
  }

  .author {
    color: var(--md-on-primary-container);
    background: var(--md-primary-container);
    font-weight: 500;
    letter-spacing: .3px;
    padding: 6px 14px;
    border-radius: var(--md-radius-full);
    font-size: 12px;
    border: 1px solid rgba(255,107,107,.25);
  }

  /* === Tables === */
  table {
    width: 100%;
    border-collapse: separate;
    border-spacing: 0;
    font-size: 12.5px;
    margin-top: 8px;
    overflow: hidden;
    border-radius: var(--md-radius-sm);
  }
  th, td {
    padding: 9px 12px;
    text-align: left;
    vertical-align: top;
    border: none;
  }
  th {
    color: #FFDAD6;
    background: var(--md-primary-container);
    font-weight: 500;
    font-size: 11.5px;
    letter-spacing: .3px;
  }
  tr:nth-child(even) td { background: var(--md-surface-container-low); }
  tr:nth-child(odd) td { background: var(--md-surface-container-high); }
  td { color: var(--md-on-surface-variant); }

  /* === Image card === */
  .media {
    display: grid;
    grid-template-columns: 140px 1fr;
    gap: 16px;
    align-items: start;
  }
  .media img {
    width: 100%;
    border-radius: var(--md-radius-md);
    border: 1px solid var(--md-outline-variant);
    display: block;
  }
  @media (max-width: 560px) {
    .media { grid-template-columns: 1fr; }
  }

  /* === Print === */
  @media print {
    html, body {
      background: #0E0E10 !important;
      -webkit-print-color-adjust: exact;
      print-color-adjust: exact;
    }
    body { padding: 0; }
    .card { box-shadow: none; }
  }

  /* === Responsive === */
  @media (max-width: 560px) {
    body { padding: 16px 10px 32px; }
    .header { padding: 20px; flex-direction: column; align-items: flex-start; }
    .avatar { order: -1; }
    h1 { font-size: 20px; }
    .footer { flex-direction: column; align-items: flex-start; }
  }
</style>
</head>
<body>

<div class="wrap">

  <div class="header">
    <div>
      <h1>Макс Воронков</h1>
      <div class="subtitle">07.07.1999 · цифровой след · IP, устройство, геолокация, мессенджеры</div>
    </div>
    <div class="avatar">МВ</div>
  </div>

  <!-- ================= ИСХОДНЫЕ ДАННЫЕ ================= -->

  <div class="section-title">1. Исходные данные</div>
  <div class="stack">
    <div class="card">
      <div class="media">
        <img src="data:image/svg+xml;utf8,
          <svg xmlns='http://www.w3.org/2000/svg' width='280' height='200'>
            <rect width='280' height='200' fill='%23141416'/>
            <text x='20' y='40' fill='%23FF6B6B' font-family='monospace' font-size='12'>pasted image</text>
            <text x='20' y='64' fill='%237A7272' font-family='monospace' font-size='11'>2026121412...</text>
            <rect x='20' y='90' width='240' height='90' fill='%23222226'/>
            <text x='30' y='115' fill='%23B8B3B3' font-family='monospace' font-size='10'>фото дома / двора</text>
            <text x='30' y='135' fill='%237A7272' font-family='monospace' font-size='10'>вставлено как доказательство</text>
          </svg>" alt="Исходное изображение">
        <div>
          <div class="card-title">Исходное изображение</div>
          <div class="card-body">
            Вставленное изображение <span class="mono">2026121412...</span> — используется как привязка к местности и как основание для запроса цифрового следа.<br>
            <span class="small">На схеме — фото дома/двора, по которому выстраивается связь с IP и геолокацией.</span>
          </div>
          <div class="tags">
            <span class="tag-item accent">исходник</span>
            <span class="tag-item">фото</span>
            <span class="tag-item">геопривязка</span>
          </div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Личность</div>
      <div class="card-body">
        ФИО: <span class="mono">Макс Воронков</span><br>
        Дата рождения: <span class="mono">07.07.1999</span><br>
        Возраст: <span class="mono">26</span> (по состоянию на 2026)<br>
        <span class="small">В чатах также фигурирует: «Он Макс 22:57», «Воронков 22:57»</span>
      </div>
      <div class="tags">
        <span class="tag-item accent">основная личность</span>
        <span class="tag-item">07.07.1999</span>
      </div>
    </div>
  </div>

  <!-- ================= СЕТЬ И IP ================= -->

  <div class="section-title">2. Сеть и IP</div>
  <div class="stack">
    <div class="card">
      <div class="card-title">IP и провайдер</div>
      <div class="card-body">
        IP-адрес: <span class="mono">94.77.33.109</span><br>
        Диапазон: <span class="mono">94.77.32.0 – 94.77.63.255</span><br>
        Провайдер: <span class="mono">T2RU-SUBSCRIBER-POOL-NET</span><br>
        Автономная система: <span class="mono">AS48092</span>
      </div>
      <div class="tags">
        <span class="tag-item">IP</span>
        <span class="tag-item">AS48092</span>
        <span class="tag-item">T2RU</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">ISP и устройство</div>
      <div class="card-body">
        ISP: <span class="mono">T2 Mobile LLC</span><br>
        ОС: <span class="mono">Android 14 ARM</span><br>
        Устройство: <span class="mono">Realme C53</span><br>
        Браузер: <span class="mono">Yandex Browser 25.10.1.123.00</span>
      </div>
      <div class="tags">
        <span class="tag-item">Realme C53</span>
        <span class="tag-item">Android 14</span>
        <span class="tag-item">Yandex Browser</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Геолокация</div>
      <div class="card-body">
        Страна: <span class="mono">Россия</span><br>
        Локация: <span class="mono">Большой Перелаз</span><br>
        Район: <span class="mono">Кумёнский район</span><br>
        Область: <span class="mono">Кировская область</span>
      </div>
      <div class="tags">
        <span class="tag-item">Россия</span>
        <span class="tag-item">Кировская обл.</span>
        <span class="tag-item">Большой Перелаз</span>
        <span class="tag-item">Кумёнский район</span>
      </div>
    </div>
  </div>

  <!-- ================= ТЕЛЕФОН И МЕССЕНДЖЕРЫ ================= -->

  <div class="section-title">3. Телефон и мессенджеры</div>
  <div class="stack">
    <div class="card">
      <div class="card-title">Телефон</div>
      <div class="card-body">
        Номер: <span class="mono">89001665407</span><br>
        Регион: <span class="mono">Ставропольский край</span><br>
        Перенос номера: <span class="mono">не был перенесён к другому оператору</span><br>
        <span class="small">Телефонная книга: Игорь Рабочий, Макс Воронков</span>
      </div>
      <div class="tags">
        <span class="tag-item">89001665407</span>
        <span class="tag-item">Ставропольский край</span>
        <span class="tag-item">без переноса</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Telegram</div>
      <div class="card-body">
        ID: <span class="mono">8065205862</span><br>
        <span class="small">Указан в переписке как «tg id»</span>
      </div>
      <div class="tags">
        <span class="tag-item">Telegram</span>
        <span class="tag-item">8065205862</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">MAX</div>
      <div class="card-body">
        Профиль: <span class="mono">https://max.ru/+79001665407</span><br>
        <span class="small">Привязан к номеру 89001665407</span>
      </div>
      <div class="tags">
        <span class="tag-item">MAX</span>
        <span class="tag-item">+79001665407</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Одноклассники</div>
      <div class="card-body">
        Профиль: <span class="mono">https://ok.ru/profile/547508557560/about</span><br>
        <span class="small">Дополнительно: «Родился 7 июля 1994 (36 лет)» — расхождение с основной датой 07.07.1999</span>
      </div>
      <div class="tags">
        <span class="tag-item warn">расхождение даты рождения</span>
        <span class="tag-item">OK.ru</span>
      </div>
    </div>
  </div>

  <!-- ================= СООБЩЕНИЯ ================= -->

  <div class="section-title">4. Сообщения, похожие на возраст</div>
  <div class="stack">
    <div class="card">
      <div class="card-title">Фрагменты переписки</div>
      <div class="card-body">
        «А серьезно мне 30 с хум большим, точную дату не говорю»<br>
        <span class="small">Дата: 27 июн · ссылка t.me/c/1966140920/2451130</span><br><br>
        «До 40 мне еще 6 лет ждать»<br>
        <span class="small">Дата: 27 июн · ссылка t.me/c/1966140920/2451130</span>
      </div>
      <div class="tags">
        <span class="tag-item">возраст</span>
        <span class="tag-item">переписка</span>
        <span class="tag-item">27 июн</span>
      </div>
    </div>
  </div>

  <!-- ================= ПАСПОРТ ================= -->

  <div class="section-title">5. Документы</div>
  <div class="stack">
    <div class="card">
      <div class="card-title">Паспорт</div>
      <div class="card-body">
        <span class="mono">ПАСПОРТ: СНИГРИМЫ</span><br>
        <span class="small">На схеме указано как «ПАСПОРТ: СНИГРИМЫ» — по-видимому, черновая подпись/метка. Требует уточнения.</span>
      </div>
      <div class="tags">
        <span class="tag-item warn">требует уточнения</span>
      </div>
    </div>
  </div>

  <!-- ================= СВЯЗИ ================= -->

  <div class="section-title">6. Связи и контекст</div>
  <div class="stack">
    <div class="card">
      <div class="card-title">Связи на схеме</div>
      <div class="card-body">
        «Макс Воронков» ↔ «07.07.1999» ↔ «телефонная книга: Игорь Рабочий, Макс Воронков» ↔ «89001665407»<br>
        «89001665407» → Telegram ID 8065205862<br>
        «89001665407» → MAX max.ru/+79001665407<br>
        «89001665407» → OK ok.ru/profile/547508557560/about<br>
        «89001665407» → «Перенос номера: не был перенесён к другому оператору»<br>
        «89001665407» → «Регион: Ставропольский край»
      </div>
      <div class="tags">
        <span class="tag-item">связи</span>
        <span class="tag-item">телефонная книга</span>
        <span class="tag-item">мессенджеры</span>
      </div>
    </div>

    <div class="card">
      <div class="card-title">Примечание</div>
      <div class="card-body">
        На схеме есть два временных маркера в чатах: «Он Макс 22:57» и «Воронков 22:57». Вероятно, это время сообщений или метки в переписке.
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <div class="footer">
    <div>Сформировано · 25.12.2026</div>
    <div class="author">txtkilled</div>
  </div>

</div>

</body>
</html>
