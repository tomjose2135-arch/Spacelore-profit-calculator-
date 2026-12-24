<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Spacelore Profit &amp; Cash-Flow Calculator v2</title>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg: #f5f5f4;
      --surface: #ffffff;
      --border: #e5e5e4;
      --text: #171717;
      --muted: #6b7280;
      --accent: #171717;
      --accent-soft: #f3f4f6;
      --positive: #15803d;
      --negative: #b91c1c;
      --warn: #b45309;
      --info: #2563eb;
    }
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 12px;
      line-height: 1.4;
    }
    .app {
      max-width: 1220px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      box-shadow: 0 1px 4px rgba(0,0,0,0.04);
    }
    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
      gap: 10px;
      flex-wrap: wrap;
    }
    .header h1 {
      margin: 0;
      font-size: 16px;
      font-weight: 700;
      letter-spacing: -0.01em;
    }
    .header-actions {
      display: flex;
      gap: 8px;
      align-items: center;
      flex-wrap: wrap;
    }
    .btn {
      padding: 6px 11px;
      font-size: 12px;
      font-weight: 600;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: #fff;
      color: var(--text);
      cursor: pointer;
    }
    .btn:hover { background: var(--accent-soft); }
    .btn-primary {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }
    .btn-primary:hover { opacity: 0.9; background: var(--accent); }
    .btn-danger {
      color: var(--negative);
      border-color: #fecaca;
      padding: 4px 8px;
    }
    .btn-danger:hover { background: #fef2f2; }

    /* Compact KPI Strip */
    .kpi-strip {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 8px;
      padding: 10px 16px;
      border-bottom: 1px solid var(--border);
      background: #fafafa;
    }
    .kpi {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 8px 10px;
    }
    .kpi-label {
      font-size: 10px;
      color: var(--muted);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.02em;
      margin-bottom: 2px;
    }
    .kpi-value {
      font-size: 15px;
      font-weight: 700;
      letter-spacing: -0.02em;
    }
    .kpi-sub {
      font-size: 10px;
      color: var(--muted);
      margin-top: 1px;
    }
    .pos { color: var(--positive); }
    .neg { color: var(--negative); }
    .warn { color: var(--warn); }
    .info { color: var(--info); }

    /* Tabs */
    .tabs {
      display: flex;
      gap: 4px;
      padding: 8px 16px 0;
      border-bottom: 1px solid var(--border);
      background: #fff;
      overflow-x: auto;
    }
    .tab {
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 600;
      color: var(--muted);
      background: transparent;
      border: none;
      border-bottom: 2px solid transparent;
      cursor: pointer;
      white-space: nowrap;
    }
    .tab.active {
      color: var(--text);
      border-bottom-color: var(--accent);
    }
    .panel {
      display: none;
      padding: 14px 16px 18px;
    }
    .panel.active { display: block; }

    /* Compact Overview Charts */
    .charts-grid {
      display: grid;
      grid-template-columns: 1.35fr 1fr;
      gap: 12px;
      margin-bottom: 12px;
    }
    .card {
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px 12px;
      background: #fff;
    }
    .card-title {
      font-size: 12px;
      font-weight: 700;
      margin: 0 0 8px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }
    .chart-box {
      position: relative;
      height: 220px;
    }

    /* Tables & Inputs */
    .table-wrap { overflow-x: auto; }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12px;
    }
    th, td {
      padding: 6px 8px;
      border-bottom: 1px solid var(--border);
      text-align: left;
    }
    th {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.03em;
      color: var(--muted);
      background: #fafafa;
      white-space: nowrap;
    }
    td.num, th.num { text-align: right; }
    input[type="text"], input[type="number"], select {
      width: 100%;
      padding: 6px 8px;
      font-size: 13px;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: #fff;
      color: var(--text);
    }
    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(185px, 1fr));
      gap: 10px;
    }
    .field label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 4px;
    }
    .field small {
      display: block;
      font-size: 10px;
      color: var(--muted);
      margin-top: 3px;
    }
    .lag-buttons {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: 4px;
    }
    .lag-btn {
      min-width: 40px;
      padding: 6px 8px;
      font-size: 12px;
      font-weight: 600;
      border: 1px solid var(--border);
      background: #fff;
      border-radius: 6px;
      cursor: pointer;
    }
    .lag-btn.active {
      background: #171717;
      color: #fff;
      border-color: #171717;
    }
    .row-add {
      display: grid;
      grid-template-columns: 1.5fr 1fr 1fr 0.9fr auto;
      gap: 8px;
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
    }
    .ms-inputs {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 8px;
      margin-top: 8px;
    }
    .saved-note {
      font-size: 11px;
      color: var(--muted);
    }

    @media (max-width: 960px) {
      .kpi-strip { grid-template-columns: repeat(3, 1fr); }
      .charts-grid { grid-template-columns: 1fr; }
      .ms-inputs { grid-template-columns: repeat(4, 1fr); }
      .row-add { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 560px) {
      .kpi-strip { grid-template-columns: repeat(2, 1fr); }
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="header">
      <h1>Spacelore Profit &amp; Cash-Flow Calculator <span style="font-weight:500;color:#6b7280;font-size:12px;">v2 · 6-Phase Hiring</span></h1>
      <div class="header-actions">
        <span class="saved-note" id="saveStatus">Auto-saved locally</span>
        <button class="btn" id="resetBtn">Reset Baseline</button>
      </div>
    </div>

    <div class="kpi-strip" id="kpiStrip"></div>

    <div class="tabs">
      <button class="tab active" data-tab="overview">Overview</button>
      <button class="tab" data-tab="team">Team &amp; Hiring Month</button>
      <button class="tab" data-tab="overheads">Overheads &amp; Costs</button>
      <button class="tab" data-tab="funnel">Funnel &amp; M0–M6</button>
      <button class="tab" data-tab="accuracy">Accuracy &amp; Tax</button>
    </div>

    <!-- OVERVIEW TAB -->
    <div class="panel active" id="panel-overview">
      <div class="charts-grid">
        <div class="card">
          <div class="card-title">
            <span>12-Month Cumulative Cash Flow (Phased vs. Full Day-1)</span>
            <span id="breakevenBadge" style="font-weight:600;font-size:11px;"></span>
          </div>
          <div class="chart-box"><canvas id="cashflowChart"></canvas></div>
        </div>
        <div class="card">
          <div class="card-title">
            <span>Monthly Headcount &amp; Payroll</span>
            <span id="capacityBadge" style="font-weight:600;font-size:11px;"></span>
          </div>
          <div class="chart-box"><canvas id="headcountChart"></canvas></div>
        </div>
      </div>
      <div class="card">
        <div class="card-title">Month-by-Month Summary (Jan–Dec)</div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Month</th>
                <th class="num">Staff</th>
                <th class="num">Payroll</th>
                <th class="num">Cash In</th>
                <th class="num">Total Out</th>
                <th class="num">Tax Reserve</th>
                <th class="num">Net Cash</th>
                <th class="num">Cumulative Cash</th>
              </tr>
            </thead>
            <tbody id="summaryBody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- TEAM TAB -->
    <div class="panel" id="panel-team">
      <div class="card">
        <div class="card-title">
          <span>Individual Staff Roster &amp; Start Month</span>
          <div style="display:flex;gap:6px;flex-wrap:wrap;">
            <button class="btn" id="preset6Phase">Apply 6-Phase Plan</button>
            <button class="btn" id="preset4Phase">Apply 4-Phase Plan</button>
            <button class="btn" id="presetFullJan">Hire All in Jan</button>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Role</th>
                <th style="width:140px;">Salary / Mo (₹)</th>
                <th style="width:130px;">Start Month</th>
                <th style="width:70px;"></th>
              </tr>
            </thead>
            <tbody id="staffBody"></tbody>
          </table>
        </div>
        <div class="row-add">
          <input type="text" id="newStaffName" placeholder="Name (e.g., Architect 5)" />
          <select id="newStaffRole">
            <option>Architect</option>
            <option>Draftsman</option>
            <option>Marketing</option>
            <option>Project Manager</option>
            <option>Founder</option>
            <option>Sales</option>
            <option>Interior Designer</option>
            <option>Other</option>
          </select>
          <input type="number" id="newStaffSalary" placeholder="Salary ₹" min="0" step="1000" value="20000" />
          <select id="newStaffStart"></select>
          <button class="btn btn-primary" id="addStaffBtn">+ Add Staff</button>
        </div>
      </div>
    </div>

    <!-- OVERHEADS TAB -->
    <div class="panel" id="panel-overheads">
      <div class="card" style="margin-bottom:12px;">
        <div class="card-title">
          <span>Fixed Monthly Overheads</span>
          <span id="overheadTotalBadge"></span>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Expense Item</th>
                <th style="width:180px;">Monthly Amount (₹)</th>
                <th style="width:70px;"></th>
              </tr>
            </thead>
            <tbody id="overheadBody"></tbody>
          </table>
        </div>
        <div class="row-add" style="grid-template-columns: 2fr 1fr auto;">
          <input type="text" id="newOhLabel" placeholder="New overhead (e.g., Internet)" />
          <input type="number" id="newOhAmount" placeholder="Amount ₹" min="0" step="500" value="0" />
          <button class="btn btn-primary" id="addOhBtn">+ Add Overhead</button>
        </div>
      </div>

      <div class="card">
        <div class="card-title">Variable &amp; One-Time Costs</div>
        <div class="form-grid">
          <div class="field">
            <label>Variable Cost per Project (₹)</label>
            <input type="number" id="varCostInput" min="0" step="1000" />
            <small>Referrals, hospitality, rework</small>
          </div>
          <div class="field">
            <label>Outsourced Consultant / Project (₹)</label>
            <input type="number" id="consultantInput" min="0" step="1000" />
            <small>Structural, MEP, soil test, 3D</small>
          </div>
          <div class="field">
            <label>One-Time Setup / Capex (Jan ₹)</label>
            <input type="number" id="capexInput" min="0" step="10000" />
            <small>Renovation, workstations, signage</small>
          </div>
          <div class="field">
            <label>Max Projects / Architect / Year</label>
            <input type="number" id="capInput" min="1" max="50" step="1" />
            <small>Annual design capacity cap</small>
          </div>
        </div>
      </div>
    </div>

    <!-- FUNNEL TAB -->
    <div class="panel" id="panel-funnel">
      <div class="card" style="margin-bottom:12px;">
        <div class="card-title">Lead Funnel &amp; Conversion Lag</div>
        <div class="form-grid" style="margin-bottom:12px;">
          <div class="field">
            <label>Leads per Day</label>
            <input type="number" id="leadsInput" min="0" step="0.5" />
          </div>
          <div class="field">
            <label>Days per Month</label>
            <input type="number" id="daysInput" min="1" max="31" step="1" />
          </div>
          <div class="field">
            <label>Conversion Rate (%)</label>
            <input type="number" id="convInput" min="0" max="100" step="0.1" />
          </div>
          <div class="field">
            <label>Avg Project Value (₹)</label>
            <input type="number" id="apvInput" min="0" step="10000" />
          </div>
        </div>
        <div class="field">
          <label>Conversion Lag (Months from Lead to Signing)</label>
          <div class="lag-buttons" id="lagButtons"></div>
        </div>
      </div>

      <div class="card">
        <div class="card-title">
          <span>Payment Milestones M0–M6 (% of project fee)</span>
          <div style="display:flex;gap:6px;flex-wrap:wrap;">
            <button class="btn" id="presetMsSaved">5/20/20/20/20/0/15</button>
            <button class="btn" id="presetMsUpfront">100% Upfront</button>
            <button class="btn" id="presetMsStd">30/20/20/15/15</button>
          </div>
        </div>
        <div class="ms-inputs" id="msInputs"></div>
        <div id="msTotalStatus" style="margin-top:10px;font-size:12px;font-weight:600;"></div>
      </div>
    </div>

    <!-- ACCURACY & TAX TAB -->
    <div class="panel" id="panel-accuracy">
      <div class="card">
        <div class="card-title">Real-World Adjustments, Tax &amp; Cash-Flow Timing</div>
        <div class="form-grid">
          <div class="field">
            <label>Annual Bonus / Increment Reserve (%)</label>
            <input type="number" id="bonusInput" min="0" max="50" step="0.5" />
            <small>e.g. 8.3% ≈ 1 month salary/yr</small>
          </div>
          <div class="field">
            <label>Project Cancellation / Drop-Off (%)</label>
            <input type="number" id="cancelInput" min="0" max="50" step="0.5" />
            <small>Reduces signed projects &amp; inflows</small>
          </div>
          <div class="field">
            <label>Bad Debt / Uncollected Milestone (%)</label>
            <input type="number" id="badDebtInput" min="0" max="30" step="0.5" />
            <small>Withheld final milestone loss</small>
          </div>
          <div class="field">
            <label>Tax Reserve (% of positive cash flow)</label>
            <input type="number" id="taxInput" min="0" max="60" step="1" />
            <small>Set to 0% for pre-tax only</small>
          </div>
          <div class="field">
            <label>Studio Contingency Reserve (%)</label>
            <input type="number" id="contingencyInput" min="0" max="50" step="1" />
            <small>Applied to positive post-tax surplus</small>
          </div>
          <div class="field">
            <label>TDS Held Back on Cash In (%)</label>
            <input type="number" id="tdsInput" min="0" max="20" step="0.5" />
            <small>Reduces immediate cash collected</small>
          </div>
          <div class="field">
            <label>Payment Delay / DSO (Extra Months)</label>
            <select id="dsoInput">
              <option value="0">0 months (on time)</option>
              <option value="1">+1 month late</option>
              <option value="2">+2 months late</option>
            </select>
            <small>Shifts M0–M6 inflows later</small>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    const STORAGE_KEY = "spacelore_profit_calc_v2_6phase";
    const MONTHS = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
    const PHASE_6 = { 1:0, 2:2, 3:5, 4:9, 5:2, 6:3, 7:5, 8:9, 9:0, 10:7, 11:3, 12:0, 13:0, 14:0 };
    const PHASE_4 = { 1:0, 2:0, 3:6, 4:9, 5:0, 6:3, 7:6, 8:9, 9:0, 10:6, 11:3, 12:0, 13:0, 14:0 };

    const DEFAULT_STATE = {
      activeTab: "overview",
      staff: [
        { id: 1, name: "Architect 1", role: "Architect", salary: 20000, start_month: 0 },
        { id: 2, name: "Architect 2", role: "Architect", salary: 20000, start_month: 2 },
        { id: 3, name: "Architect 3", role: "Architect", salary: 20000, start_month: 5 },
        { id: 4, name: "Architect 4", role: "Architect", salary: 20000, start_month: 9 },
        { id: 5, name: "Draftsman 1", role: "Draftsman", salary: 15000, start_month: 2 },
        { id: 6, name: "Draftsman 2", role: "Draftsman", salary: 15000, start_month: 3 },
        { id: 7, name: "Draftsman 3", role: "Draftsman", salary: 15000, start_month: 5 },
        { id: 8, name: "Draftsman 4", role: "Draftsman", salary: 15000, start_month: 9 },
        { id: 9, name: "Marketing Staff 1", role: "Marketing", salary: 20000, start_month: 0 },
        { id: 10, name: "Marketing Staff 2", role: "Marketing", salary: 20000, start_month: 7 },
        { id: 11, name: "Project Manager 1", role: "Project Manager", salary: 30000, start_month: 3 },
        { id: 12, name: "Founder 1", role: "Founder", salary: 50000, start_month: 0 },
        { id: 13, name: "Founder 2", role: "Founder", salary: 50000, start_month: 0 },
        { id: 14, name: "Sales Staff 1", role: "Sales", salary: 20000, start_month: 0 }
      ],
      overheads: [
        { id: 1, label: "Office Rent", amount: 23000 },
        { id: 2, label: "Office Expense", amount: 20000 },
        { id: 3, label: "Marketing Expense", amount: 20000 },
        { id: 4, label: "Software & Cloud Subscriptions", amount: 5000 },
        { id: 5, label: "Hardware Depreciation & Maintenance", amount: 0 },
        { id: 6, label: "Statutory, CA & Compliance", amount: 0 },
        { id: 7, label: "Site Visits & Travel", amount: 10000 }
      ],
      extra: {
        variable_cost_per_project: 0,
        consultant_cost_per_project: 30000,
        setup_capex: 0,
        tax_reserve_pct: 25,
        max_projects_per_architect_year: 12,
        bonus_reserve_pct: 0,
        cancellation_pct: 0,
        bad_debt_pct: 0,
        contingency_pct: 0,
        tds_pct: 0,
        dso_months: 0
      },
      milestones: [5, 20, 20, 20, 20, 0, 15],
      funnel: {
        leads_per_day: 10,
        days_per_month: 30,
        conv_rate_pct: 2.0,
        avg_project_value: 450000,
        lag_months: 3
      }
    };

    let state = loadState();
    let cashflowChart = null;
    let headcountChart = null;

    function escHtml(str) {
      return String(str).replace(/&/g, "&amp;").replace(/"/g, "&quot;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          return { ...DEFAULT_STATE, ...parsed, extra: { ...DEFAULT_STATE.extra, ...(parsed.extra || {}) } };
        }
      } catch (e) {}
      return JSON.parse(JSON.stringify(DEFAULT_STATE));
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        document.getElementById("saveStatus").textContent = "Saved locally";
      } catch (e) {}
    }

    function fmtINR(n) {
      const sign = n < 0 ? "-" : "";
      return sign + "₹" + Math.round(Math.abs(n)).toLocaleString("en-IN");
    }

    function simulate(usePhased) {
      const overheadMonthly = state.overheads.reduce((a, o) => a + (Number(o.amount) || 0), 0);
      const cancelFactor = 1 - Math.min(1, (Number(state.extra.cancellation_pct) || 0) / 100);
      const badDebtFactor = 1 - Math.min(1, (Number(state.extra.bad_debt_pct) || 0) / 100);
      const tdsFactor = 1 - Math.min(1, (Number(state.extra.tds_pct) || 0) / 100);
      const bonusPct = (Number(state.extra.bonus_reserve_pct) || 0) / 100;
      const taxPct = (Number(state.extra.tax_reserve_pct) || 0) / 100;
      const contPct = (Number(state.extra.contingency_pct) || 0) / 100;
      const lag = Math.max(0, Math.min(9, parseInt(state.funnel.lag_months, 10) || 0));
      const dso = Math.max(0, Math.min(2, parseInt(state.extra.dso_months, 10) || 0));
      const capex = Number(state.extra.setup_capex) || 0;

      const leadsPerMonth = (Number(state.funnel.leads_per_day) || 0) * (Number(state.funnel.days_per_month) || 0);
      const projectsSteady = leadsPerMonth * ((Number(state.funnel.conv_rate_pct) || 0) / 100) * cancelFactor;
      const bookedRevSteady = projectsSteady * (Number(state.funnel.avg_project_value) || 0) * badDebtFactor;
      const varPerProj = (Number(state.extra.variable_cost_per_project) || 0) + (Number(state.extra.consultant_cost_per_project) || 0);

      const msSum = state.milestones.reduce((a, b) => a + (Number(b) || 0), 0);
      const rows = [];
      let cum = 0;

      for (let i = 0; i < 12; i++) {
        const active = state.staff.filter(s => usePhased ? (Number(s.start_month) || 0) <= i : true);
        const hc = active.length;
        const payroll = active.reduce((a, s) => a + (Number(s.salary) || 0), 0);
        const bonus = payroll * bonusPct;
        const signedProj = i >= lag ? projectsSteady : 0;
        const varCost = signedProj * varPerProj;
        const totalOut = payroll + bonus + overheadMonthly + varCost + (i === 0 ? capex : 0);

        let inflow = 0;
        if (msSum > 0) {
          for (let m = 0; m < state.milestones.length; m++) {
            if (i - m - dso >= lag) {
              inflow += bookedRevSteady * ((Number(state.milestones[m]) || 0) / msSum) * tdsFactor;
            }
          }
        }
        const netOp = inflow - totalOut;
        const tax = Math.max(0, netOp * taxPct);
        const postTax = netOp - tax;
        const cont = Math.max(0, postTax * contPct);
        const net = postTax - cont;
        cum += net;
        rows.push({ month: MONTHS[i], hc, payroll, inflow, totalOut, tax, net, cum });
      }
      const peakBuffer = Math.max(0, -Math.min(0, ...rows.map(r => r.cum)));
      const beIdx = rows.findIndex(r => r.cum >= 0);
      return { rows, peakBuffer, projectsSteady, bookedRevSteady, overheadMonthly, beMonth: beIdx >= 0 ? MONTHS[beIdx] : "Year 2" };
    }

    function updateAll() {
      const phased = simulate(true);
      const full = simulate(false);
      const saved = full.peakBuffer - phased.peakBuffer;
      const archCount = state.staff.filter(s => s.role.trim().toLowerCase() === "architect").length;
      const cap = archCount * (Number(state.extra.max_projects_per_architect_year) || 0);
      const annualProj = phased.projectsSteady * 12;

      document.getElementById("kpiStrip").innerHTML = `
        <div class="kpi">
          <div class="kpi-label">Phased Peak Buffer</div>
          <div class="kpi-value warn">${fmtINR(phased.peakBuffer)}</div>
          <div class="kpi-sub">vs ${fmtINR(full.peakBuffer)} full</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Buffer Saved</div>
          <div class="kpi-value ${saved >= 0 ? 'pos' : 'neg'}">${fmtINR(saved)}</div>
          <div class="kpi-sub">Phased vs Day-1</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Jan Start Team</div>
          <div class="kpi-value">${phased.rows[0].hc} staff</div>
          <div class="kpi-sub">${fmtINR(phased.rows[0].payroll)}/mo</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Dec Team</div>
          <div class="kpi-value">${phased.rows[11].hc} staff</div>
          <div class="kpi-sub">${fmtINR(phased.rows[11].payroll)}/mo</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Dec Cumulative</div>
          <div class="kpi-value ${phased.rows[11].cum >= 0 ? 'pos' : 'neg'}">${fmtINR(phased.rows[11].cum)}</div>
          <div class="kpi-sub">After tax &amp; reserves</div>
        </div>
        <div class="kpi">
          <div class="kpi-label">Steady Booked Rev</div>
          <div class="kpi-value">${fmtINR(phased.bookedRevSteady)}</div>
          <div class="kpi-sub">${phased.projectsSteady.toFixed(1)} proj/mo</div>
        </div>
      `;

      document.getElementById("breakevenBadge").textContent = `Cumulative positive: ${phased.beMonth}`;
      document.getElementById("capacityBadge").textContent = `${annualProj.toFixed(0)} / ${cap} proj/yr cap`;
      document.getElementById("capacityBadge").className = annualProj <= cap ? "pos" : "neg";

      document.getElementById("summaryBody").innerHTML = phased.rows.map(r => `
        <tr>
          <td><strong>${r.month}</strong></td>
          <td class="num">${r.hc}</td>
          <td class="num">${fmtINR(r.payroll)}</td>
          <td class="num">${fmtINR(r.inflow)}</td>
          <td class="num">${fmtINR(r.totalOut)}</td>
          <td class="num">${fmtINR(r.tax)}</td>
          <td class="num ${r.net >= 0 ? 'pos' : 'neg'}">${fmtINR(r.net)}</td>
          <td class="num ${r.cum >= 0 ? 'pos' : 'neg'}"><strong>${fmtINR(r.cum)}</strong></td>
        </tr>
      `).join("");

      const ctxC = document.getElementById("cashflowChart").getContext("2d");
      if (cashflowChart) cashflowChart.destroy();
      cashflowChart = new Chart(ctxC, {
        type: "line",
        data: {
          labels: MONTHS,
          datasets: [
            { label: "Phased Hiring", data: phased.rows.map(r => r.cum), borderColor: "#171717", backgroundColor: "rgba(23,23,23,0.08)", fill: true, tension: 0.25, pointRadius: 3 },
            { label: "All Staff from Jan", data: full.rows.map(r => r.cum), borderColor: "#9ca3af", borderDash: [5, 4], fill: false, tension: 0.25, pointRadius: 2 },
            { label: "₹0 Break-even", data: Array(12).fill(0), borderColor: "#b91c1c", borderDash: [2, 2], pointRadius: 0, borderWidth: 1 }
          ]
        },
        options: {
          responsive: true, maintainAspectRatio: false, animation: false,
          plugins: { tooltip: { callbacks: { label: ctx => `${ctx.dataset.label}: ${fmtINR(ctx.raw)}` } } },
          scales: { y: { ticks: { callback: v => "₹" + (v / 100000).toFixed(0) + "L", font: { size: 10 } } }, x: { ticks: { font: { size: 10 } } } }
        }
      });

      const ctxH = document.getElementById("headcountChart").getContext("2d");
      if (headcountChart) headcountChart.destroy();
      headcountChart = new Chart(ctxH, {
        type: "bar",
        data: {
          labels: MONTHS,
          datasets: [{ label: "Monthly Payroll (₹)", data: phased.rows.map(r => r.payroll), backgroundColor: "#171717", borderRadius: 4 }]
        },
        options: {
          responsive: true, maintainAspectRatio: false, animation: false,
          plugins: { legend: { display: false }, tooltip: { callbacks: { label: ctx => `Payroll: ${fmtINR(ctx.raw)} (${phased.rows[ctx.dataIndex].hc} staff)` } } },
          scales: { y: { ticks: { callback: v => "₹" + (v / 100000).toFixed(1) + "L", font: { size: 10 } } }, x: { ticks: { font: { size: 10 } } } }
        }
      });

      saveState();
    }

    function monthOptions(selected) {
      return MONTHS.map((m, idx) => `<option value="${idx}" ${Number(selected) === idx ? "selected" : ""}>${m}</option>`).join("");
    }

    function renderStaff() {
      const tbody = document.getElementById("staffBody");
      tbody.innerHTML = state.staff.map(s => `
        <tr>
          <td><input type="text" value="${escHtml(s.name)}" data-id="${s.id}" data-field="name" class="staff-edit" /></td>
          <td><input type="text" value="${escHtml(s.role)}" data-id="${s.id}" data-field="role" class="staff-edit" /></td>
          <td><input type="number" value="${s.salary}" min="0" step="1000" data-id="${s.id}" data-field="salary" class="staff-edit" /></td>
          <td><select data-id="${s.id}" data-field="start_month" class="staff-edit">${monthOptions(s.start_month)}</select></td>
          <td style="text-align:right;"><button class="btn btn-danger staff-del" data-id="${s.id}">Del</button></td>
        </tr>
      `).join("");
      tbody.querySelectorAll(".staff-edit").forEach(el => {
        el.addEventListener("input", e => {
          const item = state.staff.find(x => x.id === Number(e.target.dataset.id));
          if (!item) return;
          const f = e.target.dataset.field;
          item[f] = (f === "salary" || f === "start_month") ? Number(e.target.value) || 0 : e.target.value;
          updateAll();
        });
      });
      tbody.querySelectorAll(".staff-del").forEach(btn => {
        btn.addEventListener("click", e => {
          state.staff = state.staff.filter(x => x.id !== Number(e.target.dataset.id));
          renderStaff(); updateAll();
        });
      });
      document.getElementById("newStaffStart").innerHTML = monthOptions(0);
    }

    function renderOverheads() {
      const tbody = document.getElementById("overheadBody");
      tbody.innerHTML = state.overheads.map(o => `
        <tr>
          <td><input type="text" value="${escHtml(o.label)}" data-id="${o.id}" data-field="label" class="oh-edit" /></td>
          <td><input type="number" value="${o.amount}" min="0" step="500" data-id="${o.id}" data-field="amount" class="oh-edit" /></td>
          <td style="text-align:right;"><button class="btn btn-danger oh-del" data-id="${o.id}">Del</button></td>
        </tr>
      `).join("");
      const total = state.overheads.reduce((a, o) => a + (Number(o.amount) || 0), 0);
      document.getElementById("overheadTotalBadge").textContent = `${fmtINR(total)}/mo`;

      document.getElementById("varCostInput").value = state.extra.variable_cost_per_project;
      document.getElementById("consultantInput").value = state.extra.consultant_cost_per_project;
      document.getElementById("capexInput").value = state.extra.setup_capex;
      document.getElementById("capInput").value = state.extra.max_projects_per_architect_year;

      tbody.querySelectorAll(".oh-edit").forEach(el => {
        el.addEventListener("input", e => {
          const item = state.overheads.find(x => x.id === Number(e.target.dataset.id));
          if (!item) return;
          const f = e.target.dataset.field;
          item[f] = f === "amount" ? Number(e.target.value) || 0 : e.target.value;
          const t = state.overheads.reduce((a, o) => a + (Number(o.amount) || 0), 0);
          document.getElementById("overheadTotalBadge").textContent = `${fmtINR(t)}/mo`;
          updateAll();
        });
      });
      tbody.querySelectorAll(".oh-del").forEach(btn => {
        btn.addEventListener("click", e => {
          state.overheads = state.overheads.filter(x => x.id !== Number(e.target.dataset.id));
          renderOverheads(); updateAll();
        });
      });
    }

    function renderFunnel() {
      document.getElementById("leadsInput").value = state.funnel.leads_per_day;
      document.getElementById("daysInput").value = state.funnel.days_per_month;
      document.getElementById("convInput").value = state.funnel.conv_rate_pct;
      document.getElementById("apvInput").value = state.funnel.avg_project_value;

      const lagWrap = document.getElementById("lagButtons");
      lagWrap.innerHTML = Array.from({ length: 10 }, (_, i) =>
        `<button class="lag-btn ${state.funnel.lag_months === i ? 'active' : ''}" data-lag="${i}">${i} mo</button>`
      ).join("");
      lagWrap.querySelectorAll(".lag-btn").forEach(b => {
        b.addEventListener("click", () => {
          state.funnel.lag_months = Number(b.dataset.lag);
          renderFunnel(); updateAll();
        });
      });
      renderMilestones();
    }

    function renderMilestones() {
      const apv = Number(state.funnel.avg_project_value) || 0;
      const msWrap = document.getElementById("msInputs");
      msWrap.innerHTML = state.milestones.map((val, i) => `
        <div class="field">
          <label>M${i} (${fmtINR(apv * val / 100)})</label>
          <input type="number" min="0" max="100" step="1" value="${val}" data-ms="${i}" class="ms-edit" />
        </div>
      `).join("");
      msWrap.querySelectorAll(".ms-edit").forEach(inp => {
        inp.addEventListener("input", e => {
          state.milestones[Number(e.target.dataset.ms)] = Number(e.target.value) || 0;
          updateMsStatus();
          updateAll();
        });
      });
      updateMsStatus();
    }

    function updateMsStatus() {
      const sum = state.milestones.reduce((a, b) => a + (Number(b) || 0), 0);
      const st = document.getElementById("msTotalStatus");
      if (Math.abs(sum - 100) < 0.01) {
        st.textContent = `Milestone Total: ${sum.toFixed(0)}% (Valid)`;
        st.className = "pos";
      } else {
        st.textContent = `Milestone Total: ${sum.toFixed(0)}% (Normalized automatically in cash flow)`;
        st.className = "warn";
      }
    }

    function renderAccuracy() {
      document.getElementById("bonusInput").value = state.extra.bonus_reserve_pct;
      document.getElementById("cancelInput").value = state.extra.cancellation_pct;
      document.getElementById("badDebtInput").value = state.extra.bad_debt_pct;
      document.getElementById("taxInput").value = state.extra.tax_reserve_pct;
      document.getElementById("contingencyInput").value = state.extra.contingency_pct;
      document.getElementById("tdsInput").value = state.extra.tds_pct;
      document.getElementById("dsoInput").value = state.extra.dso_months;
    }

    function setActiveTab(tabName) {
      document.querySelectorAll(".tab").forEach(x => x.classList.toggle("active", x.dataset.tab === tabName));
      document.querySelectorAll(".panel").forEach(x => x.classList.toggle("active", x.id === "panel-" + tabName));
      state.activeTab = tabName;
      saveState();
    }

    // Event bindings
    document.querySelectorAll(".tab").forEach(t => t.addEventListener("click", () => setActiveTab(t.dataset.tab)));

    document.getElementById("addStaffBtn").addEventListener("click", () => {
      const name = document.getElementById("newStaffName").value.trim() || `Staff ${state.staff.length + 1}`;
      const role = document.getElementById("newStaffRole").value;
      const salary = Number(document.getElementById("newStaffSalary").value) || 0;
      const start_month = Number(document.getElementById("newStaffStart").value) || 0;
      const nextId = state.staff.reduce((m, s) => Math.max(m, s.id), 0) + 1;
      state.staff.push({ id: nextId, name, role, salary, start_month });
      document.getElementById("newStaffName").value = "";
      renderStaff(); updateAll();
    });

    document.getElementById("addOhBtn").addEventListener("click", () => {
      const label = document.getElementById("newOhLabel").value.trim() || "Other Overhead";
      const amount = Number(document.getElementById("newOhAmount").value) || 0;
      const nextId = state.overheads.reduce((m, o) => Math.max(m, o.id), 0) + 1;
      state.overheads.push({ id: nextId, label, amount });
      document.getElementById("newOhLabel").value = "";
      document.getElementById("newOhAmount").value = "0";
      renderOverheads(); updateAll();
    });

    document.getElementById("preset6Phase").addEventListener("click", () => {
      state.staff.forEach(s => { if (PHASE_6[s.id] !== undefined) s.start_month = PHASE_6[s.id]; });
      renderStaff(); updateAll();
    });
    document.getElementById("preset4Phase").addEventListener("click", () => {
      state.staff.forEach(s => { if (PHASE_4[s.id] !== undefined) s.start_month = PHASE_4[s.id]; });
      renderStaff(); updateAll();
    });
    document.getElementById("presetFullJan").addEventListener("click", () => {
      state.staff.forEach(s => { s.start_month = 0; });
      renderStaff(); updateAll();
    });

    ["varCostInput","consultantInput","capexInput","capInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", () => {
        state.extra.variable_cost_per_project = Number(document.getElementById("varCostInput").value) || 0;
        state.extra.consultant_cost_per_project = Number(document.getElementById("consultantInput").value) || 0;
        state.extra.setup_capex = Number(document.getElementById("capexInput").value) || 0;
        state.extra.max_projects_per_architect_year = Number(document.getElementById("capInput").value) || 1;
        updateAll();
      });
    });

    ["leadsInput","daysInput","convInput","apvInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", () => {
        state.funnel.leads_per_day = Number(document.getElementById("leadsInput").value) || 0;
        state.funnel.days_per_month = Number(document.getElementById("daysInput").value) || 1;
        state.funnel.conv_rate_pct = Number(document.getElementById("convInput").value) || 0;
        state.funnel.avg_project_value = Number(document.getElementById("apvInput").value) || 0;
        renderMilestones();
        updateAll();
      });
    });

    ["bonusInput","cancelInput","badDebtInput","taxInput","contingencyInput","tdsInput","dsoInput"].forEach(id => {
      document.getElementById(id).addEventListener("input", () => {
        state.extra.bonus_reserve_pct = Number(document.getElementById("bonusInput").value) || 0;
        state.extra.cancellation_pct = Number(document.getElementById("cancelInput").value) || 0;
        state.extra.bad_debt_pct = Number(document.getElementById("badDebtInput").value) || 0;
        state.extra.tax_reserve_pct = Number(document.getElementById("taxInput").value) || 0;
        state.extra.contingency_pct = Number(document.getElementById("contingencyInput").value) || 0;
        state.extra.tds_pct = Number(document.getElementById("tdsInput").value) || 0;
        state.extra.dso_months = Number(document.getElementById("dsoInput").value) || 0;
        updateAll();
      });
    });

    document.getElementById("presetMsSaved").addEventListener("click", () => {
      state.milestones = [5, 20, 20, 20, 20, 0, 15]; renderMilestones(); updateAll();
    });
    document.getElementById("presetMsUpfront").addEventListener("click", () => {
      state.milestones = [100, 0, 0, 0, 0, 0, 0]; renderMilestones(); updateAll();
    });
    document.getElementById("presetMsStd").addEventListener("click", () => {
      state.milestones = [30, 20, 20, 15, 15, 0, 0]; renderMilestones(); updateAll();
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      state = JSON.parse(JSON.stringify(DEFAULT_STATE));
      renderStaff(); renderOverheads(); renderFunnel(); renderAccuracy(); setActiveTab("overview"); updateAll();
    });

    // Init
    renderStaff();
    renderOverheads();
    renderFunnel();
    renderAccuracy();
    setActiveTab(state.activeTab || "overview");
    updateAll();
  </script>
</body>
</html>
