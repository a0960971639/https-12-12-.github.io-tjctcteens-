# https-12-12-.github.io-tjctcteens-
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>福音成功嶺｜活動報到</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@500;700&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-page: #F4F0E6;
      --bg-card: #FAF8F2;
      --bg-tab: #EBE4D3;
      --bg-highlight-green: #E5ECE4;
      --bg-highlight-yellow: #FBF5E4;
      --primary-green: #274937;
      --accent-gold: #C89D54;
      --text-main: #232B24;
      --text-sub: #6D6B62;
      --border-color: #2B362C;
      --border-light: #D6CFC0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: #E7E1D3;
      color: var(--text-main);
      font-family: 'Noto Sans TC', sans-serif;
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .app-container {
      width: 100%;
      max-width: 440px;
      background-color: var(--bg-page);
      min-height: 100vh;
      border-left: 1px solid var(--border-light);
      border-right: 1px solid var(--border-light);
      padding-bottom: 48px;
    }

    /* 頂部標題列 */
    header {
      padding: 16px 16px 14px;
      background-color: var(--bg-card);
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-badge {
      width: 38px;
      height: 38px;
      background-color: var(--primary-green);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .brand-text h1 {
      font-size: 17px;
      font-weight: 900;
      letter-spacing: 0.5px;
      line-height: 1.25;
    }

    .brand-text p {
      font-size: 11.5px;
      color: var(--text-sub);
      margin-top: 2px;
      font-weight: 500;
    }

    .checkin-pill {
      border: 1px solid var(--border-color);
      background-color: var(--bg-page);
      padding: 5px 9px;
      font-size: 12px;
      font-weight: 700;
      white-space: nowrap;
    }

    /* 點狀分隔線 */
    .dotted-divider {
      height: 6px;
      background-image: radial-gradient(var(--primary-green) 1.5px, transparent 1.5px);
      background-size: 8px 6px;
      background-position: center;
      border-top: 1px solid var(--border-light);
      border-bottom: 1px solid var(--border-light);
      background-color: var(--bg-page);
    }

    /* 三大主分頁 */
    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background-color: var(--bg-tab);
      border-bottom: 1px solid var(--border-light);
    }

    .tab-btn {
      border: none;
      background: transparent;
      padding: 13px 4px;
      font-size: 13.5px;
      font-weight: 700;
      color: var(--text-main);
      cursor: pointer;
      border-bottom: 3px solid transparent;
      font-family: inherit;
      transition: all 0.15s ease;
    }

    .tab-btn.active {
      background-color: var(--primary-green);
      color: #FFFFFF;
      border-bottom: 3px solid var(--accent-gold);
    }

    .content-area {
      padding: 14px;
    }

    /* 我在這裡即時卡片 */
    .now-card {
      background-color: #ECECE3;
      border: 1.5px solid var(--border-color);
      padding: 14px;
      margin-bottom: 14px;
      position: relative;
    }

    .now-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 12px;
      font-weight: 700;
    }

    .live-clock {
      font-family: 'JetBrains Mono', monospace;
      font-size: 13.5px;
      font-weight: 700;
    }

    .now-time-range {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      color: var(--text-sub);
      margin-top: 4px;
      font-weight: 700;
    }

    .now-main {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 6px 0 12px;
      gap: 10px;
    }

    .now-location {
      font-size: 22px;
      font-weight: 900;
      letter-spacing: 0.5px;
    }

    .now-subtitle {
      font-size: 13.5px;
      font-weight: 700;
      margin-top: 3px;
    }

    .now-icon-box {
      width: 44px;
      height: 44px;
      border: 1.5px solid var(--border-color);
      background-color: #DCE9E2;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .now-footer {
      border-top: 1px solid #C5C2B6;
      padding-top: 10px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .next-stop {
      font-size: 12px;
      font-weight: 700;
      color: var(--text-main);
    }

    .btn-back-now {
      align-self: flex-end;
      border: 1px solid var(--border-color);
      background-color: var(--bg-card);
      padding: 5px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
    }

    /* 通用卡片 */
    .card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-light);
      padding: 14px;
      margin-bottom: 12px;
    }

    .card-yellow {
      background-color: var(--bg-highlight-yellow);
      border: 1.5px solid #B7985B;
    }

    .tag-label {
      font-size: 12px;
      font-weight: 700;
      color: #8E6B23;
      margin-bottom: 6px;
    }

    .group-title {
      font-size: 18px;
      font-weight: 900;
      margin-bottom: 6px;
    }

    .group-meta {
      font-size: 13px;
      font-weight: 700;
      margin-bottom: 10px;
    }

    .group-note {
      border-top: 1px solid #DFD4BC;
      padding-top: 8px;
      font-size: 12px;
      color: var(--text-sub);
      font-weight: 500;
    }

    /* 個人報到狀態 */
    .personal-status {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-light);
    }

    .person-info {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 13px;
      font-weight: 700;
    }

    .person-name {
      font-size: 17px;
      font-weight: 900;
    }

    .badge-fellowship {
      background-color: #DCD7C9;
      padding: 2px 6px;
      font-size: 11px;
      font-weight: 700;
    }

    .checkin-timestamp {
      font-size: 11px;
      color: var(--text-sub);
      font-family: 'JetBrains Mono', monospace;
    }

    .accordion-toggle {
      padding-top: 10px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 6px;
      user-select: none;
    }

    .accordion-body {
      display: none;
      margin-top: 8px;
      padding: 8px 10px;
      background-color: var(--bg-page);
      font-size: 12.5px;
      line-height: 1.6;
    }

    .accordion-body.open {
      display: block;
    }

    /* 今日行程區塊 */
    .section-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin: 18px 0 12px;
    }

    .section-title {
      font-size: 17px;
      font-weight: 900;
    }

    .period-filters {
      display: flex;
      gap: 4px;
    }

    .period-btn {
      border: 1px solid var(--border-light);
      background-color: var(--bg-card);
      padding: 4px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
    }

    .period-btn.active {
      background-color: var(--primary-green);
      color: #fff;
      border-color: var(--primary-green);
    }

    /* 時間軸列表 */
    .timeline {
      position: relative;
      padding-left: 18px;
    }

    .timeline::before {
      content: '';
      position: absolute;
      left: 4px;
      top: 12px;
      bottom: 12px;
      width: 1.5px;
      background-color: #C7C0B0;
    }

    .timeline-item {
      position: relative;
      background-color: var(--bg-card);
      border: 1px solid var(--border-light);
      padding: 12px;
      margin-bottom: 10px;
      display: flex;
      gap: 12px;
      align-items: flex-start;
    }

    .timeline-item.is-now {
      border: 1.5px solid var(--border-color);
      background-color: #F4F5EE;
    }

    .timeline-dot {
      position: absolute;
      left: -18px;
      top: 18px;
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background-color: var(--bg-page);
      border: 2px solid #8E8A7E;
    }

    .timeline-item.is-now .timeline-dot {
      border-color: var(--primary-green);
      background-color: var(--primary-green);
    }

    .item-icon {
      width: 36px;
      height: 36px;
      border: 1px solid var(--border-light);
      background-color: var(--bg-page);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .item-time {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      font-weight: 700;
      line-height: 1.3;
      min-width: 44px;
    }

    .item-time span {
      display: block;
      color: var(--text-sub);
      font-weight: 500;
    }

    .item-detail {
      flex: 1;
    }

    .now-badge-inline {
      display: inline-block;
      border: 1px solid var(--border-color);
      font-size: 11px;
      font-weight: 700;
      padding: 1px 6px;
      margin-bottom: 4px;
      background-color: #fff;
    }

    .item-loc {
      font-size: 14.5px;
      font-weight: 900;
    }

    .item-desc {
      font-size: 12.5px;
      color: var(--text-sub);
      margin-top: 2px;
      font-weight: 500;
    }

    .desc-link {
      display: inline-block;
      margin-top: 6px;
      font-size: 12px;
      color: var(--text-main);
      text-decoration: underline;
      cursor: pointer;
      font-weight: 700;
    }

    /* 中午交通卡片 */
    .bus-section {
      border: 1.5px solid var(--border-color);
      background-color: var(--bg-card);
      padding: 12px;
      margin: 14px 0;
    }

    .bus-section-title {
      font-size: 14px;
      font-weight: 900;
      margin-bottom: 10px;
    }

    .bus-card {
      border: 1px solid var(--border-light);
      padding: 12px;
      margin-bottom: 10px;
      display: flex;
      gap: 12px;
      align-items: center;
      background-color: #FAF8F2;
    }

    .bus-card:last-child {
      margin-bottom: 0;
    }

    .bus-card.my-bus {
      background-color: var(--bg-highlight-green);
      border: 1.5px solid var(--primary-green);
    }

    .my-bus-tag {
      display: inline-block;
      background-color: #7D9889;
      color: #fff;
      font-size: 10.5px;
      font-weight: 700;
      padding: 2px 6px;
      margin-bottom: 5px;
    }

    .bus-header {
      font-size: 14.5px;
      font-weight: 900;
      margin-bottom: 8px;
    }

    .bus-header span {
      font-size: 12px;
      font-weight: 500;
      color: var(--text-sub);
      margin-left: 4px;
    }

    .chip-list {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
    }

    .chip {
      font-size: 11.5px;
      font-weight: 700;
      padding: 3px 8px;
      color: #fff;
      background-color: #274937;
    }

    .chip.my-chip {
      background-color: #E5ECE4;
      color: var(--text-main);
      border: 1.5px solid var(--primary-green);
    }

    .chip.dark { background-color: #252E35; }
    .chip.gold { background-color: #E0A91B; color: #232B24; }
    .chip.lavender { background-color: #C2BCE0; color: #232B24; }
    .chip.blue { background-color: #1F5B99; }

    /* 第三分頁：報到與分組名單 */
    .progress-bar-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 10px 0 14px;
    }

    .progress-track {
      flex: 1;
      height: 7px;
      background-color: #DFD8C8;
    }

    .progress-fill {
      height: 100%;
      background-color: var(--primary-green);
      transition: width 0.3s ease;
    }

    .progress-pct {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12px;
      font-weight: 700;
      color: var(--text-sub);
    }

    .sub-tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      background-color: var(--bg-tab);
      margin-bottom: 14px;
    }

    .sub-tab-btn {
      border: none;
      background: transparent;
      padding: 10px 4px;
      font-size: 12.5px;
      font-weight: 700;
      cursor: pointer;
      font-family: inherit;
    }

    .sub-tab-btn.active {
      background-color: var(--primary-green);
      color: #fff;
    }

    .search-label {
      font-size: 12px;
      font-weight: 700;
      margin-bottom: 6px;
      display: block;
    }

    .search-input {
      width: 100%;
      padding: 11px 12px;
      border: 1px solid #C5BEB0;
      background-color: #fff;
      font-size: 14px;
      font-family: inherit;
      margin-bottom: 14px;
    }

    .roster-card {
      background-color: #fff;
      border: 1px solid var(--border-light);
      padding: 12px;
      margin-bottom: 10px;
    }

    .roster-header {
      display: flex;
      align-items: center;
      gap: 12px;
      cursor: pointer;
    }

    .roster-emblem {
      width: 40px;
      height: 40px;
      border: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .roster-info {
      flex: 1;
    }

    .roster-title-row {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 6px;
    }

    .roster-name {
      font-size: 15px;
      font-weight: 900;
    }

    .roster-name span {
      font-size: 12px;
      font-weight: 500;
      color: var(--text-sub);
      margin-left: 6px;
    }

    .roster-count {
      font-family: 'JetBrains Mono', monospace;
      font-size: 12.5px;
      font-weight: 700;
      text-align: right;
    }

    .roster-toggle-hint {
      font-size: 11px;
      color: var(--text-sub);
      text-align: right;
      margin-top: 2px;
    }

    .member-list {
      margin-top: 12px;
      border-top: 1px solid var(--border-light);
      padding-top: 4px;
    }

    .member-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 10px 4px;
      border-bottom: 1px dashed #DFD8C8;
      font-size: 14px;
      font-weight: 700;
    }

    .member-row:last-child {
      border-bottom: none;
    }

    .status-checked {
      border: 1px solid #9CB0A4;
      background-color: #EDF3EF;
      color: var(--primary-green);
      font-size: 11.5px;
      padding: 3px 8px;
      font-weight: 700;
    }

    .status-unchecked {
      border: 1px solid #D3CEC2;
      background-color: #F7F5F0;
      color: var(--text-sub);
      font-size: 11.5px;
      padding: 3px 8px;
      cursor: pointer;
    }

    /* 測試工具列 */
    .dev-bar {
      margin: 14px;
      padding: 8px 12px;
      background-color: #E3DEC9;
      border: 1px dashed #8F897A;
      font-size: 11.5px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .dev-bar button {
      border: 1px solid var(--border-color);
      background: #fff;
      padding: 3px 8px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .hidden { display: none !important; }
  </style>
</head>
<body>
  <div class="app-container">
    <!-- 頂部 Header -->
    <header>
      <div class="brand">
        <div class="logo-badge">
          <svg width="22" height="22" viewBox="0 0 24 24" fill="#F4F0E6">
            <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z"/>
          </svg>
        </div>
        <div class="brand-text">
          <h1>福音成功嶺｜活動報到</h1>
          <p>中區大專聯契 · 2026.12.06</p>
        </div>
      </div>
      <div class="checkin-pill" id="header-stat">已報到 74 / 76 人</div>
    </header>

    <div class="dotted-divider"></div>

    <!-- 三大主分頁 -->
    <nav class="tabs">
      <button class="tab-btn active" data-tab="my-checkin">我的報到</button>
      <button class="tab-btn" data-tab="full-schedule">活動總流程</button>
      <button class="tab-btn" data-tab="roster">報到與分組名單</button>
    </nav>

    <!-- 測試時間切換提示列（正式上線可移除） -->
    <div class="dev-bar">
      <span id="time-mode-label">時間模式：模擬活動中 (13:01)</span>
      <button id="toggle-time-btn">切換為真實時間</button>
    </div>

    <!-- 分頁 1：我的報到 -->
    <main id="tab-my-checkin" class="content-area">
      <!-- 我在這裡！即時看板 -->
      <section class="now-card" id="now-banner-1"></section>

      <!-- 我的下午分組 -->
      <section class="card card-yellow">
        <div class="tag-label">◆ 我的下午分組｜伸港教會</div>
        <div class="group-title">科系第 6 組｜設計藝術與傳播</div>
        <div class="group-meta">15:30–16:00｜3F展區｜帶領：黃畀予</div>
        <div class="group-note">14:00–15:00｜參展第 3 大組（科系 5+6 組）</div>
      </section>

      <!-- 個人報到狀態與上午分組摺疊 -->
      <section class="card">
        <div class="personal-status">
          <div class="person-info">
            <span style="color: var(--primary-green);">✓ 已完成報到</span>
            <span class="person-name">楊采育</span>
            <span class="badge-fellowship">朝陽</span>
          </div>
          <div class="checkin-timestamp">報到時間 2026-12-06 09:19:30</div>
        </div>
        <div class="accordion-toggle" id="morning-group-toggle">
          <span id="morning-arrow">▶</span> 我的上午分組
        </div>
        <div class="accordion-body" id="morning-group-body">
          <strong>朝陽團契｜上午第 3 組</strong><br>
          地點：總會 1F 會議室 B｜小組長：許心妮
        </div>
      </section>

      <!-- 今日行程（含中午交通） -->
      <div class="section-header">
        <h2 class="section-title">今日行程</h2>
        <div class="period-filters">
          <button class="period-btn active" data-period="all">全部</button>
          <button class="period-btn" data-period="上午">上午</button>
          <button class="period-btn" data-period="中午">中午</button>
          <button class="period-btn" data-period="下午">下午</button>
        </div>
      </div>

      <div id="my-timeline-container"></div>
    </main>

    <!-- 分頁 2：活動總流程 -->
    <main id="tab-full-schedule" class="content-area hidden">
      <section class="now-card" id="now-banner-2"></section>
      <div class="section-header">
        <h2 class="section-title">完整活動總流程</h2>
      </div>
      <div id="full-timeline-container"></div>
    </main>

    <!-- 分頁 3：報到與分組名單 -->
    <main id="tab-roster" class="content-area hidden">
      <section class="card">
        <div style="display: flex; justify-content: space-between; align-items: center;">
          <h2 style="font-size: 16px; font-weight: 900;">❖ 報到與分組名單</h2>
          <span style="font-size: 13px; font-weight: 700;" id="roster-stat-text">已報到 74 / 76 人</span>
        </div>

        <div class="progress-bar-wrap">
          <div class="progress-track">
            <div class="progress-fill" id="roster-progress-fill" style="width: 97%;"></div>
          </div>
          <div class="progress-pct" id="roster-pct-text">97%</div>
        </div>

        <div class="sub-tabs">
          <button class="sub-tab-btn active" data-subtab="fellowship">團契名單</button>
          <button class="sub-tab-btn" data-subtab="morning">上午團契分組</button>
          <button class="sub-tab-btn" data-subtab="afternoon">下午科系分組</button>
        </div>

        <label class="search-label" for="search-box">搜尋姓名或團契</label>
        <input type="text" id="search-box" class="search-input" placeholder="輸入姓名或團契（例如：楊采育、朝陽）" />

        <div id="roster-list-container"></div>
      </section>
    </main>
  </div>

  <script>
    // 1. 行程資料表
    const schedules = [
      { id: 1, period: '上午', start: '08:30', end: '09:00', location: '臺灣總會', title: '報到', icon: 'clipboard', desc: '' },
      { id: 2, period: '上午', start: '09:00', end: '10:30', location: '總會 1F', title: '專題講座', icon: 'podium', desc: '主題：信仰與大學生活的平衡與使命。' },
      { id: 3, period: '上午', start: '10:30', end: '10:40', location: '總會 1F 會堂', title: '休息與轉場', icon: 'clock', desc: '' },
      { id: 4, period: '上午', start: '10:40', end: '11:50', location: '總會 1F', title: '團契分組交流', icon: 'group', desc: '依各校團契分組進行破冰與見證分享。' },
      { id: 5, period: '中午', start: '12:40', end: '13:30', location: '總會 1F正門', title: '第二車遊覽車 → 伸港', icon: 'bus', desc: '請準時於總會 1F 正門集合上車前往伸港教會。' },
      { id: 6, period: '下午', start: '13:30', end: '14:00', location: '伸港 2F → 1F', title: '禱告、合照與共同導覽', icon: 'church', desc: '全體於 2F 會堂禱告後至 1F 廣場拍攝大合照。' },
      { id: 7, period: '下午', start: '14:00', end: '14:20', location: '伸港 3F 展區', title: '第一輪看展', icon: 'exhibit', desc: '參展第 3 大組（科系 5+6 組）優先導覽。' },
      { id: 8, period: '下午', start: '14:20', end: '14:40', location: '伸港 1F 展區', title: '第二輪看展', icon: 'exhibit', desc: '自由參觀各科系福音攤位。' },
      { id: 9, period: '下午', start: '15:30', end: '16:00', location: '3F 展區', title: '科系分組交流', icon: 'group', desc: '科系第 6 組｜設計藝術與傳播（帶領：黃畀予）。' }
    ];

    // 2. 團契與名單範例資料（支援點擊模擬未報到者補報到）
    const rosterGroups = [
      {
        id: 'g1',
        fellowship: '中百合',
        morningLabel: '上午第 1 組',
        afternoonLabel: '科系第 1 組｜醫藥衛生',
        emblemBg: '#C7C2E4',
        emblemColor: '#232B24',
        total: 19,
        checkedCount: 19,
        members: [
          { name: '林恩慈', checked: true },
          { name: '王佳恩', checked: true },
          { name: '張雅筑', checked: true }
        ]
      },
      {
        id: 'g2',
        fellowship: '中興',
        morningLabel: '上午第 2 組',
        afternoonLabel: '科系第 2 組｜農林生科',
        emblemBg: '#274937',
        emblemColor: '#F4F0E6',
        total: 10,
        checkedCount: 10,
        members: [
          { name: '陳冠宇', checked: true },
          { name: '李承恩', checked: true }
        ]
      },
      {
        id: 'g3',
        fellowship: '朝陽',
        morningLabel: '上午第 3 組',
        afternoonLabel: '科系第 6 組｜設計藝術與傳播',
        emblemBg: '#EAE6DC',
        emblemColor: '#232B24',
        total: 12,
        checkedCount: 12,
        expanded: true,
        members: [
          { name: '許心妮', checked: true },
          { name: '陳書渟', checked: true },
          { name: '謝嘉珊', checked: true },
          { name: '許心玫', checked: true },
          { name: '楊采育', checked: true },
          { name: '宋恩凡', checked: true }
        ]
      },
      {
        id: 'g4',
        fellowship: '逢甲',
        morningLabel: '上午第 4 組',
        afternoonLabel: '科系第 4 組｜工程資訊',
        emblemBg: '#E6C265',
        emblemColor: '#232B24',
        total: 35,
        checkedCount: 33,
        members: [
          { name: '吳柏翰', checked: true },
          { name: '劉子豪', checked: false },
          { name: '黃品睿', checked: false }
        ]
      }
    ];

    // SVG 圖示庫
    function getSvgIcon(type) {
      if (type === 'bus') {
        return `<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="#232B24" stroke-width="1.8">
          <rect x="4" y="4" width="16" height="14" rx="2" fill="#4C9A73"/>
          <rect x="6" y="7" width="12" height="5" fill="#FAF8F2"/>
          <circle cx="8" cy="18" r="2" fill="#232B24"/><circle cx="16" cy="18" r="2" fill="#232B24"/>
        </svg>`;
      }
      if (type === 'church') {
        return `<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#232B24" stroke-width="1.8">
          <path d="M12 3v4M10 5h4M5 11l7-4 7 4v9H5v-9z" fill="#639A7E"/>
          <rect x="10" y="14" width="4" height="6" fill="#FAF8F2"/>
        </svg>`;
      }
      return `<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#5A584F" stroke-width="1.8">
        <rect x="5" y="4" width="14" height="16" rx="1"/>
        <line x1="8" y1="9" x2="16" y2="9"/><line x1="8" y1="13" x2="14" y2="13"/>
      </svg>`;
    }

    // 時間處理狀態
    let useRealTime = false;
    let simSeconds = 13 * 3600 + 1 * 60 + 41; // 預設 13:01:41

    function timeToMinutes(hhmm) {
      const [h, m] = hhmm.split(':').map(Number);
      return h * 60 + m;
    }

    function getDisplayTime() {
      if (useRealTime) {
        const now = new Date();
        const h = String(now.getHours()).padStart(2, '0');
        const m = String(now.getMinutes()).padStart(2, '0');
        const s = String(now.getSeconds()).padStart(2, '0');
        return { str: `${h}:${m}:${s}`, totalMinutes: now.getHours() * 60 + now.getMinutes() };
      } else {
        const h = String(Math.floor(simSeconds / 3600) % 24).padStart(2, '0');
        const m = String(Math.floor((simSeconds % 3600) / 60)).padStart(2, '0');
        const s = String(simSeconds % 60).padStart(2, '0');
        return { str: `${h}:${m}:${s}`, totalMinutes: Math.floor(simSeconds / 60) };
      }
    }

    // 渲染「我在這裡！」即時狀態看板
    function renderNowBanner() {
      const { str, totalMinutes } = getDisplayTime();
      let currentIdx = schedules.findIndex(item => totalMinutes >= timeToMinutes(item.start) && totalMinutes < timeToMinutes(item.end));
      if (currentIdx === -1) currentIdx = 4; // 預設顯示中午遊覽車時段

      const currentItem = schedules[currentIdx];
      const nextItem = schedules[currentIdx + 1];

      const html = `
        <div class="now-top">
          <span>我在這裡！</span>
          <span class="live-clock">${str}</span>
        </div>
        <div class="now-time-range">${currentItem.start}–${currentItem.end}</div>
        <div class="now-main">
          <div>
            <div class="now-location">${currentItem.location}</div>
            <div class="now-subtitle">${currentItem.title}</div>
          </div>
          <div class="now-icon-box">${getSvgIcon(currentItem.icon)}</div>
        </div>
        <div class="now-footer">
          <div class="next-stop">${nextItem ? `下一站 ${nextItem.start}｜${nextItem.location} · ${nextItem.title}` : '今日活動圓滿結束'}</div>
          <button class="btn-back-now" onclick="scrollToCurrentSchedule()">↳ 返回現在</button>
        </div>
      `;

      document.getElementById('now-banner-1').innerHTML = html;
      document.getElementById('now-banner-2').innerHTML = html;
      return currentItem.id;
    }

    // 渲染行程表與中午交通卡片
    let selectedPeriod = 'all';

    function renderTimelines(currentScheduleId) {
      const filtered = selectedPeriod === 'all'
        ? schedules
        : schedules.filter(s => s.period === selectedPeriod);

      let myHtml = '<div class="timeline">';
      filtered.forEach(item => {
        const isNow = item.id === currentScheduleId;
        myHtml += `
          <div class="timeline-item ${isNow ? 'is-now' : ''}" id="${isNow ? 'current-schedule-card' : ''}">
            <div class="timeline-dot"></div>
            <div class="item-icon">${getSvgIcon(item.icon)}</div>
            <div class="item-time">${item.start}<span>${item.end}</span></div>
            <div class="item-detail">
              ${isNow ? '<div class="now-badge-inline">現在</div>' : ''}
              <div class="item-loc">${item.location}</div>
              <div class="item-desc">${item.title}</div>
              ${item.desc ? `<div class="desc-link" onclick="alert('${item.desc}')">活動說明</div>` : ''}
            </div>
          </div>
        `;

        // 在中午移動時段下方插入「我的中午交通」卡片
        if (item.id === 5) {
          myHtml += `
            <div class="bus-section">
              <div class="bus-section-title">我的中午交通</div>
              <div class="bus-card my-bus">
                <svg width="56" height="32" viewBox="0 0 64 36">
                  <rect x="4" y="6" width="56" height="20" rx="2" fill="#467599" stroke="#232B24" stroke-width="2"/>
                  <rect x="8" y="10" width="10" height="7" fill="#DCE9F2"/><rect x="21" y="10" width="10" height="7" fill="#DCE9F2"/>
                  <rect x="34" y="10" width="10" height="7" fill="#DCE9F2"/><rect x="47" y="10" width="9" height="7" fill="#DCE9F2"/>
                  <circle cx="16" cy="27" r="4" fill="#232B24"/><circle cx="48" cy="27" r="4" fill="#232B24"/>
                </svg>
                <div style="flex:1;">
                  <div class="my-bus-tag">你搭這台</div>
                  <div class="bus-header">第二車｜遊覽車 <span>有效學生 33人</span></div>
                  <div class="chip-list">
                    <span class="chip">中興 10人</span>
                    <span class="chip my-chip">朝陽 12人</span>
                    <span class="chip dark">東海 6人</span>
                    <span class="chip dark">羅以 2人</span>
                    <span class="chip">苗栗 3人</span>
                  </div>
                </div>
              </div>

              <div class="bus-card">
                <svg width="56" height="32" viewBox="0 0 64 36">
                  <rect x="4" y="6" width="56" height="20" rx="2" fill="#4D8A6B" stroke="#232B24" stroke-width="2"/>
                  <rect x="8" y="10" width="10" height="7" fill="#E3EFE8"/><rect x="21" y="10" width="10" height="7" fill="#E3EFE8"/>
                  <rect x="34" y="10" width="10" height="7" fill="#E3EFE8"/><rect x="47" y="10" width="9" height="7" fill="#E3EFE8"/>
                  <circle cx="16" cy="27" r="4" fill="#232B24"/><circle cx="48" cy="27" r="4" fill="#232B24"/>
                </svg>
                <div style="flex:1;">
                  <div class="bus-header">第一車｜遊覽車 <span>有效學生 31人</span></div>
                  <div class="chip-list">
                    <span class="chip gold">逢甲 12人</span>
                    <span class="chip lavender">中百合 19人</span>
                  </div>
                </div>
              </div>

              <div class="bus-card">
                <svg width="56" height="32" viewBox="0 0 64 36">
                  <path d="M12 16L18 8H42L48 16H58V25H6V16H12Z" fill="#B67B48" stroke="#232B24" stroke-width="2"/>
                  <circle cx="18" cy="26" r="4" fill="#232B24"/><circle cx="46" cy="26" r="4" fill="#232B24"/>
                </svg>
                <div style="flex:1;">
                  <div class="bus-header">彰真｜自駕車 <span>有效學生 6人</span></div>
                  <div class="chip-list">
                    <span class="chip blue">彰真 6人</span>
                  </div>
                </div>
              </div>
            </div>
          `;
        }
      });
      myHtml += '</div>';
      document.getElementById('my-timeline-container').innerHTML = myHtml;

      // 活動總流程分頁
      let fullHtml = '<div class="timeline">';
      schedules.forEach(item => {
        const isNow = item.id === currentScheduleId;
        fullHtml += `
          <div class="timeline-item ${isNow ? 'is-now' : ''}">
            <div class="timeline-dot"></div>
            <div class="item-icon">${getSvgIcon(item.icon)}</div>
            <div class="item-time">${item.start}<span>${item.end}</span></div>
            <div class="item-detail">
              ${isNow ? '<div class="now-badge-inline">現在</div>' : ''}
              <div class="item-loc">${item.location}</div>
              <div class="item-desc">${item.title}</div>
            </div>
          </div>
        `;
      });
      fullHtml += '</div>';
      document.getElementById('full-timeline-container').innerHTML = fullHtml;
    }

    function scrollToCurrentSchedule() {
      const el = document.getElementById('current-schedule-card');
      if (el) el.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    // 渲染報到與分組名單
    let activeSubTab = 'fellowship';
    let searchKeyword = '';

    function updateGlobalStats() {
      const totalPeople = rosterGroups.reduce((sum, g) => sum + g.total, 0);
      const totalChecked = rosterGroups.reduce((sum, g) => sum + g.checkedCount, 0);
      const pct = Math.round((totalChecked / totalPeople) * 100);

      document.getElementById('header-stat').textContent = `已報到 ${totalChecked} / ${totalPeople} 人`;
      document.getElementById('roster-stat-text').textContent = `已報到 ${totalChecked} / ${totalPeople} 人`;
      document.getElementById('roster-progress-fill').style.width = `${pct}%`;
      document.getElementById('roster-pct-text').textContent = `${pct}%`;
    }

    function renderRoster() {
      const container = document.getElementById('roster-list-container');
      const kw = searchKeyword.trim().toLowerCase();

      let html = '';
      rosterGroups.forEach(group => {
        const matchGroup = group.fellowship.toLowerCase().includes(kw) || group.afternoonLabel.toLowerCase().includes(kw);
        const matchedMembers = group.members.filter(m => m.name.toLowerCase().includes(kw));

        if (kw && !matchGroup && matchedMembers.length === 0) return;

        const isExpanded = kw ? true : Boolean(group.expanded);
        const pct = Math.round((group.checkedCount / group.total) * 100);
        const titleMain = activeSubTab === 'afternoon' ? group.afternoonLabel : group.fellowship;
        const titleSub = activeSubTab === 'afternoon' ? group.fellowship : group.morningLabel;

        html += `
          <div class="roster-card">
            <div class="roster-header" onclick="toggleRosterGroup('${group.id}')">
              <div class="roster-emblem" style="background-color:${group.emblemBg}; color:${group.emblemColor};">
                <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 2L14.5 9.5L22 12L14.5 14.5L12 22L9.5 14.5L2 12L9.5 9.5L12 2Z"/>
                </svg>
              </div>
              <div class="roster-info">
                <div class="roster-title-row">
                  <div class="roster-name">${titleMain} <span>${titleSub}</span></div>
                  <div>
                    <div class="roster-count">${group.checkedCount} / ${group.total}</div>
                    <div class="roster-toggle-hint">${isExpanded ? '・收合' : '・名單'}</div>
                  </div>
                </div>
                <div class="progress-track" style="height: 5px;">
                  <div class="progress-fill" style="width: ${pct}%;"></div>
                </div>
              </div>
            </div>
            ${isExpanded ? `
              <div class="member-list">
                ${(kw && !matchGroup ? matchedMembers : group.members).map((m, idx) => `
                  <div class="member-row">
                    <span>${m.name}</span>
                    ${m.checked
                      ? `<span class="status-checked">✓ 已報到</span>`
                      : `<button class="status-unchecked" onclick="checkInMember('${group.id}', ${idx})">點擊模擬報到</button>`
                    }
                  </div>
                `).join('')}
              </div>
            ` : ''}
          </div>
        `;
      });

      container.innerHTML = html || '<p style="text-align:center; color:var(--text-sub); padding:20px;">找不到符合的姓名或團契</p>';
      updateGlobalStats();
    }

    function toggleRosterGroup(groupId) {
      const target = rosterGroups.find(g => g.id === groupId);
      if (target) {
        target.expanded = !target.expanded;
        renderRoster();
      }
    }

    function checkInMember(groupId, memberIdx) {
      const target = rosterGroups.find(g => g.id === groupId);
      if (target && !target.members[memberIdx].checked) {
        target.members[memberIdx].checked = true;
        target.checkedCount = Math.min(target.total, target.checkedCount + 1);
        renderRoster();
      }
    }

    // 事件綁定
    document.querySelectorAll('.tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const targetId = `tab-${btn.dataset.tab}`;
        document.querySelectorAll('main').forEach(m => m.classList.add('hidden'));
        document.getElementById(targetId).classList.remove('hidden');
      });
    });

    document.getElementById('morning-group-toggle').addEventListener('click', () => {
      const body = document.getElementById('morning-group-body');
      const arrow = document.getElementById('morning-arrow');
      const isOpen = body.classList.toggle('open');
      arrow.textContent = isOpen ? '▼' : '▶';
    });

    document.querySelectorAll('.period-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.period-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        selectedPeriod = btn.dataset.period;
        renderTimelines(renderNowBanner());
      });
    });

    document.querySelectorAll('.sub-tab-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        document.querySelectorAll('.sub-tab-btn').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        activeSubTab = btn.dataset.subtab;
        renderRoster();
      });
    });

    document.getElementById('search-box').addEventListener('input', (e) => {
      searchKeyword = e.target.value;
      renderRoster();
    });

    document.getElementById('toggle-time-btn').addEventListener('click', () => {
      useRealTime = !useRealTime;
      document.getElementById('time-mode-label').textContent = useRealTime
        ? '時間模式：目前系統真實時間'
        : '時間模式：模擬活動中 (13:01)';
      document.getElementById('toggle-time-btn').textContent = useRealTime
        ? '切回模擬活動時間'
        : '切換為真實時間';
      renderTimelines(renderNowBanner());
    });

    // 初始化與每秒更新時鐘
    const initialNowId = renderNowBanner();
    renderTimelines(initialNowId);
    renderRoster();

    setInterval(() => {
      if (!useRealTime) simSeconds++;
      renderNowBanner();
    }, 1000);
  </script>
</body>
</html>