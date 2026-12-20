
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>月間報酬計算</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 18px 14px 40px;
  font-family: sans-serif;
  background: #f5f6fa;
  color: #333;
}

h1 {
  text-align: center;
  font-size: 25px;
}

.month, .category, .total {
  background: white;
  border-radius: 14px;
  padding: 16px;
  margin-bottom: 16px;
  box-shadow: 0 2px 8px #0000000b;
}

.month {
  text-align: center;
}

input {
  padding: 11px 8px;
  border: 1px solid #ddd;
  border-radius: 8px;
  min-width: 0;
  width: 100%;
  font-size: 14px;
}

.month input {
  width: auto;
}

.entry {
  display: grid;
  grid-template-columns: 1.1fr 0.85fr 1.2fr 32px;
  gap: 5px;
  margin: 10px 0;
  align-items: center;
  width: 100%;
}

.entry input {
  font-size: 13px;
  width: 100%;
  min-width: 0;
  padding: 11px 5px;
}

.delete {
  border: 0;
  background: #ffe8e8;
  color: #d33;
  border-radius: 7px;
  height: 36px;
  font-size: 17px;
}

.add {
  width: 100%;
  border: 0;
  border-radius: 9px;
  padding: 12px;
  background: #e9f1ff;
  color: #2764bc;
  font-weight: bold;
  font-size: 15px;
  margin-top: 8px;
}

.category h2 {
  font-size: 19px;
  margin: 0 0 14px;
}

.category-name {
  font-size: 19px;
  font-weight: bold;
  margin-bottom: 14px;
}

.subtotal {
  display: flex;
  justify-content: space-between;
  border-top: 1px solid #eee;
  padding-top: 12px;
  margin-top: 12px;
  font-weight: bold;
}

.total {
  background: #243b64;
  color: white;
  text-align: center;
  padding: 24px 15px;
}

.total h2 {
  font-size: 17px;
}

.total strong {
  font-size: 32px;
}

.total p {
  font-size: 12px;
  opacity: .8;
  line-height: 1.7;
}

@media (max-width: 360px) {
  .entry {
    grid-template-columns: 1fr 0.85fr 1fr 28px;
    gap: 3px;
  }

  .entry input {
    font-size: 12px;
    padding: 10px 3px;
  }
}
</style>
</head>

<body>

<h1>月間報酬計算</h1>

<div class="month">
  <h3>集計する月</h3>
  <input type="month" id="month">
</div>

<div id="categories"></div>

<div class="total">
  <h2>今月の合計金額</h2>
  <strong id="grandTotal">¥0</strong>
  <p id="totalDetails"></p>
</div>

<script>

const names = ["講師料", "手当", "報酬", "演出料"];
const EXTRA_KEY = "__extra__";

let data = {};

const monthInput = document.getElementById("month");

monthInput.value = new Date().toLocaleDateString(
  "sv-SE",
  { year: "numeric", month: "2-digit" }
).slice(0, 7);


// データ読み込み
function load() {

  try {
    data = JSON.parse(
      localStorage.getItem("monthlyPay_" + monthInput.value)
    ) || {};
  } catch {
    data = {};
  }

  names.forEach(name => {
    if (!Array.isArray(data[name])) {
      data[name] = [];
    }
  });

  if (!Array.isArray(data[EXTRA_KEY])) {
    data[EXTRA_KEY] = [];
  }

  if (typeof data.extraName !== "string") {
    data.extraName = "";
  }

  render();
}


// データ保存
function save() {

  localStorage.setItem(
    "monthlyPay_" + monthInput.value,
    JSON.stringify(data)
  );

  calculate();
}


// 金額表示
function yen(value) {
  return "¥" + Number(value || 0).toLocaleString("ja-JP");
}


// 画面表示
function render() {

  const root = document.getElementById("categories");
  root.innerHTML = "";

  const allCategories = [
    ...names.map(name => ({
      key: name,
      label: name,
      editable: false
    })),

    {
      key: EXTRA_KEY,
      label: data.extraName || "追加カテゴリー",
      editable: true
    }
  ];

  allCategories.forEach(category => {

    const name = category.key;

    const section = document.createElement("section");
    section.className = "category";

    // 5つ目のカテゴリー名
    if (category.editable) {

      const nameInput = document.createElement("input");

      nameInput.className = "category-name";
      nameInput.placeholder = "カテゴリー名を入力";
      nameInput.value = data.extraName;

      nameInput.addEventListener("input", () => {

        data.extraName = nameInput.value;

        save();

        const subtotalLabel =
          section.querySelector(".subtotal span:first-child");

        subtotalLabel.textContent =
          (data.extraName.trim() || "追加カテゴリー") + " 小計";

        document.getElementById("totalDetails").textContent =
          allCategories.map(c =>
            c.key === EXTRA_KEY
              ? (data.extraName.trim() || "追加カテゴリー")
              : c.label
          ).join(" ＋ ");
      });

      section.appendChild(nameInput);

    } else {

      const heading = document.createElement("h2");
      heading.textContent = category.label;
      section.appendChild(heading);

    }

    const list = document.createElement("div");

    // 入力項目
    data[name].forEach((item, index) => {

      const row = document.createElement("div");
      row.className = "entry";

      // 内容・クラス名
      const title = document.createElement("input");

      title.placeholder = name === "講師料"
        ? "クラス名"
        : "内容";

      title.value = item.title || "";

      // 日付
      const date = document.createElement("input");

      date.type = "date";
      date.value = item.date || "";

      // 金額
      const price = document.createElement("input");

      price.type = "number";
      price.min = "0";
      price.step = "1";
      price.placeholder = "金額";
      price.value = item.price ?? "";

      // 入力変更時に保存
      [title, date, price].forEach((input, i) => {

        input.addEventListener("input", () => {

          if (i === 0) item.title = input.value;
          if (i === 1) item.date = input.value;
          if (i === 2) item.price = input.value;

          save();

        });

      });

      // 削除ボタン
      const del = document.createElement("button");

      del.className = "delete";
      del.textContent = "×";
      del.title = "削除";

      del.onclick = () => {

        data[name].splice(index, 1);

        save();
        render();

      };

      row.append(title, date, price, del);
      list.appendChild(row);

    });

    section.appendChild(list);

    // 追加ボタン
    const add = document.createElement("button");

    add.className = "add";
    add.textContent = "＋ 追加";

    add.onclick = () => {

      data[name].push({
        title: "",
        date: "",
        price: ""
      });

      save();
      render();

    };

    section.appendChild(add);

    // 小計
    const subtotal = document.createElement("div");
    subtotal.className = "subtotal";

    const subtotalLabel = document.createElement("span");
    subtotalLabel.textContent = category.label + " 小計";

    const subtotalValue = document.createElement("span");
    subtotalValue.id = "sum_" + name;

    subtotal.append(subtotalLabel, subtotalValue);

    section.appendChild(subtotal);

    root.appendChild(section);

  });

  calculate();

}


// 合計計算
function calculate() {

  let grand = 0;

  const allNames = [
    ...names,
    data.extraName.trim() || "追加カテゴリー"
  ];

  const allKeys = [...names, EXTRA_KEY];

  allKeys.forEach((key, index) => {

    const sum = data[key].reduce(
      (total, item) =>
        total + Math.max(0, Number(item.price) || 0),
      0
    );

    grand += sum;

    const el = document.getElementById("sum_" + key);

    if (el) {
      el.textContent = yen(sum);
    }

    const section = el?.closest(".subtotal");

    if (section) {
      section.querySelector("span:first-child").textContent =
        allNames[index] + " 小計";
    }

  });

  document.getElementById("grandTotal").textContent = yen(grand);

  document.getElementById("totalDetails").textContent =
    allNames.join(" ＋ ");

}


// 月変更
monthInput.addEventListener("change", load);


// 起動
load();

</script>

</body>
</html>
