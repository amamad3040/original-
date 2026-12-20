
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>月別・年間報酬管理</title>
<style>
* { box-sizing: border-box; }

body {
  font-family: sans-serif;
  margin: 0;
  padding: 14px;
  background: #f5f6f8;
  color: #222;
}

.container { max-width: 760px; margin: auto; }
h1 { font-size: 23px; }
h2 { font-size: 18px; margin-top: 8px; }

.panel {
  background: white;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 15px;
  box-shadow: 0 2px 6px #0000000d;
}

input, button { font: inherit; }

input {
  min-width: 0;
  width: 100%;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 7px;
}

button {
  border: 0;
  border-radius: 7px;
  padding: 10px 13px;
  cursor: pointer;
  background: #e8edf5;
}

.primary { background: #2563eb; color: white; }
.delete { background: #fee2e2; color: #b91c1c; padding: 8px; }

.month-select {
  display: flex;
  align-items: center;
  gap: 10px;
}

.month-select input { max-width: 190px; }

.category { margin-bottom: 20px; }

.category-title {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
}

.category-title input { font-weight: bold; }

.entry {
  display: grid;
  grid-template-columns: 1.1fr 0.85fr 1.2fr 32px;
  gap: 6px;
  margin-bottom: 8px;
}

.subtotal {
  text-align: right;
  font-weight: bold;
  margin-top: 8px;
}

.total {
  font-size: 25px;
  font-weight: bold;
  text-align: right;
  color: #2563eb;
}

.annual-number {
  font-size: 27px;
  font-weight: bold;
  margin: 8px 0;
}

.remaining {
  font-size: 20px;
  font-weight: bold;
  color: #16834a;
}

.over { color: #dc2626; }

.progress {
  height: 14px;
  background: #e5e7eb;
  border-radius: 20px;
  overflow: hidden;
  margin: 14px 0;
}

.progress-fill {
  height: 100%;
  width: 0%;
  background: #22a06b;
  transition: width .2s;
}

.month-row {
  display: grid;
  grid-template-columns: 1fr 1.2fr auto;
  align-items: center;
  gap: 8px;
  padding: 11px 0;
  border-bottom: 1px solid #eee;
}

.month-row:last-child { border-bottom: 0; }
.month-row button { white-space: nowrap; }
.muted { color: #777; font-size: 13px; }

@media(max-width: 480px) {
  body { padding: 10px; }
  .entry {
    grid-template-columns: 1fr 0.8fr 1fr 30px;
    gap: 4px;
  }
  .entry input {
    padding: 8px 4px;
    font-size: 12px;
  }
  .month-row { font-size: 13px; }
  .month-row button { padding: 8px; }
}
</style>
</head>

<body>
<div class="container">

<h1>月別・年間報酬管理</h1>

<div class="panel">
  <div class="month-select">
    <strong>対象月</strong>
    <input type="month" id="month">
  </div>
  <p class="muted">入力内容は月ごとに自動保存されます。</p>
</div>

<div class="panel">
  <h2>年間収入の管理</h2>
  <div class="muted" id="annualYear"></div>

  <div class="muted">年間目標金額（円）</div>
  <input
    type="number"
    id="annualLimitInput"
    min="1"
    step="10000"
    style="margin:8px 0 16px;"
  >

  <div class="muted">1月〜12月の年間累計</div>
  <div class="annual-number" id="annualTotal">0円</div>

  <div class="muted">目標金額までの残り</div>
  <div class="remaining" id="remaining">1,250,000円</div>

  <div class="progress">
    <div class="progress-fill" id="progressFill"></div>
  </div>

  <div class="muted" id="progressText">年間目標の0%</div>

  <p class="muted">
    ※目標金額は自由に変更できます。
    扶養の判定基準を保証するものではありません。
  </p>
</div>

<div class="panel">
  <div id="categories"></div>
  <button class="primary" onclick="addCategory()">
    ＋ カテゴリーを追加
  </button>
</div>

<div class="panel">
  <h2>今月の合計</h2>
  <div class="total" id="grandTotal">0円</div>
</div>

<div class="panel">
  <h2>年間の月別一覧</h2>
  <div id="annualList"></div>
</div>

<div class="panel">
  <h2>保存した月の一覧</h2>
  <div id="history"></div>
</div>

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
        (rowSum, row) =>
          rowSum + (Number(row.amount) || 0),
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
  root.innerHTML = "";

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

    nameInput.addEventListener("change", () => {
      category.name = nameInput.value || "その他";
      saveData();
    });

    title.appendChild(nameInput);

    if (isExtra) {
      const removeCategory = document.createElement("button");
      removeCategory.className = "delete";
      removeCategory.textContent = "削除";

      removeCategory.onclick = () => {
        if (confirm("このカテゴリーを削除しますか？")) {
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

    category.rows.forEach((row, rowIndex) => {
      const entry = document.createElement("div");
      entry.className = "entry";

      const content = document.createElement("input");
      content.placeholder = "内容・クラス名";
      content.value = row.content || "";

      content.addEventListener("input", () => {
        row.content = content.value;
        saveData();
      });

      const date = document.createElement("input");
      date.type = "date";
      date.value = row.date || "";

      date.addEventListener("change", () => {
        row.date = date.value;
        saveData();
      });

      const amount = document.createElement("input");
      amount.type = "number";
      amount.inputMode = "decimal";
      amount.placeholder = "金額";
      amount.value = row.amount ?? "";

      amount.addEventListener("input", () => {
        row.amount = amount.value;
        saveData();
      });

      const remove = document.createElement("button");
      remove.className = "delete";
      remove.textContent = "×";

      remove.onclick = () => {
        category.rows.splice(rowIndex, 1);
        saveData();
        renderCategories();
      };

      entry.append(content, date, amount, remove);
      section.appendChild(entry);
    });

    const add = document.createElement("button");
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
    remaining < 0 ? "#dc2626" : "#22a06b";

  document.getElementById("progressText").textContent =
    "年間目標の" + percentage.toFixed(1) + "%";

  renderAnnualList(year);
}

function renderAnnualList(year) {
  const root = document.getElementById("annualList");
  root.innerHTML = "";

  for (let month = 1; month <= 12; month++) {
    const key =
      year + "-" + String(month).padStart(2, "0");

    const total = getMonthTotal(key);

    const row = document.createElement("div");
    row.className = "month-row";

    const label = document.createElement("strong");
    label.textContent = month + "月";

    const amount = document.createElement("span");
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
  root.innerHTML = "";

  const months = Object.keys(localStorage)
    .filter(key => key.startsWith(STORAGE_PREFIX))
    .map(key => key.slice(STORAGE_PREFIX.length))
    .sort()
    .reverse();

  if (months.length === 0) {
    root.textContent = "まだ記録がありません。";
    return;
  }

  months.forEach(month => {
    const row = document.createElement("div");
    row.className = "month-row";

    const label = document.createElement("strong");
    label.textContent = month.replace("-", "年") + "月";

    const amount = document.createElement("span");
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
