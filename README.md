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
    text-align: center; box-shadow
