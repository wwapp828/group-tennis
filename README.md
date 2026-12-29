<!DOCTYPE html>
<html lang="zh-HK">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>三五成群學網球</title>
<style>
  :root {
    --bg: #f4f7f2;
    --surface: #ffffff;
    --surface-2: #edf3e8;
    --ink: #1e2d24;
    --muted: #5a6f62;
    --primary: #2e7d32;
    --primary-dark: #1f5a22;
    --accent: #c7e628;
    --border: #d5e0d0;
    --danger: #c62828;
    --shadow: 0 6px 20px rgba(30, 45, 36, 0.08);
    --radius: 14px;
  }
  * { box-sizing: border-box; }
  html, body {
    margin: 0; padding: 0;
    width: 100%;
    max-width: 100vw;
    overflow-x: hidden;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang HK", "Noto Sans TC", sans-serif;
    background: var(--bg); color: var(--ink);
    line-height: 1.5;
    -webkit-text-size-adjust: 100%;
  }
  .hidden { display: none !important; }

  #lock-screen {
    position: fixed; inset: 0; z-index: 9999;
    background: linear-gradient(135deg, #1b4323, #2e7d32);
    display: flex; align-items: center; justify-content: center;
    padding: 20px;
  }
  .lock-card {
    background: var(--surface);
    width: 100%; max-width: 380px;
    border-radius: 20px; padding: 28px 24px;
    text-align: center; box-shadow: 0 20px 50px rgba(0,0,0,0.25);
  }
  .lock-card h1 { margin: 12px 0 4px; font-size: 1.35rem; }
  .lock-card p { margin: 0 0 18px; color: var(--muted); font-size: 0.92rem; }
  .lock-input {
    width: 100%; padding: 12px 14px; font-size: 16px;
    border: 1.5px solid var(--border); border-radius: 12px;
    text-align: center; letter-spacing: 3px;
  }
  .lock-input:focus { outline: none; border-color: var(--primary); }
  .lock-error { color: var(--danger); font-size: 0.88rem; min-height: 20px; margin: 8px 0 0; }

  .btn {
    display: inline-flex; align-items: center; justify-content: center; gap: 6px;
    padding: 9px 14px; border-radius: 10px; border: 1px solid transparent;
    font-size: 0.9rem; font-weight: 600; cursor: pointer;
    text-decoration: none;
    transition: background 0.15s, transform 0.08s;
  }
  .btn:active { transform: translateY(1px); }
  .btn:disabled { opacity: 0.5; cursor: not-allowed; }
  .btn-primary { background: var(--primary); color: #fff; }
  .btn-primary:hover { background: var(--primary-dark); }
  .btn-outline { background: var(--surface); color: var(--ink); border-color: var(--border); }
  .btn-outline:hover { background: var(--surface-2); }
  .btn-danger { background: #ffebee; color: var(--danger); border-color: #ffcdd2; }
  .btn-sm { padding: 6px 10px; font-size: 0.82rem; border-radius: 8px; }
  .btn-pill {
    border-radius: 999px; padding: 5px 14px; font-size: 0.82rem;
    background: var(--surface-2); color: var(--primary-dark);
    border: 1px solid var(--border); cursor: pointer; font-weight: 600;
  }
  .btn-pill:hover { background: #dcebd4; }

  header.topbar {
    position: sticky; top: 0; z-index: 100;
    background: rgba(255,255,255,0.96); backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
    width: 100%;
  }
  .topbar-inner {
    max-width: 980px; margin: 0 auto; padding: 10px 14px;
    display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
  }
  .brand { display: flex; align-items: center; gap: 8px; font-weight: 800; font-size: 1rem; }
  .sync-pill {
    font-size: 0.74rem; padding: 2px 8px; border-radius: 999px;
    background: var(--surface-2); color: var(--primary-dark); border: 1px solid var(--border);
  }
  .top-actions { display: flex; align-items: center; gap: 6px; flex-wrap: wrap; }
  .member-select {
    padding: 6px 8px; border-radius: 8px; border: 1px solid var(--border);
    background: var(--surface-2); font-weight: 600; color: var(--ink); font-size: 0.88rem;
  }

  .container {
    width: 100%;
    max-width: 980px;
    margin: 0 auto;
    padding: 12px;
  }

  .cover-wrap {
    background: var(--surface); border-radius: var(--radius);
    overflow: hidden; border: 1px solid var(--border); box-shadow: var(--shadow);
    margin-bottom: 14px; width: 100%;
  }
  .cover-stage {
    width: 100%;
    min-height: 160px;
    max-height: 360px;
    background: #dbe8d4;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .cover-stage img {
    width: 100%;
    height: auto;
    max-height: 360px;
    object-fit: contain;
    display: block;
  }
  .cover-stage svg {
    width: 100%;
    height: auto;
    max-height: 260px;
    display: block;
  }
  .cover-bar {
    padding: 8px 12px; background: var(--surface);
    border-top: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between; gap: 8px; flex-wrap: wrap;
    font-size: 0.8rem; color: var(--muted);
  }

  .tabs { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
  .tab-btn {
    padding: 8px 14px; border-radius: 999px; border: 1px solid var(--border);
    background: var(--surface); color: var(--muted); font-weight: 700; font-size: 0.88rem; cursor: pointer;
  }
  .tab-btn.active { background: var(--primary); color: #fff; border-color: var(--primary); }

  .card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: var(--radius); padding: 14px; box-shadow: var(--shadow);
    margin-bottom: 12px; width: 100%;
  }
  .card h2 { margin: 0 0 10px; font-size: 1rem; }

  .motto-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 8px;
    width: 100%;
  }
  @media (min-width: 640px) {
    .motto-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  }
  .motto-item {
    background: var(--surface-2); padding: 8px 10px; border-radius: 10px;
    font-size: 0.84rem; font-weight: 600; color: var(--primary-dark);
    word-break: break-word;
  }

  .toolbar {
    display: flex; align-items: center; justify-content: space-between; gap: 8px;
    flex-wrap: wrap; margin-bottom: 12px;
  }
  .filters { display: flex; gap: 6px; flex-wrap: wrap; }
  .filter-chip {
    padding: 5px 12px; border-radius: 999px; border: 1px solid var(--border);
    background: var(--surface); font-size: 0.82rem; font-weight: 600; cursor: pointer;
  }
  .filter-chip.active { background: var(--ink); color: #fff; border-color: var(--ink); }

  .item-card {
    border: 1px solid var(--border); border-radius: 12px; padding: 12px;
    margin-bottom: 10px; background: #fcfefd; width: 100%;
  }
  .item-head {
    display: flex; align-items: flex-start; justify-content: space-between; gap: 8px; flex-wrap: wrap;
  }
  .badge {
    display: inline-block; padding: 2px 8px; border-radius: 999px;
    font-size: 0.76rem; font-weight: 700;
  }
  .badge-lesson { background: #e8f5e9; color: #1b5e20; }
  .badge-practice { background: #fff8e1; color: #8d6e00; }
  .badge-book { background: #e3f2fd; color: #1565c0; }
  .badge-full { background: #ffebee; color: #c62828; }
  .badge-owner { background: #f1f5f9; color: #334155; }
  .item-meta { font-size: 0.88rem; color: var(--muted); margin: 6px 0 8px; word-break: break-word; }
  .fee-box {
    display: flex; gap: 8px; flex-wrap: wrap; align-items: center;
    background: var(--surface-2); padding: 8px 10px; border-radius: 10px;
    font-size: 0.82rem; margin: 8px 0;
  }
  .fee-highlight { font-weight: 800; color: var(--primary-dark); }
  .item-actions { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; }
  .attendees { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 8px; align-items: center; }
  .attendee-tag {
    padding: 3px 9px; border-radius: 999px; font-size: 0.76rem; font-weight: 600;
    background: #eef4eb; color: var(--ink);
  }
  .attendee-tag.me { background: var(--accent); color: #1b2e13; }

  .modal-backdrop {
    position: fixed; inset: 0; z-index: 500;
    background: rgba(15, 25, 18, 0.52);
    display: flex; align-items: center; justify-content: center; padding: 14px;
  }
  .modal {
    background: var(--surface); width: 100%; max-width: 520px;
    border-radius: 16px; padding: 18px; box-shadow: 0 20px 50px rgba(0,0,0,0.25);
    max-height: 90vh; overflow-y: auto;
  }
  .modal h3 { margin: 0 0 12px; font-size: 1.05rem; }
  .field { display: flex; flex-direction: column; gap: 5px; margin-bottom: 12px; min-width: 0; }
  .field label { font-size: 0.84rem; font-weight: 700; color: var(--ink); }
  .input, .select, .textarea {
    width: 100%; min-width: 0; min-height: 42px; padding: 8px 10px;
    border: 1px solid var(--border); border-radius: 10px;
    font-size: 16px;
    font-family: inherit; background: #fff; color: var(--ink);
  }
  .textarea { min-height: 76px; resize: vertical; }
  .row-2 { display: grid; grid-template-columns: 1fr; gap: 10px; }
  @media (min-width: 640px) {
    .row-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px; }
  }
  .modal-footer { display: flex; justify-content: flex-end; gap: 8px; margin-top: 12px; flex-wrap: wrap; }
  .quick-loc { margin-top: 6px; display: flex; gap: 6px; flex-wrap: wrap; }
  .toast {
    position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
    background: #1e2d24; color: #fff; padding: 9px 16px; border-radius: 999px;
    font-size: 0.84rem; font-weight: 600; z-index: 2000; max-width: 90vw; text-align: center;
  }
</style>
</head>
<body>

<div id="lock-screen">
  <div class="lock-card">
    <svg width="56" height="56" viewBox="0 0 64 64" fill="none" aria-label="三五成群學網球 Logo">
      <circle cx="32" cy="32" r="30" fill="#EDF3E8" stroke="#2E7D32" stroke-width="2.5"/>
      <ellipse cx="25" cy="24" rx="8" ry="11" transform="rotate(-30 25 24)" stroke="#1F5A22" stroke-width="2.5" fill="#fff"/>
      <line x1="30" y1="32" x2="40" y2="49" stroke="#1F5A22" stroke-width="3" stroke-linecap="round"/>
      <ellipse cx="39" cy="24" rx="8" ry="11" transform="rotate(30 39 24)" stroke="#2E7D32" stroke-width="2.5" fill="#fff"/>
      <line x1="34" y1="32" x2="24" y2="49" stroke="#2E7D32" stroke-width="3" stroke-linecap="round"/>
      <circle cx="32" cy="37" r="7" fill="#C7E628" stroke="#1F5A22" stroke-width="2"/>
      <path d="M26.5 34.5C29.5 35.5 31 39 30.5 43.2" stroke="#fff" stroke-width="1.4" stroke-linecap="round"/>
      <path d="M37.5 34.5C34.5 35.5 33 39 33.5 43.2" stroke="#fff" stroke-width="1.4" stroke-linecap="round"/>
    </svg>
    <h1>三五成群學網球</h1>
    <p>私人空間 · 請輸入登入密碼進入</p>
    <form id="lock-form">
      <input id="lock-password" class="lock-input" type="password" placeholder="輸入登入密碼" autocomplete="off" />
      <div id="lock-error" class="lock-error"></div>
      <button type="submit" class="btn btn-primary" style="width:100%; margin-top:8px;">解鎖進入</button>
    </form>
  </div>
</div>

<div id="app-shell" class="hidden">
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand">
        <svg width="30" height="30" viewBox="0 0 64 64" fill="none">
          <circle cx="32" cy="32" r="30" fill="#EDF3E8" stroke="#2E7D32" stroke-width="3"/>
          <ellipse cx="25" cy="24" rx="8" ry="11" transform="rotate(-30 25 24)" stroke="#1F5A22" stroke-width="2.8" fill="#fff"/>
          <line x1="30" y1="32" x2="40" y2="49" stroke="#1F5A22" stroke-width="3.2" stroke-linecap="round"/>
          <ellipse cx="39" cy="24" rx="8" ry="11" transform="rotate(30 39 24)" stroke="#2E7D32" stroke-width="2.8" fill="#fff"/>
          <line x1="34" y1="32" x2="24" y2="49" stroke="#2E7D32" stroke-width="3.2" stroke-linecap="round"/>
          <circle cx="32" cy="37" r="7" fill="#C7E628" stroke="#1F5A22" stroke-width="2"/>
        </svg>
        <span>三五成群學網球</span>
        <span id="sync-status" class="sync-pill">本機模式</span>
      </div>
      <div class="top-actions">
        <label style="font-size:0.82rem; color:var(--muted);">身分：</label>
        <select id="member-select" class="member-select"></select>
        <button id="btn-admin-auth" class="btn btn-outline btn-sm">慧慧解鎖修改</button>
        <button id="btn-refresh-sync" class="btn btn-outline btn-sm">同步</button>
        <button id="btn-lock" class="btn btn-outline btn-sm">上鎖</button>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="cover-wrap">
      <div id="cover-stage" class="cover-stage"></div>
      <div class="cover-bar">
        <span id="cover-status">固定封面 · 僅慧慧（密碼驗證）可修改內容</span>
      </div>
    </section>

    <nav class="tabs">
      <button class="tab-btn active" data-tab="sessions">課堂總覽</button>
      <button class="tab-btn" data-tab="calendar">行事曆預覽</button>
      <button class="tab-btn" data-tab="bookings">Book 場管理</button>
    </nav>

    <section id="tab-sessions">
      <div class="card">
        <h2>本會宗旨</h2>
        <div class="motto-grid">
          <div class="motto-item">1. 認真學網球</div>
          <div class="motto-item">2. 虛心學網球</div>
          <div class="motto-item">3. 不準批評球技</div>
          <div class="motto-item">4. 不準遲到</div>
          <div class="motto-item">5. 不準自吹自擂</div>
          <div class="motto-item">6. 不準賭博</div>
        </div>
      </div>
      <div class="card">
        <div class="toolbar">
          <div class="filters">
            <button class="filter-chip active" data-filter="all">全部</button>
            <button class="filter-chip" data-filter="lesson">網球堂</button>
            <button class="filter-chip" data-filter="practice">自己練習</button>
          </div>
          <button id="btn-add-session" class="btn btn-primary btn-sm">＋ 新增課堂／練習</button>
        </div>
        <div id="sessions-list"></div>
      </div>
    </section>

    <section id="tab-calendar" class="hidden">
      <div class="card">
        <div class="toolbar">
          <h2 style="margin:0;">行事曆預覽（課堂＋Book 場）</h2>
          <button id="btn-export-all-ics" class="btn btn-primary btn-sm">下載全部 .ics</button>
        </div>
        <div id="calendar-list"></div>
      </div>
    </section>

    <section id="tab-bookings" class="hidden">
      <div class="card">
        <div class="toolbar">
          <h2 style="margin:0;">Book 場管理</h2>
          <button id="btn-add-booking" class="btn btn-primary btn-sm">＋ 新增 Book 場</button>
        </div>
        <div id="bookings-list"></div>
      </div>
    </section>
  </main>
</div>

<!-- 慧慧修改密碼驗證 Modal -->
<div id="admin-modal" class="modal-backdrop hidden">
  <div class="modal">
    <h3>慧慧管理員驗證</h3>
    <p style="font-size:0.88rem; color:var(--muted); margin:0 0 10px;">修改內容只可以係慧慧，請輸入管理員密碼。</p>
    <form id="admin-form">
      <div class="field">
        <label for="admin-password">管理員密碼</label>
        <input id="admin-password" class="input" type="password" placeholder="輸入管理員密碼" autocomplete="off" required />
      </div>
      <div id="admin-error" class="lock-error"></div>
      <div class="modal-footer">
        <button type="button" class="btn btn-outline" data-close-modal="admin-modal">取消</button>
        <button type="submit" class="btn btn-primary">確認</button>
      </div>
    </form>
  </div>
</div>

<!-- 課堂／練習 Modal -->
<div id="session-modal" class="modal-backdrop hidden">
  <div class="modal">
    <h3 id="session-modal-title">新增課堂／練習</h3>
    <form id="session-form">
      <input type="hidden" id="s-id" />
      <div class="row-2">
        <div class="field">
          <label for="s-creator">新增成員</label>
          <select id="s-creator" class="select" required></select>
        </div>
        <div class="field">
          <label for="s-type">類型</label>
          <select id="s-type" class="select">
            <option value="lesson">網球堂</option>
            <option value="practice">自己練習</option>
          </select>
        </div>
      </div>
      <div class="row-2">
        <div class="field">
          <label for="s-date">日期</label>
          <input id="s-date" class="input" type="date" required />
        </div>
        <div class="field">
          <label for="s-slot">時間（一小時一節）</label>
          <select id="s-slot" class="select" required></select>
        </div>
      </div>
      <div class="field">
        <label for="s-max">限定人數（0 或留空＝不限）</label>
        <input id="s-max" class="input" type="number" min="0" max="30" step="1" placeholder="例如：6" />
      </div>
      <div class="field">
        <label for="s-location">地點</label>
        <input id="s-location" class="input" type="text" placeholder="輸入地點" required />
        <div class="quick-loc">
          <button type="button" class="btn-pill" data-fill-target="s-location" data-fill-value="牽晴間">牽晴間</button>
        </div>
      </div>
      <div class="row-2">
        <div class="field">
          <label for="s-court-fee">場錢 HK$</label>
          <input id="s-court-fee" class="input" type="number" min="0" step="1" placeholder="例如：120" />
        </div>
        <div class="field">
          <label for="s-coach-fee">教練錢 HK$</label>
          <input id="s-coach-fee" class="input" type="number" min="0" step="1" placeholder="例如：600" />
        </div>
      </div>
      <div class="field">
        <label for="s-note">備註（選填）</label>
        <textarea id="s-note" class="textarea" placeholder="場地編號、帶波等"></textarea>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-outline" data-close-modal="session-modal">取消</button>
        <button type="submit" class="btn btn-primary">儲存</button>
      </div>
    </form>
  </div>
</div>

<!-- Book 場 Modal -->
<div id="booking-modal" class="modal-backdrop hidden">
  <div class="modal">
    <h3 id="booking-modal-title">新增 Book 場</h3>
    <form id="booking-form">
      <input type="hidden" id="b-id" />
      <div class="row-2">
        <div class="field">
          <label for="b-date">日期</label>
          <input id="b-date" class="input" type="date" required />
        </div>
        <div class="field">
          <label for="b-slot">時間（一小時一節）</label>
          <select id="b-slot" class="select" required></select>
        </div>
      </div>
      <div class="field">
        <label for="b-location">地點</label>
        <input id="b-location" class="input" type="text" placeholder="輸入地點" required />
        <div class="quick-loc">
          <button type="button" class="btn-pill" data-fill-target="b-location" data-fill-value="牽晴間">牽晴間</button>
        </div>
      </div>
      <div class="row-2">
        <div class="field">
          <label for="b-court">場號（選填）</label>
          <input id="b-court" class="input" type="text" placeholder="例如：1 號場" />
        </div>
        <div class="field">
          <label for="b-owner">負責人</label>
          <select id="b-owner" class="select"></select>
        </div>
      </div>
      <div class="field">
        <label for="b-fee">場租總額 HK$（選填）</label>
        <input id="b-fee" class="input" type="number" min="0" step="1" placeholder="例如：120" />
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-outline" data-close-modal="booking-modal">取消</button>
        <button type="submit" class="btn btn-primary">儲存</button>
      </div>
    </form>
  </div>
</div>

<!-- 報名成功後自動彈出通知 Modal -->
<div id="notify-modal" class="modal-backdrop hidden">
  <div class="modal">
    <h3 id="notify-title">報名成功！立即發出通知</h3>
    <p id="notify-summary" style="font-size:0.88rem; color:var(--muted); white-space:pre-line; background:var(--surface-2); padding:12px; border-radius:10px;"></p>
    <div style="display:flex; gap:8px; flex-wrap:wrap; margin-top:14px;">
      <a id="notify-gcal" class="btn btn-primary btn-sm" href="#" target="_blank" rel="noopener">加入 Google Calendar</a>
      <a id="notify-wa" class="btn btn-outline btn-sm" href="#" target="_blank" rel="noopener">發出 WhatsApp 通知</a>
      <button id="notify-ics" type="button" class="btn btn-outline btn-sm">下載 .ics</button>
    </div>
    <div class="modal-footer">
      <button type="button" class="btn btn-outline" data-close-modal="notify-modal">完成</button>
    </div>
  </div>
</div>

<div id="toast" class="toast hidden"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
(() => {
  'use strict';

  const SUPABASE_URL = 'https://vpbzsbyqdzszaeilruvn.supabase.co';
  const SUPABASE_ANON_KEY = 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InZwYnpzYnlxZHpzemFlaWxydXZuIiwicm9sZSI6ImFub24iLCJpYXQiOjE3OTg0NTUwNzYsImV4cCI6MjExNDAzMTA3Nn0.Rh5hM4--yU47Mf9SbyIdf3yIyz7NxQFBJIe8T6HfMd4';
  const STATE_ROW_ID = 'group_tennis';

  const STORAGE_KEY = 'group_tennis_v18_supabase';
  const LOGIN_PASSCODE = '17b';
  const ADMIN_PASSCODE = '828828';
  const ADMIN_NAME = '慧慧';
  const MEMBERS = ['慧慧', '呀麟', '揚仔', 'Izzy', '肥傑', '鄧永傑'];
  const FIXED_COVER_URL = 'https://raw.githubusercontent.com/wwapp828/Tennis-main-page/refs/heads/main/B060B58E-6D0C-4FAB-9ECA-49531696EC32.jpeg';

  const TIME_SLOTS = [];
  for (let h = 7; h <= 21; h++) {
    const start = String(h).padStart(2, '0') + ':00';
    const end = String(h + 1).padStart(2, '0') + ':00';
    TIME_SLOTS.push(`${start} - ${end}`);
  }

  const DEFAULT_COVER_SVG = `
    <svg viewBox="0 0 1200 500" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid meet">
      <defs>
        <linearGradient id="courtBg" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0%" stop-color="#2e7d32"/>
          <stop offset="100%" stop-color="#4e9a51"/>
        </linearGradient>
      </defs>
      <rect width="1200" height="500" fill="url(#courtBg)"/>
      <rect x="80" y="55" width="1040" height="390" fill="none" stroke="#ffffff" stroke-width="6" opacity="0.9"/>
      <line x1="80" y1="115" x2="1120" y2="115" stroke="#ffffff" stroke-width="4" opacity="0.8"/>
      <line x1="80" y1="385" x2="1120" y2="385" stroke="#ffffff" stroke-width="4" opacity="0.8"/>
      <line x1="600" y1="55" x2="600" y2="445" stroke="#ffffff" stroke-width="6" opacity="0.9"/>
      <line x1="340" y1="115" x2="340" y2="385" stroke="#ffffff" stroke-width="4" opacity="0.8"/>
      <line x1="860" y1="115" x2="860" y2="385" stroke="#ffffff" stroke-width="4" opacity="0.8"/>
      <line x1="340" y1="250" x2="860" y2="250" stroke="#ffffff" stroke-width="4" opacity="0.8"/>
      <circle cx="980" cy="145" r="24" fill="#c7e628" stroke="#1f5a22" stroke-width="3"/>
      <path d="M960 137C971 141 976 153 975 168" stroke="#ffffff" stroke-width="3" fill="none" stroke-linecap="round"/>
    </svg>`;

  const defaultState = () => ({
    updatedAt: 0,
    sessions: [
      {
        id: 's-demo-1',
        creator: ADMIN_NAME,
        type: 'lesson',
        date: '2026-12-29',
        slot: '20:00 - 21:00',
        location: '牽晴間',
        maxAttendees: 6,
        courtFee: 120,
        coachFee: 600,
        note: '記得帶水同球拍',
        attendees: [ADMIN_NAME, '呀麟', '揚仔']
      }
    ],
    bookings: [
      {
        id: 'b-demo-1',
        creator: ADMIN_NAME,
        date: '2026-12-30',
        slot: '19:00 - 20:00',
        location: '牽晴間',
        court: '1 號場',
        owner: ADMIN_NAME,
        fee: 120,
        attendees: [ADMIN_NAME, '呀麟']
      }
    ]
  });

  function normalizePayload(raw) {
    const base = defaultState();
    if (!raw || typeof raw !== 'object') return base;
    const sessions = Array.isArray(raw.sessions) ? raw.sessions : base.sessions;
    const bookings = Array.isArray(raw.bookings) ? raw.bookings : base.bookings;
    return {
      updatedAt: Number(raw.updatedAt || 0),
      sessions,
      bookings
    };
  }

  function loadLocalState() {
    try {
      const raw = localStorage.getItem(STORAGE_KEY) || localStorage.getItem('group_tennis_v17');
      if (!raw) return { currentMember: '呀麟', ...defaultState() };
      const parsed = JSON.parse(raw);
      return {
        currentMember: MEMBERS.includes(parsed.currentMember) ? parsed.currentMember : '呀麟',
        ...normalizePayload(parsed)
      };
    } catch (_) {
      return { currentMember: '呀麟', ...defaultState() };
    }
  }

  let state = loadLocalState();
  let adminVerified = false;
  let pendingAdminAction = null;
  let activeTab = 'sessions';
  let activeFilter = 'all';
  let lastNotifySession = null;
  let isApplyingRemote = false;
  let realtimeChannel = null;

  const hasSupabaseConfig =
    typeof window.supabase !== 'undefined' &&
    !SUPABASE_URL.includes('YOUR_PROJECT_REF') &&
    !SUPABASE_ANON_KEY.includes('YOUR_SUPABASE_ANON_KEY');

  let sb = null;
  try {
    if (hasSupabaseConfig && typeof window.supabase.createClient === 'function') {
      sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    }
  } catch (err) {
    console.error('Supabase init failed:', err);
  }

  function setSyncStatus(text) {
    const el = document.getElementById('sync-status');
    if (el) el.textContent = text;
  }

  function saveLocalOnly() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify({
        currentMember: state.currentMember,
        updatedAt: state.updatedAt,
        sessions: state.sessions,
        bookings: state.bookings
      }));
    } catch (_) {
      showToast('本機儲存空間已滿');
    }
  }

  async function saveState() {
    state.updatedAt = Date.now();
    saveLocalOnly();

    if (!sb) {
      setSyncStatus('本機模式');
      return;
    }

    setSyncStatus('同步中…');
    const payload = {
      updatedAt: state.updatedAt,
      sessions: state.sessions,
      bookings: state.bookings
    };
    const { error } = await sb
      .from('app_state')
      .upsert({
        id: STATE_ROW_ID,
        payload,
        updated_at: new Date(state.updatedAt).toISOString()
      }, { onConflict: 'id' });

    if (error) {
      setSyncStatus('同步失敗');
      showToast('雲端同步失敗，已暫存本機');
    } else {
      setSyncStatus('已同步');
    }
  }

  async function fetchRemoteState(silent = false) {
    if (!sb) {
      setSyncStatus('未設定 Supabase');
      return;
    }
    if (!silent) setSyncStatus('讀取中…');
    const { data, error } = await sb
      .from('app_state')
      .select('payload, updated_at')
      .eq('id', STATE_ROW_ID)
      .maybeSingle();

    if (error) {
      setSyncStatus('連線異常');
      if (!silent) showToast('未能讀取雲端資料');
      return;
    }

    if (!data || !data.payload || !Object.keys(data.payload).length) {
      setSyncStatus('已連線');
      await saveState();
      return;
    }

    const remote = normalizePayload(data.payload);
    const remoteTs = remote.updatedAt || Date.parse(data.updated_at || '') || 0;
    if (remoteTs >= (state.updatedAt || 0) || !state.updatedAt) {
      isApplyingRemote = true;
      state.sessions = remote.sessions;
      state.bookings = remote.bookings;
      state.updatedAt = remoteTs;
      saveLocalOnly();
      renderAll();
      isApplyingRemote = false;
      if (!silent) showToast('已同步最新雲端資料');
    }
    setSyncStatus('已同步');
  }

  function startRealtimeSync() {
    if (!sb || realtimeChannel) return;
    realtimeChannel = sb
      .channel('group-tennis-realtime')
      .on(
        'postgres_changes',
        { event: '*', schema: 'public', table: 'app_state', filter: `id=eq.${STATE_ROW_ID}` },
        payload => {
          if (isApplyingRemote) return;
          const row = payload.new;
          if (!row || !row.payload) return;
          const remote = normalizePayload(row.payload);
          const remoteTs = remote.updatedAt || Date.parse(row.updated_at || '') || 0;
          if (remoteTs > (state.updatedAt || 0)) {
            isApplyingRemote = true;
            state.sessions = remote.sessions;
            state.bookings = remote.bookings;
            state.updatedAt = remoteTs;
            saveLocalOnly();
            renderAll();
            isApplyingRemote = false;
            setSyncStatus('已同步');
            showToast('收到最新群組更新');
          }
        }
      )
      .subscribe(status => {
        if (status === 'SUBSCRIBED') setSyncStatus('即時同步中');
      });
  }

  function canModifyContent() {
    return state.currentMember === ADMIN_NAME && adminVerified;
  }

  function requireAdmin(actionFn) {
    if (canModifyContent()) {
      actionFn();
      return;
    }
    pendingAdminAction = actionFn;
    document.getElementById('admin-password').value = '';
    document.getElementById('admin-error').textContent = '';
    openModal('admin-modal');
  }

  function showToast(msg) {
    const el = document.getElementById('toast');
    el.textContent = msg;
    el.classList.remove('hidden');
    clearTimeout(showToast._t);
    showToast._t = setTimeout(() => el.classList.add('hidden'), 2400);
  }

  function escapeHtml(str) {
    return String(str || '')
      .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;').replace(/'/g, '&#39;');
  }

  function calcFees(s) {
    const court = Number(s.courtFee || 0);
    const coach = Number(s.coachFee || 0);
    const total = court + coach;
    const count = (s.attendees || []).length;
    const perPerson = count > 0 && total > 0 ? Math.ceil(total / count) : 0;
    return { court, coach, total, count, perPerson };
  }

  function calcBookingFee(b) {
    const fee = Number(b.fee || 0);
    const attendees = Array.isArray(b.attendees) ? b.attendees : [];
    const count = attendees.length;
    const perPerson = fee > 0 && count > 0 ? Math.ceil(fee / count) : 0;
    return { fee, count, perPerson, attendees };
  }

  function populateSelects() {
    const memberSel = document.getElementById('member-select');
    memberSel.innerHTML = MEMBERS.map(m => `<option value="${escapeHtml(m)}">${escapeHtml(m)}</option>`).join('');
    memberSel.value = state.currentMember;

    const creatorSel = document.getElementById('s-creator');
    creatorSel.innerHTML = MEMBERS.map(m => `<option value="${escapeHtml(m)}">${escapeHtml(m)}</option>`).join('');

    const ownerSel = document.getElementById('b-owner');
    ownerSel.innerHTML = MEMBERS.map(m => `<option value="${escapeHtml(m)}">${escapeHtml(m)}</option>`).join('');

    const slotOpts = TIME_SLOTS.map(t => `<option value="${t}">${t}</option>`).join('');
    document.getElementById('s-slot').innerHTML = slotOpts;
    document.getElementById('b-slot').innerHTML = slotOpts;
  }

  function renderCover() {
    const stage = document.getElementById('cover-stage');
    const img = document.createElement('img');
    img.src = FIXED_COVER_URL;
    img.alt = '三五成群學網球封面';
    img.addEventListener('error', () => {
      stage.innerHTML = DEFAULT_COVER_SVG;
    }, { once: true });
    stage.innerHTML = '';
    stage.appendChild(img);

    const authBtn = document.getElementById('btn-admin-auth');
    if (canModifyContent()) {
      authBtn.textContent = '慧慧已解鎖修改';
      document.getElementById('cover-status').textContent = '已驗證慧慧權限：可新增／編輯／刪除所有內容';
    } else {
      authBtn.textContent = '慧慧解鎖修改';
      document.getElementById('cover-status').textContent = `目前身分：${state.currentMember}（只可參加；修改內容只可以係慧慧，密碼 828828）`;
    }
  }

  function parseSlotToGoogleDates(dateStr, slotStr) {
    const [start, end] = String(slotStr || '09:00 - 10:00').split(' - ');
    const d = dateStr.replace(/-/g, '');
    const s = (start || '09:00').replace(':', '') + '00';
    const e = (end || '10:00').replace(':', '') + '00';
    return { start: `${d}T${s}`, end: `${d}T${e}` };
  }

  function buildGoogleCalUrl(title, dateStr, slotStr, location, details) {
    const { start, end } = parseSlotToGoogleDates(dateStr, slotStr);
    const params = new URLSearchParams({
      action: 'TEMPLATE',
      text: title,
      dates: `${start}/${end}`,
      location: location || '',
      details: details || ''
    });
    return `https://calendar.google.com/calendar/render?${params.toString()}`;
  }

  function downloadIcs(events, filename) {
    const lines = [
      'BEGIN:VCALENDAR',
      'VERSION:2.0',
      'PRODID:-//三五成群學網球//HK//ZH',
      'CALSCALE:GREGORIAN'
    ];
    events.forEach(ev => {
      const { start, end } = parseSlotToGoogleDates(ev.date, ev.slot);
      lines.push(
        'BEGIN:VEVENT',
        `UID:${ev.id}@group-tennis-hk`,
        `SUMMARY:${ev.title}`,
        `DTSTART:${start}`,
        `DTEND:${end}`,
        `LOCATION:${ev.location || ''}`,
        `DESCRIPTION:${(ev.details || '').replace(/\n/g, '\\n')}`,
        'END:VEVENT'
      );
    });
    lines.push('END:VCALENDAR');
    const blob = new Blob([lines.join('\r\n')], { type: 'text/calendar;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url; a.download = filename;
    document.body.appendChild(a); a.click(); a.remove();
    URL.revokeObjectURL(url);
  }

  function buildSessionNotifyText(s, actionLabel) {
    const label = s.type === 'lesson' ? '網球堂' : '自己練習';
    const { court, coach, total, count, perPerson } = calcFees(s);
    const capText = Number(s.maxAttendees) > 0 ? `${count} / ${s.maxAttendees} 人` : `${count} 人（不限）`;
    const lines = [
      `【三五成群學網球】${actionLabel || ''}`,
      `${label}（建立者：${s.creator || ADMIN_NAME}）`,
      `日期：${s.date}`,
      `時間：${s.slot}`,
      `地點：${s.location}`,
      `參加人數：${capText}`,
      `名單：${(s.attendees || []).join('、') || '暫無'}`
    ];
    if (total > 0) {
      lines.push(`費用：場錢 HK$${court} + 教練錢 HK$${coach} = 總共 HK$${total}`);
      lines.push(`人均收費：約 HK$${perPerson} / 人`);
    }
    if (s.note) lines.push(`備註：${s.note}`);
    return lines.join('\n');
  }

  function openNotifyModal(s, actionLabel) {
    lastNotifySession = s;
    const text = buildSessionNotifyText(s, actionLabel);
    const label = s.type === 'lesson' ? '網球堂' : '自己練習';
    document.getElementById('notify-title').textContent = `${state.currentMember} ${actionLabel}！`;
    document.getElementById('notify-summary').textContent = text;
    document.getElementById('notify-gcal').href = buildGoogleCalUrl(`三五成群：${label}`, s.date, s.slot, s.location, text);
    document.getElementById('notify-wa').href = `https://wa.me/?text=${encodeURIComponent(text)}`;
    openModal('notify-modal');
  }

  function renderSessions() {
    const wrap = document.getElementById('sessions-list');
    const list = state.sessions
      .filter(s => activeFilter === 'all' || s.type === activeFilter)
      .sort((a, b) => (a.date + a.slot).localeCompare(b.date + b.slot));
    const canEdit = canModifyContent();

    if (!list.length) {
      wrap.innerHTML = `<p style="color:var(--muted); margin:8px 0;">暫時未有記錄。</p>`;
      return;
    }

    wrap.innerHTML = list.map(s => {
      const label = s.type === 'lesson' ? '網球堂' : '自己練習';
      const badgeCls = s.type === 'lesson' ? 'badge-lesson' : 'badge-practice';
      const attendees = s.attendees || [];
      const joined = attendees.includes(state.currentMember);
      const max = Number(s.maxAttendees || 0);
      const isFull = max > 0 && attendees.length >= max;
      const capText = max > 0 ? `${attendees.length} / ${max} 人` : `${attendees.length} 人`;
      const { court, coach, total, perPerson } = calcFees(s);
      const waText = buildSessionNotifyText(s, '最新通知');
      const gcalUrl = buildGoogleCalUrl(`三五成群：${label}`, s.date, s.slot, s.location, waText);

      let joinBtn = '';
      if (joined) {
        joinBtn = `<button class="btn btn-sm btn-outline" data-toggle-attend="${escapeHtml(s.id)}">取消參加</button>`;
      } else if (isFull) {
        joinBtn = `<button class="btn btn-sm btn-outline" disabled>已滿額</button>`;
      } else {
        joinBtn = `<button class="btn btn-sm btn-primary" data-toggle-attend="${escapeHtml(s.id)}">參加</button>`;
      }

      return `
        <div class="item-card">
          <div class="item-head">
            <div>
              <span class="badge ${badgeCls}">${label}</span>
              <span class="badge badge-owner" style="margin-left:4px;">建立：${escapeHtml(s.creator || ADMIN_NAME)}</span>
              ${isFull ? `<span class="badge badge-full" style="margin-left:4px;">已滿額</span>` : ''}
              <strong style="margin-left:6px; font-size:0.9rem;">${escapeHtml(s.date)} · ${escapeHtml(s.slot)}</strong>
            </div>
            ${joinBtn}
          </div>
          <div class="item-meta">
            地點：<strong>${escapeHtml(s.location)}</strong> ｜ 人數：<strong>${capText}</strong>
            ${s.note ? `<br/>備註：${escapeHtml(s.note)}` : ''}
          </div>
          ${total > 0 ? `
            <div class="fee-box">
              <span>場錢：HK$${court}</span>
              <span>教練錢：HK$${coach}</span>
              <span>總額：HK$${total}</span>
              <span class="fee-highlight">人均：${perPerson > 0 ? `HK$${perPerson} / 人` : '未有人報名'}</span>
            </div>` : ''}
          <div class="attendees">
            ${attendees.map(m => `<span class="attendee-tag ${m === state.currentMember ? 'me' : ''}">${escapeHtml(m)}</span>`).join('') || '<span style="font-size:0.82rem;color:var(--muted);">暫無人報名</span>'}
          </div>
          <div class="item-actions">
            <a class="btn btn-outline btn-sm" href="${gcalUrl}" target="_blank" rel="noopener">Google Calendar</a>
            <button class="btn btn-outline btn-sm" data-ics-session="${escapeHtml(s.id)}">.ics</button>
            <a class="btn btn-outline btn-sm" href="https://wa.me/?text=${encodeURIComponent(waText)}" target="_blank" rel="noopener">WhatsApp 提醒</a>
            ${canEdit ? `<button class="btn btn-outline btn-sm" data-edit-session="${escapeHtml(s.id)}">編輯</button>` : ''}
            ${canEdit ? `<button class="btn btn-danger btn-sm" data-del-session="${escapeHtml(s.id)}">刪除</button>` : ''}
          </div>
        </div>`;
    }).join('');
  }

  function renderBookings() {
    const wrap = document.getElementById('bookings-list');
    const list = [...state.bookings].sort((a, b) => (a.date + a.slot).localeCompare(b.date + b.slot));
    const canEdit = canModifyContent();

    if (!list.length) {
      wrap.innerHTML = `<p style="color:var(--muted); margin:8px 0;">暫時未有 Book 場記錄。</p>`;
      return;
    }

    wrap.innerHTML = list.map(b => {
      const creator = b.creator || b.owner || ADMIN_NAME;
      const { fee, count, perPerson, attendees } = calcBookingFee(b);
      const joined = attendees.includes(state.currentMember);
      const feeText = fee > 0 ? `HK$${fee}` : '未填';
      const splitText = fee > 0
        ? (count > 0 ? `人均：HK$${perPerson} / 人（${count} 人）` : '未有人參加')
        : '免收／未填';
      const extra = `建立：${creator}｜場號：${b.court || '未填'}｜負責人：${b.owner}｜場租：${feeText}｜${splitText}｜名單：${attendees.join('、') || '暫無'}`;
      const waText = `【三五成群學網球】Book 場提醒\n日期：${b.date}\n時間：${b.slot}\n地點：${b.location}\n${extra}`;
      const gcalUrl = buildGoogleCalUrl(`三五成群 Book 場`, b.date, b.slot, b.location, extra);

      return `
        <div class="item-card">
          <div class="item-head">
            <div>
              <span class="badge badge-book">Book 場</span>
              <span class="badge badge-owner" style="margin-left:4px;">建立：${escapeHtml(creator)}</span>
              <strong style="margin-left:6px; font-size:0.9rem;">${escapeHtml(b.date)} · ${escapeHtml(b.slot)}</strong>
            </div>
            <button class="btn btn-sm ${joined ? 'btn-outline' : 'btn-primary'}" data-toggle-booking="${escapeHtml(b.id)}">
              ${joined ? '取消參加' : '參加'}
            </button>
          </div>
          <div class="item-meta">
            地點：<strong>${escapeHtml(b.location)}</strong>${b.court ? `（${escapeHtml(b.court)}）` : ''}<br/>
            負責人：${escapeHtml(b.owner)} ｜ 場租：${escapeHtml(feeText)}
          </div>
          ${fee > 0 ? `
            <div class="fee-box">
              <span>場租總額：HK$${fee}</span>
              <span>參加人數：${count} 人</span>
              <span class="fee-highlight">${escapeHtml(splitText)}</span>
            </div>` : ''}
          <div class="attendees">
            ${attendees.map(m => `<span class="attendee-tag ${m === state.currentMember ? 'me' : ''}">${escapeHtml(m)}</span>`).join('') || '<span style="font-size:0.82rem;color:var(--muted);">暫無人參加</span>'}
          </div>
          <div class="item-actions">
            <a class="btn btn-outline btn-sm" href="${gcalUrl}" target="_blank" rel="noopener">Google Calendar</a>
            <button class="btn btn-outline btn-sm" data-ics-booking="${escapeHtml(b.id)}">.ics</button>
            <a class="btn btn-outline btn-sm" href="https://wa.me/?text=${encodeURIComponent(waText)}" target="_blank" rel="noopener">WhatsApp 提醒</a>
            ${canEdit ? `<button class="btn btn-outline btn-sm" data-edit-booking="${escapeHtml(b.id)}">編輯</button>` : ''}
            ${canEdit ? `<button class="btn btn-danger btn-sm" data-del-booking="${escapeHtml(b.id)}">刪除</button>` : ''}
          </div>
        </div>`;
    }).join('');
  }

  function renderCalendar() {
    const wrap = document.getElementById('calendar-list');
    const items = [
      ...state.sessions.map(s => ({
        id: s.id,
        kind: s.type === 'lesson' ? '網球堂' : '自己練習',
        badge: s.type === 'lesson' ? 'badge-lesson' : 'badge-practice',
        date: s.date,
        slot: s.slot,
        location: s.location,
        details: `建立：${s.creator || ADMIN_NAME}${s.note ? `｜${s.note}` : ''}`
      })),
      ...state.bookings.map(b => ({
        id: b.id,
        kind: 'Book 場',
        badge: 'badge-book',
        date: b.date,
        slot: b.slot,
        location: b.location,
        details: `建立：${b.creator || b.owner || ADMIN_NAME}｜場號：${b.court || '未填'}｜負責人：${b.owner}`
      }))
    ].sort((a, b) => (a.date + a.slot).localeCompare(b.date + b.slot));

    if (!items.length) {
      wrap.innerHTML = `<p style="color:var(--muted); margin:8px 0;">未有任何排程。</p>`;
      return;
    }

    wrap.innerHTML = items.map(ev => `
      <div class="item-card">
        <div class="item-head">
          <div>
            <span class="badge ${ev.badge}">${ev.kind}</span>
            <strong style="margin-left:6px; font-size:0.9rem;">${escapeHtml(ev.date)} · ${escapeHtml(ev.slot)}</strong>
          </div>
          <span style="font-size:0.84rem; color:var(--muted);">${escapeHtml(ev.location)}</span>
        </div>
        ${ev.details ? `<div class="item-meta" style="margin-bottom:0;">${escapeHtml(ev.details)}</div>` : ''}
      </div>`).join('');
  }

  function renderAll() {
    populateSelects();
    renderCover();
    renderSessions();
    renderCalendar();
    renderBookings();
  }

  function openModal(id) { document.getElementById(id).classList.remove('hidden'); }
  function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

  async function unlockLogin(raw) {
    const val = String(raw || '').trim().toLowerCase();
    const err = document.getElementById('lock-error');
    if (val !== LOGIN_PASSCODE) {
      err.textContent = '登入密碼不正確，請再試一次。';
      return;
    }
    err.textContent = '';
    const lockEl = document.getElementById('lock-screen');
    lockEl.classList.add('hidden');
    lockEl.style.display = 'none';
    document.getElementById('app-shell').classList.remove('hidden');
    renderAll();
    startRealtimeSync();
    await fetchRemoteState(true);
  }

  function lockLogin() {
    adminVerified = false;
    pendingAdminAction = null;
    const lockEl = document.getElementById('lock-screen');
    lockEl.classList.remove('hidden');
    lockEl.style.display = 'flex';
    document.getElementById('app-shell').classList.add('hidden');
    document.getElementById('lock-password').value = '';
    document.getElementById('lock-error').textContent = '';
  }

  function openAddSessionModal() {
    populateSelects();
    document.getElementById('session-modal-title').textContent = '新增課堂／練習';
    document.getElementById('s-id').value = '';
    document.getElementById('s-creator').value = ADMIN_NAME;
    document.getElementById('s-type').value = 'lesson';
    document.getElementById('s-max').value = '6';
    document.getElementById('s-date').value = new Date().toISOString().slice(0, 10);
    document.getElementById('s-slot').value = '20:00 - 21:00';
    document.getElementById('s-location').value = '';
    document.getElementById('s-court-fee').value = '';
    document.getElementById('s-coach-fee').value = '';
    document.getElementById('s-note').value = '';
    openModal('session-modal');
  }

  function openAddBookingModal() {
    populateSelects();
    document.getElementById('booking-modal-title').textContent = '新增 Book 場';
    document.getElementById('b-id').value = '';
    document.getElementById('b-date').value = new Date().toISOString().slice(0, 10);
    document.getElementById('b-slot').value = '19:00 - 20:00';
    document.getElementById('b-location').value = '';
    document.getElementById('b-court').value = '';
    document.getElementById('b-owner').value = ADMIN_NAME;
    document.getElementById('b-fee').value = '';
    openModal('booking-modal');
  }

  document.getElementById('lock-form').addEventListener('submit', e => {
    e.preventDefault();
    unlockLogin(document.getElementById('lock-password').value);
  });

  document.getElementById('btn-lock').addEventListener('click', lockLogin);
  document.getElementById('btn-refresh-sync').addEventListener('click', () => fetchRemoteState(false));

  document.getElementById('btn-admin-auth').addEventListener('click', () => {
    pendingAdminAction = null;
    document.getElementById('admin-password').value = '';
    document.getElementById('admin-error').textContent = '';
    openModal('admin-modal');
  });

  document.getElementById('admin-form').addEventListener('submit', e => {
    e.preventDefault();
    const val = String(document.getElementById('admin-password').value || '').trim();
    const err = document.getElementById('admin-error');
    if (val !== ADMIN_PASSCODE) {
      err.textContent = '管理員密碼不正確（修改內容只可以係慧慧）。';
      return;
    }
    state.currentMember = ADMIN_NAME;
    adminVerified = true;
    saveLocalOnly();
    closeModal('admin-modal');
    renderAll();
    showToast('已驗證慧慧管理員權限');
    if (typeof pendingAdminAction === 'function') {
      const fn = pendingAdminAction;
      pendingAdminAction = null;
      fn();
    }
  });

  document.getElementById('member-select').addEventListener('change', e => {
    const nextMember = e.target.value;
    if (nextMember === ADMIN_NAME && !adminVerified) {
      e.target.value = state.currentMember;
      pendingAdminAction = null;
      document.getElementById('admin-password').value = '';
      document.getElementById('admin-error').textContent = '';
      openModal('admin-modal');
      return;
    }
    state.currentMember = nextMember;
    saveLocalOnly();
    renderAll();
    showToast(`已切換身分為 ${state.currentMember}`);
  });

  document.querySelectorAll('.tab-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      activeTab = btn.dataset.tab;
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.toggle('active', b === btn));
      ['sessions', 'calendar', 'bookings'].forEach(t => {
        document.getElementById(`tab-${t}`).classList.toggle('hidden', t !== activeTab);
      });
      renderAll();
    });
  });

  document.querySelectorAll('.filter-chip').forEach(chip => {
    chip.addEventListener('click', () => {
      activeFilter = chip.dataset.filter;
      document.querySelectorAll('.filter-chip').forEach(c => c.classList.toggle('active', c === chip));
      renderSessions();
    });
  });

  document.querySelectorAll('[data-close-modal]').forEach(btn => {
    btn.addEventListener('click', () => closeModal(btn.dataset.closeModal));
  });

  document.querySelectorAll('[data-fill-target]').forEach(btn => {
    btn.addEventListener('click', () => {
      const target = document.getElementById(btn.dataset.fillTarget);
      if (target) {
        target.value = btn.dataset.fillValue;
        target.focus();
      }
    });
  });

  document.getElementById('notify-ics').addEventListener('click', () => {
    if (!lastNotifySession) return;
    const s = lastNotifySession;
    downloadIcs([{
      id: s.id, title: `三五成群：${s.type === 'lesson' ? '網球堂' : '自己練習'}`,
      date: s.date, slot: s.slot, location: s.location, details: buildSessionNotifyText(s, '行事曆提醒')
    }], `${s.date}_tennis.ics`);
  });

  document.getElementById('btn-add-session').addEventListener('click', () => {
    requireAdmin(openAddSessionModal);
  });

  document.getElementById('session-form').addEventListener('submit', async e => {
    e.preventDefault();
    if (!canModifyContent()) {
      return requireAdmin(() => document.getElementById('session-form').requestSubmit());
    }
    const id = document.getElementById('s-id').value;
    const creator = document.getElementById('s-creator').value;
    const payload = {
      id: id || `s-${Date.now()}`,
      creator: MEMBERS.includes(creator) ? creator : ADMIN_NAME,
      type: document.getElementById('s-type').value,
      maxAttendees: Number(document.getElementById('s-max').value || 0),
      date: document.getElementById('s-date').value,
      slot: document.getElementById('s-slot').value,
      location: document.getElementById('s-location').value.trim(),
      courtFee: Number(document.getElementById('s-court-fee').value || 0),
      coachFee: Number(document.getElementById('s-coach-fee').value || 0),
      note: document.getElementById('s-note').value.trim()
    };
    if (id) {
      const idx = state.sessions.findIndex(x => x.id === id);
      if (idx > -1) state.sessions[idx] = { ...state.sessions[idx], ...payload };
    } else {
      state.sessions.push({ ...payload, attendees: [payload.creator] });
    }
    closeModal('session-modal');
    renderAll();
    await saveState();
    showToast('已儲存課堂／練習');
  });

  document.getElementById('btn-add-booking').addEventListener('click', () => {
    requireAdmin(openAddBookingModal);
  });

  document.getElementById('booking-form').addEventListener('submit', async e => {
    e.preventDefault();
    if (!canModifyContent()) {
      return requireAdmin(() => document.getElementById('booking-form').requestSubmit());
    }
    const id = document.getElementById('b-id').value;
    const existing = id ? state.bookings.find(x => x.id === id) : null;
    const payload = {
      id: id || `b-${Date.now()}`,
      creator: existing ? (existing.creator || existing.owner || ADMIN_NAME) : ADMIN_NAME,
      date: document.getElementById('b-date').value,
      slot: document.getElementById('b-slot').value,
      location: document.getElementById('b-location').value.trim(),
      court: document.getElementById('b-court').value.trim(),
      owner: document.getElementById('b-owner').value,
      fee: Number(document.getElementById('b-fee').value || 0),
      attendees: existing
        ? (Array.isArray(existing.attendees) ? existing.attendees : [])
        : [ADMIN_NAME]
    };
    if (existing) {
      const idx = state.bookings.findIndex(x => x.id === id);
      if (idx > -1) state.bookings[idx] = payload;
    } else {
      state.bookings.push(payload);
    }
    closeModal('booking-modal');
    renderAll();
    await saveState();
    showToast('已儲存 Book 場記錄');
  });

  document.getElementById('btn-export-all-ics').addEventListener('click', () => {
    const events = [
      ...state.sessions.map(s => ({
        id: s.id, title: `三五成群：${s.type === 'lesson' ? '網球堂' : '自己練習'}`,
        date: s.date, slot: s.slot, location: s.location, details: buildSessionNotifyText(s, '')
      })),
      ...state.bookings.map(b => ({
        id: b.id, title: `三五成群：Book 場`,
        date: b.date, slot: b.slot, location: b.location, details: `場號：${b.court || '未填'}｜負責人：${b.owner}`
      }))
    ];
    if (!events.length) return showToast('未有可匯出的排程');
    downloadIcs(events, 'group_tennis_all.ics');
  });

  document.body.addEventListener('click', async e => {
    const attendId = e.target.getAttribute('data-toggle-attend');
    if (attendId) {
      const s = state.sessions.find(x => x.id === attendId);
      if (!s) return;
      s.attendees = s.attendees || [];
      const joined = s.attendees.includes(state.currentMember);
      if (joined) {
        s.attendees = s.attendees.filter(m => m !== state.currentMember);
        renderSessions();
        await saveState();
        openNotifyModal(s, '已取消參加');
      } else {
        const max = Number(s.maxAttendees || 0);
        if (max > 0 && s.attendees.length >= max) {
          showToast('名額已滿，未能參加');
          return;
        }
        s.attendees.push(state.currentMember);
        renderSessions();
        await saveState();
        openNotifyModal(s, '已成功參加');
      }
      return;
    }

    const toggleBookingId = e.target.getAttribute('data-toggle-booking');
    if (toggleBookingId) {
      const b = state.bookings.find(x => x.id === toggleBookingId);
      if (!b) return;
      b.attendees = Array.isArray(b.attendees) ? b.attendees : [];
      if (b.attendees.includes(state.currentMember)) {
        b.attendees = b.attendees.filter(m => m !== state.currentMember);
        showToast('已取消參加 Book 場');
      } else {
        b.attendees.push(state.currentMember);
        showToast('已加入 Book 場拆帳名單');
      }
      renderBookings();
      await saveState();
      return;
    }

    const editS = e.target.getAttribute('data-edit-session');
    if (editS) {
      requireAdmin(() => {
        const s = state.sessions.find(x => x.id === editS);
        if (!s) return;
        populateSelects();
        document.getElementById('session-modal-title').textContent = '編輯課堂／練習';
        document.getElementById('s-id').value = s.id;
        document.getElementById('s-creator').value = s.creator || ADMIN_NAME;
        document.getElementById('s-type').value = s.type;
        document.getElementById('s-max').value = s.maxAttendees || '';
        document.getElementById('s-date').value = s.date;
        document.getElementById('s-slot').value = s.slot;
        document.getElementById('s-location').value = s.location;
        document.getElementById('s-court-fee').value = s.courtFee || '';
        document.getElementById('s-coach-fee').value = s.coachFee || '';
        document.getElementById('s-note').value = s.note || '';
        openModal('session-modal');
      });
      return;
    }

    const delS = e.target.getAttribute('data-del-session');
    if (delS) {
      requireAdmin(async () => {
        state.sessions = state.sessions.filter(x => x.id !== delS);
        renderAll();
        await saveState();
        showToast('已刪除記錄');
      });
      return;
    }

    const icsS = e.target.getAttribute('data-ics-session');
    if (icsS) {
      const s = state.sessions.find(x => x.id === icsS);
      if (!s) return;
      downloadIcs([{
        id: s.id, title: `三五成群：${s.type === 'lesson' ? '網球堂' : '自己練習'}`,
        date: s.date, slot: s.slot, location: s.location, details: buildSessionNotifyText(s, '')
      }], `${s.date}_tennis.ics`);
      return;
    }

    const editB = e.target.getAttribute('data-edit-booking');
    if (editB) {
      requireAdmin(() => {
        const b = state.bookings.find(x => x.id === editB);
        if (!b) return;
        populateSelects();
        document.getElementById('booking-modal-title').textContent = '編輯 Book 場';
        document.getElementById('b-id').value = b.id;
        document.getElementById('b-date').value = b.date;
        document.getElementById('b-slot').value = b.slot;
        document.getElementById('b-location').value = b.location;
        document.getElementById('b-court').value = b.court || '';
        document.getElementById('b-owner').value = b.owner || ADMIN_NAME;
        document.getElementById('b-fee').value = b.fee || '';
        openModal('booking-modal');
      });
      return;
    }

    const delB = e.target.getAttribute('data-del-booking');
    if (delB) {
      requireAdmin(async () => {
        state.bookings = state.bookings.filter(x => x.id !== delB);
        renderAll();
        await saveState();
        showToast('已刪除 Book 場記錄');
      });
      return;
    }

    const icsB = e.target.getAttribute('data-ics-booking');
    if (icsB) {
      const b = state.bookings.find(x => x.id === icsB);
      if (!b) return;
      downloadIcs([{
        id: b.id, title: '三五成群：Book 場',
        date: b.date, slot: b.slot, location: b.location, details: `場號：${b.court || '未填'}｜負責人：${b.owner}`
      }], `${b.date}_booking.ics`);
    }
  });
})();
</script>
</body>
</html>
