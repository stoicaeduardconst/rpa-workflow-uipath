# Project A — Invoice processing (Phase 2, UiPath Studio)

Group 3, phase 2 → **Project A** (invoice processing), implemented as a classic, deterministic UiPath Studio robot. The robot talks to the course hub **only through the API** (no UI automation, no AI model, no Invoke Code), receives only `in_BaseUrl`, and reads the business date from `GET /context` and every rule parameter from `GET /config`.

## What the assignment requires

Sources: "01 Ghid student", "02 Proiect A - Procesarea facturilor", "05 UiPath - fazele 2 si 3".

**Process** — for every document in `GET /inbox` (canonical order), record exactly one decision (`APPROVED`, `REJECTED`, `MANUAL_REVIEW`, `DUPLICATE`) with reason codes and extracted fields, then send the notifications required by the outcome (once each, after the decision), and at the end post the report.

1. `GET /context` (business date) and `GET /config` (parameters).
2. `GET /inbox` and `GET /history` without filter (for restarts).
3. Per document: `GET /history?document_id=...`; if a decision exists → restart rules.
4. `GET /documents/{id}` and extraction (UBL XML, or PDF in the `ro` / `en` / `bilingual` templates). Unreadable → A-R01.
5. `GET /history?supplier_cui=...&invoice_number=...` (normalized) → A-R15 duplicate.
6. Rules A-R02..A-R14 with `GET /suppliers/{cui}` and `GET /purchase-orders/{po}` read now.
7. `POST /decisions` with key `{document_id}:decision`.
8. After 201: `POST /notifications` with key `{document_id}:notification:{recipient_role}`.
9. After the last document: `POST /report` (key `report`, then `report-2`, `report-3`… on `IDEMPOTENCY_KEY_REUSED`) and exit 0.

**Rules** (all triggered codes are listed, sorted alphabetically, no repeats; `REJECTED` if any code is of class REJECTED, else `MANUAL_REVIEW` if any code, else `APPROVED`; equality never triggers):

| Rule | Trigger | Outcome | Code |
|---|---|---|---|
| A-R01 | document unreadable (only code) | MANUAL_REVIEW | `EXTRACTION_FAILED` |
| A-R15 | other document in history, same normalized CUI + number, outcome ≠ REJECTED (only code) | DUPLICATE | `DUPLICATE_INVOICE` |
| A-R02 | supplier `GET /suppliers/{cui}` → 404 | MANUAL_REVIEW | `SUPPLIER_UNKNOWN` |
| A-R03 | supplier `INACTIVE` / `BLOCKED` | REJECTED | `SUPPLIER_INACTIVE` / `SUPPLIER_BLOCKED` |
| A-R13 | normalized invoice IBAN ≠ registry IBAN | MANUAL_REVIEW | `IBAN_MISMATCH` |
| A-R04 | no PO reference | MANUAL_REVIEW | `PO_MISSING` |
| A-R05 | PO → 404 (number exactly as printed) | MANUAL_REVIEW | `PO_NOT_FOUND` |
| A-R06 | PO `supplier_cui` ≠ invoice CUI | REJECTED | `PO_SUPPLIER_MISMATCH` |
| A-R07 | PO `CLOSED` | REJECTED | `PO_CLOSED` |
| A-R08 | invoice currency ≠ PO currency | REJECTED | `CURRENCY_MISMATCH` |
| A-R09 | issue > business date / due < issue / issue < PO `order_date` | REJECTED / REJECTED / MANUAL_REVIEW | `INVOICE_DATE_IN_FUTURE` / `DUE_DATE_BEFORE_ISSUE` / `INVOICE_BEFORE_PO` |
| A-R10 | a line value or one of the 3 totals differs from the recalculation by more than `amount_tolerance` | MANUAL_REVIEW | `TOTAL_MISMATCH` |
| A-R11 | a line VAT rate not valid at delivery date (else issue date) | REJECTED | `VAT_RATE_INVALID` |
| A-R12 | net > PO `remaining_balance` (live) | MANUAL_REVIEW | `PO_BALANCE_EXCEEDED` |
| A-R14 | gross > `auto_approval_limit[currency]` | MANUAL_REVIEW | `ABOVE_APPROVAL_LIMIT` |

Omissions: A-R03, A-R06, A-R13 if A-R02 fired; A-R06, A-R07, A-R08, A-R12 and `INVOICE_BEFORE_PO` if A-R04 or A-R05 fired; A-R12 if A-R08 fired.

**Special cases**: A-R16 notifications from `notification_matrix` (SUPPLIER email from the registry only, omitted when the supplier is not in the registry); A-R17 `POST /decisions` answering 500 on all 3 attempts → report `FAILED`, no notifications, continue; A-R18 decision with source `EARLIER_RUN` → report `ALREADY_PROCESSED`, nothing downloaded or written.

**Restarts** — the robot can be stopped at any moment and started again on the same `BASE_URL`: `THIS_RUN` decision → only missing notifications, report `RECORDED`; no decision → decide normally, but as at its inbox position (A-R12 adds back nets of later `APPROVED THIS_RUN` decisions on the same PO; A-R15 ignores `THIS_RUN` decisions of later documents).

**Common rules** — exact decimals (never float), half-up rounding only in A-R10; retry policy (500/502/503/504/timeout: max 3 attempts honoring `Retry-After`; 429 `RATE_LIMITED`: wait and resend without consuming an attempt, max 10 waits; 429 `RUN_REQUEST_LIMIT` → stop; other 4xx are not retried); fixed idempotency keys; same key and body on every attempt; one log line per document and per retry.

**Phase 2 constraints** — UiPath Studio, Cross-platform project, all hub calls through `HubRequest.xaml`, no Retry Scope, no UI automation, no business rules in Invoke Code / coded workflows (max 40 lines total, helpers only), one rule per workflow with the rule id in the file name, no hard-coded parameters, no machine clock, no key in the project.

**Deliverables** — project in git (`.local/` ignored), this README, the log of a public run with its `run_id`, tags `phase2-submission` and `phase2-cr` (see CR-2 below).

## Project

- UiPath Studio **2026.10** (`studioVersion` 26.10.0.0), Process, Cross-platform, C# expressions, entry point `Main.xaml` (`in_BaseUrl`).
- Packages: `UiPath.System.Activities` 26.10.0, `UiPath.WebAPI.Activities` 2.5.2, `UiPath.PDF.Activities` 4.7.0.
- Invoke Code: **none**. Coded workflows: **none authored** (`.codedworkflows/` holds only Studio-generated files).

| Workflow | Responsibility |
|---|---|
| `Main.xaml` | `/context`, `/config`, `/inbox`, `/history` at start; loop in inbox order; `POST /report` with `report`, `report-2`, … |
| `HubRequest.xaml` | Course template, unchanged: every HTTP call, retry policy, idempotency header, PDF download |
| `ProcessDocument.xaml` | Per document: history lookup, A-R18, restart replay, `POST /decisions`, A-R17, `IDEMPOTENCY_KEY_REUSED` read-back, log line, report item |
| `DecideDocument.xaml` | Steps 4–6: download, extraction, A-R01, A-R15, supplier and PO reads, live balance with restart correction |
| `Extraction/ExtractUbl.xaml` | UBL paths from the spec, namespace-aware; any parse/missing/invalid field → unreadable |
| `Extraction/ExtractPdf.xaml` | `Read PDF Text` (preserve formatting); template from title; exact `label: value` lookup; notes row ignored; two-column rows split on 2+ spaces (or before `Supplier…`/`Customer…` labels if spaces are compressed) |
| `Rules/A_R01_ExtractionFailed.xaml` … `Rules/A_R15_Duplicate.xaml` | One workflow per rule; each returns `out_ReasonCodes` |
| `Rules/EvaluateInvoice.xaml` | Calls A-R02..A-R14 in order, applies the omissions, sorts codes, picks the outcome, builds the decision body |
| `Notifications/A_R16_SendNotifications.xaml` | Notification matrix row, skips roles already in `GET /notifications`, SUPPLIER email from the registry |

Rule → workflow: A-R01 `A_R01_ExtractionFailed`, A-R02 `A_R02_SupplierUnknown`, A-R03 `A_R03_SupplierStatus`, A-R04 `A_R04_PO_Missing`, A-R05 `A_R05_PO_NotFound`, A-R06 `A_R06_PO_SupplierMismatch`, A-R07 `A_R07_PO_Closed`, A-R08 `A_R08_CurrencyMismatch`, A-R09 `A_R09_Dates`, A-R10 `A_R10_Arithmetic`, A-R11 `A_R11_VatRate`, A-R12 `A_R12_PoBalance`, A-R13 `A_R13_Iban`, A-R14 `A_R14_ApprovalLimit`, A-R15 `A_R15_Duplicate`, A-R20 `A_R20_PreferredApprovalLimit` (CR-2), A-R21 `A_R21_LowPoRemaining` (CR-2), A-R16 `Notifications/A_R16_SendNotifications`, A-R17 and A-R18 in `ProcessDocument.xaml`.

## Assumptions

- `content_type` from `/inbox` containing `PDF` selects the PDF extractor; everything else is UBL XML.
- Amounts are kept as invariant decimal strings and parsed with `decimal.Parse(..., CultureInfo.InvariantCulture)`; decision amounts are formatted `0.00`.
- PO `supplier_cui` is normalized like an invoice CUI before comparison; `order_date` uses its first 10 characters (`yyyy-MM-dd`).
- A missing `auto_approval_limit` entry for the invoice currency means no A-R14 check.
- A matrix row entry is skipped when its recipient address is unknown (SUPPLIER not in the registry, or role missing from `recipients`).
- Any other failed call (after the retry policy) stops the robot with a non-zero exit, without inventing a result.

## How to run and test

Prerequisites: UiPath Studio 2026.10 signed in, Python 3.10+, Node.js 22+, and the uip CLI:

```bash
npm install -g @uipath/cli
uip login
```

Set the variables once per terminal (never commit the key):

```bash
export BPA_HUB=https://apb.majordom.tech
export BPA_KEY='your-personal-key'
export PROJECT="$HOME/Documents/UiPath/rpa-workflow-uipath"
export RUNNER="$HOME/Downloads/Instrumente/bpa_runner.py"
```

1. Validate and build (compiles every workflow and all C# expressions):

   ```bash
   uip rpa validate --project-dir "$PROJECT" --file-path Main.xaml --output json
   uip rpa build "$PROJECT" --log-level Warn --output json
   ```

2. Public suite, robot started by the runner; the log (with `run_id`) is saved for submission:

   ```bash
   mkdir -p "$PROJECT/logs"
   python3 "$RUNNER" --project A --suite public -- \
     uip rpa run --file-path Main.xaml --project-dir "$PROJECT" --input-arguments "in_BaseUrl={base_url}" \
     2>&1 | tee "$PROJECT/logs/public-run.log"
   ```

3. Sandbox suite with other values and identifiers:

   ```bash
   python3 "$RUNNER" --project A --suite sandbox --seed 42 -- \
     uip rpa run --file-path Main.xaml --project-dir "$PROJECT" --input-arguments "in_BaseUrl={base_url}"
   ```

4. Only some scenarios:

   ```bash
   python3 "$RUNNER" --project A --suite public --scenarios A-P03,A-P07 -- \
     uip rpa run --file-path Main.xaml --project-dir "$PROJECT" --input-arguments "in_BaseUrl={base_url}"
   ```

5. Restart test (paused after the 5th write, then 2 more starts). The robot stops itself on `RUN_PAUSED`:

   ```bash
   python3 "$RUNNER" --project A --suite public --kill-after-writes 5 --invocations 2 -- \
     uip rpa run --file-path Main.xaml --project-dir "$PROJECT" --input-arguments "in_BaseUrl={base_url}"
   ```

   If a robot execution is still running afterwards, stop it with `uip rpa execution cancel --project-dir "$PROJECT"`.

6. From Studio instead of the CLI: run `python3 "$RUNNER" --project A --suite public --manual`, paste the printed `BASE_URL` as the default value of `in_BaseUrl`, run `Main.xaml`, then press Enter in the runner. Clear the default value before committing.

7. Trace of a run (every request, injected error, key and body):

   ```bash
   curl -H "Authorization: Bearer $BPA_KEY" "$BPA_HUB/v1/runs/<run_id>/trace"
   ```

PowerShell: use `$env:BPA_KEY = "..."` and write `"in_BaseUrl={base_url}"` in double quotes.

## Change request CR-2: preferred suppliers and low PO remaining

Active only when `GET /config` has `features.preferred_suppliers: true`. With the flag missing or `false`, the robot runs exactly as before: A-R14 is used and A-R21 is not evaluated.

| Rule | Workflow | Behavior |
|---|---|---|
| A-R20 (replaces A-R14 when active) | `Rules/A_R20_PreferredApprovalLimit.xaml` | Limit is `preferred_auto_approval_limit[currency]` for a registry supplier with `preferred: true` (any status), else `auto_approval_limit[currency]`; gross > limit gives `ABOVE_APPROVAL_LIMIT`, an equal gross is accepted. An unknown supplier (A-R02) is never preferred. |
| A-R21 `LOW_PO_REMAINING` (MANUAL_REVIEW) | `Rules/A_R21_LowPoRemaining.xaml` | Evaluated when the PO is found and has the invoice currency (any PO status or supplier). Fires when `net > low_po_remaining.net_amount_above[currency]` and `(balance - net) × 100 < min_remaining_percent × total_amount`, both strict, exact decimals. `balance` is the same value as A-R12: the live `remaining_balance` plus, after a restart, the nets of later `APPROVED THIS_RUN` decisions on the same PO. Independent of A-R12; consumes nothing. |

The switch is in `Rules/EvaluateInvoice.xaml` (`CR-2 active: A-R20 replaces A-R14`, `CR-2 A-R21`).

CR-2 assumptions: a missing `preferred_auto_approval_limit` entry for the currency falls back to `auto_approval_limit`; a missing `net_amount_above` entry for the currency means A-R21 is not checked; `preferred` is accepted as JSON `true` or the string `"true"`.

Run the change-request scenarios (the report shows only the total and the categories):

```bash
python3 "$RUNNER" --project A --suite change-request --change-request CR-2 -- \
  uip rpa run --file-path Main.xaml --project-dir "$PROJECT" --input-arguments "in_BaseUrl={base_url}"
```

Submit with the `phase2-cr` tag:

```bash
cd "$PROJECT"
git add -A
git commit -m "Phase 2 CR-2: preferred suppliers and low PO remaining"
git tag phase2-cr
git push origin HEAD --tags
```

## Submission

```bash
cd "$PROJECT"
git add -A
git commit -m "Phase 2: Project A invoice processing"
git tag phase2-submission
git push origin HEAD --tags
```

The grader runs the tag with `uip rpa run`, passing only `in_BaseUrl`.
