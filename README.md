DOCTYPE html>
<html lang="zh-HK">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>三五成群學網球</title>
  <style>
    :root {
      --bg: #f4f7f5;
      --surface: #ffffff;
      --ink: #16261d;
      --muted: #5a6d62;
      --primary: #1f6f4a;
      --primary-ink: #ffffff;
      --accent: #dcebe3;
      --border: #d7e2db;
      --danger: #b42318;
      --radius: 14px;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang HK", "Noto Sans TC", sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.5;
    }
    .hidden { display: none !important; }

    /* 17b 密碼鎖定 */
    #lock-screen {
      position: fixed;
      inset: 0;
      z-index: 999;
      background: #e9f0ec;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .lock-card {
      width: 100%;
      max-width: 380px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 28px 24px;
      box-shadow: 0 12px 32px rgba(22, 38, 29, 0.08);
      text-align: center;
    }
    .lock-card h1 { margin: 8px 0 6px; font-size: 1.35rem; }
    .lock-card p { margin: 0 0 16px; color: var(--muted); font-size: 0.92rem; }
    .lock-card input {
      width: 100%;
      padding: 11px 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 1rem;
      margin-bottom: 10px;
    }
    .lock-error { color: var(--danger); font-size: 0.88rem; min-height: 1.2em; margin-bottom: 8px; }

    /* 主版面 */
    .wrap { max-width: 960px; margin: 0 auto; padding: 16px; }
    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 12px 16px;
      margin-bottom: 14px;
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: 700; font-size: 1.08rem; }
    .controls { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }

    /* 純淨置頂封面（無文字疊加） */
    .cover-box {
      width: 100%;
      height: 220px;
      border-radius: var(--radius);
      overflow: hidden;
      border: 1px solid var(--border);
      background: #cfe0d6;
      margin-bottom: 10px;
    }
    .cover-box img { width: 100%; height: 100%; object-fit: cover; display: block; }
    .cover-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 16px;
      font-size: 0.9rem;
      color: var(--muted);
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      margin-bottom: 14px;
    }
    .tabs { display: flex; gap: 8px; margin-bottom: 14px; flex-wrap: wrap; }
    .btn {
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--ink);
      padding: 9px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 0.92rem;
      font-weight: 600;
    }
    .btn.primary { background: var(--primary); color: var(--primary-ink); border-color: var(--primary); }
    .btn.pill { border-radius: 999px; padding: 6px 14px; background: var(--accent); border-color: transparent; color: var(--primary); }

    /* 表單 Grid（修正日期與時間重疊） */
    .form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 14px;
    }
    @media (max-width: 640px) {
      .form-grid { grid-template-columns: 1fr; }
    }
    .field { display: flex; flex-direction: column; gap: 6px; min-width: 0; }
    .field.full { grid-column: 1 / -1; }
    .field input, .field select {
      width: 100%;
      min-width: 0;
      min-height: 42px;
      padding: 9px 12px;
      border: 1px solid var(--border);
      border-radius: 10px;
      font-size: 0.95rem;
      background: #fff;
    }
    .quick-row { display: flex; gap: 8px; margin-top: 6px; flex-wrap: wrap; }

    .list-item {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
    }
    ol.aims { margin: 0; padding-left: 20px; }
    ol.aims li { margin-bottom: 6px; }
  </style>
</head>
<body>
  <section id="lock-screen" aria-label="密碼鎖定">
    <form class="lock-card" id="lock-form">
      <svg width="52" height="52" viewBox="0 0 64 64" fill="none" aria-hidden="true">
        <circle cx="24" cy="26" r="12" stroke="#1f6f4a" stroke-width="3.5"/>
        <circle cx="40" cy="26" r="12" stroke="#1f6f4a" stroke-width="3.5"/>
        <path d="M24 38v16M40 38v16" stroke="#1f6f4a" stroke-width="3.5" stroke-linecap="round"/>
        <circle cx="52" cy="48" r="6" fill="#d9f99d" stroke="#1f6f4a" stroke-width="2.5"/>
      </svg>
      <h1>三五成群學網球</h1>
      <p>私人群組專頁，請輸入密碼解鎖</p>
      <input id="passcode-input" type="password" autocomplete="current-password" placeholder="輸入密碼" required />
      <div class="lock-error" id="lock-error"></div>
      <button class="btn primary" type="submit" style="width:100%;">解鎖進入</button>
    </form>
  </section>

  <main id="app-shell" class="hidden">
    <div class="wrap">
      <header class="topbar">
        <div class="brand">
          <svg width="28" height="28" viewBox="0 0 64 64" fill="none" aria-hidden="true">
            <circle cx="24" cy="26" r="12" stroke="#1f6f4a" stroke-width="4"/>
            <circle cx="40" cy="26" r="12" stroke="#1f6f4a" stroke-width="4"/>
            <path d="M24 38v16M40 38v16" stroke="#1f6f4a" stroke-width="4" stroke-linecap="round"/>
            <circle cx="52" cy="48" r="6" fill="#d9f99d" stroke="#1f6f4a" stroke-width="3"/>
          </svg>
          <span>三五成群學網球</span>
        </div>
        <div class="controls">
          <label for="member-select">成員：</label>
          <select id="member-select">
            <option value="慧慧">慧慧（管理員）</option>
            <option value="呀麟">呀麟</option>
            <option value="揚仔">揚仔</option>
            <option value="Izzy">Izzy</option>
            <option value="肥傑">肥傑</option>
            <option value="鄧永傑">鄧永傑</option>
          </select>
          <button class="btn" id="lock-btn" type="button">上鎖</button>
        </div>
      </header>

      <div class="cover-box">
        <img id="cover-img" alt="封面圖片" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='400'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%231f6f4a'/%3E%3Cstop offset='100%25' stop-color='%2359a982'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='1200' height='400' fill='url(%23g)'/%3E%3C/svg%3E" />
      </div>
      <div class="cover-bar">
        <span id="cover-status">封面已鎖定：只有慧慧可更換</span>
        <div id="cover-admin-controls" class="hidden">
          <input type="file" id="cover-file" accept="image/*" class="hidden" />
          <button class="btn" id="cover-upload-btn" type="button">更換封面</button>
          <button class="btn" id="cover-reset-btn" type="button">重設封面</button>
        </div>
      </div>

      <div class="tabs">
        <button class="btn primary" data-tab="sessions" type="button">課堂／練習</button>
        <button class="btn" data-tab="courts" type="button">Book 場管理</button>
        <button class="btn" data-tab="aims" type="button">本會宗旨</button>
      </div>

      <section id="tab-sessions" class="card">
        <h2>新增課堂／練習</h2>
        <form id="session-form" class="form-grid">
          <div class="field">
            <label for="session-type">類別</label>
            <select id="session-type">
              <option value="網球堂">網球堂</option>
              <option value="自己練習">自己練習</option>
            </select>
          </div>
          <div class="field">
            <label for="session-location">地點</label>
            <input id="session-location" type="text" placeholder="輸入球場地點" required />
            <div class="quick-row">
              <button class="btn pill" id="preset-location-btn" type="button">牽晴間</button>
            </div>
          </div>
          <div class="field">
            <label for="session-date">日期</label>
            <input id="session-date" type="date" required />
          </div>
          <div class="field">
            <label for="session-slot">時間（一小時一節）</label>
            <select id="session-slot"></select>
          </div>
          <div class="field full">
            <button class="btn primary" type="submit">新增紀錄</button>
          </div>
        </form>

        <hr style="margin:18px 0;border:0;border-top:1px solid var(--border);" />
        <div class="controls" style="margin-bottom:10px;">
          <button class="btn primary" data-filter="all" type="button">全部</button>
          <button class="btn" data-filter="網球堂" type="button">網球堂</button>
          <button class="btn" data-filter="自己練習" type="button">自己練習</button>
        </div>
        <div id="session-list"></div>
      </section>

      <section id="tab-courts" class="card hidden">
        <h2>Book 場管理</h2>
        <form id="court-form" class="form-grid">
          <div class="field">
            <label for="court-location">地點</label>
            <input id="court-location" type="text" placeholder="輸入場地名稱" required />
            <div class="quick-row">
              <button class="btn pill" id="court-preset-btn" type="button">牽晴間</button>
            </div>
          </div>
          <div class="field">
            <label for="court-fee">場費（HK$）</label>
            <input id="court-fee" type="number" min="0" step="1" value="0" />
          </div>
          <div class="field">
            <label for="court-date">日期</label>
            <input id="court-date" type="date" required />
          </div>
          <div class="field">
            <label for="court-slot">時間（一小時一節）</label>
            <select id="court-slot"></select>
          </div>
          <div class="field full">
            <button class="btn primary" type="submit">登記 Book 場</button>
          </div>
        </form>
        <div id="court-list" style="margin-top:14px;"></div>
      </section>

      <section id="tab-aims" class="card hidden">
        <h2>本會宗旨</h2>
        <ol class="aims">
          <li>以球會友，建立三五成群嘅固定網球練習圈。</li>
          <li>穩步提升基本功、步法與實戰配合。</li>
          <li>互相提醒時間、場地與出席安排，減少甩底。</li>
          <li>公平分攤場地與相關費用，帳目清晰。</li>
          <li>重視安全熱身、防傷與運動禮儀。</li>
          <li>保持輕鬆愉快氛圍，長玩長有。</li>
        </ol>
      </section>
    </div>
  </main>

  <script>
    const PASSCODE = '17b';
    const STORAGE_KEY = 'group_tennis_v12';
    const ADMIN_NAME = '慧慧';
    const DEFAULT_COVER = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='1200' height='400'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0%25' stop-color='%231f6f4a'/%3E%3Cstop offset='100%25' stop-color='%2359a982'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='1200' height='400' fill='url(%23g)'/%3E%3C/svg%3E";

    const state = {
      currentMember: ADMIN_NAME,
      filter: 'all',
      cover: DEFAULT_COVER,
      sessions: [],
      courts: []
    };

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return;
        const parsed = JSON.parse(raw);
        if (parsed.cover) state.cover = parsed.cover;
        if (Array.isArray(parsed.sessions)) state.sessions = parsed.sessions;
        if (Array.isArray(parsed.courts)) state.courts = parsed.courts;
      } catch (_) {}
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
          cover: state.cover,
          sessions: state.sessions,
          courts: state.courts
        }));
      } catch (_) {}
    }

    function populateSlots() {
      const options = [];
      for (let h = 7; h <= 21; h++) {
        const start = String(h).padStart(2, '0') + ':00';
        const end = String(h + 1).padStart(2, '0') + ':00';
        options.push(`<option value="${start} - ${end}">${start} - ${end}</option>`);
      }
      document.getElementById('session-slot').innerHTML = options.join('');
      document.getElementById('court-slot').innerHTML = options.join('');
    }

    function lockApp() {
      document.getElementById('lock-screen').classList.remove('hidden');
      document.getElementById('app-shell').classList.add('hidden');
      document.getElementById('passcode-input').value = '';
      document.getElementById('lock-error').textContent = '';
    }

    function unlockApp(value) {
      const norm = String(value || '').trim().toLowerCase();
      if (norm !== PASSCODE) {
        document.getElementById('lock-error').textContent = '密碼不正確，請再試一次。';
        return;
      }
      document.getElementById('lock-error').textContent = '';
      document.getElementById('lock-screen').classList.add('hidden');
      document.getElementById('app-shell').classList.remove('hidden');
      renderAll();
    }

    function buildWhatsAppLink(text) {
      return 'https://wa.me/?text=' + encodeURIComponent(text);
    }

    function renderCover() {
      document.getElementById('cover-img').src = state.cover || DEFAULT_COVER;
      const isAdmin = state.currentMember === ADMIN_NAME;
      document.getElementById('cover-admin-controls').classList.toggle('hidden', !isAdmin);
      document.getElementById('cover-status').textContent = isAdmin
        ? '管理員模式（慧慧）：可更換或重設封面'
        : '封面已鎖定：只有慧慧可更換';
    }

    function renderSessions() {
      const list = document.getElementById('session-list');
      const items = state.sessions.filter(s => state.filter === 'all' || s.type === state.filter);
      if (!items.length) {
        list.innerHTML = '<p style="color:var(--muted);">暫無紀錄。</p>';
        return;
      }
      list.innerHTML = items.map(s => {
        const msg = `【三五成群學網球】${s.type}\n日期：${s.date}\n時間：${s.slot}\n地點：${s.location}`;
        return `
          <div class="list-item">
            <div>
              <strong>${s.type}</strong> · ${s.date} · ${s.slot}<br/>
              <span style="color:var(--muted);">地點：${s.location}</span>
            </div>
            <div class="controls">
              <a class="btn" href="${buildWhatsAppLink(msg)}" target="_blank" rel="noopener">WhatsApp 提醒</a>
              <button class="btn" data-del-session="${s.id}" type="button">刪除</button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderCourts() {
      const list = document.getElementById('court-list');
      if (!state.courts.length) {
        list.innerHTML = '<p style="color:var(--muted);">暫無 Book 場紀錄。</p>';
        return;
      }
      list.innerHTML = state.courts.map(c => {
        const share = c.fee > 0 ? Math.ceil(c.fee / 6) : 0;
        return `
          <div class="list-item">
            <div>
              <strong>${c.location}</strong> · ${c.date} · ${c.slot}<br/>
              <span style="color:var(--muted);">場費：HK$${c.fee}（6人分攤約 HK$${share}/人）</span>
            </div>
            <button class="btn" data-del-court="${c.id}" type="button">刪除</button>
          </div>
        `;
      }).join('');
    }

    function renderAll() {
      renderCover();
      renderSessions();
      renderCourts();
    }

    document.addEventListener('DOMContentLoaded', () => {
      loadState();
      populateSlots();
      lockApp();

      document.getElementById('lock-form').addEventListener('submit', e => {
        e.preventDefault();
        unlockApp(document.getElementById('passcode-input').value);
      });

      document.getElementById('lock-btn').addEventListener('click', lockApp);

      document.getElementById('member-select').addEventListener('change', e => {
        state.currentMember = e.target.value;
        renderCover();
      });

      document.getElementById('cover-upload-btn').addEventListener('click', () => {
        if (state.currentMember !== ADMIN_NAME) return;
        document.getElementById('cover-file').click();
      });

      document.getElementById('cover-file').addEventListener('change', e => {
        if (state.currentMember !== ADMIN_NAME) return;
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          state.cover = reader.result;
          saveState();
          renderCover();
        };
        reader.readAsDataURL(file);
      });

      document.getElementById('cover-reset-btn').addEventListener('click', () => {
        if (state.currentMember !== ADMIN_NAME) return;
        state.cover = DEFAULT_COVER;
        saveState();
        renderCover();
      });

      document.querySelectorAll('[data-tab]').forEach(btn => {
        btn.addEventListener('click', () => {
          const tab = btn.dataset.tab;
          document.querySelectorAll('[data-tab]').forEach(b => b.classList.toggle('primary', b === btn));
          ['sessions', 'courts', 'aims'].forEach(name => {
            document.getElementById('tab-' + name).classList.toggle('hidden', name !== tab);
          });
        });
      });

      document.querySelectorAll('[data-filter]').forEach(btn => {
        btn.addEventListener('click', () => {
          state.filter = btn.dataset.filter;
          document.querySelectorAll('[data-filter]').forEach(b => b.classList.toggle('primary', b === btn));
          renderSessions();
        });
      });

      document.getElementById('preset-location-btn').addEventListener('click', () => {
        document.getElementById('session-location').value = '牽晴間';
      });
      document.getElementById('court-preset-btn').addEventListener('click', () => {
        document.getElementById('court-location').value = '牽晴間';
      });

      document.getElementById('session-form').addEventListener('submit', e => {
        e.preventDefault();
        state.sessions.unshift({
          id: Date.now(),
          type: document.getElementById('session-type').value,
          location: document.getElementById('session-location').value.trim(),
          date: document.getElementById('session-date').value,
          slot: document.getElementById('session-slot').value
        });
        saveState();
        renderSessions();
        e.target.reset();
      });

      document.getElementById('court-form').addEventListener('submit', e => {
        e.preventDefault();
        state.courts.unshift({
          id: Date.now(),
          location: document.getElementById('court-location').value.trim(),
          fee: Number(document.getElementById('court-fee').value) || 0,
          date: document.getElementById('court-date').value,
          slot: document.getElementById('court-slot').value
        });
        saveState();
        renderCourts();
        e.target.reset();
      });

      document.getElementById('session-list').addEventListener('click', e => {
        const id = e.target.dataset.delSession;
        if (!id) return;
        state.sessions = state.sessions.filter(s => String(s.id) !== String(id));
        saveState();
        renderSessions();
      });

      document.getElementById('court-list').addEventListener('click', e => {
        const id = e.target.dataset.delCourt;
        if (!id) return;
        state.courts = state.courts.filter(c => String(c.id) !== String(id));
        saveState();
        renderCourts();
      });
    });
  </script>
</body>
</html>
