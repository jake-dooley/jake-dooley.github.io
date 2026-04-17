<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Snover Contracting — Sales Portal</title>
<link href="https://fonts.googleapis.com/css2?family=Barlow:wght@400;500;600&family=Barlow+Condensed:wght@600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --navy: #0f1f2e;
    --navy-mid: #162840;
    --navy-light: #1e3550;
    --steel: #2a4a6b;
    --accent: #e87722;
    --accent-light: #f49843;
    --white: #f5f2ee;
    --white-dim: #ccc9c2;
    --muted: #7a8ea0;
    --success: #2ecc8a;
    --warning: #f4b942;
    --danger: #e05555;
    --border: rgba(255,255,255,0.08);
    --card-bg: rgba(255,255,255,0.04);
    --font-display: 'Barlow Condensed', sans-serif;
    --font-body: 'Barlow', sans-serif;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: var(--font-body);
    background: var(--navy);
    color: var(--white);
    min-height: 100vh;
    font-size: 15px;
  }
  /* SIDEBAR */
  .sidebar {
    position: fixed; top: 0; left: 0; bottom: 0; width: 220px;
    background: var(--navy-mid);
    border-right: 1px solid var(--border);
    display: flex; flex-direction: column;
    z-index: 100;
  }
  .logo {
    padding: 24px 20px 20px;
    border-bottom: 1px solid var(--border);
  }
  .logo-mark {
    font-family: var(--font-display);
    font-size: 22px; font-weight: 700;
    letter-spacing: 0.04em;
    color: var(--white);
    line-height: 1.1;
  }
  .logo-sub {
    font-size: 11px; color: var(--accent);
    letter-spacing: 0.12em; text-transform: uppercase;
    margin-top: 2px;
  }
  .nav { padding: 16px 0; flex: 1; }
  .nav-item {
    display: flex; align-items: center; gap: 10px;
    padding: 11px 20px;
    font-size: 14px; font-weight: 500;
    color: var(--muted);
    cursor: pointer;
    border-left: 3px solid transparent;
    transition: all 0.15s;
    text-decoration: none;
  }
  .nav-item:hover { color: var(--white); background: rgba(255,255,255,0.04); }
  .nav-item.active { color: var(--white); border-left-color: var(--accent); background: rgba(232,119,34,0.08); }
  .nav-icon {
    width: 18px; height: 18px; flex-shrink: 0;
    opacity: 0.7;
  }
  .nav-item.active .nav-icon { opacity: 1; }
  .sidebar-footer {
    padding: 16px 20px;
    border-top: 1px solid var(--border);
  }
  .user-chip {
    display: flex; align-items: center; gap: 10px;
  }
  .user-avatar {
    width: 34px; height: 34px; border-radius: 50%;
    background: var(--accent);
    display: flex; align-items: center; justify-content: center;
    font-family: var(--font-display); font-weight: 700; font-size: 14px;
    color: var(--navy);
    flex-shrink: 0;
  }
  .user-name { font-size: 13px; font-weight: 600; color: var(--white); }
  .user-role { font-size: 11px; color: var(--muted); }

  /* MAIN */
  .main {
    margin-left: 220px;
    min-height: 100vh;
    display: flex; flex-direction: column;
  }
  .topbar {
    padding: 18px 32px;
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
    background: var(--navy-mid);
    position: sticky; top: 0; z-index: 50;
  }
  .page-title {
    font-family: var(--font-display);
    font-size: 24px; font-weight: 700;
    letter-spacing: 0.03em;
    color: var(--white);
  }
  .today-badge {
    font-size: 12px; color: var(--muted);
    background: rgba(255,255,255,0.06);
    padding: 6px 12px; border-radius: 20px;
    border: 1px solid var(--border);
  }
  .content { padding: 28px 32px; flex: 1; }

  /* SECTIONS */
  .section { display: none; }
  .section.active { display: block; }

  /* METRICS */
  .metrics {
    display: grid;
    grid-template-columns: repeat(4, minmax(0,1fr));
    gap: 14px;
    margin-bottom: 28px;
  }
  .metric-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 20px;
    position: relative; overflow: hidden;
  }
  .metric-card::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 3px;
    background: var(--accent);
    opacity: 0.6;
  }
  .metric-card.green::before { background: var(--success); }
  .metric-card.blue::before { background: #4a9edd; }
  .metric-card.warn::before { background: var(--warning); }
  .metric-label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.1em; color: var(--muted); margin-bottom: 8px; }
  .metric-value { font-family: var(--font-display); font-size: 32px; font-weight: 700; color: var(--white); line-height: 1; }
  .metric-sub { font-size: 12px; color: var(--muted); margin-top: 4px; }

  /* GRID LAYOUT */
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
  .three-col { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 14px; margin-bottom: 20px; }
  .full-col { margin-bottom: 20px; }

  /* CARDS */
  .panel {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
  }
  .panel-header {
    padding: 14px 20px;
    border-bottom: 1px solid var(--border);
    display: flex; align-items: center; justify-content: space-between;
  }
  .panel-title {
    font-family: var(--font-display);
    font-size: 15px; font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: var(--white-dim);
  }
  .panel-body { padding: 0; }

  /* APPOINTMENTS LIST */
  .appt-row {
    display: flex; align-items: center; gap: 14px;
    padding: 13px 20px;
    border-bottom: 1px solid var(--border);
    transition: background 0.1s;
    cursor: pointer;
  }
  .appt-row:last-child { border-bottom: none; }
  .appt-row:hover { background: rgba(255,255,255,0.03); }
  .appt-time-col {
    text-align: right; min-width: 56px;
    font-family: var(--font-display); font-size: 15px; font-weight: 600;
    color: var(--accent-light);
  }
  .appt-divider { width: 1px; height: 36px; background: var(--border); flex-shrink: 0; }
  .appt-info { flex: 1; }
  .appt-name { font-size: 14px; font-weight: 600; color: var(--white); }
  .appt-detail { font-size: 12px; color: var(--muted); margin-top: 2px; }
  .type-pill {
    font-size: 11px; font-weight: 600; letter-spacing: 0.05em;
    text-transform: uppercase;
    padding: 3px 9px; border-radius: 4px;
  }
  .pill-roof { background: rgba(74,158,221,0.18); color: #7dc4f5; }
  .pill-siding { background: rgba(46,204,138,0.18); color: #5de0a8; }
  .pill-paint { background: rgba(244,185,66,0.18); color: #f9d07a; }
  .pill-storm { background: rgba(224,85,85,0.18); color: #f08080; }
  .pill-full { background: rgba(232,119,34,0.18); color: var(--accent-light); }
  .status-dot {
    width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0;
  }
  .dot-confirmed { background: var(--success); }
  .dot-pending { background: var(--warning); }
  .dot-new { background: #4a9edd; }

  /* CALENDAR */
  .cal-grid {
    display: grid;
    grid-template-columns: 60px repeat(5, minmax(0,1fr));
    gap: 1px;
    background: var(--border);
    border-radius: 8px; overflow: hidden;
  }
  .cal-header-cell {
    background: var(--navy-light);
    padding: 10px 8px;
    text-align: center;
    font-family: var(--font-display); font-size: 13px; font-weight: 700;
    letter-spacing: 0.06em; text-transform: uppercase;
    color: var(--muted);
  }
  .cal-time-cell {
    background: var(--navy-mid);
    padding: 8px 6px;
    text-align: right;
    font-size: 11px; color: var(--muted);
    font-family: var(--font-display);
  }
  .cal-slot {
    background: var(--navy-mid);
    min-height: 38px;
    cursor: pointer;
    transition: background 0.1s;
  }
  .cal-slot:hover { background: var(--navy-light); }
  .cal-block {
    min-height: 38px;
    padding: 6px 8px;
    font-size: 11px; font-weight: 600;
    cursor: pointer;
    overflow: hidden;
  }
  .cb-roof { background: rgba(74,158,221,0.22); border-left: 3px solid #4a9edd; }
  .cb-siding { background: rgba(46,204,138,0.22); border-left: 3px solid #2ecc8a; }
  .cb-paint { background: rgba(244,185,66,0.22); border-left: 3px solid #f4b942; }
  .cb-storm { background: rgba(224,85,85,0.22); border-left: 3px solid #e05555; }
  .cb-full { background: rgba(232,119,34,0.22); border-left: 3px solid var(--accent); }
  .cb-name { color: var(--white); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .cb-svc { color: rgba(255,255,255,0.5); font-size: 10px; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

  /* FORM */
  .form-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
  .form-group { margin-bottom: 16px; }
  .form-group.full { grid-column: 1 / -1; }
  label { display: block; font-size: 12px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); margin-bottom: 6px; font-weight: 600; }
  input, select, textarea {
    width: 100%;
    background: rgba(255,255,255,0.06);
    border: 1px solid var(--border);
    border-radius: 7px;
    padding: 10px 14px;
    color: var(--white);
    font-family: var(--font-body); font-size: 14px;
    outline: none;
    transition: border-color 0.15s;
    appearance: none;
  }
  input:focus, select:focus, textarea:focus {
    border-color: var(--accent);
    background: rgba(255,255,255,0.08);
  }
  input::placeholder, textarea::placeholder { color: rgba(255,255,255,0.2); }
  select option { background: var(--navy-mid); color: var(--white); }
  textarea { resize: vertical; min-height: 80px; }
  .btn {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 11px 24px;
    border-radius: 7px;
    font-family: var(--font-display); font-size: 15px; font-weight: 700;
    letter-spacing: 0.05em; text-transform: uppercase;
    cursor: pointer; border: none;
    transition: all 0.15s;
  }
  .btn-primary { background: var(--accent); color: var(--navy); }
  .btn-primary:hover { background: var(--accent-light); }
  .btn-ghost {
    background: transparent; color: var(--muted);
    border: 1px solid var(--border);
  }
  .btn-ghost:hover { color: var(--white); border-color: rgba(255,255,255,0.2); }
  .btn-sm { padding: 7px 14px; font-size: 12px; }

  /* LEADS */
  .lead-row {
    display: flex; align-items: center; gap: 14px;
    padding: 13px 20px;
    border-bottom: 1px solid var(--border);
    cursor: pointer;
    transition: background 0.1s;
  }
  .lead-row:last-child { border-bottom: none; }
  .lead-row:hover { background: rgba(255,255,255,0.03); }
  .lead-avatar {
    width: 38px; height: 38px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: var(--font-display); font-size: 14px; font-weight: 700;
    flex-shrink: 0; color: var(--navy);
  }
  .av-orange { background: var(--accent); }
  .av-blue { background: #4a9edd; }
  .av-green { background: var(--success); }
  .av-yellow { background: var(--warning); }
  .lead-name { font-size: 14px; font-weight: 600; color: var(--white); }
  .lead-meta { font-size: 12px; color: var(--muted); margin-top: 2px; }
  .lead-right { margin-left: auto; display: flex; align-items: center; gap: 10px; }
  .stage-pill {
    font-size: 11px; font-weight: 600; letter-spacing: 0.04em; text-transform: uppercase;
    padding: 3px 9px; border-radius: 4px;
  }
  .stage-new { background: rgba(74,158,221,0.2); color: #7dc4f5; }
  .stage-contact { background: rgba(232,119,34,0.2); color: var(--accent-light); }
  .stage-estimate { background: rgba(244,185,66,0.2); color: #f9d07a; }
  .stage-signed { background: rgba(46,204,138,0.2); color: #5de0a8; }

  /* ESTIMATES */
  .est-row {
    display: flex; align-items: center; gap: 14px;
    padding: 13px 20px;
    border-bottom: 1px solid var(--border);
    cursor: pointer;
    transition: background 0.1s;
  }
  .est-row:last-child { border-bottom: none; }
  .est-row:hover { background: rgba(255,255,255,0.03); }
  .est-amount {
    font-family: var(--font-display); font-size: 18px; font-weight: 700;
    color: var(--accent-light); min-width: 90px;
  }
  .est-info { flex: 1; }
  .est-name { font-size: 14px; font-weight: 600; color: var(--white); }
  .est-detail { font-size: 12px; color: var(--muted); margin-top: 2px; }
  .est-status {
    font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.05em;
    padding: 3px 9px; border-radius: 4px;
  }
  .est-draft { background: rgba(122,142,160,0.2); color: var(--muted); }
  .est-sent { background: rgba(74,158,221,0.2); color: #7dc4f5; }
  .est-approved { background: rgba(46,204,138,0.2); color: #5de0a8; }

  /* MODAL */
  .modal-overlay {
    display: none; position: fixed; inset: 0;
    background: rgba(10,20,30,0.75);
    z-index: 200; align-items: center; justify-content: center;
  }
  .modal-overlay.open { display: flex; }
  .modal-box {
    background: var(--navy-mid);
    border: 1px solid rgba(255,255,255,0.12);
    border-radius: 12px;
    padding: 28px 30px;
    width: 90%; max-width: 420px;
  }
  .modal-title {
    font-family: var(--font-display); font-size: 20px; font-weight: 700;
    letter-spacing: 0.04em; color: var(--white); margin-bottom: 6px;
  }
  .modal-msg { font-size: 14px; color: var(--muted); line-height: 1.6; margin-bottom: 20px; }
  .modal-icon {
    width: 44px; height: 44px; border-radius: 50%;
    background: rgba(46,204,138,0.15);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 14px;
  }

  /* EMPTY STATE */
  .empty { padding: 40px 20px; text-align: center; color: var(--muted); font-size: 13px; }

  /* SECTION HEADER */
  .section-header {
    display: flex; align-items: center; justify-content: space-between;
    margin-bottom: 22px;
  }
  .section-title {
    font-family: var(--font-display); font-size: 28px; font-weight: 700;
    letter-spacing: 0.03em;
  }

  /* LEGEND */
  .legend { display: flex; gap: 16px; flex-wrap: wrap; }
  .legend-item { display: flex; align-items: center; gap: 6px; font-size: 12px; color: var(--muted); }
  .legend-dot { width: 10px; height: 10px; border-radius: 2px; flex-shrink: 0; }

  /* TOAST */
  .toast {
    position: fixed; bottom: 24px; right: 24px;
    background: var(--navy-light);
    border: 1px solid rgba(46,204,138,0.4);
    border-radius: 8px;
    padding: 12px 18px;
    font-size: 13px; color: var(--white);
    display: flex; align-items: center; gap: 10px;
    transform: translateY(80px); opacity: 0;
    transition: all 0.3s; z-index: 300;
  }
  .toast.show { transform: translateY(0); opacity: 1; }
  .toast-dot { width: 8px; height: 8px; border-radius: 50%; background: var(--success); flex-shrink: 0; }

  @media (max-width: 900px) {
    .sidebar { width: 60px; }
    .logo-mark, .logo-sub, .user-name, .user-role, .nav-item span { display: none; }
    .nav-item { justify-content: center; padding: 12px; }
    .main { margin-left: 60px; }
    .metrics { grid-template-columns: repeat(2, 1fr); }
    .two-col, .form-grid { grid-template-columns: 1fr; }
    .content { padding: 20px 16px; }
    .topbar { padding: 14px 16px; }
  }
</style>
</head>
<body>

<!-- SIDEBAR -->
<aside class="sidebar">
  <div class="logo">
    <div class="logo-mark">SNOVER</div>
    <div class="logo-sub">Contracting</div>
  </div>
  <nav class="nav">
    <a class="nav-item active" onclick="showSection('dashboard',this)">
      <svg class="nav-icon" viewBox="0 0 20 20" fill="currentColor"><path d="M2 10a8 8 0 018-8v8h8a8 8 0 11-16 0z"/><path d="M12 2.252A8.014 8.014 0 0117.748 8H12V2.252z"/></svg>
      <span>Dashboard</span>
    </a>
    <a class="nav-item" onclick="showSection('calendar',this)">
      <svg class="nav-icon" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M6 2a1 1 0 00-1 1v1H4a2 2 0 00-2 2v10a2 2 0 002 2h12a2 2 0 002-2V6a2 2 0 00-2-2h-1V3a1 1 0 10-2 0v1H7V3a1 1 0 00-1-1zm0 5a1 1 0 000 2h8a1 1 0 100-2H6z" clip-rule="evenodd"/></svg>
      <span>Calendar</span>
    </a>
    <a class="nav-item" onclick="showSection('schedule',this)">
      <svg class="nav-icon" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm1-11a1 1 0 10-2 0v2H7a1 1 0 100 2h2v2a1 1 0 102 0v-2h2a1 1 0 100-2h-2V7z" clip-rule="evenodd"/></svg>
      <span>New appointment</span>
    </a>
    <a class="nav-item" onclick="showSection('leads',this)">
      <svg class="nav-icon" viewBox="0 0 20 20" fill="currentColor"><path d="M9 6a3 3 0 11-6 0 3 3 0 016 0zM17 6a3 3 0 11-6 0 3 3 0 016 0zM12.93 17c.046-.327.07-.66.07-1a6.97 6.97 0 00-1.5-4.33A5 5 0 0119 16v1h-6.07zM6 11a5 5 0 015 5v1H1v-1a5 5 0 015-5z"/></svg>
      <span>Leads</span>
    </a>
    <a class="nav-item" onclick="showSection('estimates',this)">
      <svg class="nav-icon" viewBox="0 0 20 20" fill="currentColor"><path fill-rule="evenodd" d="M4 4a2 2 0 012-2h4.586A2 2 0 0112 2.586L15.414 6A2 2 0 0116 7.414V16a2 2 0 01-2 2H6a2 2 0 01-2-2V4zm2 6a1 1 0 011-1h6a1 1 0 110 2H7a1 1 0 01-1-1zm1 3a1 1 0 100 2h6a1 1 0 100-2H7z" clip-rule="evenodd"/></svg>
      <span>Estimates</span>
    </a>
  </nav>
  <div class="sidebar-footer">
    <div class="user-chip">
      <div class="user-avatar">JD</div>
      <div>
        <div class="user-name">Jake Dooley</div>
        <div class="user-role">Sales Rep</div>
      </div>
    </div>
  </div>
</aside>

<!-- MAIN -->
<main class="main">
  <div class="topbar">
    <div class="page-title" id="pageTitle">Dashboard</div>
    <div class="today-badge" id="todayBadge"></div>
  </div>

  <div class="content">

    <!-- DASHBOARD -->
    <div id="sec-dashboard" class="section active">
      <div class="metrics">
        <div class="metric-card">
          <div class="metric-label">Appointments this week</div>
          <div class="metric-value" id="m-week">7</div>
          <div class="metric-sub">Mon – Fri</div>
        </div>
        <div class="metric-card warn">
          <div class="metric-label">Pending estimates</div>
          <div class="metric-value" id="m-est">4</div>
          <div class="metric-sub">Awaiting response</div>
        </div>
        <div class="metric-card green">
          <div class="metric-label">Signed this month</div>
          <div class="metric-value">3</div>
          <div class="metric-sub">Jobs confirmed</div>
        </div>
        <div class="metric-card blue">
          <div class="metric-label">Active leads</div>
          <div class="metric-value" id="m-leads">5</div>
          <div class="metric-sub">In pipeline</div>
        </div>
      </div>
      <div class="two-col">
        <div class="panel">
          <div class="panel-header">
            <span class="panel-title">Today's schedule</span>
            <button class="btn btn-ghost btn-sm" onclick="showSection('schedule', document.querySelectorAll('.nav-item')[2])">+ Add</button>
          </div>
          <div class="panel-body" id="today-list"></div>
        </div>
        <div class="panel">
          <div class="panel-header">
            <span class="panel-title">Rest of week</span>
          </div>
          <div class="panel-body" id="week-list"></div>
        </div>
      </div>
    </div>

    <!-- CALENDAR -->
    <div id="sec-calendar" class="section">
      <div class="section-header">
        <div>
          <div class="section-title">Weekly Calendar</div>
          <div style="font-size:13px;color:var(--muted);margin-top:2px;" id="cal-week-label"></div>
        </div>
        <div class="legend">
          <div class="legend-item"><div class="legend-dot" style="background:#4a9edd"></div>Roofing</div>
          <div class="legend-item"><div class="legend-dot" style="background:#2ecc8a"></div>Siding</div>
          <div class="legend-item"><div class="legend-dot" style="background:#f4b942"></div>Painting</div>
          <div class="legend-item"><div class="legend-dot" style="background:#e05555"></div>Storm</div>
          <div class="legend-item"><div class="legend-dot" style="background:var(--accent)"></div>Full</div>
        </div>
      </div>
      <div class="panel">
        <div class="panel-body" style="padding:16px">
          <div class="cal-grid" id="calGrid"></div>
        </div>
      </div>
    </div>

    <!-- SCHEDULE NEW APPOINTMENT -->
    <div id="sec-schedule" class="section">
      <div class="section-header">
        <div class="section-title">New Appointment</div>
      </div>
      <div class="panel" style="max-width:680px">
        <div class="panel-body" style="padding:24px">
          <div class="form-grid">
            <div class="form-group">
              <label>First name</label>
              <input type="text" id="f-fn" placeholder="John">
            </div>
            <div class="form-group">
              <label>Last name</label>
              <input type="text" id="f-ln" placeholder="Smith">
            </div>
            <div class="form-group">
              <label>Phone</label>
              <input type="tel" id="f-phone" placeholder="(910) 555-0100">
            </div>
            <div class="form-group">
              <label>Email</label>
              <input type="email" id="f-email" placeholder="john@email.com">
            </div>
            <div class="form-group full">
              <label>Property address</label>
              <input type="text" id="f-addr" placeholder="123 Oak Street, Wilmington, NC 28401">
            </div>
            <div class="form-group">
              <label>Service type</label>
              <select id="f-svc">
                <option value="roof">Roofing inspection</option>
                <option value="siding">Siding estimate</option>
                <option value="window">Window estimate</option>
                <option value="paint">Exterior painting</option>
                <option value="storm">Storm damage assessment</option>
                <option value="full">Full exterior estimate</option>
              </select>
            </div>
            <div class="form-group">
              <label>Lead source</label>
              <select id="f-src">
                <option>Referral</option>
                <option>Door knock</option>
                <option>Online / website</option>
                <option>Yard sign</option>
                <option>Social media</option>
                <option>Insurance claim</option>
                <option>Repeat customer</option>
              </select>
            </div>
            <div class="form-group">
              <label>Appointment date</label>
              <input type="date" id="f-date">
            </div>
            <div class="form-group">
              <label>Appointment time</label>
              <select id="f-time">
                <option>7:00 AM</option><option>8:00 AM</option><option>9:00 AM</option>
                <option>10:00 AM</option><option>11:00 AM</option><option>12:00 PM</option>
                <option>1:00 PM</option><option>2:00 PM</option><option>3:00 PM</option>
                <option>4:00 PM</option><option>5:00 PM</option><option>6:00 PM</option>
              </select>
            </div>
            <div class="form-group full">
              <label>Notes</label>
              <textarea id="f-notes" placeholder="e.g. Storm damage on west-facing roof, customer mentioned gutters also need inspection..."></textarea>
            </div>
          </div>
          <div style="display:flex;gap:12px;margin-top:4px">
            <button class="btn btn-primary" onclick="bookAppointment()">Book appointment</button>
            <button class="btn btn-ghost" onclick="clearForm()">Clear</button>
          </div>
        </div>
      </div>
    </div>

    <!-- LEADS -->
    <div id="sec-leads" class="section">
      <div class="section-header">
        <div class="section-title">Leads</div>
        <button class="btn btn-primary btn-sm" onclick="showSection('schedule', document.querySelectorAll('.nav-item')[2])">+ Schedule appointment</button>
      </div>
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">Pipeline</span>
        </div>
        <div id="leads-list"></div>
      </div>
    </div>

    <!-- ESTIMATES -->
    <div id="sec-estimates" class="section">
      <div class="section-header">
        <div class="section-title">Estimates</div>
      </div>
      <div class="panel">
        <div class="panel-header">
          <span class="panel-title">All estimates</span>
        </div>
        <div id="est-list"></div>
      </div>
    </div>

  </div>
</main>

<!-- SUCCESS MODAL -->
<div class="modal-overlay" id="modal">
  <div class="modal-box">
    <div class="modal-icon">
      <svg width="22" height="22" viewBox="0 0 20 20" fill="#2ecc8a"><path fill-rule="evenodd" d="M16.707 5.293a1 1 0 010 1.414l-8 8a1 1 0 01-1.414 0l-4-4a1 1 0 011.414-1.414L8 12.586l7.293-7.293a1 1 0 011.414 0z" clip-rule="evenodd"/></svg>
    </div>
    <div class="modal-title" id="modal-title">Appointment booked!</div>
    <div class="modal-msg" id="modal-msg"></div>
    <div style="display:flex;gap:10px">
      <button class="btn btn-primary" onclick="closeModal()">Done</button>
      <button class="btn btn-ghost" onclick="closeModal();showSection('calendar',document.querySelectorAll('.nav-item')[1])">View calendar</button>
    </div>
  </div>
</div>

<!-- TOAST -->
<div class="toast" id="toast"><div class="toast-dot"></div><span id="toast-msg"></span></div>

<script>
const DAYS = ['Mon 4/14','Tue 4/15','Wed 4/16','Thu 4/17','Fri 4/18'];
const TIMES = ['7 AM','8 AM','9 AM','10 AM','11 AM','12 PM','1 PM','2 PM','3 PM','4 PM','5 PM','6 PM'];

let appointments = [
  {id:1,name:'Mike Torres',svc:'Roofing inspection',type:'roof',time:'9:00 AM',day:0,hour:2,addr:'4421 Pine Ave',status:'confirmed',src:'Insurance claim'},
  {id:2,name:'Linda Marsh',svc:'Siding estimate',type:'siding',time:'11:00 AM',day:0,hour:4,addr:'210 Oleander Dr',status:'confirmed',src:'Referral'},
  {id:3,name:'Dave Pollock',svc:'Exterior painting',type:'paint',time:'2:00 PM',day:1,hour:7,addr:'88 Wrightsville Ave',status:'pending',src:'Door knock'},
  {id:4,name:'Sara Nguyen',svc:'Storm damage',type:'storm',time:'10:00 AM',day:2,hour:3,addr:'631 Market St',status:'confirmed',src:'Insurance claim'},
  {id:5,name:'James Hill',svc:'Window estimate',type:'siding',time:'1:00 PM',day:3,hour:6,addr:'1802 Burnett Blvd',status:'new',src:'Online'},
  {id:6,name:'Carol Banks',svc:'Full exterior',type:'full',time:'3:00 PM',day:4,hour:8,addr:'509 Forest Hills Dr',status:'pending',src:'Yard sign'},
  {id:7,name:'Tom Reed',svc:'Roofing inspection',type:'roof',time:'9:00 AM',day:2,hour:2,addr:'77 Cedar Ln',status:'new',src:'Referral'},
];

const leads = [
  {name:'Rachel Kim',svc:'Roofing',src:'Insurance claim',stage:'estimate',av:'av-orange',init:'RK',addr:'340 Randall Pkwy'},
  {name:'Darnell Webb',svc:'Siding & windows',src:'Door knock',stage:'contact',av:'av-blue',init:'DW',addr:'88 Masonboro Loop Rd'},
  {name:'Patricia Moss',svc:'Exterior painting',src:'Referral',stage:'signed',av:'av-green',init:'PM',addr:'1120 Airlie Rd'},
  {name:'Omar Castillo',svc:'Full exterior',src:'Online',stage:'new',av:'av-yellow',init:'OC',addr:'21 Dock St'},
  {name:'Brenda Lyons',svc:'Storm damage',src:'Insurance claim',stage:'estimate',av:'av-orange',init:'BL',addr:'5 Bradley Creek Pt'},
];

const estimates = [
  {name:'Rachel Kim',svc:'Roofing replacement',amount:'$14,200',date:'Apr 12',status:'sent'},
  {name:'Mike Torres',svc:'Roof repair + gutters',amount:'$4,800',date:'Apr 10',status:'approved'},
  {name:'Brenda Lyons',svc:'Storm damage full',amount:'$22,500',date:'Apr 14',status:'sent'},
  {name:'Carol Banks',svc:'Full exterior paint + siding',amount:'$18,900',date:'Apr 8',status:'draft'},
  {name:'Dave Pollock',svc:'Exterior repaint',amount:'$6,400',date:'Apr 7',status:'approved'},
];

function typeClass(t){return{roof:'cb-roof',siding:'cb-siding',paint:'cb-paint',storm:'cb-storm',full:'cb-full'}[t]||'cb-full';}
function pillClass(t){return{roof:'pill-roof',siding:'pill-siding',paint:'pill-paint',storm:'pill-storm',full:'pill-full'}[t]||'pill-full';}
function dotClass(s){return{confirmed:'dot-confirmed',pending:'dot-pending',new:'dot-new'}[s]||'dot-new';}
function stageClass(s){return{new:'stage-new',contact:'stage-contact',estimate:'stage-estimate',signed:'stage-signed'}[s]||'stage-new';}
function estClass(s){return{draft:'est-draft',sent:'est-sent',approved:'est-approved'}[s]||'est-draft';}

function renderDashboard(){
  const today = document.getElementById('today-list');
  const week = document.getElementById('week-list');
  const todayApts = appointments.filter(a=>a.day===0);
  const weekApts = appointments.filter(a=>a.day>0);
  today.innerHTML = todayApts.length ? todayApts.map(a=>`
    <div class="appt-row">
      <div class="appt-time-col">${a.time.split(':')[0]}<span style="font-size:11px;opacity:0.7">${a.time.includes('AM')?'am':'pm'}</span></div>
      <div class="appt-divider"></div>
      <div class="appt-info">
        <div class="appt-name">${a.name}</div>
        <div class="appt-detail">${a.addr}</div>
      </div>
      <span class="type-pill ${pillClass(a.type)}">${a.svc.split(' ')[0]}</span>
      <div class="status-dot ${dotClass(a.status)}" title="${a.status}"></div>
    </div>`).join('') : '<div class="empty">No appointments today</div>';
  week.innerHTML = weekApts.length ? weekApts.map(a=>`
    <div class="appt-row">
      <div class="appt-time-col" style="font-size:12px;color:var(--muted)">${DAYS[a.day].split(' ')[0]}</div>
      <div class="appt-divider"></div>
      <div class="appt-info">
        <div class="appt-name">${a.name}</div>
        <div class="appt-detail">${a.time} &middot; ${a.svc}</div>
      </div>
      <div class="status-dot ${dotClass(a.status)}" title="${a.status}"></div>
    </div>`).join('') : '<div class="empty">No more appointments this week</div>';
  document.getElementById('m-week').textContent = appointments.length;
}

function renderCalendar(){
  const g = document.getElementById('calGrid');
  let html = '<div class="cal-header-cell"></div>';
  DAYS.forEach(d=>{ html+=`<div class="cal-header-cell">${d}</div>`; });
  TIMES.forEach((t,hi)=>{
    html+=`<div class="cal-time-cell">${t}</div>`;
    for(let di=0;di<5;di++){
      const a = appointments.find(ap=>ap.day===di&&ap.hour===hi);
      if(a){
        html+=`<div class="cal-block ${typeClass(a.type)}"><div class="cb-name">${a.name.split(' ')[0]}</div><div class="cb-svc">${a.svc}</div></div>`;
      } else {
        html+=`<div class="cal-slot" title="Click to add appointment" onclick="showSection('schedule',document.querySelectorAll('.nav-item')[2])"></div>`;
      }
    }
  });
  g.innerHTML = html;
  const now = new Date();
  document.getElementById('cal-week-label').textContent = 'Week of Apr 14 – 18, 2026';
}

function renderLeads(){
  document.getElementById('leads-list').innerHTML = leads.map(l=>`
    <div class="lead-row">
      <div class="lead-avatar ${l.av}">${l.init}</div>
      <div>
        <div class="lead-name">${l.name}</div>
        <div class="lead-meta">${l.svc} &middot; ${l.src} &middot; ${l.addr}</div>
      </div>
      <div class="lead-right">
        <span class="stage-pill ${stageClass(l.stage)}">${l.stage}</span>
      </div>
    </div>`).join('');
}

function renderEstimates(){
  document.getElementById('est-list').innerHTML = estimates.map(e=>`
    <div class="est-row">
      <div class="est-amount">${e.amount}</div>
      <div class="est-info">
        <div class="est-name">${e.name}</div>
        <div class="est-detail">${e.svc} &middot; Sent ${e.date}</div>
      </div>
      <span class="est-status ${estClass(e.status)}">${e.status}</span>
    </div>`).join('');
}

function showSection(id, navEl){
  document.querySelectorAll('.section').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById('sec-'+id).classList.add('active');
  if(navEl) navEl.classList.add('active');
  const titles={dashboard:'Dashboard',calendar:'Calendar',schedule:'New Appointment',leads:'Leads',estimates:'Estimates'};
  document.getElementById('pageTitle').textContent = titles[id]||id;
}

function bookAppointment(){
  const fn = document.getElementById('f-fn').value.trim();
  const ln = document.getElementById('f-ln').value.trim();
  const date = document.getElementById('f-date').value;
  const time = document.getElementById('f-time').value;
  const svc = document.getElementById('f-svc');
  const svcText = svc.options[svc.selectedIndex].text;
  const type = svc.value;
  const addr = document.getElementById('f-addr').value.trim();
  if(!fn||!ln||!date){showToast('Please fill in name and date'); return;}
  const d = new Date(date+'T12:00:00');
  const dateStr = d.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});
  appointments.push({id:Date.now(),name:`${fn} ${ln}`,svc:svcText,type,time,day:0,hour:2,addr:addr||'—',status:'confirmed',src:document.getElementById('f-src').value});
  document.getElementById('m-week').textContent = appointments.length;
  document.getElementById('modal-title').textContent = 'Appointment booked!';
  document.getElementById('modal-msg').innerHTML = `<strong style="color:var(--white)">${fn} ${ln}</strong> is confirmed for a <strong style="color:var(--accent-light)">${svcText}</strong> on <strong style="color:var(--white)">${dateStr}</strong> at <strong style="color:var(--white)">${time}</strong>.`;
  document.getElementById('modal').classList.add('open');
  renderDashboard(); renderCalendar();
}

function clearForm(){
  ['f-fn','f-fn','f-ln','f-phone','f-email','f-addr','f-notes'].forEach(id=>{
    const el=document.getElementById(id); if(el) el.value='';
  });
}

function closeModal(){ document.getElementById('modal').classList.remove('open'); }

function showToast(msg){
  const t=document.getElementById('toast');
  document.getElementById('toast-msg').textContent=msg;
  t.classList.add('show');
  setTimeout(()=>t.classList.remove('show'),2800);
}

// Init
const now = new Date();
document.getElementById('todayBadge').textContent = now.toLocaleDateString('en-US',{weekday:'long',month:'long',day:'numeric',year:'numeric'});
document.getElementById('f-date').valueAsDate = now;
renderDashboard();
renderCalendar();
renderLeads();
renderEstimates();
</script>
</body>
</html>
