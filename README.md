# ashutoshrana.github1
SMART CITY APP
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nagarik — Smart City App</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,300&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet">
<style>
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg: #0B0F1A;
    --surface: #141825;
    --surface2: #1C2235;
    --border: rgba(255,255,255,0.07);
    --border2: rgba(255,255,255,0.12);
    --text: #F0F2F8;
    --muted: #7A8099;
    --accent: #3EE6A8;
    --accent2: #5B8DFF;
    --accent3: #FF6B6B;
    --accent4: #FFB347;
    --mono: 'Space Mono', monospace;
    --sans: 'DM Sans', sans-serif;
  }

  body {
    background: #1a1a2e;
    font-family: var(--sans);
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    padding: 24px;
    overflow-x: hidden;
  }

  /* Phone shell */
  .phone {
    width: 375px;
    height: 812px;
    background: var(--bg);
    border-radius: 44px;
    border: 1.5px solid rgba(255,255,255,0.12);
    box-shadow: 0 0 0 8px #0d0d1a, 0 40px 80px rgba(0,0,0,0.7), inset 0 1px 0 rgba(255,255,255,0.08);
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
  }

  /* Status bar */
  .status-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 14px 24px 0;
    font-family: var(--mono);
    font-size: 11px;
    color: var(--muted);
    flex-shrink: 0;
  }
  .status-bar .time { color: var(--text); font-weight: 700; }
  .status-icons { display: flex; gap: 6px; align-items: center; }

  /* Screen container */
  .screens { flex: 1; overflow: hidden; position: relative; }
  .screen {
    position: absolute; inset: 0;
    overflow-y: auto; overflow-x: hidden;
    opacity: 0; transform: translateX(24px);
    transition: opacity 0.3s ease, transform 0.3s ease;
    pointer-events: none;
    scrollbar-width: none;
  }
  .screen::-webkit-scrollbar { display: none; }
  .screen.active {
    opacity: 1; transform: translateX(0);
    pointer-events: all;
  }
  .screen.exit { opacity: 0; transform: translateX(-24px); }

  /* Bottom nav */
  .bottom-nav {
    display: flex;
    padding: 12px 0 20px;
    border-top: 1px solid var(--border);
    background: var(--bg);
    flex-shrink: 0;
  }
  .nav-item {
    flex: 1; display: flex; flex-direction: column;
    align-items: center; gap: 4px;
    cursor: pointer; padding: 4px 0;
    transition: opacity 0.2s;
  }
  .nav-item:active { opacity: 0.6; transform: scale(0.95); }
  .nav-icon { font-size: 20px; transition: transform 0.2s; }
  .nav-item.active .nav-icon { transform: scale(1.15); }
  .nav-label { font-size: 10px; font-family: var(--mono); color: var(--muted); transition: color 0.2s; }
  .nav-item.active .nav-label { color: var(--accent); }

  /* ── HOME SCREEN ── */
  #home { padding: 0 0 16px; }

  .home-header {
    padding: 16px 20px 20px;
    background: linear-gradient(180deg, rgba(62,230,168,0.06) 0%, transparent 100%);
  }
  .greeting-row { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 4px; }
  .greeting { font-size: 13px; color: var(--muted); font-family: var(--mono); }
  .user-name { font-size: 22px; font-weight: 600; color: var(--text); line-height: 1.2; }
  .avatar {
    width: 40px; height: 40px; border-radius: 50%;
    background: linear-gradient(135deg, var(--accent2), var(--accent));
    display: flex; align-items: center; justify-content: center;
    font-weight: 700; font-size: 14px; color: #fff;
    flex-shrink: 0;
  }

  .city-chip {
    display: inline-flex; align-items: center; gap: 6px;
    background: var(--surface); border: 1px solid var(--border2);
    border-radius: 20px; padding: 5px 12px;
    font-family: var(--mono); font-size: 11px; color: var(--muted);
    margin-top: 10px;
  }
  .city-dot { width: 6px; height: 6px; border-radius: 50%; background: var(--accent); animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:0.4} }

  /* Alert banner */
  .alert-banner {
    margin: 0 16px 16px;
    background: rgba(255,179,71,0.08);
    border: 1px solid rgba(255,179,71,0.2);
    border-radius: 14px;
    padding: 12px 14px;
    display: flex; gap: 10px; align-items: flex-start;
  }
  .alert-icon { font-size: 18px; flex-shrink: 0; margin-top: 1px; }
  .alert-title { font-size: 13px; font-weight: 600; color: #FFB347; margin-bottom: 2px; }
  .alert-body { font-size: 12px; color: var(--muted); line-height: 1.5; }

  /* Quick stats */
  .stats-row {
    display: grid; grid-template-columns: 1fr 1fr 1fr;
    gap: 8px; margin: 0 16px 20px;
  }
  .stat-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 14px; padding: 12px 10px; text-align: center;
  }
  .stat-val { font-family: var(--mono); font-size: 18px; font-weight: 700; }
  .stat-val.green { color: var(--accent); }
  .stat-val.red { color: var(--accent3); }
  .stat-val.amber { color: var(--accent4); }
  .stat-label { font-size: 10px; color: var(--muted); margin-top: 2px; line-height: 1.3; }

  /* Section heading */
  .section-head {
    display: flex; justify-content: space-between; align-items: center;
    padding: 0 20px; margin-bottom: 12px;
  }
  .section-title { font-size: 13px; font-weight: 600; color: var(--text); font-family: var(--mono); text-transform: uppercase; letter-spacing: 0.08em; }
  .section-link { font-size: 11px; color: var(--accent); font-family: var(--mono); cursor: pointer; }

  /* Services grid */
  .services-grid {
    display: grid; grid-template-columns: repeat(4, 1fr);
    gap: 10px; padding: 0 16px; margin-bottom: 20px;
  }
  .service-tile {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 14px 6px 10px;
    display: flex; flex-direction: column;
    align-items: center; gap: 6px;
    cursor: pointer; transition: all 0.2s; text-decoration: none;
  }
  .service-tile:active { transform: scale(0.94); background: var(--surface2); }
  .tile-icon { font-size: 22px; }
  .tile-name { font-size: 10px; font-family: var(--mono); color: var(--muted); text-align: center; line-height: 1.3; }

  /* Recent activity */
  .activity-list { padding: 0 16px; display: flex; flex-direction: column; gap: 8px; }
  .activity-item {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 14px; padding: 12px 14px;
    display: flex; align-items: center; gap: 12px;
    cursor: pointer; transition: background 0.2s;
  }
  .activity-item:active { background: var(--surface2); }
  .activity-icon-wrap {
    width: 38px; height: 38px; border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px; flex-shrink: 0;
  }
  .activity-info { flex: 1; }
  .activity-title { font-size: 13px; font-weight: 500; color: var(--text); margin-bottom: 2px; }
  .activity-sub { font-size: 11px; color: var(--muted); }
  .activity-status { font-family: var(--mono); font-size: 10px; padding: 3px 8px; border-radius: 6px; }
  .status-done { background: rgba(62,230,168,0.1); color: var(--accent); }
  .status-pending { background: rgba(255,179,71,0.1); color: var(--accent4); }
  .status-issue { background: rgba(255,107,107,0.1); color: var(--accent3); }

  /* ── TRANSIT SCREEN ── */
  #transit { padding: 0 0 16px; }

  .screen-header {
    padding: 16px 20px 16px;
    display: flex; align-items: center; gap: 12px;
  }
  .back-btn {
    width: 34px; height: 34px; border-radius: 10px;
    background: var(--surface); border: 1px solid var(--border);
    display: flex; align-items: center; justify-content: center;
    cursor: pointer; font-size: 16px; flex-shrink: 0;
  }
  .screen-title { font-size: 20px; font-weight: 600; color: var(--text); }

  /* Map placeholder */
  .map-box {
    margin: 0 16px 16px;
    height: 180px; border-radius: 18px;
    background: var(--surface);
    border: 1px solid var(--border);
    overflow: hidden; position: relative;
  }
  .map-grid {
    position: absolute; inset: 0;
    background-image:
      linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
    background-size: 24px 24px;
  }
  .map-road-h {
    position: absolute; left: 0; right: 0;
    background: rgba(255,255,255,0.06); border-radius: 2px;
  }
  .map-road-v {
    position: absolute; top: 0; bottom: 0;
    background: rgba(255,255,255,0.06); border-radius: 2px;
  }
  .map-label {
    position: absolute; font-family: var(--mono); font-size: 9px;
    color: var(--muted); background: var(--surface); padding: 2px 5px;
    border-radius: 4px; border: 1px solid var(--border);
  }
  .bus-dot {
    position: absolute; width: 12px; height: 12px;
    background: var(--accent); border-radius: 50%;
    border: 2px solid var(--bg);
    animation: moveBus 4s ease-in-out infinite;
  }
  .bus-dot2 {
    position: absolute; width: 10px; height: 10px;
    background: var(--accent2); border-radius: 50%;
    border: 2px solid var(--bg);
    animation: moveBus2 5s ease-in-out infinite;
  }
  @keyframes moveBus {
    0%{left:40px;top:60px} 33%{left:120px;top:60px} 66%{left:200px;top:90px} 100%{left:40px;top:60px}
  }
  @keyframes moveBus2 {
    0%{left:180px;top:110px} 50%{left:80px;top:120px} 100%{left:180px;top:110px}
  }
  .map-you {
    position: absolute; left: 50%; top: 50%;
    transform: translate(-50%,-50%);
    width: 16px; height: 16px;
    background: #5B8DFF; border-radius: 50%;
    border: 3px solid var(--bg);
    box-shadow: 0 0 0 6px rgba(91,141,255,0.15);
  }
  .map-badge {
    position: absolute; bottom: 10px; right: 10px;
    background: var(--surface2); border: 1px solid var(--border2);
    border-radius: 10px; padding: 5px 10px;
    font-family: var(--mono); font-size: 10px; color: var(--accent);
  }

  /* Route tabs */
  .route-tabs {
    display: flex; gap: 8px; padding: 0 16px; margin-bottom: 14px;
    overflow-x: auto; scrollbar-width: none;
  }
  .route-tabs::-webkit-scrollbar { display: none; }
  .route-tab {
    padding: 7px 14px; border-radius: 20px;
    font-family: var(--mono); font-size: 11px; white-space: nowrap;
    cursor: pointer; transition: all 0.2s; border: 1px solid var(--border);
    color: var(--muted); background: transparent;
  }
  .route-tab.active { background: var(--accent); color: #0B0F1A; border-color: var(--accent); font-weight: 700; }

  /* Bus cards */
  .bus-cards { padding: 0 16px; display: flex; flex-direction: column; gap: 8px; }
  .bus-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 14px;
    display: flex; align-items: center; gap: 12px;
    cursor: pointer; transition: background 0.2s;
  }
  .bus-card:active { background: var(--surface2); }
  .bus-num {
    width: 46px; height: 46px; border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-family: var(--mono); font-weight: 700; font-size: 14px;
    flex-shrink: 0;
  }
  .bus-info { flex: 1; }
  .bus-name { font-size: 13px; font-weight: 500; color: var(--text); margin-bottom: 3px; }
  .bus-route { font-size: 11px; color: var(--muted); }
  .bus-eta {
    text-align: right;
  }
  .eta-val { font-family: var(--mono); font-size: 18px; font-weight: 700; }
  .eta-unit { font-family: var(--mono); font-size: 10px; color: var(--muted); }
  .eta-stops { font-size: 10px; color: var(--muted); margin-top: 2px; }

  /* ── GRIEVANCE SCREEN ── */
  #grievance { padding: 0 0 24px; }

  .grievance-form { padding: 0 16px; }

  .form-label { font-size: 11px; font-family: var(--mono); color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 6px; display: block; }

  .photo-upload {
    width: 100%; height: 120px;
    background: var(--surface); border: 1.5px dashed var(--border2);
    border-radius: 16px; margin-bottom: 16px;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center; gap: 6px;
    cursor: pointer; transition: all 0.2s;
  }
  .photo-upload:active { background: var(--surface2); border-color: var(--accent); }
  .photo-upload-icon { font-size: 28px; }
  .photo-upload-text { font-size: 12px; color: var(--muted); font-family: var(--mono); }

  /* Uploaded photo state */
  .photo-preview {
    width: 100%; height: 120px;
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; margin-bottom: 16px;
    overflow: hidden; position: relative; display: none;
  }
  .photo-preview-img {
    width: 100%; height: 100%; object-fit: cover;
    background: linear-gradient(135deg, #1C2235 0%, #141825 100%);
    display: flex; align-items: center; justify-content: center;
  }
  .photo-preview-overlay {
    position: absolute; inset: 0;
    background: linear-gradient(to bottom, transparent 40%, rgba(0,0,0,0.6));
  }
  .photo-preview-tag {
    position: absolute; bottom: 8px; left: 8px;
    background: rgba(62,230,168,0.15); border: 1px solid rgba(62,230,168,0.3);
    color: var(--accent); font-family: var(--mono); font-size: 10px;
    padding: 3px 8px; border-radius: 6px;
  }

  .form-select {
    width: 100%; background: var(--surface); border: 1px solid var(--border2);
    border-radius: 12px; padding: 12px 14px;
    font-family: var(--sans); font-size: 14px; color: var(--text);
    margin-bottom: 16px; outline: none; appearance: none;
    cursor: pointer;
  }
  .form-select:focus { border-color: var(--accent); }

  .form-textarea {
    width: 100%; background: var(--surface); border: 1px solid var(--border2);
    border-radius: 12px; padding: 12px 14px;
    font-family: var(--sans); font-size: 14px; color: var(--text);
    resize: none; outline: none; height: 80px;
    margin-bottom: 16px; line-height: 1.5;
  }
  .form-textarea::placeholder { color: var(--muted); }
  .form-textarea:focus { border-color: var(--accent); }

  .geo-row {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 12px; padding: 12px 14px;
    display: flex; align-items: center; gap: 10px;
    margin-bottom: 20px;
  }
  .geo-icon { font-size: 16px; }
  .geo-text { font-size: 12px; color: var(--muted); flex: 1; }
  .geo-text strong { color: var(--text); display: block; font-size: 13px; margin-bottom: 1px; }
  .geo-tag { font-family: var(--mono); font-size: 9px; color: var(--accent); background: rgba(62,230,168,0.1); padding: 2px 7px; border-radius: 5px; }

  .submit-btn {
    width: 100%; background: var(--accent); border: none;
    border-radius: 14px; padding: 16px;
    font-family: var(--mono); font-size: 14px; font-weight: 700;
    color: #0B0F1A; cursor: pointer; transition: all 0.2s;
    letter-spacing: 0.05em;
  }
  .submit-btn:active { transform: scale(0.97); background: #2bcf90; }

  /* Success state */
  .success-overlay {
    position: absolute; inset: 0;
    background: var(--bg); display: none;
    flex-direction: column; align-items: center; justify-content: center;
    gap: 16px; padding: 40px;
    z-index: 10;
  }
  .success-overlay.show { display: flex; }
  .success-circle {
    width: 72px; height: 72px; border-radius: 50%;
    background: rgba(62,230,168,0.1); border: 2px solid var(--accent);
    display: flex; align-items: center; justify-content: center;
    font-size: 30px; animation: scaleIn 0.4s ease;
  }
  @keyframes scaleIn { from{transform:scale(0)} to{transform:scale(1)} }
  .success-title { font-size: 20px; font-weight: 600; color: var(--text); text-align: center; }
  .success-body { font-size: 13px; color: var(--muted); text-align: center; line-height: 1.6; }
  .ticket-chip { font-family: var(--mono); font-size: 12px; color: var(--accent); background: rgba(62,230,168,0.08); border: 1px solid rgba(62,230,168,0.2); padding: 6px 16px; border-radius: 20px; }

  /* ── PAYMENTS SCREEN ── */
  #payments { padding: 0 0 24px; }

  .balance-card {
    margin: 0 16px 20px;
    background: linear-gradient(135deg, rgba(91,141,255,0.15) 0%, rgba(62,230,168,0.1) 100%);
    border: 1px solid rgba(91,141,255,0.25);
    border-radius: 20px; padding: 20px;
  }
  .balance-label { font-family: var(--mono); font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 6px; }
  .balance-val { font-family: var(--mono); font-size: 32px; font-weight: 700; color: var(--text); margin-bottom: 16px; }
  .balance-chips { display: flex; gap: 8px; }
  .balance-chip {
    font-family: var(--mono); font-size: 10px; padding: 5px 10px;
    border-radius: 8px; border: 1px solid var(--border);
    color: var(--muted); background: rgba(255,255,255,0.04);
  }

  /* Bills */
  .bills-list { padding: 0 16px; display: flex; flex-direction: column; gap: 8px; margin-bottom: 20px; }
  .bill-item {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 14px;
    display: flex; align-items: center; gap: 12px; cursor: pointer;
    transition: background 0.2s;
  }
  .bill-item:active { background: var(--surface2); }
  .bill-icon-wrap {
    width: 42px; height: 42px; border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px; flex-shrink: 0;
  }
  .bill-info { flex: 1; }
  .bill-name { font-size: 13px; font-weight: 500; color: var(--text); margin-bottom: 2px; }
  .bill-due { font-size: 11px; color: var(--muted); }
  .bill-amount { text-align: right; }
  .bill-amt { font-family: var(--mono); font-size: 16px; font-weight: 700; color: var(--text); }
  .bill-status { font-family: var(--mono); font-size: 9px; padding: 2px 7px; border-radius: 5px; margin-top: 2px; display: inline-block; }
  .bill-overdue { background: rgba(255,107,107,0.1); color: var(--accent3); }
  .bill-soon { background: rgba(255,179,71,0.1); color: var(--accent4); }
  .bill-ok { background: rgba(62,230,168,0.1); color: var(--accent); }

  /* Pay all */
  .pay-all-btn {
    display: flex; align-items: center; justify-content: space-between;
    margin: 0 16px;
    background: var(--accent2); border: none;
    border-radius: 14px; padding: 16px 20px;
    cursor: pointer; transition: all 0.2s;
    width: calc(100% - 32px);
  }
  .pay-all-btn:active { transform: scale(0.97); }
  .pay-btn-label { font-family: var(--mono); font-size: 14px; font-weight: 700; color: #fff; }
  .pay-btn-amount { font-family: var(--mono); font-size: 14px; color: rgba(255,255,255,0.7); }

  /* ── SOS SCREEN ── */
  #sos-screen { padding: 0 0 24px; }

  .sos-hero {
    margin: 10px 16px 20px;
    background: rgba(255,107,107,0.05);
    border: 1px solid rgba(255,107,107,0.15);
    border-radius: 20px;
    padding: 28px 20px;
    text-align: center;
  }
  .sos-btn-wrap { position: relative; display: inline-block; margin-bottom: 16px; }
  .sos-ring {
    position: absolute; inset: -10px;
    border-radius: 50%; border: 1.5px solid rgba(255,107,107,0.2);
    animation: sosPulse 2s ease-in-out infinite;
  }
  .sos-ring2 {
    position: absolute; inset: -20px;
    border-radius: 50%; border: 1px solid rgba(255,107,107,0.1);
    animation: sosPulse 2s ease-in-out infinite 0.4s;
  }
  @keyframes sosPulse { 0%{transform:scale(0.95);opacity:0.5} 50%{transform:scale(1.05);opacity:1} 100%{transform:scale(0.95);opacity:0.5} }
  .sos-btn {
    width: 88px; height: 88px; border-radius: 50%;
    background: var(--accent3); border: none;
    display: flex; align-items: center; justify-content: center;
    font-family: var(--mono); font-weight: 700; font-size: 18px;
    color: #fff; cursor: pointer; transition: transform 0.2s;
    position: relative; z-index: 1;
  }
  .sos-btn:active { transform: scale(0.93); }
  .sos-headline { font-size: 15px; font-weight: 600; color: var(--text); margin-bottom: 4px; }
  .sos-sub { font-size: 12px; color: var(--muted); line-height: 1.5; }

  .emergency-cards { padding: 0 16px; display: flex; flex-direction: column; gap: 8px; }
  .emergency-card {
    background: var(--surface); border: 1px solid var(--border);
    border-radius: 16px; padding: 14px 16px;
    display: flex; align-items: center; gap: 12px;
    cursor: pointer; transition: background 0.2s;
  }
  .emergency-card:active { background: var(--surface2); }
  .emg-icon { font-size: 24px; flex-shrink: 0; }
  .emg-info { flex: 1; }
  .emg-name { font-size: 13px; font-weight: 500; color: var(--text); margin-bottom: 2px; }
  .emg-num { font-family: var(--mono); font-size: 11px; color: var(--muted); }
  .call-btn {
    padding: 7px 14px; border-radius: 10px;
    background: rgba(62,230,168,0.1); border: 1px solid rgba(62,230,168,0.2);
    font-family: var(--mono); font-size: 11px; color: var(--accent);
    cursor: pointer; transition: all 0.2s;
  }
  .call-btn:active { background: rgba(62,230,168,0.2); }

  /* home indicator */
  .home-indicator {
    width: 134px; height: 5px; border-radius: 3px;
    background: rgba(255,255,255,0.2);
    margin: 8px auto 0; flex-shrink: 0;
  }
</style>
</head>
<body>

<div class="phone">
  <!-- Status Bar -->
  <div class="status-bar">
    <span class="time">9:41</span>
    <div class="status-icons">
      <span>▲▲▲</span>
      <span>WiFi</span>
      <span>⬛</span>
    </div>
  </div>

  <!-- Screens -->
  <div class="screens">

    <!-- HOME -->
    <div class="screen active" id="home">
      <div class="home-header">
        <div class="greeting-row">
          <div>
            <div class="greeting">Namaste,</div>
            <div class="user-name">Priya Sharma</div>
          </div>
          <div class="avatar">PS</div>
        </div>
        <div class="city-chip">
          <div class="city-dot"></div>
          Meerut Municipal Zone 3
        </div>
      </div>

      <div class="alert-banner">
        <div class="alert-icon">⚠️</div>
        <div>
          <div class="alert-title">High AQI Alert — 187 (Unhealthy)</div>
          <div class="alert-body">Avoid outdoor activity near Pallavpuram. Mask advisory issued by MCMC.</div>
        </div>
      </div>

      <div class="stats-row">
        <div class="stat-card">
          <div class="stat-val green">187</div>
          <div class="stat-label">AQI Index</div>
        </div>
        <div class="stat-card">
          <div class="stat-val amber">38°C</div>
          <div class="stat-label">Temp</div>
        </div>
        <div class="stat-card">
          <div class="stat-val red">₹2,340</div>
          <div class="stat-label">Bills Due</div>
        </div>
      </div>

      <div class="section-head">
        <span class="section-title">Services</span>
        <span class="section-link">All →</span>
      </div>

      <div class="services-grid">
        <div class="service-tile" onclick="goTo('transit')">
          <div class="tile-icon">🚌</div>
          <div class="tile-name">Transit</div>
        </div>
        <div class="service-tile" onclick="goTo('grievance')">
          <div class="tile-icon">📍</div>
          <div class="tile-name">Report Issue</div>
        </div>
        <div class="service-tile" onclick="goTo('payments')">
          <div class="tile-icon">💳</div>
          <div class="tile-name">Pay Bills</div>
        </div>
        <div class="service-tile" onclick="goTo('sos-screen')">
          <div class="tile-icon">🆘</div>
          <div class="tile-name">SOS</div>
        </div>
        <div class="service-tile">
          <div class="tile-icon">🏥</div>
          <div class="tile-name">Health</div>
        </div>
        <div class="service-tile">
          <div class="tile-icon">🅿️</div>
          <div class="tile-name">Parking</div>
        </div>
        <div class="service-tile">
          <div class="tile-icon">♻️</div>
          <div class="tile-name">Waste</div>
        </div>
        <div class="service-tile">
          <div class="tile-icon">📜</div>
          <div class="tile-name">DigiLocker</div>
        </div>
      </div>

      <div class="section-head">
        <span class="section-title">Recent</span>
        <span class="section-link">View all →</span>
      </div>

      <div class="activity-list">
        <div class="activity-item">
          <div class="activity-icon-wrap" style="background:rgba(62,230,168,0.1)">💧</div>
          <div class="activity-info">
            <div class="activity-title">Water Bill Paid</div>
            <div class="activity-sub">₹480 · 2 days ago</div>
          </div>
          <div class="activity-status status-done">PAID</div>
        </div>
        <div class="activity-item" onclick="goTo('grievance')">
          <div class="activity-icon-wrap" style="background:rgba(255,179,71,0.1)">🚧</div>
          <div class="activity-info">
            <div class="activity-title">Pothole Reported</div>
            <div class="activity-sub">Near Gandhi Nagar · 5 days ago</div>
          </div>
          <div class="activity-status status-pending">IN REVIEW</div>
        </div>
        <div class="activity-item">
          <div class="activity-icon-wrap" style="background:rgba(255,107,107,0.1)">⚡</div>
          <div class="activity-info">
            <div class="activity-title">Electricity Bill</div>
            <div class="activity-sub">₹1,860 · Due in 3 days</div>
          </div>
          <div class="activity-status status-issue">OVERDUE</div>
        </div>
      </div>
    </div>

    <!-- TRANSIT -->
    <div class="screen" id="transit">
      <div class="screen-header">
        <div class="back-btn" onclick="goTo('home')">←</div>
        <div class="screen-title">Live Transit</div>
      </div>

      <div class="map-box">
        <div class="map-grid"></div>
        <div class="map-road-h" style="top:55px;height:8px;opacity:0.7"></div>
        <div class="map-road-h" style="top:105px;height:6px"></div>
        <div class="map-road-v" style="left:80px;width:8px;opacity:0.7"></div>
        <div class="map-road-v" style="left:190px;width:6px"></div>
        <div class="map-road-v" style="left:290px;width:8px;opacity:0.6"></div>
        <div class="map-label" style="top:8px;left:8px">Meerut Cantonment</div>
        <div class="map-label" style="bottom:8px;right:8px">Civil Lines</div>
        <div class="bus-dot"></div>
        <div class="bus-dot2"></div>
        <div class="map-you"></div>
        <div class="map-badge">● 2 buses nearby</div>
      </div>

      <div class="route-tabs">
        <div class="route-tab active">All Routes</div>
        <div class="route-tab">Metro</div>
        <div class="route-tab">City Bus</div>
        <div class="route-tab">E-Rickshaw</div>
      </div>

      <div class="bus-cards">
        <div class="bus-card">
          <div class="bus-num" style="background:rgba(62,230,168,0.1);color:var(--accent)">14C</div>
          <div class="bus-info">
            <div class="bus-name">Meerut Cantt → Hapur Adda</div>
            <div class="bus-route">Via Gandhi Nagar · Abu Nala</div>
          </div>
          <div class="bus-eta">
            <div class="eta-val" style="color:var(--accent)">3</div>
            <div class="eta-unit">min away</div>
            <div class="eta-stops">2 stops</div>
          </div>
        </div>
        <div class="bus-card">
          <div class="bus-num" style="background:rgba(91,141,255,0.1);color:var(--accent2)">7B</div>
          <div class="bus-info">
            <div class="bus-name">Shastri Nagar → Begum Bridge</div>
            <div class="bus-route">Via Medical College · Pallavpuram</div>
          </div>
          <div class="bus-eta">
            <div class="eta-val" style="color:var(--accent2)">11</div>
            <div class="eta-unit">min away</div>
            <div class="eta-stops">5 stops</div>
          </div>
        </div>
        <div class="bus-card">
          <div class="bus-num" style="background:rgba(255,179,71,0.1);color:var(--accent4)">22</div>
          <div class="bus-info">
            <div class="bus-name">Mawana Road → Bus Stand</div>
            <div class="bus-route">Via Lisari Gate · Suraj Kund</div>
          </div>
          <div class="bus-eta">
            <div class="eta-val" style="color:var(--accent4)">18</div>
            <div class="eta-unit">min away</div>
            <div class="eta-stops">8 stops</div>
          </div>
        </div>
        <div class="bus-card">
          <div class="bus-num" style="background:rgba(255,107,107,0.1);color:var(--accent3)">M1</div>
          <div class="bus-info">
            <div class="bus-name">Metro · Modipuram → Bhainsali</div>
            <div class="bus-route">Rapid Metro Meerut · AC</div>
          </div>
          <div class="bus-eta">
            <div class="eta-val" style="color:var(--accent3)">6</div>
            <div class="eta-unit">min away</div>
            <div class="eta-stops">Next station</div>
          </div>
        </div>
      </div>
    </div>

    <!-- GRIEVANCE -->
    <div class="screen" id="grievance">
      <div class="screen-header">
        <div class="back-btn" onclick="goTo('home')">←</div>
        <div class="screen-title">Report Issue</div>
      </div>

      <div class="grievance-form" id="grievanceForm">
        <label class="form-label">Photo of issue</label>
        <div class="photo-upload" id="photoUpload" onclick="simulatePhoto()">
          <div class="photo-upload-icon">📷</div>
          <div class="photo-upload-text">Tap to capture</div>
        </div>
        <div class="photo-preview" id="photoPreview">
          <div class="photo-preview-img" style="display:flex;align-items:center;justify-content:center;font-size:48px;background:#1C2235">🚧</div>
          <div class="photo-preview-overlay"></div>
          <div class="photo-preview-tag">📍 GPS tagged</div>
        </div>

        <label class="form-label">Issue category</label>
        <select class="form-select">
          <option value="">Select category…</option>
          <option selected>Road — Pothole / Damage</option>
          <option>Street Light — Not working</option>
          <option>Water Supply — Leakage</option>
          <option>Garbage — Uncollected</option>
          <option>Drainage — Blocked</option>
        </select>

        <label class="form-label">Description</label>
        <textarea class="form-textarea" placeholder="Describe the issue briefly…">Large pothole near Gandhi Nagar crossing, causing accidents for two-wheelers.</textarea>

        <div class="geo-row">
          <div class="geo-icon">📍</div>
          <div class="geo-text">
            <strong>Gandhi Nagar, Meerut</strong>
            28.9845° N, 77.7064° E
          </div>
          <div class="geo-tag">AUTO</div>
        </div>

        <button class="submit-btn" onclick="submitGrievance()">SUBMIT REPORT →</button>
      </div>

      <div class="success-overlay" id="successOverlay">
        <div class="success-circle">✓</div>
        <div class="success-title">Report Submitted!</div>
        <div class="success-body">Your grievance has been geo-tagged and routed to Ward Officer 14. You'll receive updates via SMS.</div>
        <div class="ticket-chip"># GRV-2024-08741</div>
        <button class="submit-btn" style="margin-top:8px" onclick="resetGrievance()">REPORT ANOTHER</button>
      </div>
    </div>

    <!-- PAYMENTS -->
    <div class="screen" id="payments">
      <div class="screen-header">
        <div class="back-btn" onclick="goTo('home')">←</div>
        <div class="screen-title">Pay Bills</div>
      </div>

      <div class="balance-card">
        <div class="balance-label">Total Outstanding</div>
        <div class="balance-val">₹2,340</div>
        <div class="balance-chips">
          <div class="balance-chip">Consumer: 0041-PS</div>
          <div class="balance-chip">Zone 3 · Meerut</div>
        </div>
      </div>

      <div class="section-head">
        <span class="section-title">Pending Bills</span>
      </div>

      <div class="bills-list">
        <div class="bill-item">
          <div class="bill-icon-wrap" style="background:rgba(255,107,107,0.1)">⚡</div>
          <div class="bill-info">
            <div class="bill-name">Electricity — PVVNL</div>
            <div class="bill-due">Due: 3 days ago</div>
          </div>
          <div class="bill-amount">
            <div class="bill-amt">₹1,860</div>
            <div class="bill-status bill-overdue">OVERDUE</div>
          </div>
        </div>
        <div class="bill-item">
          <div class="bill-icon-wrap" style="background:rgba(91,141,255,0.1)">🏠</div>
          <div class="bill-info">
            <div class="bill-name">Property Tax — MNN</div>
            <div class="bill-due">Due: Nov 30, 2024</div>
          </div>
          <div class="bill-amount">
            <div class="bill-amt">₹480</div>
            <div class="bill-status bill-soon">DUE SOON</div>
          </div>
        </div>
        <div class="bill-item">
          <div class="bill-icon-wrap" style="background:rgba(62,230,168,0.1)">💧</div>
          <div class="bill-info">
            <div class="bill-name">Water Bill — Jal Nigam</div>
            <div class="bill-due">Due: Dec 15, 2024</div>
          </div>
          <div class="bill-amount">
            <div class="bill-amt">₹0</div>
            <div class="bill-status bill-ok">PAID</div>
          </div>
        </div>
      </div>

      <button class="pay-all-btn" onclick="simulatePay()">
        <span class="pay-btn-label">Pay All via UPI →</span>
        <span class="pay-btn-amount">₹2,340</span>
      </button>
    </div>

    <!-- SOS -->
    <div class="screen" id="sos-screen">
      <div class="screen-header">
        <div class="back-btn" onclick="goTo('home')">←</div>
        <div class="screen-title">Emergency SOS</div>
      </div>

      <div class="sos-hero">
        <div class="sos-btn-wrap">
          <div class="sos-ring2"></div>
          <div class="sos-ring"></div>
          <button class="sos-btn" onclick="triggerSOS()">SOS</button>
        </div>
        <div class="sos-headline">Press to send emergency alert</div>
        <div class="sos-sub">Your live location will be shared with Police, Ambulance &amp; your emergency contacts</div>
      </div>

      <div class="section-head" style="margin-top:4px">
        <span class="section-title">Quick Call</span>
      </div>

      <div class="emergency-cards">
        <div class="emergency-card">
          <div class="emg-icon">🚔</div>
          <div class="emg-info">
            <div class="emg-name">Meerut Police</div>
            <div class="emg-num">112 · SSP Control Room</div>
          </div>
          <div class="call-btn">CALL</div>
        </div>
        <div class="emergency-card">
          <div class="emg-icon">🚑</div>
          <div class="emg-info">
            <div class="emg-name">Ambulance</div>
            <div class="emg-num">108 · EMRI GVK</div>
          </div>
          <div class="call-btn">CALL</div>
        </div>
        <div class="emergency-card">
          <div class="emg-icon">🚒</div>
          <div class="emg-info">
            <div class="emg-name">Fire Brigade</div>
            <div class="emg-num">101 · Civil Lines Station</div>
          </div>
          <div class="call-btn">CALL</div>
        </div>
        <div class="emergency-card">
          <div class="emg-icon">👩‍⚕️</div>
          <div class="emg-info">
            <div class="emg-name">Women Helpline</div>
            <div class="emg-num">1090 · UP Police</div>
          </div>
          <div class="call-btn">CALL</div>
        </div>
      </div>
    </div>

  </div><!-- end screens -->

  <!-- Bottom Nav -->
  <div class="bottom-nav">
    <div class="nav-item active" id="nav-home" onclick="goTo('home')">
      <div class="nav-icon">🏠</div>
      <div class="nav-label">Home</div>
    </div>
    <div class="nav-item" id="nav-transit" onclick="goTo('transit')">
      <div class="nav-icon">🚌</div>
      <div class="nav-label">Transit</div>
    </div>
    <div class="nav-item" id="nav-grievance" onclick="goTo('grievance')">
      <div class="nav-icon">📍</div>
      <div class="nav-label">Report</div>
    </div>
    <div class="nav-item" id="nav-payments" onclick="goTo('payments')">
      <div class="nav-icon">💳</div>
      <div class="nav-label">Payments</div>
    </div>
    <div class="nav-item" id="nav-sos-screen" onclick="goTo('sos-screen')">
      <div class="nav-icon">🆘</div>
      <div class="nav-label">SOS</div>
    </div>
  </div>

  <div class="home-indicator"></div>
</div>

<script>
let currentScreen = 'home';

function goTo(id) {
  const prev = document.getElementById(currentScreen);
  const next = document.getElementById(id);
  if (!next || id === currentScreen) return;

  prev.classList.remove('active');
  prev.classList.add('exit');
  setTimeout(() => prev.classList.remove('exit'), 300);

  next.classList.add('active');

  // Update nav
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  const navItem = document.getElementById('nav-' + id);
  if (navItem) navItem.classList.add('active');

  currentScreen = id;
  next.scrollTop = 0;
}

function simulatePhoto() {
  document.getElementById('photoUpload').style.display = 'none';
  document.getElementById('photoPreview').style.display = 'block';
}

function submitGrievance() {
  document.getElementById('successOverlay').classList.add('show');
}

function resetGrievance() {
  document.getElementById('successOverlay').classList.remove('show');
  document.getElementById('photoUpload').style.display = 'flex';
  document.getElementById('photoPreview').style.display = 'none';
}

function simulatePay() {
  const btn = document.querySelector('.pay-all-btn');
  const label = btn.querySelector('.pay-btn-label');
  const amt = btn.querySelector('.pay-btn-amount');
  btn.style.background = 'var(--accent)';
  label.textContent = '✓ Payment Initiated';
  amt.textContent = 'via UPI';
  setTimeout(() => {
    btn.style.background = '';
    label.textContent = 'Pay All via UPI →';
    amt.textContent = '₹2,340';
  }, 2500);
}

function triggerSOS() {
  const btn = document.querySelector('.sos-btn');
  const headline = document.querySelector('.sos-headline');
  const sub = document.querySelector('.sos-sub');
  btn.style.background = '#ff3333';
  btn.textContent = '📡';
  headline.textContent = 'Alert Sent! Help is on the way';
  sub.textContent = 'Police & Ambulance notified. Your live location is being shared.';
  setTimeout(() => {
    btn.style.background = '';
    btn.textContent = 'SOS';
    headline.textContent = 'Press to send emergency alert';
    sub.textContent = 'Your live location will be shared with Police, Ambulance & your emergency contacts';
  }, 3000);
}
</script>
</body>
</html>
