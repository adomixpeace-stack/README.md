<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SpendWise — Dashboard Shell</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700&display=swap"
    rel="stylesheet"
  />
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="dashboard-shell">
    <aside class="sidebar" aria-label="Primary Navigation">
      <div class="brand-block">
        <span class="brand-mark" aria-hidden="true">SW</span>
        <span class="brand-name">SpendWise</span>
      </div>

      <nav class="nav-list">
        <a href="#overview" class="nav-item is-active" aria-current="page">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Overview</span>
        </a>
        <a href="#categories" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Categories</span>
        </a>
        <a href="#budgets" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Monthly Budgets</span>
        </a>
        <a href="#savings" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Savings Goals</span>
        </a>
        <a href="#reports" class="nav-item">
          <span class="nav-dot" aria-hidden="true"></span>
          <span>Reports</span>
        </a>
      </nav>
    </aside>

    <div class="workspace">
      <header class="topbar" id="overview">
        <div class="header-titles">
          <h1 class="page-title">SpendWise Dashboard</h1>
          <p class="page-subtitle">December 2026 Budget Overview</p>
        </div>

        <div class="header-summary">
          <div class="summary-pill">
            <span class="summary-label">Total Budget</span>
            <strong class="summary-value">$2,400.00</strong>
          </div>
          <div class="summary-pill">
            <span class="summary-label">Spent to Date</span>
            <strong class="summary-value">$1,565.00</strong>
          </div>
        </div>
      </header>

      <main class="main-content" id="categories">
        <section class="cards-section" aria-label="Spending Categories">
          <div class="cards-grid">
            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Food</h2>
                <span class="card-badge">68% used</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$340.00</span>
                <span class="amount-limit">of $500.00</span>
              </div>
              <div class="card-footer">
                <span>Groceries &amp; dining</span>
                <span>$160.00 left</span>
              </div>
            </article>

            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Transport</h2>
                <span class="card-badge">55% used</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$110.00</span>
                <span class="amount-limit">of $200.00</span>
              </div>
              <div class="card-footer">
                <span>Transit pass &amp; fuel</span>
                <span>$90.00 left</span>
              </div>
            </article>

            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Rent</h2>
                <span class="card-badge">100% paid</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$750.00</span>
                <span class="amount-limit">of $750.00</span>
              </div>
              <div class="card-footer">
                <span>Monthly housing</span>
                <span>Settled</span>
              </div>
            </article>

            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Entertainment</h2>
                <span class="card-badge">45% used</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$90.00</span>
                <span class="amount-limit">of $200.00</span>
              </div>
              <div class="card-footer">
                <span>Movies &amp; hobbies</span>
                <span>$110.00 left</span>
              </div>
            </article>

            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Savings</h2>
                <span class="card-badge">80% target</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$320.00</span>
                <span class="amount-limit">of $400.00 goal</span>
              </div>
              <div class="card-footer">
                <span>Emergency reserve</span>
                <span>$80.00 to goal</span>
              </div>
            </article>

            <article class="category-card" tabindex="0">
              <div class="card-top">
                <h2 class="card-title">Utilities</h2>
                <span class="card-badge">56% used</span>
              </div>
              <div class="card-metric">
                <span class="amount-spent">$195.00</span>
                <span class="amount-limit">of $350.00</span>
              </div>
              <div class="card-footer">
                <span>Electricity, water &amp; data</span>
                <span>$155.00 left</span>
              </div>
            </article>
          </div>
        </section>
      </main>
    </div>
  </div>
</body>
</html>
:root {
  --brand: #0f766e;
  --accent: #d97706;
  --bg-surface: #f1f5f9;
  --bg-card: #ffffff;
  --bg-subtle: #f8fafc;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --border-color: #cbd5e1;
  --shadow-card: 0 2px 6px rgba(15, 23, 42, 0.06);
  --shadow-card-hover: 0 10px 20px rgba(15, 23, 42, 0.12);
  --font-heading: "Plus Jakarta Sans", Arial, sans-serif;
  --font-body: "Inter", Arial, sans-serif;
}

@media (prefers-color-scheme: dark) {
  :root {
    --brand: #2dd4bf;
    --accent: #fbbf24;
    --bg-surface: #0b1120;
    --bg-card: #111827;
    --bg-subtle: #1e293b;
    --text-primary: #f8fafc;
    --text-secondary: #94a3b8;
    --border-color: #334155;
    --shadow-card: 0 2px 6px rgba(0, 0, 0, 0.35);
    --shadow-card-hover: 0 10px 22px rgba(0, 0, 0, 0.55);
  }
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: var(--font-body);
  background-color: var(--bg-surface);
  color: var(--text-primary);
  line-height: 1.5;
}

/* Overall page layout using CSS Grid */
.dashboard-shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 240px 1fr;
}

/* Sidebar */
.sidebar {
  background-color: var(--bg-card);
  border-right: 1px solid var(--border-color);
  padding: 24px 16px;
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.brand-block {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 4px 8px;
}

.brand-mark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 36px;
  height: 36px;
  border-radius: 8px;
  background-color: var(--brand);
  color: var(--bg-surface);
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 0.95rem;
}

.brand-name {
  font-family: var(--font-heading);
  font-weight: 700;
  font-size: 1.15rem;
  color: var(--text-primary);
}

.nav-list {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

/* Flexbox inside sidebar navigation items */
.nav-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 10px 12px;
  border-radius: 8px;
  text-decoration: none;
  color: var(--text-secondary);
  font-weight: 500;
  font-size: 0.95rem;
  transition: background-color 180ms ease, color 180ms ease;
}

.nav-item:hover,
.nav-item:focus-visible {
  background-color: var(--bg-subtle);
  color: var(--text-primary);
  outline: 2px solid var(--brand);
  outline-offset: -2px;
}

.nav-item.is-active {
  background-color: var(--bg-subtle);
  color: var(--brand);
  font-weight: 600;
}

.nav-dot {
  width: 8px;
  height: 8px;
  border-radius: 999px;
  background-color: var(--accent);
  flex-shrink: 0;
}

/* Main workspace area */
.workspace {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

/* Flexbox inside header */
.topbar {
  background-color: var(--bg-card);
  border-bottom: 1px solid var(--border-color);
  padding: 20px 28px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 16px;
}

.page-title {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--text-primary);
}

.page-subtitle {
  margin: 4px 0 0;
  font-size: 0.9rem;
  color: var(--text-secondary);
}

.header-summary {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.summary-pill {
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  border-radius: 10px;
  padding: 8px 14px;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.summary-label {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.summary-value {
  font-family: var(--font-heading);
  font-size: 1rem;
  color: var(--brand);
}

/* Cards container */
.main-content {
  padding: 28px;
}

.cards-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 20px;
}

/* Flexbox inside each dashboard card + hover/focus micro-interaction */
.category-card {
  background-color: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: 12px;
  padding: 20px;
  box-shadow: var(--shadow-card);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 14px;
  transition: transform 200ms ease, box-shadow 200ms ease, border-color 200ms ease;
}

.category-card:hover,
.category-card:focus-visible {
  transform: translateY(-4px);
  box-shadow: var(--shadow-card-hover);
  border-color: var(--brand);
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

.card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.card-title {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 1.05rem;
  font-weight: 600;
  color: var(--text-primary);
}

.card-badge {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent);
  background-color: var(--bg-subtle);
  border: 1px solid var(--border-color);
  padding: 3px 8px;
  border-radius: 999px;
  white-space: nowrap;
}

.card-metric {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 8px;
}

.amount-spent {
  font-family: var(--font-heading);
  font-size: 1.4rem;
  font-weight: 700;
  color: var(--brand);
}

.amount-limit {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.card-footer {
  padding-top: 12px;
  border-top: 1px solid var(--border-color);
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  font-size: 0.825rem;
  color: var(--text-secondary);
}

/* Collapse into a single-column layout below 768px */
@media (max-width: 767.98px) {
  .dashboard-shell {
    grid-template-columns: 1fr;
  }

  .sidebar {
    border-right: none;
    border-bottom: 1px solid var(--border-color);
    padding: 16px;
    gap: 14px;
  }

  .nav-list {
    flex-direction: row;
    flex-wrap: wrap;
  }

  .topbar {
    padding: 16px;
  }

  .main-content {
    padding: 16px;
  }

  .cards-grid {
    grid-template-columns: 1fr;
  }
}
