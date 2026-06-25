# Smart Contracts (Tezos / SmartPy) ⛓️

A collection of educational **smart contracts for the Tezos blockchain**, written in [SmartPy](https://smartpy.io/) — a Python-like language for developing Tezos contracts. Each contract demonstrates key concepts: access control, condition checks (`verify`), balance handling, token transfers, and time locks. All contracts come with test scenarios.

---

## 📑 Table of Contents

- [Contracts](#-contracts)
  - [Add / Substract / Reset](#1-addsubstractresetandverifycontractpy--counter-with-checks)
  - [Wallet contract](#2-wallet_contractpy--wallet-with-a-limit-and-a-time-lock)
  - [Wallet with variable limit](#3-wallet_with_variable_limitpy--wallet-with-an-adjustable-limit)
- [SmartPy Concepts Used](#-smartpy-concepts-used)
- [Requirements](#-requirements)
- [Running & Testing](#-running--testing)
- [Project Structure](#-project-structure)
- [Disclaimer](#-disclaimer)

---

## 📜 Contracts

### 1. `AddSubstractResetAndVerifyContract.py` — counter with checks

A counter contract (`number`) with access control and input validation.

| Entry point        | Who can call it | What it does                                                               |
|--------------------|-----------------|----------------------------------------------------------------------------|
| `add_number(value)`| anyone          | Adds `value` to the counter                                               |
| `substraction(v)`  | owner only      | Subtracts `value` from the counter                                        |
| `reset()`          | owner only      | Resets the counter to zero                                                |

**Checks (`sp.verify`):**
- ➕ `add_number` only accepts values **below 10**.
- 🔁 You cannot call `add_number` **twice in a row** from the same sender (tracked via `last_caller`).
- 🔐 `substraction` and `reset` are available **only to the owner** (`owner`), set at deployment.

---

### 2. `Wallet_contract.py` — wallet with a limit and a time lock

A faucet-style contract: it accepts donations and lets the owner withdraw funds with restrictions.

| Entry point       | Who can call it | What it does                                                        |
|-------------------|-----------------|---------------------------------------------------------------------|
| `collect(amount)` | owner only      | Withdraws `amount` (in tez) to the owner's address                  |
| `donate()`        | anyone          | Funds the contract balance (accepts a transfer)                     |

**Checks on withdrawal (`collect`):**
- 🔐 Only the **owner** can call it.
- 💰 The balance must have sufficient funds.
- 📉 The withdrawal must not exceed the **maximum limit** (`max_amount`), set at deployment.
- ⏱️ **Time lock:** at least **2 minutes** must pass between withdrawals (tracked via `last_call`).

---

### 3. `Wallet_with_variable_limit.py` — wallet with an adjustable limit

An extension of the previous contract: the withdrawal limit can be changed with a large donation.

In addition to `collect` and `donate`, it adds an entry point:

| Entry point             | What it does                                                              |
|-------------------------|--------------------------------------------------------------------------|
| `donate_and_change(new_top)` | Funds the contract and **sets a new withdrawal limit** (`max_amount`) |

**Checks in `donate_and_change`:**
- 💵 The transfer amount must be **greater than 100 tez**.
- 📈 The new limit must be **greater than 1 tez**.

---

## 🧠 SmartPy Concepts Used

- **State storage** — `self.init(...)` (e.g. `owner`, `number`, `max_amount`, `last_call`).
- **Entry points** — `@sp.entry_point`, the contract's public methods.
- **Access control** — `sp.verify(sp.sender == self.data.owner, ...)`.
- **Optional types** — `sp.none` / `sp.some(...)` / `.open_some()`.
- **Working with time** — `sp.now`, `.add_minutes(2)` for time locks.
- **Transfers and balance** — `sp.send(...)`, `sp.balance`, `sp.amount`, `sp.utils.nat_to_tez(...)`.
- **Test scenarios** — `@sp.add_test` + `sp.test_scenario()` with `valid = True/False` assertions.

---

## 🧰 Requirements

- **Python 3.x**
- **[SmartPy](https://smartpy.io/)** — install via the official installer:

```bash
sh <(curl -s https://smartpy.io/cli/install.sh)
```

> 💡 The easiest way to explore and run the contracts is the online **[SmartPy IDE](https://smartpy.io/ide)**: paste the file contents and click **Run**.

---

## ▶️ Running & Testing

Each file contains a built-in test scenario (`@sp.add_test`) that verifies correct and incorrect behavior of the contract.

**Option 1 — SmartPy IDE (recommended):**
1. Open [smartpy.io/ide](https://smartpy.io/ide).
2. Paste the contents of the desired `.py` file.
3. Click **Run** — the test results and storage state appear on the right.

**Option 2 — SmartPy CLI:**

```bash
# Run a contract and its tests; results are saved to the output directory
~/smartpy-cli/SmartPy.sh test AddSubstractResetAndVerifyContract.py output
~/smartpy-cli/SmartPy.sh test Wallet_contract.py output
~/smartpy-cli/SmartPy.sh test Wallet_with_variable_limit.py output
```

The test results verify that:
- ✅ valid calls succeed (`valid = True`);
- ❌ rule violations (wrong sender, exceeding the limit, calling twice in a row, withdrawing too early) are **rejected** (`valid = False`).

---

## 📂 Project Structure

```
smart_contract/
├── AddSubstractResetAndVerifyContract.py   # Counter with access control and checks
├── Wallet_contract.py                      # Wallet with a withdrawal limit and a 2-min time lock
├── Wallet_with_variable_limit.py           # Wallet with an adjustable withdrawal limit
└── README.md                               # This file
```

---

## ⚠️ Disclaimer

These are **educational** contracts created for learning SmartPy/Tezos development. They are **not intended for production use** and have not undergone a security audit. Always test thoroughly and audit before deploying real contracts.

---

> A set of SmartPy smart contracts demonstrating access control, input validation, limits, time locks, and token transfers on the Tezos blockchain.
