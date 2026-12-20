
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#eef2ff">
<title>お給料・年間収入管理</title>

<style>
:root {
  --main: #5367d9;
  --main-light: #eef0ff;
  --green: #159765;
  --red: #dc5151;
  --bg: #f4f6fb;
  --text: #252a3a;
  --muted: #858b9c;
  --border: #e6e9f1;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 16px;
  padding-bottom: calc(30px + env(safe-area-inset-bottom));
  background: var(--bg);
  color: var(--text);
  font-family: -apple-system, BlinkMacSystemFont, "Hiragino Kaku Gothic ProN",
    "Noto Sans JP", sans-serif;
  -webkit-text-size-adjust: 100%;
}

.container {
  width: 100%;
  max-width: 720px;
  margin: 0 auto;
}

.header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 5px 0 20px;
}

.app-icon {
  width: 48px;
  height: 48px;
  border-radius: 15px;
  background: var(--main-light);
  display: grid;
  place-items: center;
  font-size: 26px;
  flex-shrink: 0;
}

h1 {
  font-size: 21px;
  margin: 0;
  font-weight: 750;
}

.header-sub {
  font-size: 12px;
  color: var(--muted);
  margin-top: 4px;
}

.panel {
  background: white;
  border-radius: 16px;
  padding: 17px;
  margin-bottom: 15px;
  box-shadow: 0 3px 12px rgba(35, 45, 90, .045);
  min-width: 0;
}

h2 {
  font-size: 16px;
  margin: 0 0 15px;
  display: flex;
  align-items: center;
  gap: 8px;
}

.section-icon {
  font-size: 19px;
}

label, .muted {
  color: var(--muted);
  font-size: 12px;
}

input, button {
  font: inherit;
}

input {
  min-width: 0;
  width: 100%;
  padding: 11px 10px;
  border: 1px solid var(--border);
  border-radius: 9px;
  background: #fff;
  color: var(--text);
  font-size: 15px;
}

input:focus {
  outline: 2px solid rgba(83, 103, 217, .2);
  border-color: var(--main);
}

button {
  border: 0;
  border-radius: 10px;
  padding: 11px 14px;
  cursor: pointer;
  background: #edf0f7;
  color: var(--text);
  font-size: 14px;
  font-weight: 600;
  touch-action: manipulation;
}

button:active {
  transform: scale(.98);
}

.primary {
  background: var(--main);
  color: white;
}

.month-select {
  display: flex;
  align-items: center;
  gap: 12px;
}

.month-select strong {
  white-space: nowrap;
  font-size: 14px;
}

.month-select input {
  max-width: 210px;
}

.help {
  margin: 9px 0 0;
  line-height: 1.6;
}

.limit-input {
  margin: 8px 0 17px;
}

.annual-total {
  font-size: clamp(27px, 7vw, 34px);
  font-weight: 800;
  letter-spacing: -.5px;
  margin: 5px 0 15px;
  overflow-wrap: anywhere;
}

.remaining {
  font-size: clamp(20px, 5vw, 24px);
  font-weight: 750;
  color: var(--green);
  margin-top: 5px;
  overflow-wrap: anywhere;
}

.remaining.over {
  color: var(--red);
}

.progress {
  width: 100%;
  height: 13px;
  background: #edf0f5;
  border-radius: 20px;
  overflow: hidden;
  margin: 15px 0 8px;
}

.progress-fill {
  height: 100%;
  width: 0%;
  background: var(--green);
  border-radius: 20px;
  transition: width .25s;
}

.progress-text {
  text-align: right;
  font-size: 12px;
  color: var(--muted);
}

.category {
  border-bottom: 1px solid var(--border);
  padding-bottom: 17px;
  margin-bottom: 17px;
}

.category:last-child {
  border-bottom: 0;
}

.category-title {
  display: flex;
  gap: 8px;
  align-items: center;
  margin-bottom: 12px;
}

.category-title input {
  font-weight: 700;
  background: #f8f9fc;
}

.entry-labels,
.entry {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(112px, .82fr) minmax(0, 1fr) 34px;
  gap: 6px;
  align-items: center;
}

.entry-labels {
  margin-bottom: 5px;
  padding: 0 2px;
}

.entry-labels span {
  font-size: 10px;
  color: var(--muted);
}

.entry {
  margin-bottom: 8px;
}

.entry input {
  padding: 10px 7px;
  font-size: 13px;
}

.entry input[type="date"] {
  font-size: 12px;
  padding-left: 4px;
  padding-right: 2px;
}

.delete {
  background: #fff0f0;
  color: var(--red);
  width: 34px;
  height: 38px;
  padding: 0;
  font-size: 17px;
}

.add-row {
  background: var(--main-light);
  color: var(--main);
  margin-top: 4px;
  padding: 9px 12px;
}

.subtotal {
  text-align: right;
  font-weight: 700;
  font-size: 13px;
  margin-top: 10px;
}

.category-add {
  width: 100%;
  margin-top: 3px;
  padding: 13px;
}

.month-total {
  font-size: 27px;
  font-weight: 800;
  color: var(--main);
  text-align: right;
  overflow-wrap: anywhere;
}

.month-row {
  display: grid;
  grid-template-columns: 55px minmax(0, 1fr) auto;
  align-items: center;
  gap: 8px;
  padding: 12px 0;
  border-bottom: 1px solid var(--border);
}

.month-row:last-child {
  border-bottom: 0;
}

.month-row strong {
  font-size: 14px;
}

.month-amount {
  text-align: right;
  font-size: 14px;
  font-weight: 650;
  overflow-wrap: anywhere;
}

.month-row button {
  padding: 8px 12px;
  background: var(--main-light);
  color: var(--main);
  font-size: 12px;
}

.empty {
  font-size: 13px;
  color: var(--muted);
  padding: 8px 0;
}

.note {
  font-size: 11px;
  line-height: 1.7;
  color: var(--muted);
  margin: 12px 0 0;
}

@media (max-width: 420px) {
  body {
    padding: 10px;
    padding-bottom: calc(25px + env(safe-area-inset-bottom));
  }

  .panel {
    padding: 13px;
    border-radius: 14px;
  }

  h1 {
    font-size: 19px;
  }

  .entry-labels,
  .entry {
    grid-template-columns: minmax(0, 1fr) 102px minmax(0, 1fr) 30px;
    gap: 4px;
  }

  .entry input {
    font-size: 12px;
    padding: 10px 5px;
  }

  .entry input[type="date"] {
    font-size: 11px;
  }

  .delete {
    width: 30px;
  }

  .month-select {
    gap: 8px;
  }

  .month-select input {
    max-width: none;
  }
}

@media (max-width: 350px) {
  .entry-labels,
  .entry {
    grid-template-columns: minmax(0, 1fr) 90px minmax(0, .9fr) 28px;
    gap: 3px;
  }

  .entry input {
    font-size: 11px;
    padding: 9px 3px;
  }

  .delete {
    width: 28px;
  }
}
</style>
</head>

<body>
<div class="container">

<header class="header">
  <div class="app-icon">💰</div>
  <div>
    <h1>お給料・年間収入管理</h1>
    <div class="header-sub">毎月の収入と年間目標をかんたん管理</div>
  </div>
</header>

<section class="panel">
  <div class="month-select">
    <strong>📅 対象月</strong>
    <input type="month" id="month">
  </div>
  <p class="muted help">入力した内容は月ごとに自動保存されます。</p>
</section>

<section class="panel">
  <h2><span class="section-icon">🎯</span> 年間収入の管理</h2>

  <div class="muted" id="annualYear"></div>

  <label for="annualLimitInput">年間目標金額（円）</label>
  <input
    class="limit-input"
    type="number"
    id="annualLimitInput"
    min="1"
    step="10000"
    inputmode="numeric"
  >

  <div class="muted">1月〜12月の年間累計</div>
  <div class="annual-total" id="annualTotal">0円</div>

  <div class="muted">目標金額までの残り</div>
  <div class="remaining" id="remaining">1,250,000円</div>

  <div class="progress">
    <div class="progress-fill" id="progressFill"></div>
  </div>
  <div class="progress-text" id="progressText">年間目標の0%</div>

  <p class="note">
    ※目標金額は自由に変更できます。ここでの金額は管理用の目安です。
    税金や社会保険の扶養判定を保証するものではありません。
  </p>
</section>

<section class="panel">
  <h2><span class="section-icon">📝</span> 月ごとの収入入力</h2>
  <div id="categories"></div>
  <button class="primary category-add" onclick="addCategory()">
    ＋ カテゴリーを追加
  </button>
</section>

<section class="panel">
  <h2><span class="section-icon">💵</span> 今月の合計</h2>
  <div class="month-total" id="grandTotal">0円</div>
</section>

<section class="panel">
  <h2><span class="section-icon">📊</span> 年間の月別一覧</h2>
  <div id="annualList"></div>
</section>

<section class="panel">
  <h2><span class="section-icon">🗂️</span> 保存した月の一覧</h2>
  <div id="history"></div>
</section>

</div>

<script>
const STORAGE_PREFIX = "monthlyPay_";
const DEFAULT_ANNUAL_LIMIT = 1250000;
const LIMIT_KEY = "annualIncomeLimit";

let currentMonth = "";
let data = null;

function getAnnualLimit() {
  const saved = localStorage.getItem(LIMIT_KEY);

  if (saved === null) return DEFAULT_ANNUAL_LIMIT;

  const value = Number(saved);
  return Number.isFinite(value) && value > 0
    ? value
    : DEFAULT_ANNUAL_LIMIT;
}

function newData() {
  return {
    categories: [
      "講師料",
      "手当",
      "報酬",
      "演出料"
    ].map(name => ({
      name,
      rows: []
    })),
    extraCategories: []
  };
}

function yen(value) {
  return Math.round(value).toLocaleString("ja-JP") + "円";
}

function getAllCategories() {
  return [
    ...data.categories,
    ...data.extraCategories
  ];
}

function categoryTotal(category) {
  return category.rows.reduce(
    (sum, row) => sum + (Number(row.amount) || 0),
    0
  );
}

function grandTotal() {
  return getAllCategories().reduce(
    (sum, category) => sum + categoryTotal(category),
    0
  );
}

function getMonthTotal(month) {
  const saved = localStorage.getItem(STORAGE_PREFIX + month);
  if (!saved) return 0;

  try {
    const monthData = JSON.parse(saved);
    const categories = [
      ...(monthData.categories || []),
      ...(monthData.extraCategories || [])
    ];

    return categories.reduce((sum, category) => {
      return sum + (category.rows || []).reduce(
        (rowSum, row) => rowSum + (Number(row.amount) || 0),
        0
      );
    }, 0);
  } catch {
    return 0;
  }
}

function saveData() {
  if (!currentMonth || !data) return;

  localStorage.setItem(
    STORAGE_PREFIX + currentMonth,
    JSON.stringify(data)
  );

  renderTotal();
  renderAnnual();
  renderHistory();
}

function loadMonth(month) {
  currentMonth = month;

  const saved = localStorage.getItem(
    STORAGE_PREFIX + month
  );

  if (saved) {
    try {
      data = JSON.parse(saved);

      if (!Array.isArray(data.categories)) {
        data.categories = [];
      }

      if (!Array.isArray(data.extraCategories)) {
        data.extraCategories = [];
      }

      data.categories.forEach(category => {
        if (!Array.isArray(category.rows)) category.rows = [];
      });

      data.extraCategories.forEach(category => {
        if (!Array.isArray(category.rows)) category.rows = [];
      });

    } catch {
      data = newData();
    }
  } else {
    data = newData();
  }

  render();
}

function render() {
  renderCategories();
  renderTotal();
  renderAnnual();
  renderHistory();
}

function renderCategories() {
  const root = document.getElementById("categories");
  root.replaceChildren();

  getAllCategories().forEach((category, categoryIndex) => {
    const isExtra =
      categoryIndex >= data.categories.length;

    const section = document.createElement("div");
    section.className = "category";

    const title = document.createElement("div");
    title.className = "category-title";

    const nameInput = document.createElement("input");
    nameInput.value = category.name;
    nameInput.placeholder = "カテゴリー名";
    nameInput.setAttribute("aria-label", "カテゴリー名");

    nameInput.addEventListener("change", () => {
      category.name = nameInput.value || "その他";
      saveData();
    });

    title.appendChild(nameInput);

    if (isExtra) {
      const removeCategory = document.createElement("button");
      removeCategory.className = "delete";
      removeCategory.textContent = "🗑";
      removeCategory.setAttribute("aria-label", "カテゴリー削除");

      removeCategory.onclick = () => {
        if (confirm("このカテゴリーと入力内容を削除しますか？")) {
          data.extraCategories.splice(
            categoryIndex - data.categories.length,
            1
          );
          saveData();
          renderCategories();
        }
      };

      title.appendChild(removeCategory);
    }

    section.appendChild(title);

    const labels = document.createElement("div");
    labels.className = "entry-labels";

    ["内容・クラス名", "日付", "金額（円）", ""].forEach(text => {
      const span = document.createElement("span");
      span.textContent = text;
      labels.appendChild(span);
    });

    section.appendChild(labels);

    category.rows.forEach((row, rowIndex) => {
      const entry = document.createElement("div");
      entry.className = "entry";

      const content = document.createElement("input");
      content.placeholder = "内容";
      content.value = row.content || "";
      content.setAttribute("aria-label", "内容・クラス名");

      content.addEventListener("input", () => {
        row.content = content.value;
        saveData();
      });

      const date = document.createElement("input");
      date.type = "date";
      date.value = row.date || "";
      date.setAttribute("aria-label", "日付");

      date.addEventListener("change", () => {
        row.date = date.value;
        saveData();
      });

      const amount = document.createElement("input");
      amount.type = "number";
      amount.inputMode = "decimal";
      amount.placeholder = "金額";
      amount.value = row.amount ?? "";
      amount.setAttribute("aria-label", "金額");

      amount.addEventListener("input", () => {
        row.amount = amount.value;
        saveData();
      });

      const remove = document.createElement("button");
      remove.className = "delete";
      remove.textContent = "×";
      remove.setAttribute("aria-label", "入力行を削除");

      remove.onclick = () => {
        category.rows.splice(rowIndex, 1);
        saveData();
        renderCategories();
      };

      entry.append(content, date, amount, remove);
      section.appendChild(entry);
    });

    const add = document.createElement("button");
    add.className = "add-row";
    add.textContent = "＋ 行を追加";

    add.onclick = () => {
      category.rows.push({
        content: "",
        date: "",
        amount: ""
      });
      saveData();
      renderCategories();
    };

    section.appendChild(add);

    const subtotal = document.createElement("div");
    subtotal.className = "subtotal";
    subtotal.textContent =
      "小計：" + yen(categoryTotal(category));

    section.appendChild(subtotal);
    root.appendChild(section);
  });
}

function renderTotal() {
  document.getElementById("grandTotal").textContent =
    yen(grandTotal());
}

function renderAnnual() {
  const year = currentMonth.slice(0, 4);
  const annualLimit = getAnnualLimit();

  let total = 0;

  for (let month = 1; month <= 12; month++) {
    const key =
      year + "-" + String(month).padStart(2, "0");
    total += getMonthTotal(key);
  }

  const remaining = annualLimit - total;
  const percentage = total / annualLimit * 100;

  document.getElementById("annualLimitInput").value =
    annualLimit;

  document.getElementById("annualYear").textContent =
    year + "年 1月〜12月";

  document.getElementById("annualTotal").textContent =
    yen(total);

  const remainingElement =
    document.getElementById("remaining");

  if (remaining >= 0) {
    remainingElement.textContent = yen(remaining);
    remainingElement.className = "remaining";
  } else {
    remainingElement.textContent =
      yen(Math.abs(remaining)) + " 超過";
    remainingElement.className = "remaining over";
  }

  document.getElementById("progressFill").style.width =
    Math.min(percentage, 100) + "%";

  document.getElementById("progressFill").style.background =
    remaining < 0 ? "#dc5151" : "#159765";

  document.getElementById("progressText").textContent =
    "年間目標の" + percentage.toFixed(1) + "%";

  renderAnnualList(year);
}

function renderAnnualList(year) {
  const root = document.getElementById("annualList");
  root.replaceChildren();

  for (let month = 1; month <= 12; month++) {
    const key =
      year + "-" + String(month).padStart(2, "0");

    const total = getMonthTotal(key);

    const row = document.createElement("div");
    row.className = "month-row";

    const label = document.createElement("strong");
    label.textContent = month + "月";

    const amount = document.createElement("span");
    amount.className = "month-amount";
    amount.textContent = yen(total);

    const open = document.createElement("button");
    open.textContent = "開く";

    open.onclick = () => {
      document.getElementById("month").value = key;
      loadMonth(key);
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    row.append(label, amount, open);
    root.appendChild(row);
  }
}

function renderHistory() {
  const root = document.getElementById("history");
  root.replaceChildren();

  const months = Object.keys(localStorage)
    .filter(key => key.startsWith(STORAGE_PREFIX))
    .map(key => key.slice(STORAGE_PREFIX.length))
    .filter(key => /^\d{4}-\d{2}$/.test(key))
    .sort()
    .reverse();

  if (months.length === 0) {
    const empty = document.createElement("div");
    empty.className = "empty";
    empty.textContent = "まだ記録がありません。";
    root.appendChild(empty);
    return;
  }

  months.forEach(month => {
    const row = document.createElement("div");
    row.className = "month-row";

    const label = document.createElement("strong");
    label.textContent = month.replace("-", "年") + "月";

    const amount = document.createElement("span");
    amount.className = "month-amount";
    amount.textContent = yen(getMonthTotal(month));

    const open = document.createElement("button");
    open.textContent = "開く";

    open.onclick = () => {
      document.getElementById("month").value = month;
      loadMonth(month);
      window.scrollTo({ top: 0, behavior: "smooth" });
    };

    row.append(label, amount, open);
    root.appendChild(row);
  });
}

function addCategory() {
  data.extraCategories.push({
    name: "新しいカテゴリー",
    rows: []
  });

  saveData();
  renderCategories();
}

document.getElementById("month").addEventListener(
  "change",
  event => {
    if (event.target.value) {
      loadMonth(event.target.value);
    }
  }
);

document.getElementById("annualLimitInput")
  .addEventListener("change", function() {
    const value = Number(this.value);

    if (!Number.isFinite(value) || value <= 0) {
      alert("1円以上の金額を入力してください。");
      this.value = getAnnualLimit();
      return;
    }

    localStorage.setItem(LIMIT_KEY, String(value));
    renderAnnual();
  });

const now = new Date();
const initialMonth =
  now.getFullYear() + "-" +
  String(now.getMonth() + 1).padStart(2, "0");

document.getElementById("month").value = initialMonth;
loadMonth(initialMonth);
</script>
</body>
</html>
