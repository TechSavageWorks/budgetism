<h1 align="center">Budgetism</h1>

<p align="center"><b>Your finances. Your control.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/budgetism/releases"><img src="https://img.shields.io/github/v/release/TechSavageWorks/budgetism?include_prereleases&label=preview&color=1765c5" alt="Latest development prerelease"></a>
  <img src="https://img.shields.io/badge/Windows-x64-0b1f43" alt="Windows x64">
  <img src="https://img.shields.io/badge/Flutter-client-0b1f43" alt="Flutter client">
  <img src="https://img.shields.io/badge/data-encrypted%20local-ff8b17" alt="Encrypted local workspace">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="Budgetism main window with fictional accounts and amounts">
</p>

> **0.1.0-dev.18 development preview.** Building on user-confirmed dev.17, this iteration adds a provider-independent fictional bank feed, explicit account mapping and a unified Needs Review inbox. Pending records, reported balances and refresh checkpoints stay separate from recorded transactions. First mapping requires backup and format-8 consent; simply opening the app does not upgrade data. Check [validation](docs/VALIDATION.md) for exact test and package evidence. Keep independent encrypted backups. This is not a production release.

## Features

Budgetism is a private personal-finance app for people who want their accounts, budgets and plans in an encrypted workspace on their own Windows PC.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🔐 Private workspace</h3>Encrypted local SQLite data, an optional password or protected device key, and independent encrypted backups.</td>
    <td width="33%" valign="top"><h3>💳 Accounts and transactions</h3>Exact cents, balanced postings, transfers, splits, edits, voids, audit and a searchable register.</td>
    <td width="33%" valign="top"><h3>📊 Budgets</h3>Monthly allocations against actual spending, three rollover modes, copying and drilldown.</td>
  </tr>
  <tr>
    <td valign="top"><h3>📅 Plans and forecasts</h3>Scheduled bills, income and transfers, a financial calendar and a daily cash-flow forecast.</td>
    <td valign="top"><h3>📥 Imports and review</h3>Previewed CSV imports, categorization rules and one Needs Review inbox, all applied only when you say so.</td>
    <td valign="top"><h3>🧾 Reports and reconciliation</h3>Historical reports with CSV export, and statement reconciliation to an exact zero difference.</td>
  </tr>
</table>

### Everyday use

- **Home and navigation:** through-today Home summaries and direct actions, Settings tools, searchable entry choices, local payee completion and explicit repeat entry.
- **Accounts and transactions:** USD checking/savings/cash/debt, exact cents, balanced postings, transfers, splits, edits, voids, audit and search.
- **Transaction register:** search words/phrases/exclusions, combined dates/accounts/categories/types/amount/source/status filters, sorting, whole and split totals, protected details.
- **Date controls:** calendar selection for schedule/occurrence/statement/rule/register dates, Today/Yesterday, quick ranges and visual budget month/year.
- **Local workspace:** encrypted SQLite data, optional password or protected device key, independent encrypted backup/restore.

### Budgets and planning

- **Budgets:** monthly allocations, actual spending, three rollover modes, copying and transaction drilldown.
- **Scheduled:** bills, income and transfers; manual recording, postpone/skip, pause/resume and history.
- **Matching:** explicit linking of an existing actual transaction to an unresolved occurrence without reposting.
- **Calendar and forecasts:** read-only dated activity and scheduled daily cash flow, with overdue disclosure and device-only thresholds.

### Imports, rules and review

- **CSV imports:** local mapping/review, signed amounts, transfers, existing matches, persistent duplicate receipts.
- **Import profiles:** saved header/date/sign settings, default categories, explicit application, rename/archive/restore.
- **Categorization rules:** ordered payee/account/amount/source conditions, preview and explicit selected category changes; protected entries excluded.
- **Category history:** inspect prior rule-applied batches and explicitly undo eligible complete batches without moving money.
- **CSV category suggestions:** explicit preview and selected rule suggestions for new import rows; manual choices, transfers and duplicate decisions protected.
- **Fictional bank simulation:** account mapping, source identities, atomic paged refresh, reported/available balances, timestamps, interruption/retry and disconnect.
- **Needs Review:** categories, duplicates, pending ambiguity, transfers/card payments, schedule matches, corrections/removals and reconciliation conflicts.

### Reports and reconciliation

- **Reports:** historical date/account filters, income/spending totals, category drilldown, monthly trends, recorded balances and explicit CSV export.
- **Statement reconciliation:** selected cleared transactions, exact zero difference, retained history, protected records and explicit latest-statement reopening.

**Not enabled:** local cross-device synchronization, live bank feeds, multi-currency, automatic posting, reminders or in-app installation. The web build retains the sample/existing-server interface; it does not provide browser-local financial storage. No server setup is required or added in this milestone.

## Screenshots

Captured from the Flutter client running natively on Linux (not a validated target; the published build is Windows x64) with an encrypted local workspace that holds only fictional accounts, payees and amounts. The bank feed is the app's built-in fictional simulation.

Select a screenshot title to expand it here without leaving the README.

<details>
<summary><b>Transaction register with search, sorting and filters</b></summary>

<img src="docs/images/transactions.png" alt="Transaction register with search, sorting and filters" width="900">

</details>

<details>
<summary><b>Monthly budgets</b></summary>

<img src="docs/images/budgets.png" alt="Monthly budgets" width="900">

</details>

<details>
<summary><b>Scheduled cash-flow forecast</b></summary>

<img src="docs/images/forecasts.png" alt="Scheduled cash-flow forecast" width="900">

</details>

<details>
<summary><b>Needs Review inbox</b></summary>

<img src="docs/images/needs-review.png" alt="Needs Review inbox" width="900">

</details>

<details>
<summary><b>Accounts</b></summary>

<img src="docs/images/accounts.png" alt="Accounts" width="900">

</details>

<details>
<summary><b>Adding a transaction</b></summary>

<img src="docs/images/add-transaction.png" alt="Adding a transaction" width="900">

</details>

<details>
<summary><b>Categorization rules with preview</b></summary>

<img src="docs/images/categorization-rules.png" alt="Categorization rules with preview" width="900">

</details>

<details>
<summary><b>Scheduled bills, income and transfers</b></summary>

<img src="docs/images/scheduled.png" alt="Scheduled bills, income and transfers" width="900">

</details>

<details>
<summary><b>Financial calendar</b></summary>

<img src="docs/images/calendar.png" alt="Financial calendar" width="900">

</details>

<details>
<summary><b>Fictional bank connection and refresh status</b></summary>

<img src="docs/images/connections.png" alt="Fictional bank connection and refresh status" width="900">

</details>

<details>
<summary><b>Financial reports with date, account and CSV export options</b></summary>

<img src="docs/images/reports.png" alt="Financial reports with date, account and CSV export options" width="900">

</details>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/budgetism/releases"><b>⬇️ Development prereleases</b></a> · no stable release has been published yet
</p>

The build documented here (dev.18) is a verified development artifact: use **Budgetism-Windows-x64-development** from the successful GitHub Actions run recorded in [the handoff](DEVELOPMENT_HANDOFF.md). Extract the outer artifact ZIP and then the inner **Budgetism-Windows-x64.zip**. Keep `Budgetism.exe`, every DLL and the data folder together. Do not download the source snapshot or updater-only binary to run the application.

Development prereleases on the releases page carry these files:

| File | What it is |
| --- | --- |
| `Budgetism-Windows-x64.zip` | The desktop app: `Budgetism.exe`, its DLLs and data folder. |
| `Budgetism-API-Windows-x64.zip` | The retained API program, for API program updates only. Not needed to run the desktop app. |
| `checksums.sha256` | SHA-256 hashes of both ZIPs. |

Development artifacts and prereleases are test downloads, not production releases. Executables are unsigned. Before delivery, CI must build/test and scan both the exact Windows ZIP and extracted runtime files with Microsoft Defender; scan evidence is retained separately. A clean scan is not signing, an independent audit or universal browser reputation. Do not bypass antivirus detections; retain the exact detection name and affected file for investigation.

## Requirements

- Windows x64 for the validated portable distribution. Other native targets remain unvalidated.
- No Flutter, developer tools, bank connection or server is required to run the saved local workspace.
- Use the same Windows account and its protected key store when replacing only the program folder.

## Getting started

1. Export a backup before testing a newer build, keep its separate password, and close all Budgetism windows.
2. Extract the new application into its own folder and launch `Budgetism.exe`.
3. Choose **Open local workspace** for saved records; **Explore with sample data** is temporary and separate. Do not delete or recreate the saved workspace when updating.
4. Open **Settings** for categories, categorization rules/history, saved import profiles, statements, workspace security and backups. Narrow windows offer the full navigation through **More**.

Local password prompting is optional; independently encrypted exports still require a backup password. There is no recovery of a forgotten backup password or lost device key without a usable backup.

## How to use

- **Home:** separates recorded balances through today from future-dated actuals, scheduled plans and forecasts. Its budget shortcut opens the current month. See [everyday use](docs/DAILY_USE.md).
- **Record money:** record actual income/expenses/transfers in **Transactions**. Budget allocations and schedules do not move money. **Save and add another** commits one entry, then clears amount, payee, notes, splits and transfer destination.
- **Scheduled items:** record a scheduled occurrence only when appropriate, or use **Match existing** when its actual transaction is already present.
- **CSV import:** preview is read-only until explicit import; review signs, dates, categories, transfer direction and duplicate decisions.
- **Reconcile:** **Accounts > Reconcile statements**; select only entries cleared on the statement. Finish requires an exact zero difference.
- **Reports:** select dates/accounts and inspect Overview, Categories, Monthly or Balances. CSV exports are unencrypted and are not backups.
- **Dates:** date fields have a calendar-month icon; choose a day and **Use date** rather than typing.

<details>
<summary><b>Fictional bank feed and Needs Review</b></summary>

Connections stages a fictional feed locally. Use separate fictional accounts, review the opening baseline, and explicitly approve the format upgrade before mapping. Needs Review controls recording, linking, paired transfers and corrections. Refresh never alters recorded spending or user categories/notes. Reconciled corrections require reopening statements or keeping the recorded entry unchanged. See [bank synchronization](docs/BANK_SYNC.md) and [desktop test steps](docs/WINDOWS_TESTING.md). No live bank enrollment, credentials, remote service or background retrieval is enabled.
</details>

<details>
<summary><b>Statement reconciliation</b></summary>

Accounts > Reconcile statements compares outstanding recorded entries with a signed statement closing balance. The first statement starts at the account opening balance; later statements start at the prior completed closing balance. Select only entries cleared on the statement. Finish requires exact zero difference and review confirmation. No balancing transactions are created. Reopen the latest statement with a reason before correcting a protected transaction. Transfers remain protected while reconciled on either side.

The first reconciliation completion still requires backup/consent for financial schema 5. Viewing alone does not upgrade. Older builds cannot read the upgraded workspace. See [reconciliation semantics](docs/RECONCILIATION.md) and [the new-feature desktop test](docs/WINDOWS_TESTING.md). Earlier budgeting/import/forecast setup tests need not be repeated.
</details>

<details>
<summary><b>Reports</b></summary>

Reports reads existing records without a new format upgrade. Select dates/accounts and inspect Overview, Categories, Monthly or Balances. CSV exports are unencrypted, require explicit confirmation and are not backups. See [report semantics](docs/REPORTS.md), including the limits of undated opening balances.
</details>

<details>
<summary><b>Categorization rules, history and CSV suggestions</b></summary>

Categorization rules are opened from **User options > Manage categories > Categorization rules**. Add a rule, then generate a dated preview and select the entries to change. Saving a rule does not change transactions, and no rule runs automatically. Category changes can move spending between budgets, but account balances and transaction counts stay unchanged. Reconciled, split, transfer and voided entries are excluded. The first rule save needs backup/consent for financial schema 6; older builds cannot open it. See [categorization rules](docs/CATEGORIZATION_RULES.md).

Categorization rules > History shows prior batches and supports reviewed, reasoned, category-only undo when every affected transaction remains unchanged and unprotected. See [category history](docs/CATEGORY_HISTORY.md).

During CSV review, **Review category suggestions** uses saved enabled rules for eligible new rows. Nothing is selected automatically. Acceptance only changes the unsaved preview; the final CSV review/import remains separate. Manual categories, matches, transfers, handled and skipped rows are protected. No new format upgrade. See [CSV rule suggestions](docs/CSV_RULE_SUGGESTIONS.md).
</details>

<details>
<summary><b>Transaction register search and filters</b></summary>

The local Transactions screen provides combined search and filters. Search words are ANDed; use quoted phrases or a minus-prefixed exclusion. Amount filters/sorting use the full unsigned transaction amount. A category filter uses that category's exact contribution in income/expense summaries. Transfers are listed separately, never as spending. Voided entries are hidden by default and excluded from totals when shown. Filters stay in this workspace session only. Select a row to inspect it, then explicitly choose Edit transaction when allowed. No format upgrade. See [register behavior](docs/TRANSACTION_REGISTER.md).
</details>

<details>
<summary><b>CSV import profiles</b></summary>

CSV import profiles save only mapping settings and defaults inside the encrypted workspace. Select a file and profile, choose Apply selected profile, review its mapping and destination account, then preview before importing. Missing or ambiguous mapped headers are rejected. First profile save requires backup/consent for schema 7, which older apps cannot open. See [saved import profiles](docs/IMPORT_PROFILES.md).
</details>

<details>
<summary><b>Date controls and quick entry</b></summary>

Date fields have a calendar-month icon; choose a day and Use date rather than typing. Optional end dates can be cleared. Register and rule ranges support calendar ranges and common shortcuts, preserving other filters. Budget month navigation offers a month grid and year picker. Transaction entry has Today and Yesterday. Choosing or cancelling a date never saves a transaction by itself, and locked dates remain protected. See [date controls](docs/DATE_CONTROLS.md).

When adding local transactions, account/category fields are searchable and payees can be completed from existing local history. Save and add another explicitly commits one entry, then clears amount, payee, notes, splits and transfer destination. The ordinary category, account, type and date remain only for the open dialog. Closing does not undo entries already saved. No personal defaults or search terms are written to unencrypted preferences.
</details>

## Updates and settings

The public release checker uses caching, rate limits and verified downloads. Installation remains disabled pending native end-to-end update validation. Stable filenames are `Budgetism.exe` and `Budgetism-Windows-x64.zip`. Settings and data are per-user, not beside the executable.

| What | Where |
| --- | --- |
| Encrypted workspace (Windows) | `%LOCALAPPDATA%/Budgetism/finance/workspace.sqlite3` |
| Backups | Encrypted exports you choose to save, each with its own password |

Copying the workspace database alone is not a portable backup. Read [local storage](docs/LOCAL_STORAGE.md) before changing recovery or security behavior.

## Troubleshooting

- **The app is missing files after extraction:** keep all supporting files (DLLs and the data folder) beside `Budgetism.exe`.
- **An older build can't open the workspace:** an older executable must not open a newer financial schema; use the pre-upgrade exported backup for recovery rather than deleting application data.
- **A stale-window error appears:** close and reopen the workspace.
- **A statement shows a nonzero difference:** review entries and balances; don't force an adjustment.
- **Reporting a problem:** give the exact message without posting private financial data.

## Development

Read [AGENTS.md](AGENTS.md) and [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md) before changes. Source is Flutter/Dart with a retained .NET API, PostgreSQL design, Go update helper and non-publishing GitHub Actions validation. Do not enable server deployment, integrations, releases, tags or automatic installation without the relevant authorization.

```bash
python scripts/check_layout.py --self-test
python scripts/check_layout.py
```

Flutter remains pinned to 3.47.8 in CI. Generate temporary runners, resolve packages, run analysis and all unit/widget tests, then the native security/schedule/import/matching/reconciliation/rules/undo/profiles/CSV-rules/quick-entry/bank-sync write/read process pairs and planning/report/register preservation tests plus native calendar UI/save/reopen checks. Build Windows/web with `APP_VERSION=0.1.0-dev.18`. Run the source-layout and package-verifier negative controls, backend ledger contracts, Go tests and the exact-package scan. Record any unperformed checks explicitly.

Supporting details: [everyday use](docs/DAILY_USE.md), [bank connection plan](docs/BANK_CONNECTION_PLAN.md), [date controls](docs/DATE_CONTROLS.md), [next usability priorities](docs/USABILITY_ROADMAP.md), [CSV rule suggestions](docs/CSV_RULE_SUGGESTIONS.md), [import profiles](docs/IMPORT_PROFILES.md), [category history](docs/CATEGORY_HISTORY.md), [register](docs/TRANSACTION_REGISTER.md), [categorization rules](docs/CATEGORIZATION_RULES.md), [status](docs/IMPLEMENTATION_STATUS.md), [recurring](docs/RECURRING.md), [matching](docs/MATCHING.md), [CSV](docs/CSV_IMPORT.md), [planning](docs/PLANNING.md), [reconciliation](docs/RECONCILIATION.md), [reports](docs/REPORTS.md), [validation](docs/VALIDATION.md), and [development notes](docs/releases/0.1.0-dev.18.md).
