DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101611">
<title>MoneyMagnet | Personal Finance</title>

<style>
:root {
    --bg: #101611;
    --panel: #19221b;
    --line: #2c392e;
    --text: #f2f5ef;
    --muted: #9ba99c;
    --green: #c7f36b;
    --red: #ff887d;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background: var(--bg);
    color: var(--text);
    font-family: Arial, sans-serif;
    min-height: 100vh;
}

button, input, select {
    font: inherit;
}

button {
    cursor: pointer;
}

.app {
    max-width: 1200px;
    margin: auto;
    padding: 30px 24px;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 40px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 22px;
    font-weight: bold;
}

.logo {
    background: var(--green);
    color: #182012;
    width: 42px;
    height: 42px;
    display: grid;
    place-items: center;
    border-radius: 12px;
    font-size: 25px;
}

.brand small {
    display: block;
    color: var(--muted);
    font-size: 11px;
    font-weight: normal;
}

.controls {
    display: flex;
    gap: 9px;
}

select, input {
    background: #111812;
    color: var(--text);
    border: 1px solid var(--line);
    border-radius: 9px;
    padding: 11px;
    outline: none;
    max-width: 100%;
}

input:focus, select:focus {
    border-color: var(--green);
}

.intro {
    margin-bottom: 25px;
}

.eyebrow {
    color: var(--green);
    text-transform: uppercase;
    letter-spacing: 2px;
    font-size: 11px;
    font-weight: bold;
}

h1 {
    font-size: clamp(27px, 4vw, 39px);
    margin: 10px 0;
}

.intro p, .muted {
    color: var(--muted);
    font-size: 13px;
}

.summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-bottom: 20px;
}

.card {
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 15px;
    padding: 22px;
}

.card-label {
    color: var(--muted);
    font-size: 13px;
}

.value {
    font-size: clamp(23px, 3vw, 34px);
    font-weight: bold;
    margin: 15px 0 6px;
    overflow-wrap: anywhere;
}

.profit {
    color: var(--green);
}

.loss {
    color: var(--red);
}

.dashboard-grid {
    display: grid;
    grid-template-columns: 1.3fr .9fr;
    gap: 17px;
    margin-bottom: 18px;
}

.section-title {
    font-size: 17px;
    margin-bottom: 18px;
}

.chart {
    height: 210px;
    display: flex;
    align-items: flex-end;
    justify-content: space-around;
    gap: 12px;
    border-bottom: 1px solid var(--line);
    padding-top: 20px;
}

.month {
    flex: 1;
    height: 100%;
    display: flex;
    flex-direction: column;
    justify-content: flex-end;
    align-items: center;
    gap: 8px;
}

.bar-area {
    width: 100%;
    max-width: 45px;
    height: 100%;
    display: flex;
    align-items: flex-end;
}

.bar {
    width: 100%;
    background: linear-gradient(var(--green), #779f3b);
    border-radius: 7px 7px 2px 2px;
    min-height: 3px;
}

.bar.negative {
    background: linear-gradient(var(--red), #a64e4e);
}

.month-name {
    color: var(--muted);
    font-size: 11px;
    padding-bottom: 9px;
}

.note {
    color: var(--muted);
    font-size: 11px;
    margin-top: 13px;
}

.form-card h2 {
    font-size: 17px;
    margin-bottom: 17px;
}

.toggle {
    display: grid;
    grid-template-columns: 1fr 1fr;
    background: #111812;
    border: 1px solid var(--line);
    border-radius: 9px;
    padding: 4px;
    margin-bottom: 16px;
}

.toggle button {
    padding: 10px;
    border: none;
    background: transparent;
    color: var(--muted);
    border-radius: 7px;
}

.toggle .active[data-type="income"] {
    background: #2b3b26;
    color: var(--green);
}

.toggle .active[data-type="expense"] {
    background: #392621;
    color: var(--red);
}

.field {
    margin-bottom: 13px;
}

.field label {
    display: block;
    font-size: 12px;
    color: var(--muted);
    margin-bottom: 6px;
}

.field input, .field select {
    width: 100%;
}

.two {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
}

.primary {
    background: var(--green);
    color: #182012;
    border: none;
    border-radius: 9px;
    width: 100%;
    padding: 13px;
    font-weight: bold;
}

.primary:hover {
    background: #d9ff89;
}

.secondary {
    background: #283328;
    color: var(--text);
    border: 1px solid var(--line);
    padding: 9px 13px;
    border-radius: 8px;
}

.danger {
    background: #402522;
    color: var(--red);
}

.budget-section, .savings-section {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 17px;
    margin-bottom: 18px;
}

.progress-track {
    height: 10px;
    border-radius: 20px;
    background: #303a30;
    overflow: hidden;
    margin: 17px 0;
}

.progress-fill {
    height: 100%;
    width: 0%;
    background: var(--green);
    border-radius: 20px;
    transition: width .3s;
}

.progress-fill.over {
    background: var(--red);
}

.progress-info {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    color: var(--muted);
    font-size: 12px;
}

.goal-controls {
    display: flex;
    gap: 8px;
    margin-top: 15px;
}

.goal-controls input {
    min-width: 0;
    width: 100%;
}

.transactions {
    margin-top: 18px;
}

.transaction-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 15px;
}

.transaction-row {
    display: grid;
    grid-template-columns: 1fr auto auto;
    align-items: center;
    gap: 15px;
    padding: 14px 0;
    border-top: 1px solid #ffffff12;
}

.transaction-main {
    display: flex;
    align-items: center;
    gap: 12px;
    min-width: 0;
}

.transaction-icon {
    background: #293328;
    width: 37px;
    height: 37px;
    border-radius: 10px;
    display: grid;
    place-items: center;
}

.transaction-description {
    font-weight: bold;
    font-size: 13px;
    overflow-wrap: anywhere;
}

.transaction-meta {
    color: var(--muted);
    font-size: 11px;
    margin-top: 4px;
}

.amount {
    font-size: 13px;
    font-weight: bold;
    white-space: nowrap;
}

.income-text {
    color: var(--green);
}

.expense-text {
    color: var(--red);
}

.actions {
    display: flex;
    gap: 5px;
}

.actions button {
    border: none;
    background: transparent;
    color: var(--muted);
    padding: 6px;
    border-radius: 5px;
}

.actions button:hover {
    background: #ffffff15;
    color: var(--green);
}

.empty {
    text-align: center;
    color: var(--muted);
    padding: 30px;
    font-size: 13px;
}

footer {
    text-align: center;
    color: #718073;
    font-size: 11px;
    padding: 25px;
}

#toast {
    position: fixed;
    bottom: 22px;
    left: 50%;
    transform: translate(-50%, 20px);
    opacity: 0;
    background: #263522;
    color: var(--green);
    border: 1px solid #526a3e;
    border-radius: 9px;
    padding: 12px 18px;
    transition: .2s;
    pointer-events: none;
    z-index: 10;
}

#toast.show {
    opacity: 1;
    transform: translate(-50%, 0);
}

@media(max-width: 750px) {
    .dashboard-grid, .budget-section, .savings-section {
        grid-template-columns: 1fr;
    }

    .summary {
        grid-template-columns: 1fr 1fr;
    }

    .summary .card:last-child {
        grid-column: 1 / -1;
    }
}

@media(max-width: 480px) {
    .app {
        padding: 20px 13px;
    }

    header {
        align-items: flex-start;
    }

    .brand {
        font-size: 17px;
    }

    .controls {
        flex-direction: column;
    }

    .controls select {
        width: 110px;
        padding: 8px;
        font-size: 11px;
    }

    .card {
        padding: 16px;
    }

    .summary {
        gap: 9px;
    }

    .transaction-row {
        gap: 7px;
    }

    .amount {
        font-size: 11px;
    }
}
</style>
</head>

<body>

<main class="app">

<header>
    <div class="brand">
        <div class="logo">↗</div>
        <div>
            MoneyMagnet
            <small>Your money, in focus</small>
        </div>
    </div>

    <div class="controls">
        <select id="currency">
            <option value="INR">INR ₹</option>
            <option value="USD">USD $</option>
            <option value="EUR">EUR €</option>
            <option value="GBP">GBP £</option>
            <option value="CAD">CAD $</option>
            <option value="AUD">AUD $</option>
        </select>

        <select id="monthSelect"></select>
    </div>
</header>

<section class="intro">
    <div class="eyebrow">Personal finance dashboard</div>
    <h1>Make every rupee count.</h1>
    <p>A clear picture of what you earn, spend and save.</p>
</section>

<section class="summary">

    <article class="card">
        <div class="card-label">↗ Total Income</div>
        <div class="value profit" id="incomeTotal">₹0</div>
        <div class="muted">Money coming in</div>
    </article>

    <article class="card">
        <div class="card-label">↘ Total Expenses</div>
        <div class="value loss" id="expenseTotal">₹0</div>
        <div class="muted">Money going out</div>
    </article>

    <article class="card">
        <div class="card-label">✳ Net Balance</div>
        <div class="value profit" id="netTotal">₹0</div>
        <div class="muted" id="netCaption">Your financial position</div>
    </article>

</section>

<section class="dashboard-grid">

    <article class="card">
        <h2 class="section-title">Monthly overview</h2>
        <div class="chart" id="chart"></div>
        <p class="note">Net income minus expenses over six months.</p>
    </article>

    <form class="card form-card" id="transactionForm">

        <h2 id="formHeading">Add a transaction</h2>

        <div class="toggle">
            <button type="button" class="active" data-type="expense">Expense</button>
            <button type="button" data-type="income">Income</button>
        </div>

        <input type="hidden" id="type" value="expense">
        <input type="hidden" id="editId" value="">

        <div class="field">
            <label for="description">Description</label>
            <input id="description" maxlength="60"
                placeholder="e.g. Groceries, salary" required>
        </div>

        <div class="two">
            <div class="field">
                <label for="amount">Amount</label>
                <input id="amount" type="number"
                    min="0.01" step="0.01"
                    placeholder="0.00" required>
            </div>

            <div class="field">
                <label for="category">Category</label>
                <select id="category">
                    <option>Food</option>
                    <option>Transport</option>
                    <option>Housing</option>
                    <option>Shopping</option>
                    <option>Health</option>
                    <option>Entertainment</option>
                    <option>Salary</option>
                    <option>Freelance</option>
                    <option>Education</option>
                    <option>Other</option>
                </select>
            </div>
        </div>

        <div class="field">
            <label for="date">Date</label>
            <input id="date" type="date" required>
        </div>

        <button class="primary" type="submit" id="submitButton">
            + Add Transaction
        </button>

        <button class="secondary" type="button"
            id="cancelEdit" hidden>
            Cancel Editing
        </button>

    </form>

</section>

<section class="budget-section">

    <article class="card">
        <h2 class="section-title">Monthly Budget</h2>

        <div class="field">
            <label for="budgetInput">Set your spending limit</label>
            <input type="number" id="budgetInput"
                min="0" step="0.01" placeholder="Enter budget">
        </div>

        <button class="primary" id="saveBudget">
            Save Budget
        </button>

        <div class="progress-track">
            <div class="progress-fill" id="budgetProgress"></div>
        </div>

        <div class="progress-info">
            <span id="budgetSpent">Spent: ₹0</span>
            <span id="budgetRemaining">Limit: ₹0</span>
        </div>

        <p class="note" id="budgetMessage">
            Set a budget to monitor your spending.
        </p>
    </article>

    <article class="card">
        <h2 class="section-title">Savings Goal</h2>

        <div class="field">
            <label for="goalName">Your savings goal</label>
            <input id="goalName" maxlength="50"
                placeholder="e.g. Emergency Fund">
        </div>

        <div class="field">
            <label for="goalTarget">Target amount</label>
            <input type="number" id="goalTarget"
                min="0.01" step="0.01" placeholder="Target amount">
        </div>

        <div class="field">
            <label for="goalSaved">Amount saved</label>
            <input type="number" id="goalSaved"
                min="0" step="0.01" placeholder="Amount saved">
        </div>

        <button class="primary" id="saveGoal">
            Save Savings Goal
        </button>

        <div class="progress-track">
            <div class="progress-fill" id="goalProgress"></div>
        </div>

        <div class="progress-info">
            <span id="goalCurrent">Saved: ₹0</span>
            <span id="goalTargetLabel">Target: ₹0</span>
        </div>

        <p class="note" id="goalMessage">Start building your savings.</p>
    </article>

</section>

<section class="transactions">
    <article class="card">

        <div class="transaction-header">
            <div>
                <h2 class="section-title">Recent Transactions</h2>
                <p class="muted" id="transactionCount">Your activity</p>
            </div>

            <div class="controls">
                <select id="filter">
                    <option value="all">All activity</option>
                    <option value="income">Income only</option>
                    <option value="expense">Expenses only</option>
                </select>

                <button class="secondary" id="exportCSV">
                    Export CSV
                </button>
            </div>
        </div>

        <div id="transactionList"></div>

    </article>
</section>

<footer>
    MoneyMagnet · Your money, your control.
    <br><br>
    Your records are stored locally in this browser.
</footer>

</main>

<div id="toast" role="status"></div>

<script>
"use strict";

// ==================================
// 1. APPLICATION DATA
// ==================================

const STORAGE_KEY = "moneymagnet_v2";

const today = new Date();

function localDate() {
    const y = today.getFullYear();
    const m = String(today.getMonth() + 1).padStart(2, "0");
    const d = String(today.getDate()).padStart(2, "0");
    return `${y}-${m}-${d}`;
}

function monthKey(date) {
    return date.slice(0, 7);
}

function currentMonth() {
    return monthKey(localDate());
}

let transactions = [];
let selectedMonth = currentMonth();
let currentType = "expense";
let editingId = null;
let budget = 0;
let savingsGoal = {
    name: "",
    target: 0,
    saved: 0
};

let currency = "INR";

// ==================================
// 2. LOAD SAVED DATA
// ==================================

function loadData() {
    try {
        const saved = JSON.parse(
            localStorage.getItem(STORAGE_KEY) || "{}"
        );

        if (!saved || typeof saved !== "object") return;

        transactions = Array.isArray(saved.transactions)
            ? saved.transactions.filter(t =>
                t &&
                Number.isSafeInteger(t.id) &&
                typeof t.description === "string" &&
                Number.isFinite(t.amount) &&
                t.amount > 0 &&
                ["income", "expense"].includes(t.type) &&
                typeof t.category === "string" &&
                typeof t.date === "string" &&
                /^\d{4}-\d{2}-\d{2}$/.test(t.date)
            )
            : [];

        budget = Number.isFinite(saved.budget)
            && saved.budget >= 0 ? saved.budget : 0;

        savingsGoal = saved.savingsGoal || savingsGoal;

        currency = ["INR", "USD", "EUR", "GBP", "CAD", "AUD"]
            .includes(saved.currency) ? saved.currency : "INR";

    } catch (error) {
        console.error("Unable to load saved data:", error);
    }
}

function saveData() {
    try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
            transactions,
            budget,
            savingsGoal,
            currency
        }));
    } catch (error) {
        notify("Unable to save data in this browser.");
        console.error(error);
    }
}

// ==================================
// 3. HELPER FUNCTIONS
// ==================================

function money(amount) {
    return new Intl.NumberFormat("en-IN", {
        style: "currency",
        currency: currency,
        maximumFractionDigits: 2
    }).format(amount);
}

function getMonthTransactions() {
    return transactions.filter(t =>
        monthKey(t.date) === selectedMonth
    );
}

function getTotals() {
    return getMonthTransactions().reduce((totals, t) => {
        totals[t.type] += t.amount;
        return totals;
    }, {
        income: 0,
        expense: 0
    });
}

function notify(message) {
    const toast = document.getElementById("toast");
    toast.textContent = message;
    toast.classList.add("show");

    clearTimeout(window.toastTimer);

    window.toastTimer = setTimeout(() => {
        toast.classList.remove("show");
    }, 2200);
}

// ==================================
// 4. MONTH SELECTOR
// ==================================

function setupMonths() {
    const select = document.getElementById("monthSelect");
    select.replaceChildren();

    for (let i = 0; i < 18; i++) {
        const d = new Date(
            today.getFullYear(),
            today.getMonth() - i,
            1
        );

        const key = [
            d.getFullYear(),
            String(d.getMonth() + 1).padStart(2, "0")
        ].join("-");

        const option = document.createElement("option");
        option.value = key;
        option.textContent = d.toLocaleDateString("en-IN", {
            month: "long",
            year: "numeric"
        });

        select.appendChild(option);
    }

    select.value = selectedMonth;
}

// ==================================
// 5. UPDATE FINANCIAL SUMMARY
// ==================================

function renderSummary() {
    const { income, expense } = getTotals();
    const net = income - expense;

    document.getElementById("incomeTotal").textContent =
        money(income);

    document.getElementById("expenseTotal").textContent =
        money(expense);

    const netElement = document.getElementById("netTotal");

    netElement.textContent = money(net);
    netElement.className =
        "value " + (net < 0 ? "loss" : "profit");

    document.getElementById("netCaption").textContent =
        net > 0 ? "You are in profit this month"
        : net < 0 ? "You are spending more than you earn"
        : "You are breaking even";
}

// ==================================
// 6. MONTHLY CHART
// ==================================

function renderChart() {
    const chart = document.getElementById("chart");
    chart.replaceChildren();

    const keys = [];

    const [year, month] = selectedMonth.split("-").map(Number);

    for (let i = 5; i >= 0; i--) {
        const d = new Date(year, month - 1 - i, 1);

        keys.push(
            d.getFullYear() + "-" +
            String(d.getMonth() + 1).padStart(2, "0")
        );
    }

    const values = keys.map(key => {
        const totals = transactions
            .filter(t => monthKey(t.date) === key)
            .reduce((a, t) => {
                a[t.type] += t.amount;
                return a;
            }, { income: 0, expense: 0 });

        return totals.income - totals.expense;
    });

    const max = Math.max(1, ...values.map(Math.abs));

    keys.forEach((key, i) => {
        const column = document.createElement("div");
        column.className = "month";

        const area = document.createElement("div");
        area.className = "bar-area";

        const bar = document.createElement("div");

        bar.className =
            "bar" + (values[i] < 0 ? " negative" : "");

        bar.style.height =
            Math.max(2, Math.abs(values[i]) / max * 100) + "%";

        bar.title = money(values[i]);

        area.appendChild(bar);

        const label = document.createElement("span");
        label.className = "month-name";

        const [y, m] = key.split("-").map(Number);

        label.textContent = new Date(y, m - 1, 1)
            .toLocaleDateString("en-IN", { month: "short" });

        column.append(area, label);
        chart.appendChild(column);
    });
}

// ==================================
// 7. TRANSACTION FORM
// ==================================

const form = document.getElementById("transactionForm");

document.querySelectorAll(".toggle button")
.forEach(button => {
    button.addEventListener("click", () => {
        currentType = button.dataset.type;

        document.getElementById("type").value = currentType;

        document.querySelectorAll(".toggle button")
        .forEach(b => b.classList.toggle(
            "active", b === button
        ));

        const category = document.getElementById("category");

        if (currentType === "income" &&
            !["Salary", "Freelance", "Other"].includes(category.value)) {
            category.value = "Salary";
        }

        if (currentType === "expense" &&
            ["Salary", "Freelance"].includes(category.value)) {
            category.value = "Food";
        }
    });
});

form.addEventListener("submit", event => {
    event.preventDefault();

    const description =
        document.getElementById("description").value.trim();

    const amount =
        Number(document.getElementById("amount").value);

    const category =
        document.getElementById("category").value;

    const date =
        document.getElementById("date").value;

    if (!description || description.length > 60 ||
        !Number.isFinite(amount) || amount <= 0 ||
        !date || !/^\d{4}-\d{2}-\d{2}$/.test(date)) {
        notify("Please enter valid transaction details.");
        return;
    }

    if (editingId !== null) {
        const transaction = transactions.find(
            t => t.id === editingId
        );

        if (transaction) {
            Object.assign(transaction, {
                description,
                amount,
                category,
                date,
                type: currentType
            });
        }

        notify("Transaction updated!");

    } else {
        transactions.push({
            id: Date.now(),
            description,
            amount,
            category,
            date,
            type: currentType
        });

        notify("Transaction added!");
    }

    selectedMonth = monthKey(date);

    saveData();
    setupMonths();
    render();

    cancelEditing();
});

// ==================================
// 8. EDIT TRANSACTION
// ==================================

function editTransaction(id) {
    const t = transactions.find(item => item.id === id);

    if (!t) return;

    editingId = id;

    document.getElementById("description").value = t.description;
    document.getElementById("amount").value = t.amount;
    document.getElementById("category").value = t.category;
    document.getElementById("date").value = t.date;

    currentType = t.type;

    document.getElementById("type").value = t.type;

    document.querySelectorAll(".toggle button")
    .forEach(button => {
        button.classList.toggle(
            "active", button.dataset.type === t.type
        );
    });

    document.getElementById("formHeading").textContent =
        "Edit Transaction";

    document.getElementById("submitButton").textContent =
        "Save Changes";

    document.getElementById("cancelEdit").hidden = false;

    form.scrollIntoView({ behavior: "smooth" });
}

function cancelEditing() {
    editingId = null;

    form.reset();

    document.getElementById("date").value = localDate();

    currentType = "expense";
    document.getElementById("type").value = "expense";

    document.querySelectorAll(".toggle button")
    .forEach(button => {
        button.classList.toggle(
            "active", button.dataset.type === "expense"
        );
    });

    document.getElementById("formHeading").textContent =
        "Add a transaction";

    document.getElementById("submitButton").textContent =
        "+ Add Transaction";

    document.getElementById("cancelEdit").hidden = true;
}

document.getElementById("cancelEdit")
.addEventListener("click", cancelEditing);

// ==================================
// 9. DELETE TRANSACTION
// ==================================

function deleteTransaction(id) {
    const transaction = transactions.find(t => t.id === id);

    if (!transaction) return;

    if (!confirm(
        `Delete "${transaction.description}"?`
    )) return;

    transactions = transactions.filter(t => t.id !== id);

    if (editingId === id) {
        cancelEditing();
    }

    saveData();
    render();
    notify("Transaction deleted.");
}

// ==================================
// 10. DISPLAY TRANSACTIONS
// ==================================

function renderTransactions() {
    const list = document.getElementById("transactionList");

    const filter = document.getElementById("filter").value;

    const items = getMonthTransactions()
        .filter(t => filter === "all" || t.type === filter)
        .sort((a, b) =>
            b.date.localeCompare(a.date) || b.id - a.id
        );

    document.getElementById("transactionCount").textContent =
        items.length + " transactions this month";

    list.replaceChildren();

    if (items.length === 0) {
        const empty = document.createElement("div");
        empty.className = "empty";
        empty.textContent =
            "No transactions yet. Add your first transaction!";
        list.appendChild(empty);
        return;
    }

    items.forEach(t => {
        const row = document.createElement("div");
        row.className = "transaction-row";

        const main = document.createElement("div");
        main.className = "transaction-main";

        const icon = document.createElement("div");
        icon.className = "transaction-icon";
        icon.textContent = t.type === "income" ? "↗" : "↘";

        const details = document.createElement("div");

        const description = document.createElement("div");
        description.className = "transaction-description";
        description.textContent = t.description;

        const meta = document.createElement("div");
        meta.className = "transaction-meta";
        meta.textContent = t.category + " · " + t.date;

        details.append(description, meta);
        main.append(icon, details);

        const amount = document.createElement("div");
        amount.className =
            "amount " +
            (t.type === "income" ? "income-text" : "expense-text");

        amount.textContent =
            (t.type === "income" ? "+" : "−") + money(t.amount);

        const actions = document.createElement("div");
        actions.className = "actions";

        const edit = document.createElement("button");
        edit.textContent = "Edit";
        edit.setAttribute("aria-label", "Edit " + t.description);

        edit.addEventListener("click", () => editTransaction(t.id));

        const remove = document.createElement("button");
        remove.textContent = "×";
        remove.setAttribute("aria-label", "Delete " + t.description);

        remove.addEventListener("click", () =>
            deleteTransaction(t.id)
        );

        actions.append(edit, remove);
        row.append(main, amount, actions);

        list.appendChild(row);
    });
}

// ==================================
// 11. MONTHLY BUDGET
// ==================================

document.getElementById("saveBudget")
.addEventListener("click", () => {
    const value = Number(
        document.getElementById("budgetInput").value
    );

    if (!Number.isFinite(value) || value < 0) {
        notify("Enter a valid budget.");
        return;
    }

    budget = value;
    saveData();
    renderBudget();

    notify("Budget saved!");
});

function renderBudget() {
    const spent = getTotals().expense;

    const percentage = budget > 0
        ? Math.min((spent / budget) * 100, 100)
        : 0;

    const progress = document.getElementById("budgetProgress");

    progress.style.width = percentage + "%";
    progress.classList.toggle("over", spent > budget && budget > 0);

    document.getElementById("budgetSpent").textContent =
        "Spent: " + money(spent);

    document.getElementById("budgetRemaining").textContent =
        "Limit: " + money(budget);

    document.getElementById("budgetMessage").textContent =
        budget === 0 ? "Set a budget to monitor spending."
        : spent > budget ? "You have exceeded your budget!"
        : "Remaining: " + money(budget - spent);
}

// ==================================
// 12. SAVINGS GOALS
// ==================================

document.getElementById("saveGoal")
.addEventListener("click", () => {
    const name = document.getElementById("goalName").value.trim();

    const target = Number(
        document.getElementById("goalTarget").value
    );

    const saved = Number(
        document.getElementById("goalSaved").value
    );

    if (!name || !Number.isFinite(target) || target <= 0 ||
        !Number.isFinite(saved) || saved < 0) {
        notify("Enter valid savings goal details.");
        return;
    }

    savingsGoal = { name, target, saved };

    saveData();
    renderSavings();

    notify("Savings goal saved!");
});

function renderSavings() {
    const { name, target, saved } = savingsGoal;

    const percentage = target > 0
        ? Math.min(saved / target * 100, 100)
        : 0;

    document.getElementById("goalName").value = name || "";
    document.getElementById("goalTarget").value = target || "";
    document.getElementById("goalSaved").value = saved || "";

    document.getElementById("goalProgress").style.width =
        percentage + "%";

    document.getElementById("goalCurrent").textContent =
        "Saved: " + money(saved);

    document.getElementById("goalTargetLabel").textContent =
        "Target: " + money(target);

    document.getElementById("goalMessage").textContent =
        target === 0 ? "Start building your savings."
        : saved >= target ? "Congratulations! Goal achieved!"
        : Math.round(percentage) + "% completed · " +
          money(target - saved) + " to go";
}

// ==================================
// 13. EXPORT CSV
// ==================================

document.getElementById("exportCSV")
.addEventListener("click", () => {
    const rows = [
        ["Description", "Amount", "Type", "Category", "Date"]
    ];

    getMonthTransactions().forEach(t => {
        rows.push([
            t.description,
            t.amount,
            t.type,
            t.category,
            t.date
        ]);
    });

    const csv = rows.map(row =>
        row.map(value =>
            '"' + String(value).replace(/"/g, '""') + '"'
        ).join(",")
    ).join("\r\n");

    const blob = new Blob(["\uFEFF" + csv], {
        type: "text/csv;charset=utf-8;"
    });

    const url = URL.createObjectURL(blob);
    const link = document.createElement("a");

    link.href = url;
    link.download = "MoneyMagnet-transactions.csv";

    link.click();

    URL.revokeObjectURL(url);

    notify("CSV exported!");
});

// ==================================
// 14. CURRENCY
// ==================================

document.getElementById("currency")
.addEventListener("change", event => {
    currency = event.target.value;

    saveData();
    render();

    notify("Currency updated.");
});

// ==================================
// 15. MONTH AND FILTER
// ==================================

document.getElementById("monthSelect")
.addEventListener("change", event => {
    selectedMonth = event.target.value;
    render();
});

document.getElementById("filter")
.addEventListener("change", renderTransactions);

// ==================================
// 16. MAIN RENDER FUNCTION
// ==================================

function render() {
    renderSummary();
    renderChart();
    renderTransactions();
    renderBudget();
    renderSavings();
}

// ==================================
// 17. START APPLICATION
// ==================================

function init() {
    loadData();

    document.getElementById("currency").value = currency;

    setupMonths();

    document.getElementById("date").value = localDate();

    document.getElementById("budgetInput").value = budget || "";

    render();
}

init();

</script>
</body>
</html>


