<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0f2942" />
  <title>EPZ HR Mastermind — হাজিরা ও বেতন সিস্টেম</title>
  <style>
    :root {
      --navy: #0f2942;
      --navy-2: #1a3d5e;
      --green: #16a34a;
      --green-2: #15803d;
      --blue: #2563eb;
      --red: #dc2626;
      --amber: #d97706;
      --bg: #eef2f6;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background: var(--bg);
      color: var(--text);
      padding-bottom: 84px;
    }

    .app-header {
      background: linear-gradient(135deg, var(--navy), var(--navy-2));
      color: #fff;
      padding: 14px 16px;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 3px 12px rgba(15, 41, 66, 0.2);
    }
    .header-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      max-width: 520px;
      margin: 0 auto;
    }
    .brand-box {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .brand-logo {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.16);
      border: 1.5px solid rgba(255, 255, 255, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 800;
      font-size: 13px;
    }
    .brand-title {
      font-size: 15px;
      font-weight: 800;
    }
    .brand-sub {
      font-size: 11px;
      opacity: 0.85;
    }
    .shift-btn {
      background: rgba(255, 255, 255, 0.18);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.35);
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      cursor: pointer;
    }

    .wrap {
      max-width: 520px;
      margin: 0 auto;
      padding: 12px;
    }
    .card {
      background: var(--card);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
      border: 1px solid var(--border);
      box-shadow: 0 2px 8px rgba(15, 41, 66, 0.04);
    }

    .user-strip {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
    }
    .user-name {
      font-size: 15px;
      font-weight: 800;
      color: var(--navy);
    }
    .user-meta {
      font-size: 12px;
      color: var(--muted);
      margin-top: 2px;
    }
    .clock-box {
      text-align: right;
    }
    .clock-time {
      font-size: 14px;
      font-weight: 800;
      color: var(--navy);
    }
    .clock-date {
      font-size: 11px;
      color: var(--muted);
    }

    .punch-card {
      text-align: center;
      padding: 18px 12px;
    }
    .punch-heading {
      font-size: 13px;
      font-weight: 700;
      color: var(--navy);
      margin-bottom: 14px;
    }
    .punch-stage {
      position: relative;
      width: 164px;
      height: 164px;
      margin: 0 auto 12px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .ripple-wave {
      position: absolute;
      width: 142px;
      height: 142px;
      border-radius: 50%;
      border: 4px solid var(--green);
      opacity: 0;
      pointer-events: none;
    }
    .punch-stage.rippling .ripple-wave {
      animation: punchRipple 0.9s ease-out forwards;
    }
    @keyframes punchRipple {
      0% { transform: scale(0.92); opacity: 0.9; }
      100% { transform: scale(1.48); opacity: 0; }
    }

    .round-punch-btn {
      width: 142px;
      height: 142px;
      border-radius: 50%;
      border: 4px solid rgba(255, 255, 255, 0.75);
      background: radial-gradient(circle at 30% 25%, #22c55e, var(--green-2));
      color: #fff;
      box-shadow: 0 12px 26px rgba(22, 163, 74, 0.38);
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      position: relative;
      z-index: 2;
      transition: transform 0.12s ease, background 0.25s ease;
    }
    .round-punch-btn:active {
      transform: scale(0.9);
    }
    .round-punch-btn.active-present {
      background: radial-gradient(circle at 30% 25%, #3b82f6, #1d4ed8);
      box-shadow: 0 12px 26px rgba(37, 99, 235, 0.35);
    }
    .punch-emoji {
      font-size: 30px;
      line-height: 1.1;
      margin-bottom: 4px;
    }
    .punch-label {
      font-size: 16px;
      font-weight: 900;
    }
    .punch-sub {
      font-size: 11px;
      opacity: 0.95;
      margin-top: 2px;
    }

    .punch-info-pill {
      display: inline-block;
      background: #f8fafc;
      border: 1px solid var(--border);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      padding: 6px 12px;
      border-radius: 999px;
      margin-top: 2px;
    }

    .ot-quick-bar {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 7px;
      margin-top: 12px;
    }
    .ot-pill-btn {
      background: #f1f5f9;
      border: 1px solid #cbd5e1;
      color: var(--navy);
      padding: 6px 11px;
      border-radius: 999px;
      font-size: 11.5px;
      font-weight: 700;
      cursor: pointer;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }
    .stat-card {
      background: #fff;
      border-radius: 12px;
      padding: 10px 9px;
      border: 1px solid var(--border);
    }
    .stat-title {
      font-size: 11px;
      color: var(--muted);
      font-weight: 700;
    }
    .stat-num {
      font-size: 16px;
      font-weight: 900;
      color: var(--navy);
      margin: 4px 0 3px;
    }
    .stat-desc {
      font-size: 10px;
      line-height: 1.35;
    }
    .c-green { color: var(--green); font-weight: 700; }
    .c-blue { color: var(--blue); font-weight: 700; }
    .c-red { color: var(--red); font-weight: 700; }

    .salary-banner {
      background: linear-gradient(135deg, var(--navy), #1e3a5f);
      color: #fff;
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }
    .salary-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .salary-total {
      font-size: 24px;
      font-weight: 900;
      color: #4ade80;
      margin-top: 2px;
    }
    .auto-tag {
      background: rgba(74, 222, 128, 0.18);
      color: #4ade80;
      border: 1px solid rgba(74, 222, 128, 0.4);
      padding: 4px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
    }
    .salary-sub {
      font-size: 11px;
      color: #cbd5e1;
      margin-top: 8px;
      padding-top: 8px;
      border-top: 1px solid rgba(255, 255, 255, 0.14);
      line-height: 1.5;
    }

    .cal-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 10px;
    }
    .cal-btn {
      background: #f1f5f9;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      padding: 5px 10px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .cal-month {
      font-size: 14px;
      font-weight: 800;
      color: var(--navy);
    }
    .cal-days-hdr {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      text-align: center;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .cal-cells {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 4px;
    }
    .cal-cell {
      min-height: 46px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      padding: 2px;
    }
    .cal-cell.blank {
      background: transparent;
      border: none;
      cursor: default;
    }
    .cal-cell.is-today {
      border: 2px solid var(--navy);
    }
    .cal-cell .num {
      font-size: 12px;
      font-weight: 800;
    }
    .cal-cell .tag {
      font-size: 9px;
      font-weight: 700;
      margin-top: 1px;
    }
    .st-P { background: #dcfce7; border-color: #86efac; color: #166534; }
    .st-OFF { background: #dbeafe; border-color: #93c5fd; color: #1e40af; }
    .st-A { background: #fee2e2; border-color: #fca5a5; color: #991b1b; }
    .st-L { backgroun
