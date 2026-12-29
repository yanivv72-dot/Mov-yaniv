<!DOCTYPE html>
<html lang="he" dir="rtl" data-theme="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="referrer" content="no-referrer" />
  <meta name="theme-color" id="metaTheme" content="#040814" />
  <title>mov yaniv • סרטים, שירים וקליפים</title>
  <style>
    :root {
      --bg: #040814;
      --bg-grad:
        radial-gradient(ellipse 85% 48% at 14% -6%, rgba(0, 212, 255, 0.24), transparent 58%),
        radial-gradient(ellipse 65% 42% at 88% 8%, rgba(99, 102, 241, 0.18), transparent 55%),
        radial-gradient(ellipse 75% 48% at 80% 104%, rgba(16, 185, 129, 0.16), transparent 58%),
        #040814;
      --surface: rgba(11, 19, 38, 0.88);
      --surface-solid: #0b1326;
      --surface-2: rgba(20, 34, 66, 0.94);
      --surface-3: rgba(30, 48, 90, 0.96);
      --border: rgba(148, 163, 184, 0.18);
      --border-hi: rgba(0, 212, 255, 0.52);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #0284c7;
      --accent-2: #00d4ff;
      --accent-grad: linear-gradient(135deg, #0ea5e9 0%, #00d4ff 52%, #38bdf8 100%);
      --violet: #7c3aed;
      --success: #10b981;
      --danger: #ef4444;
      --fav: #eab308;
      --grey-btn: #64748b;
      --grey-btn-hover: #7c8ba1;
      --shadow: 0 18px 42px rgba(0, 0, 0, 0.56);
      --glow: 0 0 28px rgba(0, 212, 255, 0.2);
      --inset-shine: inset 0 1px 0 rgba(255, 255, 255, 0.12);
      --safe-bottom: env(safe-area-inset-bottom, 0px);
    }

    html[data-theme="light"] {
      --bg: #eef4fb;
      --bg-grad:
        radial-gradient(ellipse 80% 45% at 15% 0%, rgba(14, 165, 233, 0.16), transparent 55%),
        radial-gradient(ellipse 60% 40% at 90% 100%, rgba(124, 58, 237, 0.1), transparent 55%),
        #eef4fb;
      --surface: rgba(255, 255, 255, 0.94);
      --surface-solid: #ffffff;
      --surface-2: rgba(241, 245, 249, 0.98);
      --surface-3: rgba(226, 232, 240, 0.98);
      --border: rgba(15, 23, 42, 0.11);
      --border-hi: rgba(2, 132, 199, 0.5);
      --text: #0f172a;
      --muted: #475569;
      --accent: #0284c7;
      --accent-2: #0ea5e9;
      --accent-grad: linear-gradient(135deg, #0284c7 0%, #0ea5e9 55%, #38bdf8 100%);
      --success: #059669;
      --danger: #dc2626;
      --shadow: 0 14px 34px rgba(15, 23, 42, 0.1);
      --glow: 0 0 22px rgba(2, 132, 199, 0.16);
      --inset-shine: inset 0 1px 0 rgba(255, 255, 255, 0.8);
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    html {
      margin: 0; padding: 0; width: 100%; max-width: 100%;
      background: var(--bg);
      overscroll-behavior: none;
      overscroll-behavior-y: contain;
      overflow-x: clip;
    }

    body {
      margin: 0;
      padding: 10px 0 calc(28px + var(--safe-bottom)) 0;
      width: 100%; max-width: 100%;
      background: var(--bg-grad);
      background-attachment: fixed;
      color: var(--text);
      font-family: system-ui, -apple-system, "Segoe UI", Heebo, Assistant, Arial, sans-serif;
      overscroll-behavior: none;
      overscroll-behavior-y: contain;
      min-height: 100vh;
      overflow-x: clip;
      -webkit-overflow-scrolling: touch;
      transition: background 0.25s ease, color 0.25s ease;
    }

    button, input, select, a { font-family: inherit; color: inherit; }
    button { cursor: pointer; border: none; background: none; touch-action: manipulation; }
    button:disabled { opacity: 0.55; cursor: not-allowed; }
    a { text-decoration: none; }
    .ell { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

    /* =========================================================
     * TOP HEADER: Logo (Right) | Servers Icon, Downloads, Theme, Folder (Left)
     * ========================================================= */
    .top-bar {
      position: sticky; top: 10px; z-index: 45;
      max-width: 760px; margin: 0 auto 12px;
      display: flex; align-items: center; justify-content: space-between; gap: 6px;
      padding: 7px 10px;
      width: calc(100% - 20px);
      background: var(--surface);
      backdrop-filter: blur(24px);
      -webkit-backdrop-filter: blur(24px);
      border: 1px solid var(--border);
      border-radius: 22px;
      box-shadow: var(--shadow), var(--glow), var(--inset-shine);
    }

    .brand { display: flex; align-items: center; min-width: 0; flex-shrink: 0; cursor: pointer; }
    .brand-logo-wrap {
      width: 46px; height: 46px; border-radius: 13px;
      overflow: hidden; flex-shrink: 0;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.5), 0 0 12px rgba(245, 196, 81, 0.2);
      border: 1px solid rgba(245, 196, 81, 0.45);
      display: grid; place-items: center;
      background: #101d38;
    }
    .brand-logo-wrap svg { width: 100%; height: 100%; display: block; }

    .top-actions { display: flex; gap: 5px; align-items: center; flex-shrink: 0; flex-wrap: nowrap; }
    .pill-btn {
      position: relative;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 13px; padding: 6px 9px; font-size: 11.5px; font-weight: 800;
      display: inline-flex; align-items: center; justify-content: center; gap: 4px;
      white-space: nowrap; min-height: 38px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.16), var(--inset-shine);
      transition: transform 0.14s ease, border-color 0.15s ease, background 0.15s ease;
    }
    .pill-btn:active { transform: scale(0.94); }
    .pill-btn.active-tab {
      background: var(--accent-grad); border-color: transparent; color: #fff;
      box-shadow: 0 4px 14px rgba(0, 212, 255, 0.35);
    }
    .srv-icon-btn { width: 38px; padding: 0; }
    .dot-ok {
      width: 7px; height: 7px; border-radius: 50%; background: var(--success);
      box-shadow: 0 0 9px var(--success); display: inline-block;
    }
    .srv-icon-btn .dot-ok { position: absolute; top: 5px; right: 5px; }
    .dot-syncing { background: #94a3b8; box-shadow: 0 0 8px #94a3b8; animation: pulse 0.9s infinite; }
    @keyframes pulse { 50% { opacity: 0.35; } }
    .dl-top-badge {
      background: var(--violet); color: #fff; font-size: 10px; font-weight: 900;
      padding: 1px 5px; border-radius: 99px;
    }

    .main-wrap { max-width: 760px; margin: 0 auto; padding: 2px 12px 24px; }
    .tab-view { display: none; }
    .tab-view.active { display: block; animation: fadeIn 0.18s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

    /* =========================================================
     * SEARCH CAPSULE + AUTOCOMPLETE DROPDOWN
     * ========================================================= */
    .search-section { position: relative; margin-bottom: 11px; }
    .search-box {
      display: flex; align-items: center; gap: 6px;
      background: var(--surface);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1.5px solid var(--border-hi);
      border-radius: 20px; padding: 6px 8px;
      box-shadow: var(--shadow), var(--glow), var(--inset-shine);
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }
    .search-box:focus-within {
      border-color: var(--accent-2);
      box-shadow: var(--shadow), 0 0 30px rgba(0, 212, 255, 0.26), var(--inset-shine);
    }
    .search-box input {
      flex: 1; background: transparent; border: none; outline: none;
      font-size: 15px; font-weight: 600; padding: 9px 4px; min-width: 0;
    }
    .search-box input::placeholder { color: var(--muted); font-weight: 500; }
    .search-go-btn {
      background: var(--accent-grad);
      color: #fff; font-weight: 900; font-size: 13.5px;
      padding: 10px 18px; border-radius: 14px; flex-shrink: 0; min-height: 40px;
      box-shadow: 0 6px 18px rgba(0, 212, 255, 0.34), var(--inset-shine);
    }
    .search-go-btn:active { transform: scale(0.95); }
    .clear-x-btn {
      width: 34px; height: 34px; border-radius: 11px;
      background: var(--surface-2); color: var(--muted);
      display: grid; place-items: center; font-size: 13px; flex-shrink: 0;
    }

    .acDrop {
      position: absolute; top: calc(100% + 7px); left: 0; right: 0; z-index: 65;
      background: var(--surface-solid); border: 1px solid var(--border-hi);
      border-radius: 18px; box-shadow: var(--shadow), var(--glow);
      display: none; flex-direction: column; max-height: 250px; overflow-y: auto; padding: 6px;
    }
    .acDrop.open { display: flex; }
    .acItem {
      display: flex; align-items: center; justify-content: space-between; gap: 8px;
      padding: 10px 12px; border-radius: 12px; cursor: pointer; font-size: 13.5px; font-weight: 600;
    }
    .acItem:hover { background: var(--surface-2); }
    .acFillBtn {
      border: 1px solid var(--border); background: var(--surface-2); color: var(--accent-2);
      border-radius: 9px; padding: 4px 10px; font-size: 12px; font-weight: 800;
    }

    /* =========================================================
     * 3 MODE BUTTONS: סרט | שיר | סימן לוגו בלבד
     * ========================================================= */
    .mode-row { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-bottom: 11px; }
    .mode-chip {
      min-height: 46px; padding: 9px 8px; border-radius: 16px; font-size: 14px; font-weight: 800;
      background: var(--surface); backdrop-filter: blur(14px);
      border: 1.5px solid var(--border); color: var(--muted);
      box-shadow: var(--shadow), var(--inset-shine);
      display: inline-flex; align-items: center; justify-content: center; gap: 7px;
      transition: all 0.18s ease;
    }
    .mode-chip:active { transform: scale(0.95); }
    .mode-chip.active {
      border-color: transparent; color: #fff;
      background: var(--accent-grad);
      box-shadow: 0 8px 24px rgba(0, 212, 255, 0.35), var(--inset-shine);
    }
    .mode-chip.clip-icon-chip.active {
      background: linear-gradient(135deg, #0f172a, #1e293b);
      border: 1.5px solid #fe2c55;
      box-shadow: 0 8px 24px rgba(254, 44, 85, 0.32), var(--inset-shine);
      color: #fff;
    }

    /* =========================================================
     * FINGER-SLIDABLE TIMEFRAME BAR (הכל עד לפני 5 שנים)
     * ========================================================= */
    .time-slider-card {
      background: var(--surface);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 9px 14px 11px;
      margin-bottom: 11px;
      box-shadow: var(--shadow), var(--inset-shine);
    }
    .time-slider-head {
      display: flex; align-items: center; justify-content: space-between;
      font-size: 12.5px; font-weight: 800; margin-bottom: 5px;
    }
    .time-val-pill {
      padding: 3px 11px; border-radius: 99px; font-size: 11.5px; font-weight: 800;
      background: var(--accent-grad); color: #fff;
    }
    .time-track-wrap {
      position: relative; width: 100%; height: 30px;
      display: flex; align-items: center; cursor: pointer;
      touch-action: none; user-select: none; direction: rtl;
    }
    .time-track-bg {
      position: relative; width: 100%; height: 7px; border-radius: 99px;
      background: rgba(148, 163, 184, 0.22);
    }
    .time-track-fill {
      position: absolute; right: 0; top: 0; height: 100%; width: 0%;
      border-radius: 99px;
      background: linear-gradient(270deg, #0284c7, #00d4ff);
    }
    .time-track-thumb {
      position: absolute; top: 50%; right: 0%;
      transform: translate(50%, -50%);
      width: 21px; height: 21px; border-radius: 50%;
      background: #fff; border: 3px solid var(--accent-2);
      box-shadow: 0 3px 12px rgba(0, 212, 255, 0.45);
      pointer-events: none;
    }
    .time-scale-labels {
      display: flex; justify-content: space-between; font-size: 10.5px;
      color: var(--muted); font-weight: 700; margin-top: 2px;
    }

    /* =========================================================
     * STATUS LINE & MEDIA CARDS
     * ========================================================= */
    .status-line {
      font-size: 12.5px; color: var(--muted); margin: 0 0 10px; font-weight: 700; min-height: 18px;
      line-height: 1.45; word-break: break-word; padding: 0 4px;
    }
    .panel-card, .songCard, .vidCard {
      position: relative;
      background: var(--surface);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border);
      border-radius: 22px; padding: 14px; margin-bottom: 14px;
      display: flex; flex-direction: column; gap: 11px;
      box-shadow: var(--shadow), var(--inset-shine);
      transition: border-color 0.2s ease;
    }
    .songCard:hover, .vidCard:hover { border-color: rgba(0, 212, 255, 0.34); }
    .songTop, .vidTop { display: flex; align-items: center; gap: 11px; }
    .songArt {
      width: 58px; height: 58px; border-radius: 14px; object-fit: cover;
      background: var(--surface-2); border: 1px solid var(--border); flex-shrink: 0;
      display: flex; align-items: center; justify-content: center; font-size: 22px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.24);
    }
    .songMeta { flex: 1; min-width: 0; }
    .songTitle { font-weight: 800; font-size: 15px; line-height: 1.35; }
    .songArtist { font-size: 12px; color: var(--muted); margin-top: 2px; }
    .songSrc {
      font-size: 11px; color: var(--accent-2); margin-top: 5px; font-weight: 700;
      display: flex; gap: 6px; flex-wrap: wrap; align-items: center;
    }
    .srcBadge {
      display: inline-flex; align-items: center; gap: 4px;
      padding: 2px 9px; border-radius: 99px;
      background: rgba(0, 212, 255, 0.12); border: 1px solid rgba(0, 212, 255, 0.3);
      color: var(--accent-2); font-size: 10.5px; font-weight: 800;
    }
    .dateTag { color: var(--muted); font-size: 11px; }
    .fav-star-btn {
      width: 40px; height: 40px; border-radius: 13px; flex-shrink: 0;
      background: var(--surface-2); border: 1px solid var(--border);
      display: grid; place-items: center; font-size: 18px; color: var(--muted);
    }
    .fav-star-btn.on { color: var(--fav); border-color: rgba(234, 179, 8, 0.55); background: rgba(234, 179, 8, 0.14); }
    .fav-star-btn:active { transform: scale(0.9); }

    /* =========================================================
     * SONG AUDIO-ONLY PLAYER (Grey Play & Pause #64748b, Spinner, ±10s, Finger Scrub)
     * ========================================================= */
    .songCtrl {
      display: flex; flex-direction: column; gap: 9px; direction: ltr;
      background: var(--surface-2); border: 1px solid var(--border);
      border-radius: 16px; padding: 11px 12px; box-shadow: var(--inset-shine);
    }
    .songBtnsRow { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
    .audioMainGroup { display: flex; align-items: center; gap: 8px; }
    .greyPlayBtn {
      width: 46px; height: 46px; border-radius: 50%;
      background: #64748b !important; color: #ffffff !important;
      border: 1.5px solid rgba(255, 255, 255, 0.24) !important;
      font-size: 16px; font-weight: 900;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
    }
    .greyPlayBtn.is-pause { background: #64748b !important; color: #ffffff !important; }
    .greyPlayBtn:active { transform: scale(0.93); }
    .btn-spin-ring {
      width: 22px; height: 22px;
      border: 3px solid rgba(255, 255, 255, 0.28);
      border-top-color: #ffffff;
      border-radius: 50%;
      animation: spin 0.7s linear infinite;
      display: inline-block;
    }
    .seek10Btn {
      height: 36px; padding: 0 11px; border-radius: 11px;
      background: var(--surface-solid); border: 1px solid var(--border);
      font-size: 12px; font-weight: 800; color: var(--text);
      display: inline-flex; align-items: center; justify-content: center; gap: 3px;
    }
    .seek10Btn:active { transform: scale(0.94); }
    .vtime { font-size: 11.5px; color: var(--muted); font-variant-numeric: tabular-nums; white-space: nowrap; font-weight: 700; }

    .scrubTrack {
      position: relative; width: 100%; height: 28px;
      display: flex; align-items: center; cursor: pointer;
      touch-action: none; user-select: none;
    }
    .scrubBg {
      position: relative; width: 100%; height: 7px; border-radius: 99px;
      background: rgba(148, 163, 184, 0.28); overflow: visible;
    }
    .scrubFill {
      position: absolute; left: 0; top: 0; height: 100%; width: 0%;
      border-radius: 99px;
      background: linear-gradient(90deg, #94a3b8, var(--accent-2));
    }
    .scrubThumb {
      position: absolute; top: 50%; left: 0%;
      transform: translate(-50%, -50%);
      width: 17px; height: 17px; border-radius: 50%;
      background: #fff; border: 2.5px solid #64748b;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.45);
      pointer-events: none;
    }

    /* =========================================================
     * PURE HTML5 VIDEO PLAYER
     * ========================================================= */
    .vwrap {
      position: relative; width: 100%; min-height: 230px;
      border-radius: 16px; overflow: hidden; background: #000;
      border: 1px solid var(--border); user-select: none;
    }
    .vwrap:fullscreen, .vwrap:-webkit-full-screen {
      width: 100vw; height: 100vh; max-height: 100vh; border-radius: 0; border: none;
      display: flex; align-items: center; justify-content: center; background: #000;
    }
    .vwrap video {
      width: 100%; height: 255px; max-height: 390px; display: block;
      background: #000; border: none; object-fit: contain;
    }
    .vwrap:fullscreen video, .vwrap:-webkit-full-screen video { width: 100%; height: 100%; max-height: 100vh; }

    .vTouchLayer {
      position: absolute; inset: 0; z-index: 4;
      display: grid; grid-template-columns: 1fr 1fr; direction: ltr;
      touch-action: manipulation;
    }
    .vZone { position: relative; height: 100%; cursor: pointer; }

    .seekRipple {
      position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%) scale(0.85);
      background: rgba(0, 0, 0, 0.85); color: #fff;
      padding: 12px 16px; border-radius: 99px;
      font-size: 13px; font-weight: 900;
      display: flex; align-items: center; gap: 5px;
      opacity: 0; pointer-events: none; transition: opacity 0.16s ease, transform 0.16s ease;
      z-index: 15; white-space: nowrap; border: 1px solid rgba(255,255,255,0.22);
    }
    .seekRipple.show { opacity: 1; transform: translate(-50%, -50%) scale(1); }

    .vCenterOverlay {
      position: absolute; inset: 0; display: flex; align-items: center; justify-content: center;
      background: rgba(0, 0, 0, 0.22);
      z-index: 20; pointer-events: none;
      opacity: 1; visibility: visible; transition: opacity 0.16s ease, visibility 0.16s ease;
    }
    .vCenterOverlay.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
    .vplay {
      pointer-events: auto;
      position: relative; z-index: 21;
      width: 68px; height: 68px; border-radius: 50%;
      background: #000000;
      border: 2px solid rgba(255, 255, 255, 0.9);
      color: #ffffff; font-size: 24px;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 8px 26px rgba(0, 0, 0, 0.72);
      transition: transform 0.12s ease, background 0.15s ease;
    }
    .vplay.is-pause { background: #64748b; }
    .vplay:active { transform: scale(0.92); }
    .vCenterOverlay.hidden .vplay { pointer-events: none; }

    .vHudBar {
      position: absolute; left: 0; right: 0; bottom: 0; z-index: 22;
      background: linear-gradient(transparent, rgba(0, 0, 0, 0.88));
      padding: 18px 10px 8px;
      display: flex; flex-direction: column; gap: 6px; direction: ltr;
      opacity: 1; visibility: visible; transition: opacity 0.16s ease, visibility 0.16s ease;
    }
    .vHudBar.hidden { opacity: 0; visibility: hidden; pointer-events: none; }
    .vHudControls { display: flex; align-items: center; justify-content: space-between; gap: 6px; }
    .vHudGroup { display: flex; align-items: center; gap: 6px; }
    .vHudBtn {
      min-width: 34px; height: 32px; padding: 0 9px; border-radius: 9px;
      background: rgba(0, 0, 0, 0.86); border: 1px solid rgba(255, 255, 255, 0.25); color: #fff;
      font-size: 12px; font-weight: 800;
      display: inline-flex; align-items: center; justify-content: center;
    }
    .vHudBtn:active { background: rgba(255, 255, 255, 0.25); }
    .vHudTime { color: #e2e8f0; font-size: 11px; font-weight: 700; font-variant-numeric: tabular-nums; }

    .vspin {
      position: absolute; inset: 0; background: rgba(0, 0, 0, 0.42); color: #fff;
      display: none; align-items: center; justify-content: center;
      z-index: 25; pointer-events: none;
    }
    .vspin.on { display: flex; }
    .vspin .spin-ring {
      width: 48px; height: 48px; border-width: 4px;
      border-color: rgba(255, 255, 255, 0.26);
      border-top-color: #ffffff;
    }
    .vtag {
      position: absolute; top: 9px; left: 9px; background: rgba(7, 12, 24, 0.88);
      color: #fff; font-size: 11px; font-weight: 700; padding: 4px 10px; border-radius: 99px;
      z-index: 6; pointer-events: none;
    }

    /* =========================================================
     * FULL-SCREEN FINGER-SWIPE CLIP REEL (TikTok Only, Infinite Swipe)
     * ========================================================= */
    .swipe-reel-shell {
      position: relative;
      width: 100%;
      height: calc(100dvh - 135px);
      min-height: 500px;
      border-radius: 22px;
      overflow-y: auto;
      scroll-snap-type: y mandatory;
      scroll-behavior: smooth;
      background: #000;
      border: 1.5px solid rgba(254, 44, 85, 0.45);
      box-shadow: var(--shadow);
      scrollbar-width: none;
      touch-action: pan-y;
    }
    .swipe-reel-shell::-webkit-scrollbar { display: none; }
    .swipe-reel-shell:fullscreen, .swipe-reel-shell:-webkit-full-screen,
    .swipe-reel-shell.immersive-full {
      position: fixed; inset: 0; z-index: 88;
      width: 100vw; height: 100dvh; max-height: 100dvh;
      border-radius: 0; border: none;
    }
    .swipe-slide {
      position: relative;
      width: 100%;
      height: 100%;
      min-height: 100%;
      scroll-snap-align: start;
      scroll-snap-stop: always;
      background: #000;
      overflow: hidden;
    }
    .swipe-slide video { width: 100%; height: 100%; object-fit: cover; display: block; background: #000; }
    .swipe-side-actions {
      position: absolute; left: 12px; bottom: 96px; z-index: 23;
      display: flex; flex-direction: column; gap: 11px; align-items: center;
    }
    .swipe-act-btn {
      width: 48px; height: 48px; border-radius: 50%;
      background: rgba(11, 19, 38, 0.82); backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.28);
      color: #fff; font-size: 16px; font-weight: 800;
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      box-shadow: 0 4px 14px rgba(0, 0, 0, 0.55);
    }
    .swipe-act-btn span { font-size: 9px; margin-top: 1px; }
    .swipe-meta-bar {
      position: absolute; right: 14px; left: 72px; bottom: 72px; z-index: 8;
      color: #fff; pointer-events: none;
      text-shadow: 0 2px 10px rgba(0, 0, 0, 0.9);
    }
    .swipe-count-pill {
      position: absolute; top: 14px; right: 14px; z-index: 9;
      background: rgba(0, 0, 0, 0.72); color: #fff;
      font-size: 11.5px; font-weight: 800; padding: 5px 12px; border-radius: 99px;
      border: 1px solid rgba(255, 255, 255, 0.22); pointer-events: none;
    }
    .swipe-loader-slide {
      height: 76px; display: flex; align-items: center; justify-content: center;
      background: #000; color: var(--accent-2); font-size: 13px; font-weight: 800; gap: 10px;
    }

    /* Action Buttons */
    .card-btns { display: flex; gap: 8px; flex-wrap: wrap; }
    .card-btns button, .card-btns a {
      flex: 1 1 120px; min-height: 44px;
      display: inline-flex; align-items: center; justify-content: center; gap: 6px; text-align: center;
      transition: transform 0.12s ease, box-shadow 0.15s ease;
    }
    .card-btns button:active, .card-btns a:active { transform: scale(0.96); }
    .btn-primary {
      background: var(--accent-grad);
      color: #fff; font-weight: 800; padding: 10px 14px; border-radius: 14px; font-size: 13px;
      box-shadow: 0 6px 18px rgba(0, 212, 255, 0.28), var(--inset-shine);
    }
    .btn-green {
      background: rgba(16, 185, 129, 0.16); border: 1.5px solid rgba(16, 185, 129, 0.5);
      color: var(--success); font-weight: 800; padding: 10px 14px; border-radius: 14px; font-size: 13px;
    }
    .btn-dark {
      background: var(--surface-2); border: 1.5px solid var(--border);
      padding: 10px 14px; border-radius: 14px; font-size: 13px; font-weight: 800;
      box-shadow: var(--inset-shine);
    }
    .btn-danger {
      background: rgba(239, 68, 68, 0.14); border: 1.5px solid rgba(239, 68, 68, 0.45);
      color: var(--danger); padding: 10px 12px; border-radius: 14px; font-size: 13px; font-weight: 800;
    }
    .btn-touch {
      min-height: 46px; padding: 10px 16px; border-radius: 14px;
      font-size: 13.5px; font-weight: 800;
      display: inline-flex; align-items: center; justify-content: center; gap: 7px;
    }
    .link-btn { color: var(--accent-2); font-weight: 800; font-size: 12px; text-decoration: underline; }
    .muted-p { font-size: 12.5px; color: var(--muted); margin: 0 0 8px; line-height: 1.5; }

    /* Single Center Search Spinner */
    .prog-bar { width: 100%; height: 8px; background: var(--surface-2); border-radius: 999px; overflow: hidden; margin: 6px 0; }
    .prog-fill { height: 100%; width: 0%; background: var(--accent-grad); transition: width 0.12s linear; }
    .spin-box { display: flex; align-items: center; justify-content: center; padding: 38px 16px; }
    .spin-ring { width: 42px; height: 42px; border: 4px solid rgba(0, 212, 255, 0.22); border-top-color: var(--accent-2); border-radius: 50%; animation: spin 0.7s linear infinite; display: inline-block; flex-shrink: 0; }
    @keyframes spin { to { transform: rotate(360deg); } }

    /* Floating Scroll-to-Top Button */
    .fab-dock {
      position: fixed; left: 14px; bottom: calc(20px + var(--safe-bottom));
      z-index: 48; display: flex; flex-direction: column; gap: 9px; pointer-events: none;
    }
    .fab-btn {
      pointer-events: auto; width: 46px; height: 46px; border-radius: 16px;
      background: var(--surface); backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border); color: var(--text); font-size: 16px; font-weight: 800;
      display: grid; place-items: center; box-shadow: var(--shadow), var(--glow), var(--inset-shine);
    }
    .fab-btn.top-btn { opacity: 0; pointer-events: none; transition: opacity 0.2s ease; }
    .fab-btn.top-btn.show { opacity: 1; pointer-events: auto; }

    /* Modals */
    .mod { position: fixed; inset: 0; background: rgba(0, 0, 0, 0.78); backdrop-filter: blur(8px); z-index: 95; display: none; align-items: flex-end; justify-content: center; padding: 12px; }
    .mod.open { display: flex; }
    .sheet { width: 100%; max-width: 560px; max-height: 85vh; overflow-y: auto; background: var(--surface-solid); border: 1px solid var(--border); border-radius: 24px; padding: 18px; display: flex; flex-direction: column; gap: 12px; box-shadow: var(--shadow), var(--inset-shine); }
    .optGrid { display: grid; grid-template-columns: repeat(auto-fit, minmax(110px, 1fr)); gap: 8px; }
    .optPill {
      border: 1.5px solid var(--border); background: var(--surface-2); border-radius: 13px;
      padding: 11px 8px; font-size: 12.5px; font-weight: 800; text-align: center; min-height: 46px;
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 2px;
    }
    .optPill small { font-size: 10.5px; opacity: 0.75; font-weight: 600; }
    .optPill.on { background: var(--accent-grad); border-color: transparent; color: #fff; box-shadow: 0 4px 14px rgba(0, 212, 255, 0.32); }
    .srv-badge { font-size: 11px; padding: 5px 10px; border-radius: 99px; background: var(--surface-2); border: 1px solid var(--border); display: inline-flex; align-items: center; gap: 5px; }
    .srv-badge.active-srv { border-color: var(--accent-2); background: rgba(0, 212, 255, 0.14); }
    .catbar { display: flex; gap: 7px; overflow-x: auto; padding: 2px 2px 8px; margin-bottom: 8px; scrollbar-width: none; }
    .catbar::-webkit-scrollbar { display: none; }
    .cattab {
      min-height: 36px; padding: 7px 14px; border-radius: 99px; border: 1px solid var(--border);
      background: var(--surface); color: var(--muted); font-weight: 800; font-size: 12.5px; white-space: nowrap;
    }
    .cattab.on { background: var(--accent-grad); border-color: transparent; color: #fff; }

    .toast {
      position: fixed; top: 72px; left: 50%; transform: translateX(-50%);
      background: var(--surface-solid); border: 1.5px solid var(--accent-2); color: var(--text);
      padding: 10px 18px; border-radius: 99px; font-size: 13px; font-weight: 700; z-index: 120; display: none; box-shadow: var(--shadow), var(--glow);
      max-width: calc(100% - 32px); text-align: center;
    }
  </style>
</head>
<body>

  <!-- TOP HEADER: Right = Logo | Left = Servers Icon, Phone Downloads, Theme, Folder -->
  <header class="top-bar">
    <div class="brand" id="logoHomeBtn" title="חזרה לחיפוש">
      <div class="brand-logo-wrap">
        <svg viewBox="0 0 120 120" xmlns="http://www.w3.org/2000/svg" aria-label="mov yaniv">
          <defs>
            <linearGradient id="bgGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#14294a"/>
              <stop offset="55%" stop-color="#0d172c"/>
              <stop offset="100%" stop-color="#1b1230"/>
            </linearGradient>
            <linearGradient id="goldGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#fff2b2"/>
              <stop offset="35%" stop-color="#f5c451"/>
              <stop offset="75%" stop-color="#d4932a"/>
              <stop offset="100%" stop-color="#9e6714"/>
            </linearGradient>
            <linearGradient id="slateGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#2a4663"/>
              <stop offset="100%" stop-color="#132235"/>
            </linearGradient>
          </defs>
          <rect width="120" height="120" rx="24" fill="url(#bgGrad)"/>
          <g transform="translate(41, 44)">
            <circle r="24" fill="url(#slateGrad)" stroke="url(#goldGrad)" stroke-width="2.6"/>
            <circle r="19" fill="none" stroke="url(#goldGrad)" stroke-width="1" opacity="0.65"/>
            <circle cx="0" cy="-11" r="4.8" fill="#0d172c" stroke="url(#goldGrad)" stroke-width="1.2"/>
            <circle cx="10.5" cy="-3.5" r="4.8" fill="#0d172c" stroke="url(#goldGrad)" stroke-width="1.2"/>
            <circle cx="6.5" cy="9" r="4.8" fill="#0d172c" stroke="url(#goldGrad)" stroke-width="1.2"/>
            <circle cx="-6.5" cy="9" r="4.8" fill="#0d172c" stroke="url(#goldGrad)" stroke-width="1.2"/>
            <circle cx="-10.5" cy="-3.5" r="4.8" fill="#0d172c" stroke="url(#goldGrad)" stroke-width="1.2"/>
            <circle r="3.4" fill="url(#goldGrad)"/>
          </g>
          <g transform="translate(51, 31)">
            <g transform="rotate(-12)">
              <rect x="0" y="0" width="46" height="9" rx="2" fill="#17283e" stroke="url(#goldGrad)" stroke-width="1.3"/>
              <polygon points="6,1 13,1 9,8 2,8" fill="url(#goldGrad)"/>
              <polygon points="18,1 25,1 21,8 14,8" fill="url(#goldGrad)"/>
              <polygon points="30,1 37,1 33,8 26,8" fill="url(#goldGrad)"/>
            </g>
            <rect x="0" y="10" width="46" height="8" rx="1.5" fill="#17283e" stroke="url(#goldGrad)" stroke-width="1.3"/>
            <polygon points="4,11 11,11 15,17 8,17" fill="url(#goldGrad)"/>
            <polygon points="16,11 23,11 27,17 20,17" fill="url(#goldGrad)"/>
            <polygon points="28,11 35,11 39,17 32,17" fill="url(#goldGrad)"/>
            <rect x="0" y="18" width="46" height="29" rx="3" fill="url(#slateGrad)" stroke="url(#goldGrad)" stroke-width="1.6"/>
            <polygon points="18,24 18,40 32,32" fill="url(#goldGrad)"/>
          </g>
          <path d="M16 54 C14 78, 96 86, 102 62 L106 67 C99 95, 11 86, 12 58 Z" fill="url(#goldGrad)" opacity="0.95"/>
          <path d="M21 63 C28 79, 86 83, 98 67" fill="none" stroke="#3d2706" stroke-width="3.2" stroke-dasharray="3.5 3"/>
          <text x="60" y="99" text-anchor="middle" font-family="system-ui, -apple-system, sans-serif" font-weight="900" font-size="18.5" fill="url(#goldGrad)" letter-spacing="0.5">mov</text>
          <text x="60" y="113" text-anchor="middle" font-family="Georgia, serif" font-style="italic" font-weight="700" font-size="14" fill="url(#goldGrad)">yaniv</text>
        </svg>
      </div>
    </div>

    <div class="top-actions">
      <button class="pill-btn srv-icon-btn" id="srvStatusBtn" type="button" aria-label="שרתים" title="כל שרתי הצפייה וההורדה">
        <span class="dot-ok" id="srvSyncDot"></span>
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <rect x="2" y="3" width="20" height="7" rx="2"></rect>
          <rect x="2" y="14" width="20" height="7" rx="2"></rect>
          <line x1="6" y1="6.5" x2="6.01" y2="6.5"></line>
          <line x1="6" y1="17.5" x2="6.01" y2="17.5"></line>
        </svg>
      </button>

      <button class="pill-btn" id="topDlBtn" type="button">
        <span>⬇ הורדות</span>
        <span class="dl-top-badge" id="navDlBadge" style="display:none;">0</span>
      </button>

      <button class="pill-btn" id="themeToggleBtn" type="button">☀ אור</button>
      <button class="pill-btn" id="topLibBtn" type="button">📁 (<span id="libCnt">0</span>)</button>
    </div>
  </header>

  <main class="main-wrap">

    <!-- SEARCH BAR (With Live Autocomplete) -->
    <section class="search-section" id="searchSection">
      <div class="search-box">
        <span style="color:var(--accent-2);padding-right:4px;">🔍</span>
        <input type="search" id="searchIn" autocomplete="off" placeholder="חפש סרט, שיר או קליפ..." />
        <button class="clear-x-btn" id="clrSearchBtn" type="button" title="נקה">✕</button>
        <button class="search-go-btn" id="goSearchBtn" type="button">חפש</button>
      </div>
      <div id="acDrop" class="acDrop"></div>
    </section>

    <!-- 3 MODE BUTTONS: סרט | שיר | סימן לוגו בלבד -->
    <div class="mode-row">
      <button class="mode-chip active" data-kind="vid" type="button">🎬 סרט</button>
      <button class="mode-chip" data-kind="song" type="button">🎵 שיר</button>
      <button class="mode-chip clip-icon-chip" data-kind="shortclip" type="button" aria-label="קליפים">
        <svg width="21" height="21" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
          <path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.25V2h-3.45v13.67a2.89 2.89 0 0 1-2.88 2.5 2.89 2.89 0 0 1-2.89-2.89 2.89 2.89 0 0 1 2.89-2.89c.28 0 .54.04.79.1v-3.5a6.37 6.37 0 0 0-.79-.05A6.34 6.34 0 0 0 3.15 15a6.34 6.34 0 0 0 6.34 6.34 6.34 6.34 0 0 0 6.34-6.34V8.85a8.28 8.28 0 0 0 4.76 1.5v-3.4a4.85 4.85 0 0 1-1-.26z"/>
        </svg>
      </button>
    </div>

    <!-- FINGER-SLIDABLE TIMEFRAME BAR (הכל עד לפני 5 שנים) -->
    <section class="time-slider-card" id="timeSliderCard">
      <div class="time-slider-head">
        <span>טווח זמן (גרור עם האצבע):</span>
        <span class="time-val-pill" id="timeValLbl">הכל</span>
      </div>
      <div class="time-track-wrap" id="timeTrackWrap">
        <div class="time-track-bg">
          <div class="time-track-fill" id="timeTrackFill"></div>
          <div class="time-track-thumb" id="timeTrackThumb"></div>
        </div>
      </div>
      <div class="time-scale-labels">
        <span>הכל</span>
        <span>חודש</span>
        <span>שנה</span>
        <span>3 שנים</span>
        <span>5 שנים</span>
      </div>
    </section>

    <!-- TAB 1: MEDIA STREAM -->
    <section class="tab-view active" id="viewSearch">
      <div id="statusLbl" class="status-line"></div>
      <div id="resultsBox"></div>
      <button class="btn-primary" id="moreBtn" type="button" style="width:100%;min-height:46px;padding:13px;display:none;">➕ טען עוד תוצאות</button>
    </section>

    <!-- TAB 2: PHONE DOWNLOADS (Opened from Top Header) -->
    <section class="tab-view" id="viewDownloads">
      <div class="panel-card">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
          <strong>⬇ הורדות לפלאפון (MP3 לש/ • MP4 לס/)</strong>
          <div style="display:flex;gap:6px;">
            <button class="btn-dark" id="clearDoneDlBtn" type="button" style="padding:7px 11px;">נקה שהושלמו</button>
            <button class="btn-primary" data-back-search="1" type="button" style="padding:7px 12px;">חזרה לחיפוש</button>
          </div>
        </div>
        <div id="downloadsList"></div>
      </div>
    </section>

    <!-- TAB 3: IN-APP FOLDERS & FAVORITES (Opened from Top Header) -->
    <section class="tab-view" id="viewLibrary">
      <div class="panel-card">
        <div style="display:flex;justify-content:space-between;align-items:center;gap:6px;flex-wrap:wrap;">
          <strong>📁 התיקייה והמועדפים שלי</strong>
          <div style="display:flex;gap:6px;">
            <button class="btn-dark" id="newFolderBtn" type="button" style="padding:8px 12px;border-radius:12px;">+ תיקייה</button>
            <button class="btn-primary" data-back-search="1" type="button" style="padding:8px 12px;border-radius:12px;">חזרה לחיפוש</button>
          </div>
        </div>
        <div class="catbar" id="fldTabs" style="margin-bottom:4px;"></div>
        <div id="libGrid"></div>
      </div>
    </section>

  </main>

  <!-- Floating Scroll-to-Top Button -->
  <div class="fab-dock" aria-label="חזרה למעלה">
    <button type="button" class="fab-btn top-btn" id="fabTopBtn" title="חזרה למעלה">⬆</button>
  </div>

  <!-- Auto-Synced Servers Overview Modal -->
  <div id="srvMod" class="mod">
    <div class="sheet">
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <strong>כל השרתים הפעילים להעלאה והורדת MP3 / MP4</strong>
        <button class="btn-dark" data-close="srvMod" type="button" style="padding:7px 12px;border-radius:10px;">✕</button>
      </div>
      <p class="muted-p" id="srvActiveSummary"></p>
      <div id="srvStatusGrid" style="display:flex;flex-wrap:wrap;gap:6px;"></div>
    </div>
  </div>

  <!-- Download Quality Modal -->
  <div id="dlOptMod" class="mod">
    <div class="sheet">
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <strong id="dlOptTitle">⬇ הורדה מהירה לפלאפון</strong>
        <button class="btn-dark" data-close="dlOptMod" type="button" style="padding:7px 12px;border-radius:10px;">✕</button>
      </div>
      <div id="dlOptMeta" class="muted-p ell"></div>
      <div style="font-size:13px;font-weight:800;">בחר קובץ / איכות להורדה מהירה:</div>
      <div id="dlSizeGrid" class="optGrid"></div>
      <button class="btn-touch btn-primary" id="confirmDlBtn" type="button">⬇ הורד עכשיו במהירות על</button>
    </div>
  </div>

  <!-- Save / Delete Permission Modal -->
  <div id="permMod" class="mod">
    <div class="sheet">
      <strong style="color:var(--danger);font-size:15px;">הרשאת שמירה / מחיקה</strong>
      <p id="permModTxt" class="muted-p"></p>
      <div style="display:flex;gap:8px;">
        <button class="btn-touch btn-dark" id="permKeepBtn" type="button" style="flex:1;">שמור בתיקייה</button>
        <button class="btn-touch btn-danger" id="permDelBtn" type="button" style="flex:1;">מחק לצמיתות</button>
      </div>
    </div>
  </div>

  <!-- Exit Confirmation Modal (כן / לא) -->
  <div id="exitMod" class="mod">
    <div class="sheet">
      <strong style="font-size:16px;">יציאה מהאפליקציה</strong>
      <p class="muted-p">האם לצאת מ-mov yaniv?</p>
      <div style="display:flex;gap:10px;">
        <button class="btn-touch btn-primary" id="confirmExitBtn" type="button" style="flex:1;">כן</button>
        <button class="btn-touch btn-dark" id="cancelExitBtn" type="button" style="flex:1;">לא</button>
      </div>
    </div>
  </div>

  <div id="toast" class="toast"></div>

  <script>
    (() => {
      "use strict";

      /* =========================================================
       * 1. ENDPOINTS & CORE HELPERS
       * ========================================================= */
      const CUSTOM_CLIPS_API = "https://studio-yaniv.vercel.app/api/clips";
      const SEARCH_ALL_API = "https://studio-yaniv.vercel.app/api/search-all";
      const TDOWN_WORKER_API = "https://tdownv4.sl-bjs.workers.dev/?down=";
      const FAV_STORAGE_KEY = "mov_yaniv_favorites_v1";
      const HIST_Q_KEY = "mov_yaniv_query_hist_v1";

      const $ = (id) => document.getElementById(id);
      const ce = (tag) => document.createElement(tag);
      const { min, max, round, floor, random } = Math;

      const themeBtn = $("themeToggleBtn");
      function applyTheme(t) {
        document.documentElement.setAttribute("data-theme", t);
        themeBtn.textContent = t === "light" ? "🌙 חושך" : "☀ אור";
        $("metaTheme")?.setAttribute("content", t === "light" ? "#eef4fb" : "#040814");
        try { localStorage.setItem("my_theme", t); } catch {}
      }
      applyTheme(localStorage.getItem("my_theme") || "dark");
      themeBtn.addEventListener("click", () => {
        applyTheme((document.documentElement.getAttribute("data-theme") || "dark") === "dark" ? "light" : "dark");
      });

      function T(msg) {
        const el = $("toast");
        el.innerText = msg;
        el.style.display = "block";
        clearTimeout(el._t);
        el._t = setTimeout(() => { el.style.display = "none"; }, 2800);
      }

      const fto = async (u, o = {}, ms = 8500, extSignal = null) => {
        const c = new AbortController();
        const t = setTimeout(() => c.abort(), ms);
        const onExtAbort = () => c.abort();
        if (extSignal) {
          if (extSignal.aborted) { clearTimeout(t); throw new DOMException("Aborted", "AbortError"); }
          extSignal.addEventListener("abort", onExtAbort, { once: true });
        }
        try {
          return await fetch(u, { credentials: "omit", referrerPolicy: "no-referrer", ...o, signal: c.signal });
        } finally {
          clearTimeout(t);
          if (extSignal) extSignal.removeEventListener("abort", onExtAbort);
        }
      };

      const fmtDur = (s) => {
        if (typeof s === "string" && /^\d+:\d+/.test(s.trim())) return s.trim();
        const n = Number(s);
        if (!n || !isFinite(n) || n <= 0) return "אורך מלא";
        const h = floor(n / 3600), m = floor((n % 3600) / 60), sec = floor(n % 60);
        return h > 0 ? `${h}:${String(m).padStart(2, "0")}:${String(sec).padStart(2, "0")}` : `${m}:${String(sec).padStart(2, "0")}`;
      };
      const fmtTm = (s) => {
        if (!s || !isFinite(s) || s < 0) return "0:00";
        const h = floor(s / 3600), m = floor((s % 3600) / 60), sec = floor(s % 60);
        return h > 0 ? `${h}:${String(m).padStart(2, "0")}:${String(sec).padStart(2, "0")}` : `${m}:${String(sec).padStart(2, "0")}`;
      };
      const fmtSize = (bytes) => {
        const n = Number(bytes);
        if (!n || !isFinite(n)) return "";
        if (n >= 1024 * 1024 * 1024) return (n / (1024 * 1024 * 1024)).toFixed(2) + " GB";
        return (n / (1024 * 1024)).toFixed(1) + " MB";
      };

      const isHtmlText = (txt) => /^\s*(?:<!doctype|<html|<head|<script|<title)/i.test(String(txt || ""));
      const encodeArchivePath = (fileName) => String(fileName || "").split("/").map((seg) => encodeURIComponent(seg)).join("/");

      /* =========================================================
       * 2. HEBREW SIMILAR-WORD & SOFIT (מנצפ"ך) ENGINE
       * ========================================================= */
      const SOFIT_TO_REG = { "ם": "מ", "ן": "נ", "ץ": "צ", "ף": "פ", "ך": "כ" };
      const REG_TO_SOFIT = { "מ": "ם", "נ": "ן", "צ": "ץ", "פ": "ף", "כ": "ך" };

      function foldHebrewFuzzy(s) {
        return String(s || "")
          .toLowerCase()
          .replace(/[\u0591-\u05C7]/g, "")
          .replace(/[םןץףך]/g, (ch) => SOFIT_TO_REG[ch] || ch)
          .replace(/["'״׳\-_.,!?()\[\]{}:;|/\\#@]/g, " ")
          .replace(/יי/g, "י")
          .replace(/וו/g, "ו")
          .replace(/\s+/g, " ")
          .trim();
      }

      function toProperHebrewSofit(q) {
        return String(q || "").trim().split(/\s+/).map((w) => {
          if (w.length >= 2 && /[\u0590-\u05FF]/.test(w)) {
            const last = w[w.length - 1];
            if (REG_TO_SOFIT[last]) return w.slice(0, -1) + REG_TO_SOFIT[last];
          }
          return w;
        }).join(" ");
      }

      function buildQueryVariants(q) {
        const clean = q.trim();
        const sofitFixed = toProperHebrewSofit(clean);
        return [...new Set([sofitFixed, clean].filter(Boolean))];
      }

      function fuzzyRelevanceScore(candText, q) {
        const cn = foldHebrewFuzzy(candText);
        const qn = foldHebrewFuzzy(q);
        if (!cn || !qn) return 0;
        if (cn.includes(qn)) return 100;
        const words = qn.split(" ").filter((w) => w.length >= 2);
        if (!words.length) return 10;
        let hits = 0;
        for (const w of words) {
          if (cn.includes(w)) {
            hits++;
          } else if (w.length >= 3) {
            if (cn.includes(w.slice(0, -1))) hits += 0.6;
          }
        }
        return round((hits / words.length) * 80);
      }

      /* =========================================================
       * 3. EXPANDED KEYLESS SERVER POOLS (ALL WORKING 2026 SERVERS)
       * ========================================================= */
      let PIPED = [
        "https://pipedapi.kavin.rocks",
        "https://pipedapi.leptons.xyz",
        "https://pipedapi-libre.kavin.rocks",
        "https://pipedapi.adminforge.de",
        "https://api.piped.private.coffee",
        "https://api.piped.yt",
        "https://pipedapi.drgns.space",
        "https://pipedapi.owo.si",
        "https://pipedapi.ducks.party",
        "https://piped-api.privacy.com.de",
        "https://piped-api.codespace.cz",
        "https://pipedapi.reallyaweso.me",
        "https://pipedapi.darkness.services",
        "https://pipedapi.orangenet.cc",
        "https://pipedapi.nosebs.ru"
      ];
      let INVID = [
        "https://inv.nadeko.net",
        "https://invidious.nerdvpn.de",
        "https://yt.chocolatemoo53.com",
        "https://invidious.tiekoetter.com",
        "https://inv.thepixora.com",
        "https://invidious.private.coffee",
        "https://invidious.f5.si",
        "https://invidious.privacydev.net",
        "https://yewtu.be",
        "https://yt.artemislena.eu"
      ];
      const SAAVN_HOSTS = [
        "https://saavn.dev",
        "https://saavn.sumit.co",
        "https://jiosaavn-api-privatecvc2.vercel.app"
      ];
      const RELAYS = [
        { name: "allorigins", type: "ao",  fn: (u) => `https://api.allorigins.win/get?url=${encodeURIComponent(u)}` },
        { name: "allorigraw", type: "raw", fn: (u) => `https://api.allorigins.win/raw?url=${encodeURIComponent(u)}` },
        { name: "codetabs",   type: "raw", fn: (u) => `https://api.codetabs.com/v1/proxy?quest=${encodeURIComponent(u)}` },
        { name: "x2u",        type: "raw", fn: (u) => `https://cors.x2u.in/?url=${encodeURIComponent(u)}` },
        { name: "corsfix",    type: "raw", fn: (u) => `https://proxy.corsfix.com/?${u}` },
        { name: "corsproxy",  type: "raw", fn: (u) => `https://corsproxy.io/?url=${encodeURIComponent(u)}` },
        { name: "corslol",    type: "raw", fn: (u) => `https://cors.lol/?url=${encodeURIComponent(u)}` },
        { name: "apicorslol", type: "raw", fn: (u) => `https://api.cors.lol/?url=${encodeURIComponent(u)}` }
      ];

      let isSyncing = false;
      async function autoSyncServers() {
        if (isSyncing) return;
        isSyncing = true;
        $("srvSyncDot").classList.add("dot-syncing");
        await Promise.allSettled([
          fto("https://piped-instances.kavin.rocks/", {}, 3000).then(async (r) => {
            if (!r.ok) return;
            const arr = await r.json();
            const live = (Array.isArray(arr) ? arr : []).filter((x) => x?.api_url?.startsWith("https://")).map((x) => x.api_url.replace(/\/+$/, "")).slice(0, 15);
            if (live.length) PIPED = [...new Set([...live, ...PIPED])];
          }),
          fto("https://api.invidious.io/instances.json?sort_by=type,users", {}, 3000).then(async (r) => {
            if (!r.ok) return;
            const arr = await r.json();
            const live = arr.filter(([, m]) => m?.api && m?.type === "https" && m?.uri).map(([, m]) => m.uri.replace(/\/+$/, "")).slice(0, 15);
            if (live.length) INVID = [...new Set([...live, ...INVID])];
          })
        ]);
        isSyncing = false;
        $("srvSyncDot").classList.remove("dot-syncing");
        renderSrvGrid();
      }
      setInterval(autoSyncServers, 180000);

      function renderSrvGrid() {
        const g = $("srvStatusGrid"), sum = $("srvActiveSummary");
        if (!g || !sum) return;
        const modeTxt = curKind === "song" ? "שירים בכל אורך (MP3)" : (curKind === "shortclip" ? "טיקטוק בלבד (MP4 / MP3)" : "סרטים וסרטונים (MP4)");
        sum.innerText = `מצב מסונכרן אוטומטית: ${modeTxt} • כל השרתים פועלים ללא מפתח וללא סינון עם הורדות על.`;
        const list = [
          { label: `Piped API (${PIPED.length} שרתי וידאו ושמע מהירים)`, match: curKind !== "shortclip" },
          { label: `Invidious API (${INVID.length} שרתי MP4/MP3 מקומיים)`, match: curKind !== "shortclip" },
          { label: "Internet Archive (archive.org MP4 / WebM / MP3)", match: curKind !== "shortclip" },
          { label: "PeerTube / SepiaSearch (sepiasearch.org MP4)", match: curKind === "vid" },
          { label: "NASA Video + Wikimedia Commons (MP4 / OGG / MP3)", match: curKind !== "shortclip" },
          { label: "Audius + JioSaavn + Openverse + ערוצי שמע MP3", match: curKind === "song" },
          { label: "TikWM + Vercel Clips + tdownv4 Cloudflare Worker (טיקטוק)", match: curKind === "shortclip" },
          { label: `ממסרי עקיפה והאצת הורדות (${RELAYS.length} שרתים)`, match: true },
          { label: "מנוע חיפוש מאוחד (studio-yaniv.vercel.app)", match: curKind === "vid" }
        ];
        g.innerHTML = list.map((t) => `<span class="srv-badge${t.match ? " active-srv" : ""}"><span class="dot-ok"></span>${t.label}</span>`).join("");
      }
      $("srvStatusBtn").onclick = () => { renderSrvGrid(); $("srvMod").classList.add("open"); };

      /* =========================================================
       * 4. STRICT SINGLE ACTIVE PLAYER LOCK
       * ========================================================= */
      const activeControllers = new Set();

      function stopAllOtherPlayers(exceptCtrl = null) {
        activeControllers.forEach((ctrl) => {
          if (ctrl.rootEl && !document.body.contains(ctrl.rootEl)) {
            activeControllers.delete(ctrl);
            return;
          }
          if (ctrl !== exceptCtrl) {
            try { ctrl.forceStop(); } catch {}
          }
        });
        document.querySelectorAll("audio, video").forEach((el) => {
          if (!exceptCtrl || el !== exceptCtrl.mediaEl) {
            if (!el.paused) try { el.pause(); } catch {}
          }
        });
      }

      /* =========================================================
       * 5. NETWORK HELPERS & ULTRA-FAST DOWNLOAD ENGINE
       * ========================================================= */
      async function fTextFast(u, ms = 3500, extSignal = null) {
        try {
          return await Promise.any(RELAYS.slice(0, 6).map(async (rel) => {
            const r = await fto(rel.fn(u), {}, ms, extSignal);
            if (!r.ok) throw 0;
            if (rel.type === "ao") {
              const j = await r.json();
              if (!j?.contents || j.contents.length < 25) throw 0;
              return j.contents;
            }
            const t = await r.text();
            if (!t || t.length < 25) throw 0;
            return t;
          }));
        } catch { return ""; }
      }

      async function fJsonDirectOrRelay(u, ms = 5500, extSignal = null) {
        try {
          const r = await fto(u, {}, ms, extSignal);
          if (r.ok) {
            const txt = await r.text();
            if (!isHtmlText(txt)) return JSON.parse(txt);
          }
        } catch (e) {
          if (e?.name === "AbortError" && extSignal?.aborted) throw e;
        }
        for (const rel of RELAYS.slice(0, 6)) {
          if (extSignal?.aborted) throw new DOMException("Aborted", "AbortError");
          try {
            const r = await fto(rel.fn(u), {}, ms, extSignal);
            if (!r.ok) continue;
            const raw = await r.text();
            if (rel.type === "ao") {
              if (isHtmlText(raw)) continue;
              const j = JSON.parse(raw);
              if (j?.contents && !isHtmlText(j.contents)) return JSON.parse(j.contents);
            } else if (!isHtmlText(raw)) {
              return JSON.parse(raw);
            }
          } catch (e) {
            if (e?.name === "AbortError" && extSignal?.aborted) throw e;
          }
        }
        return null;
      }

      function isHtmlBlockChunk(u8) {
        if (!u8 || u8.length < 6) return false;
        let head = "";
        for (let i = 0; i < min(64, u8.length); i++) head += String.fromCharCode(u8[i]);
        return /^\s*(?:<!doctype|<html|<head|<script|<title|\{)/i.test(head);
      }

      async function probeWinningStream(candidateUrls, timeoutMs = 3400) {
        if (!candidateUrls.length) return null;
        const controllers = candidateUrls.slice(0, 6).map(() => new AbortController());
        try {
          const winning = await Promise.any(candidateUrls.slice(0, 6).map(async (u, bIdx) => {
            const ctrl = controllers[bIdx];
            const timer = setTimeout(() => ctrl.abort(), timeoutMs);
            try {
              const r = await fetch(u, { credentials: "omit", referrerPolicy: "no-referrer", signal: ctrl.signal });
              clearTimeout(timer);
              if (!r.ok) throw 0;
              const ct = (r.headers.get("content-type") || "").toLowerCase();
              if (/text\/html|application\/json|text\/plain/i.test(ct)) throw 0;
              return { r, ctrl, ct };
            } catch (e) {
              clearTimeout(timer);
              throw e;
            }
          }));
          controllers.forEach((c) => { if (c !== winning.ctrl) try { c.abort(); } catch {} });
          return winning;
        } catch {
          controllers.forEach((c) => { try { c.abort(); } catch {} });
          return null;
        }
      }

      async function reliableFetchBlob100(urls, forceMime = "", onProgress = null) {
        const rawList = [...new Set(urls.filter(Boolean))];
        if (!rawList.length) return null;

        let winning = await probeWinningStream(rawList, 3400);
        if (!winning) {
          const relayed = [];
          rawList.slice(0, 2).forEach((u) => {
            RELAYS.filter((r) => r.type === "raw").slice(0, 4).forEach((rel) => relayed.push(rel.fn(u)));
          });
          winning = await probeWinningStream([...new Set(relayed)], 3800);
        }
        if (!winning) return null;

        const { r, ct } = winning;
        const tot = +(r.headers.get("content-length") || 0);
        const t0 = performance.now();
        onProgress?.(8, 0, "");

        if (!r.body?.getReader) {
          const bl = await r.blob();
          if (bl.size < 512) return null;
          onProgress?.(100, bl.size, "");
          return forceMime ? new Blob([bl], { type: forceMime }) : bl;
        }

        const rd = r.body.getReader();
        const chunks = [];
        let rec = 0, firstChecked = false;

        while (true) {
          let stallTimer;
          const readPromise = rd.read();
          const timeoutPromise = new Promise((_, rej) => { stallTimer = setTimeout(() => rej(new Error("stall")), 22000); });
          let step;
          try { step = await Promise.race([readPromise, timeoutPromise]); }
          catch { try { rd.cancel(); } catch {} return null; }
          finally { clearTimeout(stallTimer); }

          if (step.done) break;
          const val = step.value;
          if (val?.byteLength) {
            if (!firstChecked) {
              firstChecked = true;
              if (isHtmlBlockChunk(val)) { try { rd.cancel(); } catch {} return null; }
            }
            chunks.push(val);
            rec += val.byteLength;
            const elapsed = max(0.08, (performance.now() - t0) / 1000);
            const mbps = ((rec * 8) / 1e6) / elapsed;
            const pct = tot > 0
              ? min(99, max(8, round((rec / tot) * 99)))
              : min(96, max(12, round(96 * (1 - Math.exp(-rec / (4 * 1024 * 1024))))));
            onProgress?.(pct, rec, mbps.toFixed(1));
          }
        }

        if (rec < 512) return null;
        const finalBlob = new Blob(chunks, { type: forceMime || ct || "application/octet-stream" });
        onProgress?.(100, rec, "");
        return finalBlob;
      }

      /* =========================================================
       * 6. FINGER-SLIDABLE TIMEFRAME BAR (הכל עד לפני 5 שנים)
       * ========================================================= */
      const TIME_STEPS = [
        { label: "הכל", days: 0 },
        { label: "היום", days: 1 },
        { label: "לפני שבוע", days: 7 },
        { label: "לפני חודש", days: 30 },
        { label: "לפני 3 חודשים", days: 90 },
        { label: "לפני חצי שנה", days: 180 },
        { label: "לפני שנה", days: 365 },
        { label: "לפני שנתיים", days: 730 },
        { label: "לפני 3 שנים", days: 1095 },
        { label: "לפני 4 שנים", days: 1460 },
        { label: "לפני 5 שנים", days: 1825 }
      ];
      let curTimeStepIdx = 0;

      function setTimeStep(idx, triggerSearch = false) {
        curTimeStepIdx = max(0, min(TIME_STEPS.length - 1, idx));
        const pct = (curTimeStepIdx / (TIME_STEPS.length - 1)) * 100;
        $("timeTrackFill").style.width = pct + "%";
        $("timeTrackThumb").style.right = pct + "%";
        $("timeValLbl").innerText = TIME_STEPS[curTimeStepIdx].label;
        if (triggerSearch && searchIn.value.trim()) scheduleSearch(searchIn.value, false, 0);
      }

      (() => {
        const wrap = $("timeTrackWrap");
        let dragging = false;
        const idxFromEv = (e) => {
          const rect = wrap.getBoundingClientRect();
          const cx = e.touches ? e.touches[0].clientX : (e.changedTouches ? e.changedTouches[0].clientX : e.clientX);
          const p = max(0, min(1, (rect.right - cx) / max(1, rect.width)));
          return round(p * (TIME_STEPS.length - 1));
        };
        const onMove = (e) => { if (!dragging) return; setTimeStep(idxFromEv(e), false); if (e.cancelable) e.preventDefault(); };
        const onEnd = (e) => {
          if (!dragging) return;
          dragging = false;
          window.removeEventListener("pointermove", onMove);
          window.removeEventListener("pointerup", onEnd);
          window.removeEventListener("touchmove", onMove);
          window.removeEventListener("touchend", onEnd);
          setTimeStep(idxFromEv(e), true);
        };
        const onStart = (e) => {
          dragging = true;
          setTimeStep(idxFromEv(e), false);
          window.addEventListener("pointermove", onMove);
          window.addEventListener("pointerup", onEnd);
          window.addEventListener("touchmove", onMove, { passive: false });
          window.addEventListener("touchend", onEnd);
          if (e.cancelable) e.preventDefault();
        };
        wrap.addEventListener("pointerdown", onStart);
        wrap.addEventListener("touchstart", onStart, { passive: false });
      })();

      const getTfCut = () => {
        const days = TIME_STEPS[curTimeStepIdx]?.days || 0;
        return days > 0 ? Date.now() - days * 864e5 : 0;
      };

      function parseDateMs(val, txt = "") {
        if (!val && !txt) return 0;
        if (typeof val === "number" && isFinite(val) && val > 1e8) return val > 1e12 ? val : val * 1e3;
        const s = String(txt || val || "").trim();
        if (/^\d{4}$/.test(s)) return Date.parse(`${s}-01-01`) || 0;
        const p = Date.parse(s);
        if (!isNaN(p)) return p;
        const low = s.toLowerCase();
        const m = low.match(/(\d+)\s*(second|minute|hour|day|week|month|year|שני|דק|שע|יום|ימ|שבוע|חודש|שנ)/);
        if (m) {
          const n = +m[1], u = m[2], now = Date.now();
          if (/second|שני/.test(u)) return now - n * 1e3;
          if (/minute|דק/.test(u)) return now - n * 6e4;
          if (/hour|שע/.test(u)) return now - n * 36e5;
          if (/day|יום|ימ/.test(u)) return now - n * 864e5;
          if (/week|שבוע/.test(u)) return now - n * 7 * 864e5;
          if (/month|חודש/.test(u)) return now - n * 30 * 864e5;
          if (/year|שנ/.test(u)) return now - n * 365 * 864e5;
        }
        return 0;
      }

      function fmtHebDate(ts) {
        if (!ts || ts <= 0) return "";
        const dt = new Date(ts), d = max(0, floor((Date.now() - ts) / 864e5));
        if (d === 0) return "היום";
        if (d === 1) return "אתמול";
        if (d < 7) return `לפני ${d} ימים`;
        return dt.toLocaleDateString("he-IL");
      }

      function sortAllNewestAndRelevant(list) {
        const cut = getTfCut();
        const pool = cut > 0 ? list.filter((x) => (x.pubTs || 0) >= cut) : list;
        return [...pool].sort((a, b) => {
          const ta = a.pubTs || 0, tb = b.pubTs || 0;
          if (tb !== ta) return tb - ta;
          return (b._sc || 0) - (a._sc || 0);
        });
      }

      /* =========================================================
       * 7. AUTOCOMPLETE SUGGESTIONS (With Sofit Support)
       * ========================================================= */
      function jsonp(u, ms = 2200) {
        return new Promise((res) => {
          const cb = "_jcb_" + Date.now() + "_" + floor(random() * 99999), s = ce("script");
          let dn = 0;
          const cl = () => { if (!dn) { dn = 1; delete window[cb]; s.remove(); } };
          const tm = setTimeout(() => { cl(); res(null); }, ms);
          window[cb] = (d) => { clearTimeout(tm); cl(); res(d); };
          s.src = u + (u.includes("?") ? "&" : "?") + "callback=" + cb;
          s.onerror = () => { clearTimeout(tm); cl(); res(null); };
          document.head.appendChild(s);
        });
      }

      function saveQueryHistory(q) {
        try {
          const prev = JSON.parse(localStorage.getItem(HIST_Q_KEY) || "[]");
          const next = [q, ...(Array.isArray(prev) ? prev.filter((x) => x !== q) : [])].slice(0, 20);
          localStorage.setItem(HIST_Q_KEY, JSON.stringify(next));
        } catch {}
      }

      async function fetchSuggest(q) {
        const t = q.trim();
        if (!t) return [];
        const bag = new Set();
        const sofitT = toProperHebrewSofit(t);
        try {
          const hist = JSON.parse(localStorage.getItem(HIST_Q_KEY) || "[]");
          if (Array.isArray(hist)) hist.filter((x) => foldHebrewFuzzy(x).includes(foldHebrewFuzzy(t))).slice(0, 3).forEach((x) => bag.add(x));
        } catch {}
        await Promise.race([Promise.allSettled([
          jsonp(`https://suggestqueries.google.com/complete/search?client=firefox&ds=yt&hl=iw&q=${encodeURIComponent(sofitT)}`).then((d) => {
            if (Array.isArray(d?.[1])) d[1].forEach((x) => bag.add(String(x)));
          }),
          sofitT !== t ? jsonp(`https://suggestqueries.google.com/complete/search?client=firefox&ds=yt&hl=iw&q=${encodeURIComponent(t)}`).then((d) => {
            if (Array.isArray(d?.[1])) d[1].forEach((x) => bag.add(String(x)));
          }) : Promise.resolve(),
          fto(`https://he.wikipedia.org/w/api.php?action=opensearch&search=${encodeURIComponent(sofitT)}&limit=5&format=json&origin=*`, {}, 1500).then(async (r) => {
            if (r.ok) { const d = await r.json(); if (Array.isArray(d?.[1])) d[1].forEach((x) => bag.add(String(x))); }
          }).catch(() => {})
        ]), new Promise((r) => setTimeout(r, 1200))]);
        return [...bag].slice(0, 8);
      }

      /* =========================================================
       * 8. UNFILTERED MULTI-SERVER REPOSITORIES (ANY LENGTH, SIMILAR WORDS, ALL FORMATS)
       * ========================================================= */
      function pickArchiveMediaFiles(files, wantKind) {
        if (!Array.isArray(files)) return [];
        const badHelperRe = /(?:^|\/)(?:__ia_thumb|thumb)|_thumb\.|_spectrogram\.|\.(?:gif|xml|jpg|jpeg|png|sqlite|torrent|txt|srt|vtt|json|md5|gz|afpk|asr)$/i;

        if (wantKind === "song") {
          const audios = files.filter((f) =>
            f?.name &&
            f.private !== "true" && f.private !== true &&
            /\.(mp3|m4a|ogg|wav|flac|aac|opus)$/i.test(f.name) &&
            !badHelperRe.test(f.name)
          );
          audios.sort((a, b) => {
            const aMp3 = /\.mp3$/i.test(a.name) ? 1 : 0;
            const bMp3 = /\.mp3$/i.test(b.name) ? 1 : 0;
            if (bMp3 !== aMp3) return bMp3 - aMp3;
            const aOrig = a.source === "original" ? 1 : 0;
            const bOrig = b.source === "original" ? 1 : 0;
            if (bOrig !== aOrig) return bOrig - aOrig;
            return (Number(b.size) || 0) - (Number(a.size) || 0);
          });
          return audios;
        }

        const vids = files.filter((f) =>
          f?.name &&
          f.private !== "true" && f.private !== true &&
          /\.(mp4|webm|m4v|ogv|mov)$/i.test(f.name) &&
          !badHelperRe.test(f.name)
        );
        vids.sort((a, b) => {
          const aMp4 = /\.mp4$/i.test(a.name) ? 1 : 0;
          const bMp4 = /\.mp4$/i.test(b.name) ? 1 : 0;
          if (bMp4 !== aMp4) return bMp4 - aMp4;
          const aIa = (/\.ia\.mp4$/i.test(a.name) || /h\.264\s*ia/i.test(a.format || "")) ? 1 : 0;
          const bIa = (/\.ia\.mp4$/i.test(b.name) || /h\.264\s*ia/i.test(b.format || "")) ? 1 : 0;
          if (aIa !== bIa) return aIa - bIa;
          const aOrig = a.source === "original" ? 1 : 0;
          const bOrig = b.source === "original" ? 1 : 0;
          if (bOrig !== aOrig) return bOrig - aOrig;
          return (Number(b.size) || 0) - (Number(a.size) || 0);
        });
        return vids;
      }

      async function searchInternetArchive(queryVariants, wantKind, page = 1, signal = null, onItemReady = null) {
        const mediaClause = wantKind === "song" ? "mediatype:audio" : "mediatype:movies";
        const docsMap = new Map();

        await Promise.allSettled(queryVariants.map(async (q) => {
          const qTyped = `(${q}) AND ${mediaClause} AND -access-restricted-item:true`;
          const qGen = `(${q}) AND -access-restricted-item:true AND -mediatype:texts`;
          const [resTyped, resGen] = await Promise.all([
            fJsonDirectOrRelay(`https://archive.org/advancedsearch.php?q=${encodeURIComponent(qTyped)}&fl[]=identifier&fl[]=title&fl[]=mediatype&fl[]=date&fl[]=downloads&sort[]=date+desc&rows=25&page=${page}&output=json`, 8500, signal).catch(() => null),
            page === 1 ? fJsonDirectOrRelay(`https://archive.org/advancedsearch.php?q=${encodeURIComponent(qGen)}&fl[]=identifier&fl[]=title&fl[]=mediatype&fl[]=date&fl[]=downloads&sort[]=date+desc&rows=15&page=${page}&output=json`, 8500, signal).catch(() => null) : Promise.resolve(null)
          ]);
          for (const d of (resTyped?.response?.docs || [])) if (d?.identifier) docsMap.set(d.identifier, d);
          for (const d of (resGen?.response?.docs || [])) if (d?.identifier && !docsMap.has(d.identifier)) docsMap.set(d.identifier, d);
        }));

        const docs = [...docsMap.values()];
        if (!docs.length) return;

        const CONCURRENCY = 6;
        for (let i = 0; i < docs.length; i += CONCURRENCY) {
          if (signal?.aborted) throw new DOMException("Aborted", "AbortError");
          const slice = docs.slice(i, i + CONCURRENCY);
          await Promise.allSettled(slice.map(async (doc) => {
            if (signal?.aborted) return;
            const id = doc.identifier;
            const meta = await fJsonDirectOrRelay(`https://archive.org/metadata/${encodeURIComponent(id)}`, 7500, signal);
            if (!meta || signal?.aborted) return;
            if (meta?.metadata?.["access-restricted-item"] === "true") return;

            const files = pickArchiveMediaFiles(meta.files, wantKind);
            if (!files.length) return;

            const fileUrls = files.map((f) => `https://archive.org/download/${encodeURIComponent(id)}/${encodeArchivePath(f.name)}`);
            const primaryFile = files[0];
            const thumbUrl = `https://archive.org/services/img/${encodeURIComponent(id)}`;
            const rawTitle = Array.isArray(doc.title) ? doc.title[0] : (doc.title || meta?.metadata?.title || id);
            const creatorRaw = meta?.metadata?.creator;
            const artist = Array.isArray(creatorRaw) ? creatorRaw.join(", ") : (creatorRaw || "Archive");
            const dateVal = doc.date || meta?.metadata?.date || meta?.metadata?.publicdate || meta?.metadata?.addeddate || "";
            const pubTs = parseDateMs(dateVal);
            const durSec = Number(primaryFile.length) || 0;
            const sizeTxt = fmtSize(primaryFile.size);

            onItemReady?.({
              kind: wantKind === "song" ? "song" : "vid",
              id: `ia_${wantKind}_${id}`,
              identifier: id,
              source: "Archive",
              title: String(rawTitle),
              artist: String(artist),
              thumb: thumbUrl,
              art: thumbUrl,
              dur: durSec,
              durText: durSec > 0 ? fmtDur(durSec) : (sizeTxt || "MP4"),
              pubTs,
              dateText: dateVal ? String(dateVal).slice(0, 10) : "",
              fileName: primaryFile.name,
              fileSize: Number(primaryFile.size) || 0,
              filesMeta: files.map((f, idx) => ({ name: f.name, size: Number(f.size) || 0, url: fileUrls[idx] })),
              streamUrl: fileUrls[0],
              mp4Url: wantKind === "vid" ? fileUrls[0] : "",
              mp3Url: wantKind === "song" ? fileUrls[0] : "",
              mediaPool: fileUrls,
              altUrl: fileUrls[1] || "",
              _sc: fuzzyRelevanceScore(`${rawTitle} ${artist}`, queryVariants[0]),
              src: `Archive • ${sizeTxt || "מלא"}`
            });
          }));
        }
      }

      async function searchSepiaVideos(qVariants, page = 1, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const start = (page - 1) * 15;
            const u = `https://sepiasearch.org/api/v1/search/videos?search=${encodeURIComponent(q)}&start=${start}&count=15&sort=-publishedAt`;
            const r = await fto(u, {}, 6000, signal);
            if (!r.ok) return;
            const data = (await r.json())?.data || [];
            await Promise.allSettled(data.map(async (v) => {
              if (signal?.aborted) return;
              const host = v.account?.host;
              if (!host || !v.uuid) return;
              const vr = await fto(`https://${host}/api/v1/videos/${v.uuid}`, {}, 4500, signal);
              if (!vr.ok) return;
              const vd = await vr.json();
              const mp4Files = (vd.files || []).filter((f) => f.fileUrl && /\.(mp4|webm)$/i.test(f.fileUrl)).sort((a, b) => (b.resolution?.id || 0) - (a.resolution?.id || 0));
              const hlsMp4 = (vd.streamingPlaylists?.[0]?.files || []).filter((f) => f.fileUrl && /\.(mp4|webm)$/i.test(f.fileUrl)).sort((a, b) => (b.resolution?.id || 0) - (a.resolution?.id || 0));
              const urls = [...mp4Files.map((f) => f.fileUrl), ...hlsMp4.map((f) => f.fileUrl)].filter(Boolean);
              if (!urls.length) return;
              const thumb = v.thumbnailPath ? `https://${host}${v.thumbnailPath}` : "";
              onItemReady?.({
                kind: "vid",
                id: `pt_${v.uuid}`,
                source: "PeerTube",
                title: v.name || q,
                artist: v.channel?.displayName || host,
                thumb,
                dur: Number(v.duration) || 0,
                durText: fmtDur(v.duration),
                pubTs: parseDateMs(v.publishedAt),
                streamUrl: urls[0],
                mp4Url: urls[0],
                altUrl: urls[1] || "",
                mediaPool: urls,
                fileName: `${(v.name || "video").slice(0, 40)}.mp4`,
                _sc: fuzzyRelevanceScore(`${v.name || ""} ${v.channel?.displayName || ""}`, qVariants[0]),
                src: `PeerTube • ${fmtDur(v.duration)}`
              });
            }));
          } catch {}
        }));
      }

      async function searchNasaVideos(qVariants, page = 1, signal = null, onItemReady = null) {
        try {
          const q = qVariants[0];
          const r = await fto(`https://images-api.nasa.gov/search?q=${encodeURIComponent(q)}&media_type=video&page=${page}`, {}, 5000, signal);
          if (!r.ok) return;
          const items = (await r.json())?.collection?.items?.slice(0, 10) || [];
          await Promise.allSettled(items.map(async (it) => {
            if (signal?.aborted || !it.href) return;
            const d = it.data?.[0];
            if (!d) return;
            const mr = await fto(it.href, {}, 4000, signal);
            if (!mr.ok) return;
            const files = await mr.json();
            const mp4s = (Array.isArray(files) ? files : []).filter((u) => /\.mp4$/i.test(u));
            if (!mp4s.length) return;
            const thumb = it.links?.find((l) => l.render === "image")?.href || "";
            onItemReady?.({
              kind: "vid", id: `nasa_${d.nasa_id}`, source: "NASA",
              title: d.title || q, artist: d.center || "NASA",
              thumb, streamUrl: mp4s[0], mp4Url: mp4s[0], altUrl: mp4s[1] || "", mediaPool: mp4s,
              durText: "MP4 מלא", pubTs: parseDateMs(d.date_created),
              fileName: `${(d.title || "nasa").slice(0, 40)}.mp4`,
              _sc: fuzzyRelevanceScore(`${d.title || ""} ${d.center || ""}`, q), src: "NASA MP4"
            });
          }));
        } catch {}
      }

      async function searchWikimedia(qVariants, isV, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const term = `${q} ${isV ? "filetype:video" : "filetype:audio"}`;
            const r = await fto(`https://commons.wikimedia.org/w/api.php?action=query&list=search&srsearch=${encodeURIComponent(term)}&srnamespace=6&srlimit=12&format=json&origin=*`, {}, 5500, signal);
            if (!r.ok) return;
            const titles = ((await r.json())?.query?.search || []).map((x) => x.title).filter(Boolean);
            if (!titles.length) return;
            const ir = await fto(`https://commons.wikimedia.org/w/api.php?action=query&titles=${encodeURIComponent(titles.join("|"))}&prop=imageinfo&iiprop=url|timestamp|mime|size&format=json&origin=*`, {}, 5500, signal);
            if (!ir.ok) return;
            const pages = Object.values((await ir.json())?.query?.pages || {});
            for (const p of pages) {
              const info = p.imageinfo?.[0];
              if (!info?.url) continue;
              const cleanT = p.title.replace(/^File:/i, "").replace(/\.[^.]+$/, "").replace(/_/g, " ");
              const ts = parseDateMs(info.timestamp);
              if (isV && /video|webm|mp4|ogg/i.test(info.mime || info.url)) {
                onItemReady?.({
                  kind: "vid", id: `wm_${p.pageid}`, source: "Wikimedia",
                  title: cleanT, artist: "Wikimedia Commons", thumb: "",
                  streamUrl: info.url, mp4Url: info.url, mediaPool: [info.url],
                  durText: fmtSize(info.size) || "וידאו", pubTs: ts,
                  fileName: `${cleanT.slice(0, 40)}.mp4`,
                  _sc: fuzzyRelevanceScore(cleanT, qVariants[0]), src: "Wikimedia וידאו"
                });
              } else if (!isV && /audio|ogg|mp3|flac|wav|opus/i.test(info.mime || info.url)) {
                onItemReady?.({
                  kind: "song", id: `wm_${p.pageid}`, source: "Wikimedia",
                  title: cleanT, artist: "Wikimedia Commons", art: "",
                  streamUrl: info.url, mp3Url: info.url, mediaPool: [info.url],
                  ext: "mp3", dur: 0, pubTs: ts,
                  fileName: `${cleanT.slice(0, 40)}.mp3`,
                  _sc: fuzzyRelevanceScore(cleanT, qVariants[0]), src: "Wikimedia שמע"
                });
              }
            }
          } catch {}
        }));
      }

      async function searchTelegramPublic(qVariants, wantKind, signal = null, onItemReady = null) {
        try {
          const q = qVariants[0];
          const html = await fTextFast(`https://www.bing.com/search?q=${encodeURIComponent(`site:t.me ${q}`)}`, 3200, signal);
          if (!html) return;
          const links = [...new Set([...html.matchAll(/https?:\/\/t\.me\/(?:s\/)?([A-Za-z0-9_]+\/\d+)/gi)].map((m) => m[1]))].slice(0, 10);
          await Promise.allSettled(links.map(async (p) => {
            if (signal?.aborted) return;
            const em = await fTextFast(`https://t.me/${p}?embed=1&mode=tme`, 3000, signal);
            if (!em) return;
            const vidM = em.match(/<video[^>]+src="([^"]+)"/i), audM = em.match(/<audio[^>]+src="([^"]+)"/i);
            const txt = (em.match(/<div class="tgme_widget_message_text[^"]*"[^>]*>([\s\S]*?)<\/div>/i)?.[1] || "").replace(/<[^>]+>/g, " ").trim();
            const dtM = em.match(/datetime="([^"]+)"/i), ts = dtM ? parseDateMs(dtM[1]) : 0;
            if (wantKind === "vid" && vidM?.[1]) {
              onItemReady?.({
                kind: "vid", id: `tg_v_${p}`, source: "Telegram",
                title: txt.slice(0, 80) || q, artist: "ערוץ מדיה", thumb: "",
                streamUrl: vidM[1], mp4Url: vidM[1], mediaPool: [vidM[1]],
                durText: "MP4", pubTs: ts, fileName: `${(txt || "video").slice(0, 35)}.mp4`,
                _sc: fuzzyRelevanceScore(txt || p, q), src: "ערוץ MP4"
              });
            } else if (wantKind === "song" && (audM?.[1] || vidM?.[1])) {
              const u = audM?.[1] || vidM?.[1];
              onItemReady?.({
                kind: "song", id: `tg_s_${p}`, source: "Telegram",
                title: txt.slice(0, 80) || q, artist: "ערוץ שמע", art: "",
                streamUrl: u, mp3Url: u, mediaPool: [u], ext: "mp3", dur: 0, pubTs: ts,
                fileName: `${(txt || "audio").slice(0, 35)}.mp3`,
                _sc: fuzzyRelevanceScore(txt || p, q), src: "ערוץ MP3"
              });
            }
          }));
        } catch {}
      }

      async function searchAudiusSongs(qVariants, page = 1, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const off = (page - 1) * 16;
            const r = await fto(`https://api.audius.co/v1/tracks/search?query=${encodeURIComponent(q)}&limit=18&offset=${off}&app_name=movyaniv`, {}, 5000, signal);
            if (!r.ok) return;
            const arr = (await r.json())?.data || [];
            for (const t of arr) {
              if (!t?.id || t.is_streamable === false) continue;
              const u = `https://api.audius.co/v1/tracks/${t.id}/stream?app_name=movyaniv`;
              onItemReady?.({
                kind: "song", id: `aud_${t.id}`, source: "Audius",
                title: t.title || q, artist: t.user?.name || "Audius",
                art: t.artwork?.["480x480"] || "", thumb: t.artwork?.["480x480"] || "",
                streamUrl: u, mp3Url: u, mediaPool: [u],
                ext: "mp3", dur: Number(t.duration) || 0,
                pubTs: parseDateMs(t.release_date || t.created_at),
                fileName: `${(t.title || "song").slice(0, 40)}.mp3`,
                _sc: fuzzyRelevanceScore(`${t.title} ${t.user?.name || ""}`, qVariants[0]),
                src: `Audius • ${fmtDur(t.duration)}`
              });
            }
          } catch {}
        }));
      }

      async function searchOpenverseSongs(qVariants, page = 1, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const r = await fto(`https://api.openverse.org/v1/audio/?q=${encodeURIComponent(q)}&page=${page}&page_size=15`, {}, 5000, signal);
            if (!r.ok) return;
            const arr = (await r.json())?.results || [];
            for (const x of arr) {
              if (!x.url) continue;
              const durSec = round((Number(x.duration) || 0) / 1000);
              onItemReady?.({
                kind: "song", id: `ov_${x.id}`, source: "Openverse",
                title: x.title || q, artist: x.creator || x.source || "Openverse",
                art: x.thumbnail || "", thumb: x.thumbnail || "",
                streamUrl: x.url, mp3Url: x.url, mediaPool: [x.url],
                ext: (x.filetype || "mp3").toLowerCase(), dur: durSec,
                pubTs: parseDateMs(x.created_on),
                fileName: `${(x.title || "audio").slice(0, 40)}.mp3`,
                _sc: fuzzyRelevanceScore(`${x.title} ${x.creator || ""}`, qVariants[0]),
                src: `Openverse • ${fmtDur(durSec)}`
              });
            }
          } catch {}
        }));
      }

      async function searchSaavnSongs(qVariants, page = 1, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const d = await Promise.any(SAAVN_HOSTS.map(async (host) => {
              const j = await fJsonDirectOrRelay(`${host}/api/search/songs?query=${encodeURIComponent(q)}&page=${page}&limit=16`, 4500, signal);
              const res = j?.data?.results || j?.results || [];
              if (!res.length) throw 0;
              return res;
            }));
            for (const x of d) {
              const urls = (x.downloadUrl || []).map((u) => u.url || u.link).filter(Boolean).reverse();
              if (!urls.length) continue;
              const artist = x.artists?.primary?.[0]?.name || x.primaryArtists || "Saavn";
              const art = x.image?.[x.image.length - 1]?.url || x.image?.[x.image.length - 1]?.link || "";
              onItemReady?.({
                kind: "song", id: `sv_${x.id}`, source: "Saavn",
                title: x.name || q, artist, art, thumb: art,
                streamUrl: urls[0], mp3Url: urls[0], altUrl: urls[1] || "", mediaPool: urls,
                ext: "mp3", dur: Number(x.duration) || 0,
                pubTs: x.year ? Date.parse(`${x.year}-01-01`) : 0,
                fileName: `${(x.name || "song").slice(0, 40)}.mp3`,
                _sc: fuzzyRelevanceScore(`${x.name || ""} ${artist}`, qVariants[0]),
                src: `Saavn 320k • ${fmtDur(x.duration)}`
              });
            }
          } catch {}
        }));
      }

      async function searchPipedRace(qVariants, wantKind, filter = "all", signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const res = await Promise.any(PIPED.slice(0, 7).map(async (host) => {
              const d = await fJsonDirectOrRelay(`${host}/search?q=${encodeURIComponent(q)}&filter=${filter}`, 3800, signal);
              const items = (d?.items || []).filter((x) => x.url && /watch\?v=/i.test(x.url) && !x.isLive);
              if (!items.length) throw 0;
              return { host, items };
            }));

            await Promise.allSettled(res.items.slice(0, 14).map(async (it) => {
              if (signal?.aborted) return;
              const id = (it.url.split("v=")[1] || "").split("&")[0];
              if (!id) return;
              let pool = [];
              try {
                const st = await fJsonDirectOrRelay(`${res.host}/streams/${id}`, 3500, signal);
                if (wantKind === "song") {
                  pool = (st?.audioStreams || []).filter((a) => a.url).sort((a, b) => (b.bitrate || 0) - (a.bitrate || 0)).map((a) => a.url);
                } else {
                  pool = (st?.videoStreams || []).filter((v) => !v.videoOnly && v.url && /mp4/i.test(v.mimeType || v.format || "mp4")).sort((a, b) => parseInt(b.quality || 0) - parseInt(a.quality || 0)).map((v) => v.url);
                }
              } catch {}
              INVID.slice(0, 3).forEach((ih) => pool.push(`${ih}/latest_version?id=${id}&itag=${wantKind === "song" ? 140 : 18}&local=true`));
              pool = [...new Set(pool.filter(Boolean))];
              if (!pool.length) return;
              const pubTs = parseDateMs(it.uploaded, it.uploadedDate || "");
              onItemReady?.(wantKind === "song"
                ? {
                    kind: "song", id: `pp_s_${id}`, mediaId: id, source: "Music",
                    title: it.title || q, artist: it.uploaderName || "",
                    art: it.thumbnail || "", thumb: it.thumbnail || "",
                    streamUrl: pool[0], mp3Url: pool[0], altUrl: pool[1] || "", mediaPool: pool,
                    ext: "mp3", dur: Number(it.duration) || 0, pubTs,
                    fileName: `${(it.title || "song").slice(0, 40)}.mp3`,
                    _sc: fuzzyRelevanceScore(`${it.title || ""} ${it.uploaderName || ""}`, qVariants[0]),
                    src: `שמע מלא • ${fmtDur(it.duration)}`
                  }
                : {
                    kind: "vid", id: `pp_v_${id}`, mediaId: id, source: "Video",
                    title: it.title || q, artist: it.uploaderName || "",
                    thumb: it.thumbnail || "",
                    streamUrl: pool[0], mp4Url: pool[0], altUrl: pool[1] || "", mediaPool: pool,
                    dur: Number(it.duration) || 0, durText: fmtDur(it.duration), pubTs,
                    fileName: `${(it.title || "video").slice(0, 40)}.mp4`,
                    _sc: fuzzyRelevanceScore(`${it.title || ""} ${it.uploaderName || ""}`, qVariants[0]),
                    src: `וידאו • ${fmtDur(it.duration)}`
                  });
            }));
          } catch {}
        }));
      }

      async function searchInvidiousRace(qVariants, wantKind, page = 1, signal = null, onItemReady = null) {
        await Promise.allSettled(qVariants.map(async (q) => {
          try {
            const res = await Promise.any(INVID.slice(0, 6).map(async (host) => {
              const d = await fJsonDirectOrRelay(`${host}/api/v1/search?q=${encodeURIComponent(q)}&type=video&sort_by=date&page=${page}`, 3800, signal);
              if (!Array.isArray(d) || !d.length) throw 0;
              return { host, items: d.filter((x) => x.videoId) };
            }));
            for (const x of res.items.slice(0, 14)) {
              const id = x.videoId;
              const pool = INVID.slice(0, 4).map((ih) => `${ih}/latest_version?id=${id}&itag=${wantKind === "song" ? 140 : 18}&local=true`);
              const pubTs = parseDateMs(x.published, x.publishedText || "");
              const thumb = `https://i.ytimg.com/vi/${id}/hqdefault.jpg`;
              onItemReady?.(wantKind === "song"
                ? {
                    kind: "song", id: `iv_s_${id}`, mediaId: id, source: "Audio",
                    title: x.title || q, artist: x.author || "", art: thumb, thumb,
                    streamUrl: pool[0], mp3Url: pool[0], altUrl: pool[1] || "", mediaPool: pool,
                    ext: "mp3", dur: Number(x.lengthSeconds) || 0, pubTs,
                    fileName: `${(x.title || "song").slice(0, 40)}.mp3`,
                    _sc: fuzzyRelevanceScore(`${x.title || ""} ${x.author || ""}`, qVariants[0]),
                    src: `שמע מלא • ${fmtDur(x.lengthSeconds)}`
                  }
                : {
                    kind: "vid", id: `iv_v_${id}`, mediaId: id, source: "Video",
                    title: x.title || q, artist: x.author || "", thumb,
                    streamUrl: pool[0], mp4Url: pool[0], altUrl: pool[1] || "", mediaPool: pool,
                    dur: Number(x.lengthSeconds) || 0, durText: fmtDur(x.lengthSeconds), pubTs,
                    fileName: `${(x.title || "video").slice(0, 40)}.mp4`,
                    _sc: fuzzyRelevanceScore(`${x.title || ""} ${x.author || ""}`, qVariants[0]),
                    src: `וידאו • ${fmtDur(x.lengthSeconds)}`
                  });
            }
          } catch {}
        }));
      }

      async function searchAllUnifiedEndpoint(qVariants, signal = null, onItemReady = null) {
        if (!SEARCH_ALL_API) return;
        try {
          const r = await fto(`${SEARCH_ALL_API}?q=${encodeURIComponent(qVariants[0])}`, {}, 5500, signal);
          if (!r.ok) return;
          const txt = await r.text();
          if (isHtmlText(txt)) return;
          const data = JSON.parse(txt);
          for (const it of (data?.items || [])) {
            if (!it.streamUrl) continue;
            onItemReady?.({
              kind: "vid", id: it.id || ("sa_" + floor(random() * 99999)),
              source: it.source || "מאגר", title: it.title || qVariants[0],
              artist: it.artist || it.source || "", thumb: it.thumb || "",
              dur: Number(it.dur) || 0, durText: fmtDur(it.dur),
              pubTs: Number(it.pubTs) || 0, streamUrl: it.streamUrl, mp4Url: it.streamUrl,
              mediaPool: [it.streamUrl], _sc: fuzzyRelevanceScore(`${it.title} ${it.artist}`, qVariants[0]),
              src: `${it.source || "מדיה"} • ${fmtDur(it.dur)}`
            });
          }
        } catch {}
      }

      /* =========================================================
       * 9. TIKTOK-ONLY 100% SYNCHRONIZED SEARCH
       *    (Vercel + Multi-Relay TikWM + tdownv4 Worker + Bing/DDG TikTok Discovery)
       * ========================================================= */
      function absTikWmUrl(u) {
        if (!u) return "";
        if (u.startsWith("http")) return u;
        return "https://www.tikwm.com" + (u.startsWith("/") ? u : "/" + u);
      }

      function mapTikTokClip(v, q) {
        if (!v) return null;
        const sd = absTikWmUrl(v.play || "");
        const hd = absTikWmUrl(v.hdplay || "");
        const wm = absTikWmUrl(v.wmplay || "");
        const fastPlayUrl = sd || hd || wm;
        if (!fastPlayUrl) return null;
        const titleTxt = (v.title || "").trim();
        const authorTxt = v.author?.nickname || v.author?.unique_id || "";
        const musicTxt = v.music_info?.title || "";
        const ts = parseDateMs(v.create_time ? Number(v.create_time) * 1000 : 0);
        const alt = hd && hd !== fastPlayUrl ? hd : (wm && wm !== fastPlayUrl ? wm : "");
        const dlMain = hd || sd || wm;
        return {
          kind: "shortclip",
          id: "tt_" + (v.video_id || v.id || Date.now() + "_" + floor(random() * 999)),
          title: titleTxt || authorTxt || q,
          artist: authorTxt,
          thumb: absTikWmUrl(v.cover || v.origin_cover || ""),
          dur: +v.duration || 0,
          durText: fmtDur(+v.duration || 0),
          pubTs: ts,
          streamUrl: fastPlayUrl,
          mp4Url: dlMain,
          hdUrl: hd || sd || wm,
          sdUrl: sd || hd || wm,
          altUrl: alt,
          mediaPool: [fastPlayUrl, alt, dlMain].filter(Boolean),
          filesMeta: [
            hd ? { name: `${(titleTxt || "clip").slice(0, 32)}_HD.mp4`, size: 0, url: hd } : null,
            sd ? { name: `${(titleTxt || "clip").slice(0, 32)}.mp4`, size: 0, url: sd } : null
          ].filter(Boolean),
          mp3Url: absTikWmUrl(v.music || v.music_info?.play || ""),
          fileName: `${(titleTxt || "clip").slice(0, 40)}.mp4`,
          isVertical: true,
          _sc: fuzzyRelevanceScore(`${titleTxt} ${authorTxt} ${musicTxt}`, q),
          src: fmtDur(+v.duration || 0)
        };
      }

      async function resolveTikTokUrlViaWorkers(tiktokUrl, fallbackQ, signal = null) {
        // 1. Try tdownv4 Cloudflare Worker (Keyless 2026!)
        try {
          const r = await fto(`${TDOWN_WORKER_API}${encodeURIComponent(tiktokUrl)}`, {}, 4500, signal);
          if (r.ok) {
            const j = await r.json();
            if (j?.download_url) {
              const titleTxt = (j.title || "").trim();
              const authorTxt = j.author?.nickname || j.author?.unique_id || "TikTok";
              return {
                kind: "shortclip",
                id: "td_" + Date.now() + "_" + floor(random() * 999),
                title: titleTxt || authorTxt || fallbackQ,
                artist: authorTxt,
                thumb: j.thumbnail || "",
                dur: 0,
                durText: "אורך מלא",
                pubTs: Date.now(),
                streamUrl: j.download_url,
                mp4Url: j.download_url,
                hdUrl: j.download_url,
                sdUrl: j.download_url,
                altUrl: "",
                mediaPool: [j.download_url],
                mp3Url: j.author?.audio_url || "",
                fileName: `${(titleTxt || "clip").slice(0, 40)}.mp4`,
                isVertical: true,
                _sc: fuzzyRelevanceScore(`${titleTxt} ${authorTxt}`, fallbackQ),
                src: "אורך מלא"
              };
            }
          }
        } catch {}

        // 2. Try TikWM URL resolver via direct/relays
        try {
          const d = await fJsonDirectOrRelay(`https://www.tikwm.com/api/?url=${encodeURIComponent(tiktokUrl)}&hd=1`, 4500, signal);
          if (d?.data?.play || d?.data?.hdplay) {
            return mapTikTokClip(d.data, fallbackQ);
          }
        } catch {}
        return null;
      }

      async function searchTikTokOnly(qVariants, cursor = 0, signal = null) {
        const qPrimary = qVariants[0] || "";
        if (!qPrimary.trim()) return [];

        const parseClipsPayload = (rawText) => {
          if (!rawText || isHtmlText(rawText)) return null;
          try {
            const j = JSON.parse(rawText);
            const arr = j?.data?.videos;
            return Array.isArray(arr) && arr.length > 0 ? arr : null;
          } catch { return null; }
        };

        const rankAndReturn = (mapped) => {
          const exact = mapped.filter((x) => x._sc >= 40);
          return exact.length >= 4 ? exact.sort((a, b) => (b._sc - a._sc) || (b.pubTs - a.pubTs)) : mapped.sort((a, b) => (b._sc - a._sc) || (b.pubTs - a.pubTs));
        };

        // 1. Primary Vercel endpoint
        if (CUSTOM_CLIPS_API) {
          for (const qv of qVariants) {
            try {
              const r = await fto(`${CUSTOM_CLIPS_API}?q=${encodeURIComponent(qv)}&cursor=${encodeURIComponent(cursor)}`, {}, 5000, signal);
              if (r.ok) {
                const arr = parseClipsPayload(await r.text());
                if (arr) {
                  const mapped = arr.map((v) => mapTikTokClip(v, qPrimary)).filter(Boolean);
                  if (mapped.length) return rankAndReturn(mapped);
                }
              }
            } catch (e) {
              if (e?.name === "AbortError" && signal?.aborted) throw e;
            }
          }
        }

        // 2. Relays to TikWM (both www.tikwm.com and tikwm.com)
        for (const qv of qVariants) {
          const qs = new URLSearchParams({ keywords: qv, count: "20", cursor: String(cursor), web: "1", hd: "1" }).toString();
          const targetUrl = `https://www.tikwm.com/api/feed/search?${qs}`;

          for (const rel of RELAYS) {
            if (signal?.aborted) throw new DOMException("Aborted", "AbortError");
            try {
              const r = await fto(rel.fn(targetUrl), {}, 4200, signal);
              if (!r.ok) continue;
              const rawText = await r.text();
              let innerText = rawText;
              if (rel.type === "ao") {
                if (isHtmlText(rawText)) continue;
                try { innerText = JSON.parse(rawText)?.contents || ""; } catch { continue; }
              }
              const arr = parseClipsPayload(innerText);
              if (arr) {
                const mapped = arr.map((v) => mapTikTokClip(v, qPrimary)).filter(Boolean);
                if (mapped.length) return rankAndReturn(mapped);
              }
            } catch (e) {
              if (e?.name === "AbortError" && signal?.aborted) throw e;
            }
          }
        }

        // 3. TikTok-only Web Discovery (Bing/DDG site:tiktok.com/@ -> resolved via tdownv4 Worker + TikWM!)
        if (cursor === 0) {
          try {
            const [hb, hd] = await Promise.all([
              fTextFast(`https://www.bing.com/search?q=${encodeURIComponent(`site:tiktok.com/@ ${qPrimary}`)}`, 3200, signal),
              fTextFast(`https://html.duckduckgo.com/html/?q=${encodeURIComponent(`site:tiktok.com ${qPrimary}`)}`, 3200, signal)
            ]);
            const links = [...new Set([...(hb + "\n" + hd).matchAll(/https?:\/\/(?:www\.|vm\.|vt\.)?tiktok\.com\/@[A-Za-z0-9_.]+\/video\/\d+/gi)].map((m) => m[0]))].slice(0, 12);
            const resolved = [];
            await Promise.allSettled(links.map(async (u) => {
              const item = await resolveTikTokUrlViaWorkers(u, qPrimary, signal);
              if (item) resolved.push(item);
            }));
            if (resolved.length) return rankAndReturn(resolved);
          } catch {}
        }

        // 4. Last TikTok-only fallback: TikWM regional feed filtered by fuzzy match
        if (cursor === 0) {
          try {
            const tr = await fJsonDirectOrRelay(`https://www.tikwm.com/api/feed/list?region=IL&count=30`, 4200, signal);
            const arr = tr?.data || [];
            if (Array.isArray(arr) && arr.length) {
              const mapped = arr.map((v) => mapTikTokClip(v, qPrimary)).filter((x) => x && x._sc > 0);
              if (mapped.length) return rankAndReturn(mapped);
            }
          } catch {}
        }

        return [];
      }

      /* =========================================================
       * 10. FAVORITES (localStorage) & IN-APP FOLDERS (IndexedDB)
       * ========================================================= */
      function loadFavorites() {
        try { const arr = JSON.parse(localStorage.getItem(FAV_STORAGE_KEY) || "[]"); return Array.isArray(arr) ? arr : []; }
        catch { return []; }
      }
      function saveFavorites(list) {
        try { localStorage.setItem(FAV_STORAGE_KEY, JSON.stringify(list)); } catch {}
      }
      function isFavorited(item) {
        const key = item.id || item.streamUrl;
        return loadFavorites().some((f) => (f.id || f.streamUrl) === key);
      }
      function toggleFavorite(item) {
        const list = loadFavorites();
        const key = item.id || item.streamUrl;
        const idx = list.findIndex((f) => (f.id || f.streamUrl) === key);
        let added = false;
        if (idx >= 0) { list.splice(idx, 1); T("הוסר מהמועדפים"); }
        else { list.unshift({ ...item, blob: null }); added = true; T("⭐ נשמר במועדפים"); }
        saveFavorites(list);
        rLib();
        return added;
      }

      let db = null;
      let folders = JSON.parse(localStorage.getItem("my_flds_v3") || '[{"id":"favs","name":"⭐ מועדפים"},{"id":"all","name":"הכל בתיקייה"},{"id":"ש","name":"ש - שירים"},{"id":"ס","name":"ס - סרטים וקליפים"}]');
      let curFld = "favs", libs = [];

      function initDB() {
        return new Promise((res) => {
          if (!("indexedDB" in window)) return res();
          const req = indexedDB.open("MovYanivDB_v2", 1);
          req.onupgradeneeded = (e) => {
            const d = e.target.result;
            if (!d.objectStoreNames.contains("media")) d.createObjectStore("media", { keyPath: "id" });
          };
          req.onsuccess = (e) => { db = e.target.result; res(); };
          req.onerror = () => res();
        });
      }
      const txw = (fn) => new Promise((r) => { if (!db) return r(); const t = db.transaction("media", "readwrite"); fn(t.objectStore("media")); t.oncomplete = r; t.onerror = r; });
      const txr = () => new Promise((r) => { if (!db) return r([]); db.transaction("media", "readonly").objectStore("media").getAll().onsuccess = (e) => r(e.target.result || []); });

      async function lLb() {
        libs = (await txr()).sort((a, b) => (b.pubTs || b.ts) - (a.pubTs || a.ts));
        $("libCnt").innerText = String(libs.length + loadFavorites().length);
        rLib();
      }

      async function saveToInAppFolder(item, customFolder = null, silent = false) {
        const folderId = customFolder || (item.kind === "song" ? "ש" : "ס");
        if (!silent) T(`שומר בתיקיית ${folderId}/ באפליקציה...`);
        let bl = item.blob || null;
        if (!bl) {
          const urls = item.mediaPool?.length ? item.mediaPool : [item.mp4Url, item.mp3Url, item.streamUrl, item.altUrl].filter(Boolean);
          bl = await reliableFetchBlob100(urls, item.kind === "song" ? "audio/mpeg" : "video/mp4");
        }
        const id = "m_" + Date.now() + "_" + floor(random() * 999);
        await txw((s) => s.put({
          id, ts: Date.now(), folderId,
          kind: item.kind || "vid",
          title: item.title || "מדיה",
          artist: item.artist || "",
          identifier: item.identifier || "",
          fileName: item.fileName || "",
          streamUrl: item.mp4Url || item.mp3Url || item.streamUrl || "",
          mp4Url: item.mp4Url || item.streamUrl || "",
          mp3Url: item.mp3Url || "",
          mediaPool: item.mediaPool || [],
          thumb: item.thumb || item.art || "",
          dur: item.dur || item.duration || 0,
          durText: item.durText || fmtDur(item.dur || item.duration),
          isVertical: Boolean(item.isVertical),
          pubTs: item.pubTs || Date.now(),
          blob: bl
        }));
        await lLb();
        if (!silent) T(bl ? `✅ נשמר בתיקיית ${folderId}/ (אופליין)` : `✅ נשמר בתיקיית ${folderId}/`);
      }

      let pendingPermDelId = null;
      function askDeletePermission(id, title) {
        pendingPermDelId = id;
        $("permModTxt").innerText = `בחר הרשאה עבור "${title}" — לשמור בתיקייה או למחוק לצמיתות?`;
        $("permMod").classList.add("open");
      }
      $("permKeepBtn").onclick = () => { pendingPermDelId = null; $("permMod").classList.remove("open"); T("נשמר בתיקייה"); };
      $("permDelBtn").onclick = async () => {
        if (!pendingPermDelId) return;
        await txw((s) => s.delete(pendingPermDelId));
        pendingPermDelId = null;
        $("permMod").classList.remove("open");
        await lLb();
        T("נמחק מהתיקייה");
      };

      $("newFolderBtn").onclick = () => {
        const nm = prompt("שם תיקייה חדשה:");
        if (!nm || !nm.trim()) return;
        const f = { id: "f_" + Date.now(), name: nm.trim() };
        folders.push(f);
        try { localStorage.setItem("my_flds_v3", JSON.stringify(folders)); } catch {}
        curFld = f.id;
        rLib();
      };

      function rLib() {
        const ft = $("fldTabs"), g = $("libGrid");
        $("libCnt").innerText = String(libs.length + loadFavorites().length);
        ft.innerHTML = folders.map((f) => `<button type="button" class="cattab${curFld === f.id ? " on" : ""}" data-fid="${f.id}">${f.name}</button>`).join("");
        const list = curFld === "favs"
          ? loadFavorites()
          : (curFld === "all" ? libs : libs.filter((x) => x.folderId === curFld));
        g.innerHTML = "";
        if (!list.length) {
          g.innerHTML = `<p class="muted-p" style="text-align:center;padding:18px 0;">${curFld === "favs" ? "עדיין אין מועדפים שמורים. לחץ ☆ ליד כל סרט או שיר כדי לשמור." : "התיקייה ריקה."}</p>`;
          return;
        }
        list.forEach((it) => {
          g.appendChild(it.kind === "song" ? buildSongCard(it, curFld !== "favs") : buildVidCard(it, curFld !== "favs"));
        });
      }
      $("fldTabs").addEventListener("click", (e) => {
        const b = e.target.closest("[data-fid]");
        if (b) { curFld = b.dataset.fid; rLib(); }
      });

      /* =========================================================
       * 11. ULTRA-FAST PHONE DOWNLOADS (MP3 & MP4)
       * ========================================================= */
      const downloadsMap = new Map();
      let dlCtx = null, dlExt = "mp4", dlSelectedUrl = "", dlSelectedName = "";

      function cleanFileName(title, artist, ext, origFileName = "") {
        if (origFileName && origFileName.toLowerCase().endsWith("." + ext)) {
          return origFileName.split("/").pop().replace(/[<>:"/\\|?*]/g, "_");
        }
        const c = (s) => String(s || "").replace(/[^\p{L}\p{N}\s_-]/gu, "").replace(/\s+/g, " ").trim().slice(0, 65);
        if (ext === "mp3" && artist && !c(title).toLowerCase().includes(c(artist).toLowerCase())) {
          return `${c(artist)} - ${c(title)}.mp3`;
        }
        return `${c(title) || "movie_yaniv"}.${ext}`;
      }

      function renderDownloadsList() {
        const list = [...downloadsMap.values()];
        const active = list.filter((d) => d.status === "downloading");
        const badge = $("navDlBadge");
        badge.style.display = active.length ? "inline-block" : "none";
        badge.innerText = String(active.length);

        $("downloadsList").innerHTML = list.length
          ? list.map((d) => `
            <div style="padding:10px 0;border-top:1px solid var(--border);">
              <div style="display:flex;justify-content:space-between;font-size:13px;gap:8px;">
                <strong class="ell">${d.folder}/${d.filename}</strong>
                <span style="color:var(--accent-2);font-weight:800;">${d.percent}%</span>
              </div>
              <div class="prog-bar"><div class="prog-fill" style="width:${d.percent}%"></div></div>
              <div style="display:flex;justify-content:space-between;font-size:11px;color:var(--muted);">
                <span>${d.statusText}</span>
                ${d.status === "error" ? `<button type="button" class="link-btn" data-retry-dl="${d.id}">נסה שוב</button>` : ""}
              </div>
            </div>`).join("")
          : `<p class="muted-p" style="margin:8px 0 0;">אין הורדות פעילות.</p>`;
      }

      async function stealthSaveBlobToDevice(blob, filename, folder) {
        if (window.AndroidBridge?.saveBase64File) {
          const rd = new FileReader();
          rd.onloadend = () => window.AndroidBridge.saveBase64File(filename, blob.type, String(rd.result).split(",")[1], folder);
          rd.readAsDataURL(blob);
          return;
        }
        if (typeof window.showSaveFilePicker === "function") {
          try {
            const handle = await window.showSaveFilePicker({ suggestedName: filename });
            const writable = await handle.createWritable();
            await writable.write(blob);
            await writable.close();
            return;
          } catch (e) {
            if (e?.name === "AbortError") return;
          }
        }
        const neutralBlob = new Blob([blob], { type: "application/octet-stream" });
        const u = URL.createObjectURL(neutralBlob), a = ce("a");
        a.href = u; a.download = filename; a.style.display = "none";
        document.body.appendChild(a); a.click(); a.remove();
        setTimeout(() => URL.revokeObjectURL(u), 120000);
      }

      function openDownloadQualityModal(item, ext) {
        dlCtx = item;
        dlExt = ext;
        const g = $("dlSizeGrid");
        g.innerHTML = "";

        const fileList = Array.isArray(item.filesMeta) && item.filesMeta.length
          ? item.filesMeta
          : (item.mediaPool?.length ? item.mediaPool : [ext === "mp3" ? (item.mp3Url || item.streamUrl) : (item.mp4Url || item.streamUrl)].filter(Boolean))
              .map((u, idx) => ({
                name: idx === 0 ? (item.fileName || `${item.title || "file"}.${ext}`) : `גרסה ${idx + 1}.${ext}`,
                size: idx === 0 ? (item.fileSize || 0) : 0,
                url: u
              }));

        dlSelectedUrl = fileList[0]?.url || "";
        dlSelectedName = fileList[0]?.name || "";

        $("dlOptTitle").innerText = ext === "mp3" ? "🎵 הורדת MP3 לפלאפון (תיקיית ש/)" : "⬇ הורדת MP4 לפלאפון (תיקיית ס/)";
        $("dlOptMeta").innerText = item.title || "מדיה";

        fileList.slice(0, 6).forEach((f, idx) => {
          const b = ce("button"); b.type = "button";
          b.className = "optPill" + (idx === 0 ? " on" : "");
          const shortName = f.name.split("/").pop().slice(0, 22);
          b.innerHTML = `<span>${shortName}</span><small>${fmtSize(f.size) || (idx === 0 ? "איכות מלאה מהירה" : "חלופה")}</small>`;
          b.onclick = () => {
            dlSelectedUrl = f.url;
            dlSelectedName = f.name;
            g.querySelectorAll(".optPill").forEach((x) => x.classList.remove("on"));
            b.classList.add("on");
          };
          g.appendChild(b);
        });

        $("dlOptMod").classList.add("open");
      }

      $("confirmDlBtn").onclick = () => {
        if (!dlCtx) return;
        $("dlOptMod").classList.remove("open");
        executePhoneDownload(dlCtx, dlExt, dlSelectedUrl, dlSelectedName);
      };

      async function executePhoneDownload(item, ext, chosenUrl = "", chosenName = "") {
        const folder = ext === "mp3" ? "ש" : "ס";
        const filename = cleanFileName(item.title, item.artist, ext, chosenName || item.fileName);
        const jobId = (item.id || filename) + "_" + ext;
        const job = { id: jobId, item, ext, chosenUrl, chosenName, folder, filename, percent: 5, status: "downloading", statusText: `מתחבר לשרת מהיר ← ${folder}/...` };
        downloadsMap.set(jobId, job);
        renderDownloadsList();
        T(`⬇ מוריד במהירות על ${ext.toUpperCase()} (${folder}/)`);

        try {
          if (item.blob && ((ext === "mp3" && item.kind === "song") || (ext === "mp4" && item.kind !== "song"))) {
            await stealthSaveBlobToDevice(item.blob, filename, folder);
            job.percent = 100; job.status = "done"; job.statusText = `✓ ירד 100% לפלאפון (${folder}/${filename})`;
            renderDownloadsList();
            return;
          }

          let urls = [chosenUrl, ...(item.mediaPool || []), item.mp4Url, item.mp3Url, item.streamUrl, item.altUrl].filter(Boolean);
          if (ext === "mp3" && item.mp3Url) urls = [chosenUrl || item.mp3Url, ...(item.mediaPool || [])].filter(Boolean);
          urls = [...new Set(urls)];

          if (window.AndroidBridge?.downloadDirectUrl && urls[0]) {
            window.AndroidBridge.downloadDirectUrl(urls[0], filename, folder);
            job.percent = 100; job.status = "done"; job.statusText = `✓ ירד 100% לתיקיית ${folder}/`;
            renderDownloadsList();
            return;
          }

          const bl = await reliableFetchBlob100(urls, ext === "mp3" ? "audio/mpeg" : "video/mp4", (pct, bytes, mbps) => {
            job.percent = pct;
            const mb = (bytes / (1024 * 1024)).toFixed(1);
            job.statusText = `${pct}% (${mb} MB${mbps ? ` • ${mbps} Mbps` : ""}) ← ${folder}/`;
            renderDownloadsList();
          });

          if (!bl) {
            if (urls[0]) {
              const a = ce("a");
              a.href = urls[0];
              a.download = filename;
              a.rel = "no-referrer";
              a.style.display = "none";
              document.body.appendChild(a);
              a.click();
              a.remove();
              job.percent = 100; job.status = "done"; job.statusText = `✓ הופעל בהורדה ישירה מהירה (${folder}/${filename})`;
              renderDownloadsList();
              T(`✅ הופעלה הורדה ישירה: ${filename}`);
              return;
            }
            throw new Error("הקובץ אינו זמין להורדה");
          }

          await saveToInAppFolder({ ...item, kind: ext === "mp3" ? "song" : "vid", blob: bl }, folder, true);
          await stealthSaveBlobToDevice(bl, filename, folder);

          job.percent = 100; job.status = "done"; job.statusText = `✓ הושלם 100%! (${filename})`;
          renderDownloadsList();
          T(`✅ ירד 100%: ${filename}`);
        } catch (err) {
          job.status = "error";
          job.statusText = err.message || "שגיאה בהורדה";
          renderDownloadsList();
        }
      }

      $("downloadsList").addEventListener("click", (e) => {
        const b = e.target.closest("[data-retry-dl]");
        if (b) { const j = downloadsMap.get(b.dataset.retryDl); if (j) executePhoneDownload(j.item, j.ext, j.chosenUrl, j.chosenName); }
      });
      $("clearDoneDlBtn").onclick = () => {
        for (const [k, j] of downloadsMap.entries()) if (j.status === "done") downloadsMap.delete(k);
        renderDownloadsList();
      };

      /* =========================================================
       * 12. LEAK-FREE FINGER-SCRUB HELPER
       * ========================================================= */
      function attachFingerScrub(trackEl, fillEl, thumbEl, getMediaDur, onSeekTo, onScrubPreview) {
        let dragging = false;
        const pctFromEvent = (e) => {
          const rect = trackEl.getBoundingClientRect();
          const clientX = e.touches ? e.touches[0].clientX : (e.changedTouches ? e.changedTouches[0].clientX : e.clientX);
          return max(0, min(1, (clientX - rect.left) / max(1, rect.width)));
        };
        const updateVisual = (p) => {
          fillEl.style.width = (p * 100) + "%";
          thumbEl.style.left = (p * 100) + "%";
        };
        const move = (e) => {
          if (!dragging) return;
          const p = pctFromEvent(e);
          updateVisual(p);
          const d = getMediaDur();
          if (d > 0) onScrubPreview?.(p * d, d);
          if (e.cancelable) e.preventDefault();
        };
        const end = (e) => {
          if (!dragging) return;
          dragging = false;
          window.removeEventListener("pointermove", move);
          window.removeEventListener("pointerup", end);
          window.removeEventListener("touchmove", move);
          window.removeEventListener("touchend", end);
          const p = pctFromEvent(e);
          const d = getMediaDur();
          if (d > 0) onSeekTo(p * d);
        };
        const start = (e) => {
          dragging = true;
          const p = pctFromEvent(e);
          updateVisual(p);
          const d = getMediaDur();
          if (d > 0) onScrubPreview?.(p * d, d);
          window.addEventListener("pointermove", move);
          window.addEventListener("pointerup", end);
          window.addEventListener("touchmove", move, { passive: false });
          window.addEventListener("touchend", end);
          if (e.cancelable) e.preventDefault();
        };
        trackEl.addEventListener("pointerdown", start);
        trackEl.addEventListener("touchstart", start, { passive: false });
        return () => dragging;
      }

      /* =========================================================
       * 13. SONG CARD
       * ========================================================= */
      function buildSongCard(tr, isInLib = false) {
        const card = ce("div"); card.className = "songCard";
        const dt = tr.dateText || (tr.pubTs ? fmtHebDate(tr.pubTs) : "");
        const dtHtml = dt ? `<span class="dateTag">📅 ${dt}</span>` : "";
        const topRow = ce("div"); topRow.className = "songTop";
        topRow.innerHTML = `
          ${tr.thumb || tr.art ? `<img class="songArt" referrerpolicy="no-referrer" src="${tr.thumb || tr.art}" onerror="this.style.display='none'"/>` : `<div class="songArt">🎵</div>`}
          <div class="songMeta">
            <div class="songTitle ell">${tr.title}</div>
            <div class="songArtist ell">${tr.artist || "אמן"}</div>
            <div class="songSrc"><span class="srcBadge">🎵 ${tr.src || (isInLib ? "תיקייה" : "שמע מלא")}</span>${dtHtml}</div>
          </div>`;

        const favBtn = ce("button"); favBtn.type = "button";
        favBtn.className = "fav-star-btn" + (isFavorited(tr) ? " on" : "");
        favBtn.title = "שמור במועדפים";
        favBtn.innerText = isFavorited(tr) ? "★" : "☆";
        favBtn.onclick = () => {
          const on = toggleFavorite(tr);
          favBtn.classList.toggle("on", on);
          favBtn.innerText = on ? "★" : "☆";
        };
        topRow.appendChild(favBtn);
        card.appendChild(topRow);

        const au = new Audio();
        au.preload = "none";
        au.autoplay = false;
        au.referrerPolicy = "no-referrer";

        const pool = [...new Set([...(tr.mediaPool || []), tr.mp3Url, tr.streamUrl, tr.altUrl].filter(Boolean))];
        let loaded = 0, playedOk = 0, fbStep = 0, blobTried = 0, blobUrl = "", playSession = 0, advancing = false;

        const ctrl = ce("div"); ctrl.className = "songCtrl";
        const btnsRow = ce("div"); btnsRow.className = "songBtnsRow";
        const mainGrp = ce("div"); mainGrp.className = "audioMainGroup";

        const back10 = ce("button"); back10.type = "button"; back10.className = "seek10Btn"; back10.innerHTML = "↺ 10-";
        const pb = ce("button"); pb.type = "button"; pb.className = "greyPlayBtn"; pb.innerText = "▶";
        const fwd10 = ce("button"); fwd10.type = "button"; fwd10.className = "seek10Btn"; fwd10.innerHTML = "10+ ↻";
        const tm = ce("span"); tm.className = "vtime"; tm.innerText = "0:00 / " + (tr.dur ? fmtTm(tr.dur) : "0:00");

        mainGrp.append(back10, pb, fwd10);
        btnsRow.append(mainGrp, tm);

        const scrubTrack = ce("div"); scrubTrack.className = "scrubTrack";
        const scrubBg = ce("div"); scrubBg.className = "scrubBg";
        const scrubFill = ce("div"); scrubFill.className = "scrubFill";
        const scrubThumb = ce("div"); scrubThumb.className = "scrubThumb";
        scrubBg.append(scrubFill, scrubThumb);
        scrubTrack.appendChild(scrubBg);
        ctrl.append(btnsRow, scrubTrack);

        const showSongSpinner = () => { pb.classList.remove("is-pause"); pb.innerHTML = `<span class="btn-spin-ring"></span>`; };
        const showSongPlay = () => { pb.classList.remove("is-pause"); pb.textContent = "▶"; };
        const showSongPause = () => { pb.classList.add("is-pause"); pb.textContent = "⏸"; };

        const playerCtrl = {
          rootEl: card,
          mediaEl: au,
          forceStop: () => {
            playSession++;
            advancing = false;
            try { au.pause(); } catch {}
            showSongPlay();
          }
        };
        activeControllers.add(playerCtrl);

        const isDragging = attachFingerScrub(
          scrubTrack, scrubFill, scrubThumb,
          () => (au.duration && isFinite(au.duration) ? au.duration : (tr.dur || 0)),
          (sec) => { if (au.duration && isFinite(au.duration)) au.currentTime = sec; },
          (sec, d) => { tm.innerText = `${fmtTm(sec)} / ${fmtTm(d)}`; }
        );

        const initAudioSrc = () => {
          if (loaded) return;
          loaded = 1;
          if (tr.blob) {
            if (!blobUrl) blobUrl = URL.createObjectURL(tr.blob);
            au.src = blobUrl;
          } else if (pool[0]) {
            au.src = pool[0];
          }
        };

        const tryNextMp3OrBlob = async (mySession) => {
          if (advancing || mySession !== playSession || tr.blob) return;
          advancing = true;
          showSongSpinner();
          while (fbStep + 1 < pool.length) {
            fbStep++;
            if (mySession !== playSession) { advancing = false; return; }
            au.src = pool[fbStep];
            try { await au.play(); if (mySession === playSession) { playedOk = 1; showSongPause(); } else au.pause(); advancing = false; return; } catch {}
          }
          if (!blobTried && pool.length) {
            blobTried = 1;
            const bl = await reliableFetchBlob100(pool, "audio/mpeg");
            if (bl && mySession === playSession) {
              tr.blob = bl; blobUrl = URL.createObjectURL(bl); au.src = blobUrl;
              try { await au.play(); playedOk = 1; showSongPause(); advancing = false; return; } catch {}
            }
          }
          advancing = false;
          if (mySession === playSession) {
            showSongPlay();
            T("⚠️ לא ניתן לטעון את השמע — נסה הורדה");
          }
        };

        pb.onclick = () => {
          if (au.paused) {
            stopAllOtherPlayers(playerCtrl);
            const mySession = ++playSession;
            showSongSpinner();
            initAudioSrc();
            if (!au.src) return tryNextMp3OrBlob(mySession);
            au.play().catch(() => tryNextMp3OrBlob(mySession));
          } else {
            playSession++;
            au.pause();
            showSongPlay();
          }
        };

        back10.onclick = () => { initAudioSrc(); au.currentTime = max(0, (au.currentTime || 0) - 10); };
        fwd10.onclick = () => {
          initAudioSrc();
          const d = (au.duration && isFinite(au.duration)) ? au.duration : (tr.dur || 99999);
          au.currentTime = min(d, (au.currentTime || 0) + 10);
        };

        au.onwaiting = () => { if (!au.paused) showSongSpinner(); };
        au.onplaying = () => { playedOk = 1; showSongPause(); };
        au.onpause = () => { showSongPlay(); };
        au.onended = () => { showSongPlay(); scrubFill.style.width = "0%"; scrubThumb.style.left = "0%"; };
        au.ontimeupdate = () => {
          if (isDragging()) return;
          if (au.duration && isFinite(au.duration)) {
            const p = max(0, min(100, (au.currentTime / au.duration) * 100));
            scrubFill.style.width = p + "%";
            scrubThumb.style.left = p + "%";
            tm.innerText = `${fmtTm(au.currentTime)} / ${fmtTm(au.duration)}`;
          }
        };
        au.onerror = () => { if (loaded && !tr.blob && !playedOk) tryNextMp3OrBlob(playSession); };

        const btns = ce("div"); btns.className = "card-btns";
        const dlBtn = ce("button"); dlBtn.type = "button"; dlBtn.className = "btn-primary"; dlBtn.innerText = "⬇ הורד MP3";
        dlBtn.onclick = () => openDownloadQualityModal(tr, "mp3");
        btns.appendChild(dlBtn);

        if (isInLib) {
          const delBtn = ce("button"); delBtn.type = "button"; delBtn.className = "btn-danger"; delBtn.innerText = "🗑 שמור / מחק";
          delBtn.onclick = () => askDeletePermission(tr.id, tr.title);
          btns.appendChild(delBtn);
        } else {
          const saveBtn = ce("button"); saveBtn.type = "button"; saveBtn.className = "btn-green"; saveBtn.innerText = "🔖 שמור בתיקייה";
          saveBtn.onclick = () => saveToInAppFolder({ ...tr, kind: "song" }, curFld === "all" || curFld === "favs" ? "ש" : curFld);
          btns.appendChild(saveBtn);
        }

        card.append(ctrl, btns);
        return card;
      }

      /* =========================================================
       * 14. PURE HTML5 VIDEO PLAYER
       * ========================================================= */
      function buildInteractiveVideoBox(item, containerEl, isSwipeSlide = false, fullscreenTarget = null, rootCardEl = null) {
        const v = ce("video");
        v.controls = false;
        v.playsInline = true;
        v.setAttribute("playsinline", "");
        v.preload = "none";
        v.autoplay = false;
        v.loop = isSwipeSlide;
        v.referrerPolicy = "no-referrer";
        if (item.thumb) v.poster = item.thumb;

        let blobUrl = item.blob ? URL.createObjectURL(item.blob) : "";
        const pool = [...new Set([
          blobUrl,
          ...(item.mediaPool || []),
          item.streamUrl,
          item.mp4Url,
          item.altUrl
        ].filter(Boolean))];

        const touchLayer = ce("div"); touchLayer.className = "vTouchLayer";
        const leftZone = ce("div"); leftZone.className = "vZone";
        const rightZone = ce("div"); rightZone.className = "vZone";
        const leftRipple = ce("div"); leftRipple.className = "seekRipple"; leftRipple.innerText = "⏪ -10 שנ'";
        const rightRipple = ce("div"); rightRipple.className = "seekRipple"; rightRipple.innerText = "+10 שנ' ⏩";
        leftZone.appendChild(leftRipple);
        rightZone.appendChild(rightRipple);
        touchLayer.append(leftZone, rightZone);

        const centerOv = ce("div"); centerOv.className = "vCenterOverlay";
        const playBtn = ce("button"); playBtn.type = "button"; playBtn.className = "vplay"; playBtn.innerText = "▶";
        centerOv.appendChild(playBtn);

        const hudBar = ce("div"); hudBar.className = "vHudBar";
        const vScrubTrack = ce("div"); vScrubTrack.className = "scrubTrack";
        const vScrubBg = ce("div"); vScrubBg.className = "scrubBg";
        const vScrubFill = ce("div"); vScrubFill.className = "scrubFill";
        const vScrubThumb = ce("div"); vScrubThumb.className = "scrubThumb";
        vScrubBg.append(vScrubFill, vScrubThumb);
        vScrubTrack.appendChild(vScrubBg);

        const hudControls = ce("div"); hudControls.className = "vHudControls";
        const hudLeft = ce("div"); hudLeft.className = "vHudGroup";
        const vBack10 = ce("button"); vBack10.type = "button"; vBack10.className = "vHudBtn"; vBack10.innerText = "-10";
        const vFwd10 = ce("button"); vFwd10.type = "button"; vFwd10.className = "vHudBtn"; vFwd10.innerText = "+10";
        const hudTime = ce("span"); hudTime.className = "vHudTime"; hudTime.innerText = "0:00 / " + (item.dur ? fmtTm(item.dur) : "0:00");
        hudLeft.append(vBack10, vFwd10, hudTime);

        const fsBtn = ce("button"); fsBtn.type = "button"; fsBtn.className = "vHudBtn"; fsBtn.innerText = "⛶ מסך מלא";
        hudControls.append(hudLeft, fsBtn);
        hudBar.append(vScrubTrack, hudControls);

        const spinOv = ce("div"); spinOv.className = "vspin"; spinOv.innerHTML = `<div class="spin-ring"></div>`;
        if (item.durText && !isSwipeSlide) { const tg = ce("div"); tg.className = "vtag"; tg.innerText = item.durText; containerEl.appendChild(tg); }

        let loaded = 0, playedOk = 0, fbStep = 0, blobTried = 0, playSession = 0, wantPlay = false, advancing = false;
        let autoHideTimer = null, stallWatchdog = null;

        const setPlayStateUI = () => { playBtn.innerText = "▶"; playBtn.classList.remove("is-pause"); };
        const setPauseStateUI = () => { playBtn.innerText = "⏸"; playBtn.classList.add("is-pause"); };
        const showOverlay = () => {
          clearTimeout(autoHideTimer);
          centerOv.classList.remove("hidden");
          hudBar.classList.remove("hidden");
        };
        const hideOverlay = () => {
          clearTimeout(autoHideTimer);
          centerOv.classList.add("hidden");
          hudBar.classList.add("hidden");
        };

        const playerCtrl = {
          rootEl: rootCardEl || containerEl,
          mediaEl: v,
          prewarm: () => {
            if (!loaded && pool[0]) {
              loaded = 1;
              v.preload = "auto";
              v.src = pool[0];
            }
          },
          forceStop: () => {
            playSession++;
            wantPlay = false;
            advancing = false;
            clearTimeout(stallWatchdog);
            try { v.pause(); } catch {}
            spinOv.classList.remove("on");
            setPlayStateUI();
            showOverlay();
          }
        };
        activeControllers.add(playerCtrl);

        const tryNextMp4File = async (mySession) => {
          if (advancing || mySession !== playSession) return false;
          advancing = true;
          clearTimeout(stallWatchdog);
          while (fbStep + 1 < pool.length) {
            fbStep++;
            if (pool[fbStep] && pool[fbStep] !== v.src) {
              v.src = pool[fbStep];
              if (wantPlay) {
                try {
                  await v.play();
                  if (mySession === playSession) { setPauseStateUI(); spinOv.classList.remove("on"); hideOverlay(); }
                  advancing = false;
                  return true;
                } catch {}
              } else {
                advancing = false;
                return true;
              }
            }
          }
          if (!blobTried && pool.length && wantPlay) {
            blobTried = 1;
            const bl = await reliableFetchBlob100(pool, "video/mp4");
            if (bl && mySession === playSession) {
              item.blob = bl;
              blobUrl = URL.createObjectURL(bl);
              v.src = blobUrl;
              try {
                await v.play();
                setPauseStateUI(); spinOv.classList.remove("on"); hideOverlay();
                advancing = false;
                return true;
              } catch {}
            }
          }
          advancing = false;
          return false;
        };

        const startFastPlay = () => {
          stopAllOtherPlayers(playerCtrl);
          const mySession = ++playSession;
          wantPlay = true;
          hideOverlay();
          spinOv.classList.add("on");
          v.preload = "auto";

          if (!loaded) {
            loaded = 1;
            if (pool[0]) v.src = pool[0];
          }

          if (!v.src) {
            wantPlay = false;
            spinOv.classList.remove("on");
            setPlayStateUI();
            showOverlay();
            T("⚠️ לא נמצא מקור תקין לסרטון זה");
            return;
          }

          clearTimeout(stallWatchdog);
          stallWatchdog = setTimeout(() => {
            if (mySession === playSession && wantPlay && !playedOk && v.readyState < 3) {
              tryNextMp4File(mySession);
            }
          }, 5500);

          v.play().then(() => {
            clearTimeout(stallWatchdog);
            if (mySession === playSession) {
              setPauseStateUI();
              spinOv.classList.remove("on");
              hideOverlay();
            } else {
              v.pause();
            }
          }).catch(async () => {
            clearTimeout(stallWatchdog);
            if (mySession !== playSession) return;
            const ok = await tryNextMp4File(mySession);
            if (!ok && mySession === playSession) {
              wantPlay = false;
              spinOv.classList.remove("on");
              setPlayStateUI();
              showOverlay();
              T("⚠️ הסרטון אינו זמין לצפייה — נסה להוריד");
            }
          });
        };

        const togglePlay = () => {
          if (v.paused) startFastPlay();
          else {
            playSession++;
            wantPlay = false;
            clearTimeout(stallWatchdog);
            v.pause();
            setPlayStateUI();
            showOverlay();
          }
        };

        playBtn.onclick = (e) => { e.stopPropagation(); togglePlay(); };

        let lastTapTime = 0, lastTapSide = "", singleTapTimer = null;
        const flashRipple = (el) => {
          el.classList.add("show");
          clearTimeout(el._rt);
          el._rt = setTimeout(() => el.classList.remove("show"), 550);
        };
        const handleZoneTap = (side) => {
          if (v.paused) {
            startFastPlay();
            return;
          }
          const now = Date.now();
          if (now - lastTapTime < 320 && lastTapSide === side) {
            clearTimeout(singleTapTimer);
            lastTapTime = 0;
            const delta = side === "right" ? 10 : -10;
            const d = (v.duration && isFinite(v.duration)) ? v.duration : (item.dur || 99999);
            v.currentTime = max(0, min(d, (v.currentTime || 0) + delta));
            flashRipple(side === "right" ? rightRipple : leftRipple);
            return;
          }
          lastTapTime = now;
          lastTapSide = side;
          clearTimeout(singleTapTimer);
          singleTapTimer = setTimeout(() => {
            if (centerOv.classList.contains("hidden")) {
              setPauseStateUI();
              showOverlay();
              autoHideTimer = setTimeout(() => { if (!v.paused) hideOverlay(); }, 2500);
            } else {
              hideOverlay();
            }
          }, 220);
        };

        leftZone.addEventListener("click", () => handleZoneTap("left"));
        rightZone.addEventListener("click", () => handleZoneTap("right"));

        vBack10.onclick = (e) => { e.stopPropagation(); v.currentTime = max(0, (v.currentTime || 0) - 10); flashRipple(leftRipple); };
        vFwd10.onclick = (e) => {
          e.stopPropagation();
          const d = (v.duration && isFinite(v.duration)) ? v.duration : (item.dur || 99999);
          v.currentTime = min(d, (v.currentTime || 0) + 10);
          flashRipple(rightRipple);
        };

        const fsBox = fullscreenTarget || containerEl;
        fsBtn.onclick = (e) => {
          e.stopPropagation();
          if (isSwipeSlide && fullscreenTarget) {
            if (document.fullscreenElement || document.webkitFullscreenElement) {
              (document.exitFullscreen || document.webkitExitFullscreen)?.call(document);
              fullscreenTarget.classList.remove("immersive-full");
            } else if (fullscreenTarget.classList.contains("immersive-full")) {
              fullscreenTarget.classList.remove("immersive-full");
            } else if (fsBox.requestFullscreen) {
              fsBox.requestFullscreen().catch(() => fullscreenTarget.classList.add("immersive-full"));
            } else {
              fullscreenTarget.classList.add("immersive-full");
            }
            return;
          }
          if (document.fullscreenElement || document.webkitFullscreenElement) {
            (document.exitFullscreen || document.webkitExitFullscreen)?.call(document);
          } else if (fsBox.requestFullscreen) {
            fsBox.requestFullscreen().catch(() => { if (v.webkitEnterFullscreen) v.webkitEnterFullscreen(); });
          } else if (fsBox.webkitRequestFullscreen) {
            fsBox.webkitRequestFullscreen();
          } else if (v.webkitEnterFullscreen) {
            v.webkitEnterFullscreen();
          }
        };

        const isVDragging = attachFingerScrub(
          vScrubTrack, vScrubFill, vScrubThumb,
          () => (v.duration && isFinite(v.duration) ? v.duration : (item.dur || 0)),
          (sec) => { if (v.duration && isFinite(v.duration)) v.currentTime = sec; },
          (sec, d) => { hudTime.innerText = `${fmtTm(sec)} / ${fmtTm(d)}`; }
        );

        v.onplay = () => { stopAllOtherPlayers(playerCtrl); setPauseStateUI(); hideOverlay(); if (v.readyState < 3) spinOv.classList.add("on"); };
        v.onwaiting = () => { if (!v.paused) spinOv.classList.add("on"); };
        v.oncanplay = () => { clearTimeout(stallWatchdog); spinOv.classList.remove("on"); };
        v.onplaying = () => { playedOk = 1; clearTimeout(stallWatchdog); spinOv.classList.remove("on"); setPauseStateUI(); hideOverlay(); };
        v.onpause = () => { clearTimeout(stallWatchdog); spinOv.classList.remove("on"); setPlayStateUI(); showOverlay(); };
        v.onended = () => { wantPlay = false; clearTimeout(stallWatchdog); spinOv.classList.remove("on"); setPlayStateUI(); showOverlay(); };
        v.ontimeupdate = () => {
          if (isVDragging()) return;
          if (v.duration && isFinite(v.duration)) {
            const p = max(0, min(100, (v.currentTime / v.duration) * 100));
            vScrubFill.style.width = p + "%";
            vScrubThumb.style.left = p + "%";
            hudTime.innerText = `${fmtTm(v.currentTime)} / ${fmtTm(v.duration)}`;
          }
        };

        v.onerror = async () => {
          if (!loaded || playedOk) { spinOv.classList.remove("on"); return; }
          const recovered = await tryNextMp4File(playSession);
          if (!recovered && wantPlay) {
            wantPlay = false;
            spinOv.classList.remove("on");
            setPlayStateUI();
            showOverlay();
            T("⚠️ הסרטון אינו זמין לצפייה — נסה להוריד");
          }
        };

        containerEl.append(v, touchLayer, centerOv, hudBar, spinOv);
        return { v, startFastPlay, forceStop: playerCtrl.forceStop, prewarm: playerCtrl.prewarm };
      }

      function buildVidCard(item, isInLib = false) {
        const card = ce("div"); card.className = "vidCard";
        const dt = item.dateText || (item.pubTs ? fmtHebDate(item.pubTs) : "");
        const dtHtml = dt ? `<span class="dateTag">📅 ${dt}</span>` : "";

        const topRow = ce("div"); topRow.className = "vidTop";
        topRow.innerHTML = `
          ${item.thumb ? `<img class="songArt" referrerpolicy="no-referrer" src="${item.thumb}" onerror="this.style.display='none'"/>` : `<div class="songArt">🎬</div>`}
          <div class="songMeta">
            <div class="songTitle ell">${item.title || "סרטון"}</div>
            <div class="songArtist ell">${item.artist || item.source || "מדיה"}</div>
            <div class="songSrc"><span class="srcBadge">🎬 ${item.src || (isInLib ? "תיקייה" : "MP4 מלא")}</span>${dtHtml}</div>
          </div>`;

        const favBtn = ce("button"); favBtn.type = "button";
        favBtn.className = "fav-star-btn" + (isFavorited(item) ? " on" : "");
        favBtn.title = "שמור במועדפים";
        favBtn.innerText = isFavorited(item) ? "★" : "☆";
        favBtn.onclick = () => {
          const on = toggleFavorite(item);
          favBtn.classList.toggle("on", on);
          favBtn.innerText = on ? "★" : "☆";
        };
        topRow.appendChild(favBtn);
        card.appendChild(topRow);

        const w = ce("div"); w.className = "vwrap";
        buildInteractiveVideoBox(item, w, false, w, card);

        const btns = ce("div"); btns.className = "card-btns";
        const dlBtn = ce("button"); dlBtn.type = "button"; dlBtn.className = "btn-primary"; dlBtn.innerText = "⬇ הורד MP4";
        dlBtn.onclick = () => openDownloadQualityModal(item, "mp4");
        btns.appendChild(dlBtn);

        if (item.mp3Url) {
          const mp3Btn = ce("button"); mp3Btn.type = "button"; mp3Btn.className = "btn-dark"; mp3Btn.innerText = "🎵 הורד MP3";
          mp3Btn.onclick = () => openDownloadQualityModal(item, "mp3");
          btns.appendChild(mp3Btn);
        }

        if (isInLib) {
          const delBtn = ce("button"); delBtn.type = "button"; delBtn.className = "btn-danger"; delBtn.innerText = "🗑 שמור / מחק";
          delBtn.onclick = () => askDeletePermission(item.id, item.title);
          btns.appendChild(delBtn);
        } else {
          const saveBtn = ce("button"); saveBtn.type = "button"; saveBtn.className = "btn-green"; saveBtn.innerText = "🔖 שמור בתיקייה";
          saveBtn.onclick = () => saveToInAppFolder({ ...item, kind: "vid" }, curFld === "all" || curFld === "favs" ? "ס" : curFld);
          btns.appendChild(saveBtn);
        }

        card.append(w, btns);
        return card;
      }

      /* =========================================================
       * 15. FULL-SCREEN TIKTOK SWIPE REEL (TikTok Only, Infinite Swipe)
       * ========================================================= */
      let swipeObserver = null, swipeUserStarted = false, swipeLoadingMore = false, swipeHasMore = true;

      async function triggerSwipeLoadMore() {
        if (swipeLoadingMore || !swipeHasMore || curKind !== "shortclip" || !searchSt.q) return;
        swipeLoadingMore = true;
        const shell = $("swipeReelShell");
        let loaderEl = $("swipeLoaderSlide");
        if (shell && !loaderEl) {
          loaderEl = ce("div");
          loaderEl.id = "swipeLoaderSlide";
          loaderEl.className = "swipe-loader-slide";
          loaderEl.innerHTML = `<span class="spin-ring" style="width:24px;height:24px;border-width:3px;"></span><span>טוען עוד סרטונים...</span>`;
          shell.appendChild(loaderEl);
        }
        try {
          searchSt.page++;
          const qVariants = buildQueryVariants(searchSt.q);
          const clips = await searchTikTokOnly(qVariants, (searchSt.page - 1) * 20, activeSearchAbort?.signal);
          const fresh = clips.filter((it) => {
            const k = it.streamUrl || it.id;
            if (!k || searchSt.seen.has(k)) return false;
            searchSt.seen.add(k);
            return true;
          });
          $("swipeLoaderSlide")?.remove();
          if (!fresh.length) {
            swipeHasMore = false;
          } else {
            searchSt.items.push(...fresh);
            renderSwipeClipReel(fresh, true);
            $("statusLbl").innerText = `✅ ${searchSt.items.length} סרטונים • החלק למעלה ולמטה לעוד`;
          }
        } catch {
          $("swipeLoaderSlide")?.remove();
        } finally {
          swipeLoadingMore = false;
        }
      }

      function renderSwipeClipReel(items, append = false) {
        const box = $("resultsBox");
        let shell = $("swipeReelShell");
        if (!append || !shell) {
          box.innerHTML = "";
          shell = ce("div");
          shell.id = "swipeReelShell";
          shell.className = "swipe-reel-shell";
          box.appendChild(shell);
          swipeUserStarted = false;
          swipeHasMore = true;
          if (swipeObserver) swipeObserver.disconnect();

          swipeObserver = new IntersectionObserver((entries) => {
            entries.forEach((entry) => {
              const slide = entry.target;
              const ctrl = slide._vidCtrl;
              if (!ctrl) return;
              if (entry.isIntersecting && entry.intersectionRatio >= 0.65) {
                if (swipeUserStarted) ctrl.startFastPlay();
                const nextSlide = slide.nextElementSibling;
                if (nextSlide && nextSlide._vidCtrl) nextSlide._vidCtrl.prewarm();
                const slides = [...shell.querySelectorAll(".swipe-slide")];
                const idx = slides.indexOf(slide);
                if (idx >= slides.length - 2) triggerSwipeLoadMore();
              } else {
                ctrl.forceStop();
              }
            });
          }, { root: shell, threshold: [0.65] });
        }

        const startIdx = shell.querySelectorAll(".swipe-slide").length;
        items.forEach((item, offset) => {
          const slide = ce("div"); slide.className = "swipe-slide";
          const vidCtrl = buildInteractiveVideoBox(item, slide, true, shell, slide);
          slide._vidCtrl = vidCtrl;
          vidCtrl.v.addEventListener("play", () => { swipeUserStarted = true; }, { once: true });

          const badge = ce("div"); badge.className = "swipe-count-pill";
          badge.innerText = `${startIdx + offset + 1} • החלק באצבע ↑↓`;

          const meta = ce("div"); meta.className = "swipe-meta-bar";
          meta.innerHTML = `
            <div class="ell" style="font-size:14.5px;font-weight:900;">${item.title}</div>
            <div style="font-size:11.5px;opacity:0.88;">${item.artist || ""} ${item.pubTs ? "• " + fmtHebDate(item.pubTs) : ""}</div>`;

          const side = ce("div"); side.className = "swipe-side-actions";
          const bMp4 = ce("button"); bMp4.type = "button"; bMp4.className = "swipe-act-btn";
          bMp4.innerHTML = `⬇<span>MP4</span>`;
          bMp4.onclick = (e) => { e.stopPropagation(); openDownloadQualityModal(item, "mp4"); };

          const bMp3 = ce("button"); bMp3.type = "button"; bMp3.className = "swipe-act-btn";
          bMp3.innerHTML = `🎵<span>MP3</span>`;
          bMp3.onclick = (e) => { e.stopPropagation(); openDownloadQualityModal(item, "mp3"); };

          const bSave = ce("button"); bSave.type = "button"; bSave.className = "swipe-act-btn";
          bSave.innerHTML = `🔖<span>שמור</span>`;
          bSave.onclick = (e) => { e.stopPropagation(); saveToInAppFolder({ ...item, kind: "vid" }, "ס"); };

          const bFs = ce("button"); bFs.type = "button"; bFs.className = "swipe-act-btn";
          bFs.innerHTML = `⛶<span>מסך מלא</span>`;
          bFs.onclick = (e) => {
            e.stopPropagation();
            if (document.fullscreenElement || document.webkitFullscreenElement) {
              (document.exitFullscreen || document.webkitExitFullscreen)?.call(document);
              shell.classList.remove("immersive-full");
            } else if (shell.classList.contains("immersive-full")) {
              shell.classList.remove("immersive-full");
            } else if (shell.requestFullscreen) {
              shell.requestFullscreen().catch(() => shell.classList.add("immersive-full"));
            } else {
              shell.classList.add("immersive-full");
            }
          };

          side.append(bMp4, bMp3, bSave, bFs);
          slide.append(badge, meta, side);
          shell.appendChild(slide);
          swipeObserver.observe(slide);
          if (startIdx + offset === 0) vidCtrl.prewarm();
        });
      }

      /* =========================================================
       * 16. HISTORY STACK (Back arrow returns to previous state; asks Yes/No before Exit)
       * ========================================================= */
      let curTab = "search", curKind = "vid", searchSeq = 0;
      let activeSearchAbort = null;
      let searchDebounceTimer = null;
      let searchSt = { q: "", page: 1, seen: new Set(), items: [] };

      const navStack = [{ tab: "search", kind: "vid", q: "", timeIdx: 0 }];
      function pushHistoryStateSnapshot() {
        const snap = { tab: curTab, kind: curKind, q: searchIn?.value?.trim() || "", timeIdx: curTimeStepIdx };
        const top = navStack[navStack.length - 1];
        if (top && top.tab === snap.tab && top.kind === snap.kind && top.q === snap.q && top.timeIdx === snap.timeIdx) return;
        navStack.push(snap);
        try { window.history.pushState({ idx: navStack.length - 1 }, ""); } catch {}
      }
      try {
        window.history.replaceState({ guard: true, idx: 0 }, "");
        window.history.pushState({ guard: true, idx: 0 }, "");
      } catch {}

      function syncModeButtons(kind) {
        document.querySelectorAll(".mode-chip").forEach((x) => x.classList.toggle("active", x.dataset.kind === kind));
        if (kind === "shortclip") $("moreBtn").style.display = "none";
        renderSrvGrid();
        autoSyncServers();
      }

      function applyViewTab(tab, scrollTop = true) {
        curTab = tab;
        stopAllOtherPlayers(null);
        document.querySelectorAll(".tab-view").forEach((v) => v.classList.remove("active"));
        $(`view${tab[0].toUpperCase() + tab.slice(1)}`).classList.add("active");
        $("topDlBtn").classList.toggle("active-tab", tab === "downloads");
        $("topLibBtn").classList.toggle("active-tab", tab === "library");
        const showSearchHdr = tab === "search";
        $("searchSection").style.display = showSearchHdr ? "block" : "none";
        document.querySelector(".mode-row").style.display = showSearchHdr ? "grid" : "none";
        $("timeSliderCard").style.display = showSearchHdr ? "block" : "none";
        if (scrollTop) window.scrollTo({ top: 0, behavior: "smooth" });
      }

      function switchTab(tab, push = true, scrollTop = true) {
        applyViewTab(tab, scrollTop);
        if (push) pushHistoryStateSnapshot();
      }

      function restoreSnapshot(snap) {
        if (!snap) return;
        stopAllOtherPlayers(null);
        curKind = snap.kind || "vid";
        syncModeButtons(curKind);
        setTimeStep(snap.timeIdx || 0, false);
        searchIn.value = snap.q || "";
        applyViewTab(snap.tab || "search", true);
        if (snap.tab === "search") {
          if (snap.q) {
            runExactSearch(snap.q, false, false);
          } else {
            $("resultsBox").innerHTML = "";
            $("moreBtn").style.display = "none";
            $("statusLbl").innerText = curKind === "shortclip" ? "הקלד מילת חיפוש למעלה ולחץ חפש" : "";
          }
        }
      }

      window.addEventListener("popstate", () => {
        for (const id of ["srvMod", "permMod", "dlOptMod"]) {
          if ($(id).classList.contains("open")) {
            $(id).classList.remove("open");
            try { window.history.pushState({ idx: navStack.length - 1 }, ""); } catch {}
            return;
          }
        }
        const shell = $("swipeReelShell");
        if (shell?.classList.contains("immersive-full")) {
          shell.classList.remove("immersive-full");
          try { window.history.pushState({ idx: navStack.length - 1 }, ""); } catch {}
          return;
        }
        if ($("acDrop").classList.contains("open")) {
          $("acDrop").classList.remove("open");
          try { window.history.pushState({ idx: navStack.length - 1 }, ""); } catch {}
          return;
        }
        if ($("exitMod").classList.contains("open")) {
          $("exitMod").classList.remove("open");
          try { window.history.pushState({ idx: 0 }, ""); } catch {}
          return;
        }
        if (navStack.length > 1) {
          navStack.pop();
          restoreSnapshot(navStack[navStack.length - 1]);
          return;
        }
        stopAllOtherPlayers(null);
        $("exitMod").classList.add("open");
        try { window.history.pushState({ idx: 0 }, ""); } catch {}
      });

      $("cancelExitBtn").onclick = () => $("ex
