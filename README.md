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
  .filter-chip.active { background: var(--ink);
