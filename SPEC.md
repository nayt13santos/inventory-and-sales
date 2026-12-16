# Octogo Takoyaki — Daily Tracker (PWA + Google Apps Script + Google Sheets)

One system, three parts:
1. **Google Sheet** = database (free, owner-readable, no vendor lock-in).
2. **Apps Script Web App** = free JSON API bound to that sheet (deployed by owner, "execute as me", "anyone with link").
3. **PWA** = phone-installable app (static hosting), offline-first, syncs when online.

Users: **Mama** (daily entry at closing time), **Nayt** (dashboard + bi-monthly cutoff note).
Locale: Philippines. Timezone **Asia/Manila** everywhere. Currency PHP. Dates are plain strings `yyyy-MM-dd` end-to-end (never Date objects in sheet cells — write as strings with a leading `'` not needed if column formatted as plain text; Apps Script must set number format `@` on date columns).

## Business rules (verified against owner's real cutoff notes)

### v2.34.1 — review fixes for count corrections

- **A negative Supplies used prints in the note.** An over-count can make the
  cutoff's Supplies used negative; Remaining already includes it, so the note
  line now shows it (`usedVal` / `noteUsedVal`) instead of going blank, and the
  note still adds up to Total.
- **A correction keeps its price.** StockCounts gains a `unit_cost` column: the
  cost on file when the count is saved. A correction is priced at it (else at
  today's cost, for older rows), so a later cost edit no longer restates a
  settled cutoff — the v2.22.0 rule usage rows already follow.
- **One timestamp format for counts.** The phone stamps its own count rows in
  Manila time, `yyyy-MM-dd HH:mm:ss`, like the sheet, and reads older UTC ISO
  stamps as Manila when comparing, so a recount after midnight replaces the
  earlier count of that day.
- **An unsynced recount keeps its correction.** A recount carries no reference
  until it syncs; it now borrows the reference from the synced row of the same
  product and day.
- **Costing counts corrections.** The Costing screen's stock cost includes the
  same corrections as the cutoff, so the two screens agree about a fortnight.

App, cache and API 2.34.1.

### v2.34.0 — a count correction is supplies used; one count per day

Owner, 2026-12-16: "i want to fix the notes in the supplies count, its corrected now, i need to clear up those warnings, but when i corrected the amount, it should add up to the used supplies, i dont want it to just vanish."

- **A count correction now reaches Supplies used.** A stocktake re-baselines on hand, so the gap between what the app expected and what is really on the shelf used to disappear. It is now worked out from the counts themselves — `expected = previous count + delivered after it − logged as opened after it` (up to and including the count's day), `correction = expected − counted` — and added to **Supplies used (opened)** in the cutoff the count is *dated* in, at the unit cost on file. Less on the shelf than expected **adds**; more than expected **comes off** (owner's choice: it was logged as opened but was not). Nothing is written to the sheet, so it cannot double and a re-saved night cannot wipe it. On hand is unchanged: the count is still the figure.
- **Only counts dated 2026-12-16 or later correct** (`COUNT_CORRECTION_FROM`, the same in Code.gs and the phone). Earlier counts were reconciled with the catch-up and their cutoffs are settled. A count with nothing to compare against (no earlier count, no dated opening figure) corrects nothing — blank is never zero. A product with no cost is named as unpriced, never costed at nothing.
- **One count per day.** A newer count for a date replaces that day's earlier counts (latest `updated_at`, the rule the baseline already used and the count screen already promised). The older rows stay in the sheet and say nothing. The "counts that do not agree" warning (v2.14.2) is retired: re-counting settles the day. "Used between your counts" also measures between counted *days*.
- The stock card says what the latest count corrected ("the app expected 6 kg … the missing 3 kg is added to Supplies used"); the save toast says the same; the Cutoff's Supplies used rows mark "+n from a count"; "Stock this cutoff" lists it. The below-zero note no longer says correcting the count hides the difference.
- **The phone needs no rows it does not hold.** Bootstrap ships each count with `ref_date`, `expected_qty` and — when the reference is older than `window_start` — `expected_before` (the reference plus the movements before the window), which the phone finishes with its own rows, so a local fix moves the correction at once. An unsynced count uses the server baseline's `delivered_before`/`used_before`. The seam test holds phone and sheet to the centavo for all of it.
- **Code.gs must be re-pasted** for the sheet's cutoff and note to include corrections. App/cache/API 2.34.0; photo reader 2.29.0 unchanged.

### v2.33.0 — GCash after expenses and Own money reimbursement

Owner, 2026-10-18: wants to see GCash remaining after expenses paid through it; expenses paid from Own money are reimbursed at cutoff under Major supplies. The live allocation guide now shows GCash received, all recorded GCash payments (including backlogs), and the cutoff's net GCash. Receipts already include cash/GCash transfers. This is a period movement balance, not a full wallet balance with opening funds. Mixed cash+GCash backlog payments and unassigned expense payments are explicitly excluded from an exact wallet claim; blank-source Mama/Electric allocations are not treated as missing outgoing payments.

Own-money expenses are moved out of minor expenses (or their original Mama/Electric allocation) into Major supplies, alongside the stock-opened value. Every Own-money expense is listed in a folded reimbursement breakdown. Own-funded backlog payments also become a reimbursement allocation; they are not deducted again as business-funded backlog payments. No payment-status checklist is needed. Home daily expenses and the backlog payment suggestion use the same revised guide. This reads existing expenses by their recorded source and cutoff date; it creates no payment or expense and changes no saved balances or stock costs. The old archived-note/checklist calculation APIs remain for compatibility; the visible guide is the distribution view. App/cache2.33.0; API2.32.0 unchanged.

### v2.32.0 — phone notifications for low stock

Each phone opts in under **More → Stock notifications**, also linked from Home's Stock to watch. Android uses a supporting browser; iPhone requires the installed Home Screen app. Permission is requested only from the Turn on button. Test and Turn off controls affect only this device. Blocked permission and unsupported browsers have explicit instructions.

The backend checks the same stock ledger after saved usage, deliveries, stocktakes, stock-item edits, legacy expense changes, and sync. Per-device state alerts once when an item becomes low and again if it runs out. Healthy stock re-arms the alert; partial restocking below the threshold does not spam. Unknown stock is not treated as an empty shelf; negative stock asks for a corrected count. Existing low stock is the baseline when enabling alerts. Notification failures never turn a completed financial save into a failed save. Transient failures retry after five minutes on the next stock update/sync; expired subscriptions are removed. Direct spreadsheet edits are noticed when the app next syncs, not by a scheduled background poll.

The existing bound Apps Script now deliberately adds external requests for Web Push. Owner authorization is checked before release; Drive, email, backup triggers, and Vision stay separate. `Push.gs` only sends to validated Google, Apple, or Mozilla push endpoints with redirects disabled. VAPID uses a pinned noble-curves signing bundle and an OS-generated private key in Script Properties. Payloadless pushes wake the worker, which holds only a per-device notice-read capability, never the API write token. The worker fetches current notice text, displays a generic alert if offline, and opens stock when tapped. Subscription/alert state is stored outside business sheets. No sales, expenses, counts, or balances change when opting in or notifying. App/cache/API2.32.0; photo reader2.29.0 unchanged.

### v2.31.0 — Home dashboard

The app opens on **Home**, with Sales, Expenses, Cutoff, and More still directly available. Quick actions open today's sales or a single expense, retaining unfinished entries. The latest recorded day shows total receipts and cash/GCash; the seven-day chart opens each exact date and distinguishes missing records from closed days. Excluded sales come from the same saved counts as the cutoff. Current-cutoff receipts and recorded daily expenses link to the allocation guide, with a separate previous-cutoff link. Low-stock items and outstanding backlogs lead straight to their sections in More. Paid backlogs are omitted; credits are shown separately from money owed.

Home only reads the existing local mirror; it creates no payments or expenses. Queued entries are labelled waiting to sync. The previous cutoff shows no definitive remainder when its guide is incomplete. App/cache2.31.0; API2.30.1 and photo reader2.29.0 unchanged.

### v2.30.4 — paper reader at the bottom

Owner requested **Read it from the paper** all the way at the bottom. Its camera, progress, and reading card now follow the receipt and **Save day** button on Sales. Reading and saving behavior are unchanged. App/cache2.30.4; API2.30.1 and photo reader2.29.0 unchanged.

### v2.30.3 — one cutoff summary

Owner requested removal of **Split and cutoff note**, since its values already appear in **Where the money goes**. The duplicate totals, residual, generated-note display, and generate/copy/share controls are removed from the Cutoff screen. A compact **Change split amount** fold now lives within the guide card and retains the existing saved split, live preview, and save behavior. Stock valuation detail and fixed-amount entry controls remain inside the same card. Saved notes and business records are preserved; backend note APIs remain compatible. App/cache2.30.3; API2.30.1 and photo reader2.29.0 unchanged.

### v2.30.2 — a guide for dividing the money

Owner, 2026-10-04: "I only need this values, i dont need to record it as deducted ... i just want to know where to put what."

- The Cutoff view is now **Where the money goes**: total cash + GCash received, daily expenses and wages, kept-out sales, amount to divide, then the amounts for Mama, electricity, split (with each partner's amount), and major supplies. **Total to set aside** describes these allocations; their amounts do not disappear or change when a historical payment status changes.
- **Left after setting aside** follows the existing partner-note allocation identity. Recorded business-funded backlog payments reduce **Left to assign** once; personal-funded backlog payments are shown separately. A payment source or cash/GCash split is not needed to calculate an allocation guide. These are distribution values, not claims about live wallet balances. Nori remains separate.
- The payment checklist, cash-count input, and wallet reconciliation are removed from the Cutoff UI. Saved records, old API actions, and readers remain compatible, but no status, old cash count, paper comparison, or checklist fingerprint gates this guide. Missing days, missing stock costs, incomplete history, unsynced financial records, and unsaved split values still identify an incomplete plan.
- Split editing, the partner note, daily expense entry, and backlog balance/history behavior remain available. No business records are changed by viewing this guide. App/cache2.30.2; API2.30.1 and photo reader2.29.0 unchanged.

### v2.30.1 — backlog payments from the remaining balance

Owner, 2026-10-04: four backlog payments used the entire ₱4,103 left after planned deductions, from mixed cash and GCash. Fix the red warning and remove fully paid backlogs.

- Backlog payments are separate from the current Supplies (major) allocation and its checklist. Known cash/GCash sources leave the corresponding account once. They do not change whether current allocations are paid, so adding an old-debt payment alone does not invalidate those confirmations. Other source changes still require review.
- `paid_from=cutoff` is now accepted only for Backlog: an explicit payment from the combined remaining cash + GCash, with no invented wallet split. The form defaults to this source and also offers the three individual sources. Shared payments leave the combined balance once; individual wallet balances and cash-count comparisons are not asserted when the split is unknown. The GCash line in the partner note says **before shared payments** in that case. Backlog payments stay outside the partner's allocation math and note categories.
- The payment suggestion uses the current funds remaining, including earlier payments and personal-money payments correctly. A source not yet recorded still needs checking. The note, allocations, existing payment amounts, and stored cash count are not rewritten by the UI.
- Zero balances automatically disappear from the payment selector and More. Debt records and Expenses history remain saved, so a corrected payment can restore a balance. Overpayments remain visible as a negative balance; only positive debts can be selected for another payment.
- App/cache/API are 2.30.1; the separate photo reader stays 2.29.0. No new columns or destructive migration.

### v2.30.0 — running money balance and compact expense entry

Owner, 2026-10-04: show the cutoff's total, expenses already paid, money left, unpaid deductions including the split, and the final remaining amount. Make daily expense entry easy without scrolling through ten or more types.

- The first Cutoff card now follows that running balance. Total received includes cash and GCash, plus kept-out sales; confirmed opening cash is separate. Cash payments come from the existing reconciliation checklist, and GCash payments come from Expenses. Each payment leaves the total once. The cutoff's remaining GCash is part of the available money before unpaid deductions, not an additional receipt. Its balance includes recorded transfers and is not the whole wallet balance; availability in the wallet still needs checking.
- Kept-out money (currently nori) is visibly reserved before the partner's unpaid allocations. Paid allocations have no second deduction; partly paid ones show only the unpaid portion. Personal-money payments do not reduce business funds or invent a reimbursement. Stock opened is a reserve to check against the supplier bill. A partly paid supplier balance cannot be inferred from backlog payments for other periods, so it needs checking.
- Unknown payment statuses, conflicting records, unpriced stock, changed source figures, mismatched cash/paper, unsaved edits and pending sync prevent a definitive final balance. An explicitly pending allocation with a blank payment source is unpaid, not an unidentified payment; other blank sources still need checking. Verification and payment edits are folded under the balance; the split and partner note are in their own fold. The partner note and backend allocation mathematics are unchanged.
- Expenses opens directly to the daily form. One native picker replaces the expanding type-button grid in both single and bulk entry, preserving the existing category/item mapping and Maintenance vocabulary. Choosing a type focuses the amount. Date and payment source carry over after saving; type and amount clear to prevent a second tap duplicating an entry. Add/Close remain above the bottom tabs, and reopening from history brings the form into view. The three payment sources fit one row; explanatory tips are folded. Bulk entry has its own view.
- This is a PWA-only release: app and service-worker cache are 2.30.0; the API and photo reader remain 2.29.0, with no schema or payload changes.

### v2.29.0 — boxes sold, by payment

Owner, 2026-10-03: *"also for the entry lets not count box anymore, lets just input the number of boxes sold, just like the nori, and merge the tile of cash and gcash sold, for example: box 4 howmany were sold / cash - / gcash -"*.

- **The Sales screen no longer counts boxes in and out.** One card per size asks **"How many were sold?"** as a grid — rows **Cash** and **GCash**, columns **Regular** and **Cheese** — four whole-number steppers (`payCashReg`, `payCashCheese`, `payGcashReg`, `payGcashCheese`). A simple sku that counts in the cutoff has one column (Cash / GCash, labelled *sold*); a sku kept out of the cutoff keeps the one **Quantity sold** field nori has had since v2.26.0 (`directSoldSku`). Sold is **derived** — the four figures + the special order's boxes + what was given away or ruined — and shown on the card with its money line. No start count, no end count, no prefill: `prevEodFor` is gone, and v2.7.0 item (4) and v2.9.8 are retired at the owner's word. The "Sold with GCash" card lost its per-size steppers and is now **Converted between cash and GCash** (the signed conversion alone, same `gcash` collapse key; closed unless it holds a figure); the display-only "Sold with cash" recap is gone. The give-away and special-order cards stay, and their boxes now ADD to Sold instead of being carved out of a counted stack.
- **Nothing on the wire changed.** `rowUI` reads the four figures off the row: three are the sheet's own buckets (`cheese` = cheese paid in cash, `gcash` = regular by GCash, `gcashCheese`), and Cash regular is the remainder the sheet keeps as `regular_qty`. `setBoxParts` writes a row back as nori is written: `sod = sold, eod = 0`. A loaded night keeps its stored start and end counts until it is edited — a plain re-save restates nothing — and the first edit re-encodes it. `computeDay`, `apiSaveDay`, DailyCounts, the cutoffs, the costing, the kept-out block and *Does this night look right?* (now: nothing sold though it usually sells, since there is no shelf to read a 0 against) read `sold = sod − eod` exactly as before, so the phone and the sheet still price every night to the peso. The server's start/end validation stays for payloads an older phone queued.
- **Blank is never zero, still.** A row whose start or end count the paper reader could not see shows a **blank Cash regular**; `validateBenta` refuses it — *"Box 10: enter how many were sold — 0 if none."* — the v2.9.0 RI-2 guard in its new words. A row with both counts blank is refused the same way (v2.9.0 passed it as "just an empty row"; pin turned, because on this card it is the one unanswered question; a fresh row starts at 0, not blank). A cleared box stays blank (`uiTyped`), a minus on a blank is not an answer, and each figure is its own count: no clamps, no room toasts, a minus at 0 moves nothing and does not dirty the night.
- **The paper reader** keeps reading start-and-end pairs and now also a **lone sold figure** per row: `Vision.gs` gains `sold` (schema, prompt, field words; a row carrying it is not noted as unread for its counts), the phone's `normReading` passes it through, `applyReadingToForm` lands it as `sod = sold, eod = 0`, and the review card prints the four figures the card asks for. *Vision.gs must be re-pasted by hand into the vision project.*
- Tests: the v2.7.0, v2.9.8 and v2.24.0 pins on the start/end card, the SOD prefill, the GCash card and the cash recap are turned deliberately and recorded as owner-directed in the tests themselves.

### v2.26.0: cash comparison and payment checklist

- The Cutoff screen starts with **Compare with your paper and cash**, then groups allocations into **Needs checking**, **Partly paid**, **Already deducted**, and **Still to pay**. Remaining is labelled **Remaining after allocations**, never a payment or physical cash balance. The allocation mathematics are unchanged; the partner's note changed in one place in the same release — its single `GCash - X` line became three: `GCash received - X`, `GCash expenses paid - Y` (Σ Expenses with `paid_from=gcash` in the period, returned by `cutoff` as `gcash_out`) and `GCash left (this cutoff) - Z` (or `GCash short (this cutoff) - |Z|`; `gcash_expected`). The note is 17 lines.
- A per-cutoff checklist is saved in `CutoffInputs.reconciliation_json` through `saveCutoffCheck`. It contains payment statuses and confirmed cash-from-tin totals for minor supplies, salary, Mama, electricity, split, and major/supplier payments; opening cash; optional paper sales total; and wages already netted in that paper total. Blank means unknown, not zero. There are no automatic historical confirmations or sales corrections.
- `Expected tin = opening cash + takoyaki cash + excluded/nori cash − confirmed category cash payments` *(a borrowing term existed from v2.26.0 to v2.27.0 and was removed in v2.28.0: a loan from the tin is back before the count)*. A category's confirmed cash **replaces** its recorded cash total, never adds to it. Pending categories debit zero but any contradictory Expenses rows are explicitly flagged. Supplier/backlog cash payments are not the value of stock opened. GCash payments never debit the tin. Other cash deposits/withdrawals and old-cutoff loan repayments need separate investigation.
- `Comparable paper sales = takoyaki cash + excluded/nori cash − wages already netted in paper`. Those wages are **not** subtracted twice from the tin. A bogus nori entry remains a visible difference until its original daily record is corrected.
- The checklist does not create Expenses or change sales/cutoff notes. Legacy split and cash-count saves preserve it. Offline saves queue/replay; source-total changes, unsaved values, sync/attention problems, unknowns, or conflicting records prevent a cleared verdict. This is a cutoff-total comparison, not verification of every paper transaction.
- New checklist writes migrate only the additional column, append-only. New periods begin unconfirmed. A first checklist preserves the usual split rather than creating a zero split.
- **v2.26.1 — the cash remaining, line by line.** Owner, 2026-10-03, reconciling Sept 16–30 against the paper: *"i need to see the cash remaining in the breakdown, list everything."* The "Compare with your paper and cash" card prints the whole arithmetic in the open, in the paper's own shape: takoyaki cash received, nori cash, cash already in the tin at the start, then **every checklist category on its own line** with the cash figure the arithmetic actually uses and where it came from (a confirmed figure; *from Expenses* when the box was left blank; *still to pay* at nothing; *not checked* when no status was set), then (until v2.28.0) what was borrowed, then **Cash remaining (expected in tin)**. `cutoffCashCheck` returns those `lines` (and `opening`; `borrowed` too until v2.28.0) beside `paid`; the lines sum to `paid` by construction. It replaces the folded "How the cash balance is worked out" with its single lumped "Actually paid from tin". The Sept 16–30 reconciliation that prompted it: 24,602 + 100 nori − 7,276 minor − 2,800 wages − 500 Mama − 500 electric − 4,620 borrowed = 9,006, matching his count to the peso once Sept 18's nori was corrected to 0.
- **v2.28.0 — borrowing removed, and the review's remaining findings closed.** Owner, 2026-10-03: *"lets not input borrowed anymore, its paid every cutoff anyway"*, then *"not optional, remove it at all"*. A loan from the tin is back before the count, so the tin is compared whole: the field, the line and the term are gone from the phone (`expected tin = opening + takoyaki cash + kept-out cash − confirmed category cash`); the server still validates and stores a `borrowed` key an older phone sends, unused. From the v2.26.0 review: **a checklist or a tin count alone writes no split** — `apiSaveCutoffCheck` no longer stamps today's default into a new row, and both readers (`readCutoffInputs`, `normCutoffInput`) keep a blank split blank, which `apiCutoff` reads as *not entered* (the archive, then the default) and `splitFor` as the usual amount; and a real generation now records the split it used on such a row too (not only when no row existed), with the phone mirroring that figure from the `cutoff` reply (`mirrorRecordedSplit`) so both sides read the same Split before the next bootstrap, so an archived note's Split and Remaining never move and a tin-count-only row never prints `Split - `; **the kept-out block counts paid units** (`excludedForPeriod` on both sides sums `sold − free_qty`, and the receipt's excluded line reads *"×8, less 2 given away or ruined"* like the in-cutoff lines); **the opening-stock carryover anchors only on a count dated on or after `window_start`**, since a count the day before is on one phone and not another; **the checklist fingerprint is a 16-hex digest** (`basisDigest`: an FNV-1a lane and a second lane on MurmurHash2's constants, plus the length) so it can never reach the server's 20,000-character cap; nori with its quantity blank is refused once, in the sku slot, not blamed on the give-away; the paper reader's cross-check and review speak of nori's *Quantity sold*, not an end count; typing a new tin count refreshes the cash card at once; and the kept-out line in the cash arithmetic names the excluded skus instead of hard-coding nori. (The owner's v2.25.1 and v2.25.2 commits were real releases; their comment labels stand.)
- **v2.27.0 — three boxes.** Owner, 2026-10-03: *"too many boxes"*, then *"clean also the sales and allocation result"*. The Cutoff screen had grown to nine stacked cards. It is now, below the notices and the period picker: **the cash box** ("Compare with your paper and cash": the headline figures, the paper comparison when a paper total is entered, the line-by-line cash arithmetic, the cash-count field and its save, and a fold *"Change what was paid"* (*"…or borrowed"* until v2.28.0) holding the status groups and the checklist form); **the note box** (Total sales with its day counts, Cash, GCash received — with the paid-out and left lines only when something was paid from GCash — the Split field and its save, the Split and Remaining-after-allocations lines, a fold *"How Supplies (major) was valued"* with the stock-opened detail, the one-tap chips for a Mama or electric line still missing, the Generate button and the note itself); and **Pay a backlog**. The nori block and "Stock this cutoff" follow only when they have something to say. The two regions redrawn on every keystroke (the cash arithmetic and the status groups) are inner divs holding only computed HTML, so the inputs beside them keep focus. Every id the live updaters write is unchanged; no figure, sentence or save path changed.
- **Nori uses one Quantity sold field** (paid units); giveaways remain separate. Fresh days do not carry stock forward. For old-client/backend compatibility, an explicitly changed direct quantity is encoded as `sod = paid + free`, `eod = 0`. Untouched historical SOD/EOD and prices are preserved. This field is sales entry, not nori stock tracking. *(Since v2.29.0 every sku is entered as sales: a box gets the paid-figures grid and the same encoding — see that entry.)*

- Cutoff periods: **1–15** and **16–end of month**.
- Daily sales are **entered as boxes sold, by how they were paid** (v2.29.0; owner: *"lets not count box anymore, lets just input the number of boxes sold, just like the nori, and merge the tile of cash and gcash sold"*): per size, Cash regular, Cash cheese, GCash regular, GCash cheese. Sold is derived (those four + the special order's boxes + give-aways) and travels on the wire as `sod = sold, eod = 0`, so DailyCounts keeps its four buckets — Cheese, GCash, GCash Cheese, and plain regular cash as the remainder (see the DailyCounts section) — and every reader of `sold` is unchanged. *(From 2026-07-31 to v2.28.0 sales were computed from container counts — start-of-day vs end-of-day per box size, Sold = SOD − EOD; rows saved then keep their counts, and a re-save that touches nothing restates nothing.)*
- Current prices (seed data; editable in sheet `Prices` tab):
  - Octobits (regular): 4pcs ₱50, 6pcs ₱65, 10pcs ₱105
  - Chizubits (cheese): 4pcs ₱60, 6pcs ₱80, 10pcs ₱125
  - No drinks SKU (owner sells takoyaki only). To add one later, append a Prices row with `group=simple`.
- Custom orders: free peso amount + optional note per day.
- **GCash is computed**, not typed: it is the sum of the per-sku GCash buckets plus `custom_gcash`. **Cash = Total − GCash** still holds. The receipt displays the computed GCash so it can be reconciled against GCash history.
- **Split is an ENTERED amount, not the residual** (owner, 2026-08-03). Default `split_default` = ₱3,000 (₱1,500 each), editable per cutoff. `per_partner = split / 2`.
- Identity is therefore `Total = Cash + GCash` and, since v2.22.0, `Total = Mama + Split + Supplies (minor) + Supplies used (opened) + Salary + Electric + Remaining`, where **Supplies (minor)** is every category entered on the Expenses screen (Supplies + Octopus + Other, v2.20.0), **Supplies used (opened)** is the stock consumed in the period priced at the cost each row was saved with (v2.22.0 — a deduction, because suppliers deliver on credit), and **Remaining is the residual** — what is left in the business after everything the fortnight actually cost. It is a *value* figure, not cash in hand. Remaining may be negative (a short cutoff); show it, never clamp it. Every line from Mama to the bottom of the note adds to Total.
- **Daily salary** ₱200 (`daily_salary`, Settings) is added automatically for every day NOT marked closed, snapshotted onto the day when it is saved so a later rate change never rewrites history. Editable per day for a half day. Subject to change once the owner finishes costing.
- **Mama** ₱500 per cutoff is her **share** (she is a third person — not the partner the Split is divided with) and **Electric bill** ₱500 are per-cutoff amounts logged as expenses, each offered as a one-tap chip on the Cutoff screen.
- **Octopus** is its own expense category (bulk purchase, paid per cutoff — kept separate from Supplies by owner's explicit request).
- **Backlog payments**: owner maintains a list of debts/obligations ("backlogs"), each with a total amount and running balance; he pays variable amounts per cutoff depending on excess. Since v2.23.0 a backlog payment is **settled debt in no allocation**: it is not in the note and moves none of its figures (the cost was recognised when the stock was opened). The Cutoff screen's "Pay a backlog" card offers what the fortnight still has to pay with (v2.23.1).

### Cutoff note format (must match EXACTLY, including blank line placement; numbers use thousands separators, no ₱ sign, no decimals for whole numbers)

```
Tañong: July 1 - 15 Breakdown

Total - 11,857

Cash - 10,530
GCash received - 1,327
GCash expenses paid - 0
GCash left (this cutoff) - 1,327

Mama - 500
Split - 3,000(1,500 each)
Supplies (minor) - 6,857
Supplies used (opened) - 5,440
Salary - 3,000
Electric bill - 500

Short - 2,000
```

Rules, all load-bearing:
- When a category is zero, keep the line with a **blank value after "- "** — e.g. `Electric bill - ` when nothing was paid (note the trailing space). Branch name from Settings.
- `Total`, `Cash` and the three GCash lines always print a number (`0` when empty); only the expense/share categories (Mama, Split, Supplies (minor), Salary, Electric bill) blank at zero. `Supplies used (opened)` is in no sum (v2.20.0) and blanks when nothing priced or unpriced was opened. Seventeen lines in all.
- The final line is the residual and its LABEL carries the sign, so a note never reads `- -2,000`:
  `Remaining - 1,000` when ≥ 0, `Short - 2,000` when negative. It always prints a number.
- `Salary` was added 2026-08-03 and the residual line with it. The old ten-line note is no longer canonical; this is.

## Google Sheet schema (created by `setupSheet()` in Apps Script — flat tables, row 1 = headers, NO merged cells)

Tab **Settings** (key | value):
- `token` — API shared secret (random 32 chars, generated by setup)
- `branch` — "Tañong"
- `mama_per_cutoff` — 500
- `electric_per_cutoff` — 500
- `partners` — "Nayt, Partner" (display only)
- `staff` — "Mama" (comma-separated list for staff picker)
- `daily_salary` — 200 (added to every non-closed day; snapshotted per day at save)
- `split_default` — 3000 (pre-fills the Cutoff screen's editable Split)

Tab **Prices** (sku | label | group | size | price | cheese_price | active | **in_cutoff**):
- `box4` | Box 4 | box | 4 | 50 | 60 | TRUE | TRUE
- `box6` | Box 6 | box | 6 | 65 | 80 | TRUE | TRUE
- `box10` | Box 10 | box | 10 | 105 | 125 | TRUE | TRUE
- `nori` | Nori | simple | | 25 | | TRUE | **FALSE**

**`in_cutoff` = FALSE means "sell it, count it, but keep its money out of every cutoff figure"** (owner, 2026-08-04: nori is his own line of business — "it must not be added to the bi-monthly cutoff, just show the total per cutoff, and I'll exclude it on my own").

(`group=box` → the paid grid with a Cheese column; `group=simple` in the cutoff → a one-column grid, Cash / GCash; a sku kept **out** of the cutoff → one **Quantity sold** field — nori since v2.26.0, every excluded sku since v2.29.0 — encoded as `sod = paid + free, eod = 0` for the same contract; one price, no cheese and no GCash split.)

> **A BLANK `in_cutoff` MUST read TRUE.** After migration every existing Prices row has an empty cell in that column; if blank were read as FALSE, every takoyaki sku would silently drop out of the cutoff and the note would collapse to almost nothing. Blank = counts in. The same rule applies to an unrecognised value — anything that is not explicitly false-y counts in, because the failure mode of guessing wrong is deleting money from the note.

> **The flag is SNAPSHOTTED onto each DailyCounts row at save time**, exactly as prices are, and history is classified by that snapshot — never by the current Prices flag. Otherwise flipping "counts in the cutoff" in Maintenance silently restates money that was already saved, in both directions: a past ₱300 of nori would either vanish from the excluded block or reappear inside a total it was never part of. A BLANK snapshot on a count row reads TRUE (v2.5.0): a legacy row's money provably reached `total` when it was saved, so classifying it by the CURRENT flag double-stated migrated history the moment a sku was excluded. Blank = it counted.

> **An excluded sku must be `group=simple`.** Keeping money out of the cutoff means it is one plain quantity × one price — no cheese variant and no cash/GCash split. `savePrices` and `saveDay` both refuse `in_cutoff=FALSE` on a `group=box` sku, and refuse a non-zero cheese or GCash bucket on any excluded sku, naming the item in plain English. Without that rule the UI hides the cheese steppers while the payload still carries cheese quantities, so the phone and the sheet disagree about what was sold.

Tab **DailyLog** (date | closed | staff | gcash | total | cash | custom_amount | notes | entry_id | updated_at | **custom_gcash** | **salary** | **excluded_total**) — one row per date, upsert by date. `gcash` is now **computed** (see below), not typed. `custom_gcash` = how much of `custom_amount` was paid by GCash. `salary` = that day's wage, snapshotted from Settings at save time (0 on a closed day); a blank on a pre-existing non-closed row counts at the current `daily_salary`. `excluded_total` = that day's money from `in_cutoff=FALSE` skus, stored separately and **never** part of `total`, `cash` or `gcash`.

Tab **DailyCounts** (date | sku | sod | eod | sold | cheese_qty | regular_qty | amount | entry_id | **gcash_qty** | **gcash_cheese_qty** | **gcash_amount** | **in_cutoff** | **price** | **cheese_price** | **custom_qty**) — N rows per date, rewritten on day upsert, computed **server-side**; `price`/`cheese_price` are the v2.5.0 per-row price snapshots the money was computed from, and `custom_qty` (v2.7.0, the last column) is how many of that sku's sold boxes a special order drew — priced at nothing, because the order's typed amount is its whole value.

**Four payment/variant buckets per sku** (mirrors the owner's own Sales Calculator: Cheese / GCash / GCash Cheese / Regular). They are mutually exclusive and must sum to `sold`:

| column | meaning | entered? |
| --- | --- | --- |
| `cheese_qty` | cheese, paid **cash** | yes |
| `gcash_qty` | regular, paid **GCash** | yes |
| `gcash_cheese_qty` | cheese, paid **GCash** | yes |
| `regular_qty` | regular, paid cash | **derived** = sold − the three above |

```
amount       = (regular_qty + gcash_qty) * price + (cheese_qty + gcash_cheese_qty) * cheese_price
gcash_amount = gcash_qty * price + gcash_cheese_qty * cheese_price
```

**Snapshots travel with the FIRST save too (v2.5.1).** A saveDay count may carry the `price`, `cheesePrice` and `inCutoff` the phone DISPLAYED when the night was entered; the server uses them for a sku's first row on that date, so a save queued offline lands at the money the receipt and the tin showed — never at whatever the prices happen to be when it finally syncs. On a RE-save, the stored per-date snapshots win (payload values fill only skus new to that date). Classification on re-save uses the stored `in_cutoff` snapshot for the same reason: a Maintenance flip must never move an already-saved day's money between the cutoff and the excluded block — the Sales screen, the Cutoff screen and the sheet must tell one story.

Day roll-up counts **only `in_cutoff` skus**: `total = Σ amount (in_cutoff only) + custom_amount`, `gcash = Σ gcash_amount (in_cutoff only) + custom_gcash`, `cash = total − gcash`, and `excluded_total = Σ amount (in_cutoff=FALSE)` kept entirely apart. So **Cash = Total − GCash still holds**, but GCash is now derived from what was actually entered instead of read off the GCash app. The receipt shows the computed GCash so it can still be reconciled against GCash history.

`group=simple` skus have no cheese: `cheese_qty` and `gcash_cheese_qty` must be 0; only `gcash_qty` splits payment.

Tabs **SupplyItems** / **DailySupplies** — **RETIRED 2026-08-03.** The owner judged the nightly "supplies bought today" card redundant with the Expenses tab, so the card is gone, `saveDay` no longer writes these tabs, and the cutoff no longer reads them: **`Supplies` on the note is now Expenses(category=Supplies) alone.** The tabs are left in place (never deleted — that is the migration rule) but are dead. Anything an early user typed there stops counting; there was no such data when this changed.

Tab **StockItems** (product | unit | active | sort) — the unit is the thing you OPEN, not a weight: Takoyaki Flour (pack), Takoyaki Sauce (gallon), Japanese Mayo (pack), Bonito (pack), Aonori (pack), Togarashi (pack).

Tab **StockUsage** (date | product | qty | entry_id | updated_at) — **whole units opened that day, counted like the boxes** (owner, 2026-08-03: "if a gallon of sauce is opened, it's considered used in that day"). Integers only — never fractional weights, never a running estimate. Only non-zero rows. **Never money**: it touches no total and no note line; it drives on-hand and the reorder warning.

### Stock on hand — deliveries, counts and the reorder warning

> **STATUS: being built now** (owner asked for it 2026-08-03: "Supplies section where i can see the current supplies count"). All quantities here are **whole units** — the thing you open — matching StockUsage.

A delivery has two faces: money paid, and quantity received. **Money stays in exactly one place — the `Expenses` row — and the quantity rides along on it.** So `Expenses` gains two appended columns:

### Receiving stock is its OWN action (v2.6.0 — owner, 2026-08-11: "supplies adding must be separate… it's not paid yet")

Suppliers deliver on credit, so **goods arriving and money leaving are two different events on two different days**. The earlier design (a delivery rides on an Expense row via `stock_product`/`stock_qty`) forced a price on unpaid flour and is RETIRED for new entries:

Tab **StockDeliveries** (date | product | qty | entry_id | updated_at) — whole units received, **no money anywhere near it**. New action **`saveStockDelivery`** payload `{date, product, qty, entryId}` (upsert by entry_id; same whole-unit and date rules as stockUsage/stockCounts). UI: **More → Stock on hand → "Stock came in"** — every active product listed with its own whole-unit stepper (v2.7.2, owner: "dont let me choose, just present all the stocks with + button"; rows addressed by index, the list is constant), one date defaulting to today, one Save that emits one `saveStockDelivery` per non-zero product, each with its own `entryId`. On-hand rises immediately. One narrow exception: a delivery **backdated to before `window_start`** (more than ~90 days ago) shows in on-hand only after it reaches the sheet and the next sync — the phone's ledger treats pre-window dates as already inside the server's `delivered_before`, and a still-queued row isn't there yet. No money involved, self-heals on sync, accepted rather than complicating the ledger for a case that needs a three-month-old backdate.

Paying the supplier later is a **normal Supplies expense with no stock attached** — so the note's Supplies line keeps meaning "money actually paid this period", and an unpaid delivery correctly never touches the cutoff. The owner tracks who he owes himself (his explicit choice; no debt ledger).

The `Expenses.stock_product`/`stock_qty` columns stay in the sheet and **existing rows keep counting into on-hand history** (never restate the past), but the "What arrived?" field is REMOVED from the expense form and `saveExpense` no longer accepts new stock fields. One door in (StockDeliveries), one door out (StockUsage), one door for money (Expenses) — double-counting becomes structurally impossible. `delivered` in the on-hand arithmetic = legacy expense-attached quantities + StockDeliveries rows, both split at `window_start` exactly like usage; bootstrap ships `stockDeliveries` for the window.

### v2.7.0 — the nightly screen, laid out the way the stall works (eight owner-locked items, 2026-08-05 + 2026-08-14)

**(1) Reorder points.** `setupSheet` backfills `StockItems.reorder_at` ONLY where the cell is **blank**, for exactly these products: Takoyaki Flour → 5, Takoyaki Sauce → 1, Japanese Mayo → 1 (owner's figures). The salary-backfill pattern: a hand-set value — an explicit 0 included — is never overwritten, and the backfill runs on migration, not only on tab creation. The warning machinery (`low`, the Low badge, the quiet Sales-screen line) already exists and is untouched.

**(2)+(3) Supplies picklist, category hidden when obvious.** New Settings key **`supply_picklist`** (comma-separated names; whitelisted in `saveSettings`; editable under More → Maintenance like `staff`). *Superseded in v2.7.1 by the owner's simpler design, below.*

> **v2.7.1 — the expense form is ONE row of buckets** (owner, 2026-08-19: "remove the what did you buy… just retain the category — octopus, veggies, eggs, flour, box, other"). The form is a single chip row **[Octopus] [ …`supply_picklist`… ] [Other]** plus amount and date — no free-text item box, no category chips. Mapping, exactly one way per tap: **Octopus** → category `Octopus`, item blank; **Other** → category `Other`, item blank; a **picklist name** → category `Supplies` with that name as the item. `supply_picklist` seeds **"Veggies, Eggs, Flour, Box"** (his purchase-money buckets — NOT the stock list: quantities enter under Stock on hand, an expense records what the peso was for); a picklist name equal to a bucket name is not offered. **Mama, Electric and Backlog keep their own doors on the Cutoff screen** (the one-tap chips and "Pay a backlog"); the server's `EXPENSE_CATEGORIES` and validation are unchanged, so every old row and queued payload still lands. The category concept never goes away — every note line is still driven by it.

**(4) Opening = previous close — RETIRED v2.29.0 (owner-directed):** a box is tonight's sales now, not a shelf count, so nothing prefills and `prevEodFor` is gone. *History:* When `loadBentaForm` opened a date with **no saved counts**, **each sku's** SOD pre-fills from that sku's EOD on the latest saved day strictly before it (from local state; nothing when there is no prior day). Editable — a prefill, never a lock. A day that already has saved counts always loads its own figures. **Amended v2.9.8 (owner-directed):** this read *each box sku's* from v2.7.0 until 2026-08-27, with no reason recorded for the narrowing — and since an excluded sku **must** be `group=simple`, nori (his own line of business) was the one sku it never carried. `sold` is `sod − eod` for every sku, so a start of 0 against a close of 8 read as nothing sold and the nori money vanished silently. A previous close that is **blank** prefills nothing and does **not** reach further back: an unread night is not an answer of zero, and the night before it is stale.

**(5) Money converted between the tin and GCash** (both directions since v2.7.3 — owner: "convert income cash to gcash, vice versa"). The day's Total is untouched, only the split moves. `saveDay` payload's **`gcashConverted`** is **SIGNED**: positive = tin cash swapped for a GCash transfer, negative = GCash cashed out of the tin (the phone's direction chip carries the sign — the typed amount never shows a minus). Each direction is refused, naming both figures, when it exceeds the figure on the side it leaves — *amended v2.25.0*: that figure is the **cutoff's** cash or GCash from its first day up to and including this one, not the day's (the tin holds every night's cash since the cutoff began), so a day's own Cash or GCash may go below zero while the cutoff's cannot; see the v2.25.0 entry. Payloads queued by v2.7.0–v2.7.2 phones are always ≥ 0, so nothing queued changes meaning. DailyLog appends column **`gcash_converted`** (snapshot; blank legacy cells read 0, and an old phone's payload without the key means 0). New arithmetic: `gcash = Σ per-sku gcash_amount + custom_gcash + gcash_converted`, `cash = total − gcash` — the identity `Total = Cash + GCash` holds by construction. Days rows ship `gcash_converted`; contract pins both directions. The receipt prints "₱X of the cash was converted to GCash" (positive) or "₱X of the GCash was taken out as cash" (negative), only when non-zero. The field lives at the bottom of the Sold-with-GCash section (see 8).

**(6) Box with lid.** Its own section inside the custom-order card: a counter "Lid boxes used: N". `saveDay` payload gains **`lidBoxes`** (whole ≥ 0); DailyLog appends column **`lid_boxes`**. **No price, no sales money, no stock tracking, no note impact** — twice offered, twice declined. Receipt prints "Lid boxes used: N" when non-zero.

**(7) Special orders draw their boxes from the counted stack.** `saveDay` payload gains **`customBoxes: [{sku, qty}]`** — whole units of counted box skus the special order physically used. Per sku: `qty ≤ sold` (refused naming the sku and both figures), the sku must be `group=box` and `in_cutoff=TRUE` (an excluded sku is refused in plain English — its money is settled separately, a special order cannot draw from it). Pricing: that sku's **priced quantity = sold − custom qty**, so those boxes contribute NO menu-price money — the typed custom amount is the order's entire value (owner: "money from the typed amount only"). The four buckets describe PRICED sales only, so `cheese + gcash + gcashCheese ≤ sold − custom qty` (refused otherwise, in the same words the bucket guard uses). DailyCounts appends column **`custom_qty`** (snapshot, like price/cheese_price); re-saves reuse it via the payload as usual. Receipt per affected sku: "Box 10 ×6, less 1 for the special order". Counts rows ship `custom_qty`; server recomputes, phone preview matches.

**(8) Three sections on the Sales screen — SUPERSEDED v2.29.0 (owner-directed, see that entry):** ① is one paid-figures grid per size with ② folded into it, the conversion field has its own card, and ③ is gone; the cash *counts* are typed now, the cash *money* is still computed. *History* (owner's proposal; cash computed, never typed): **① Box counts** — SOD/EOD per size, computed Sold, and "how many were cheese" per size (a fact about what she made, not payment; SOD pre-filled per (4)); **② Sold with GCash** — per size: how many **regular boxes** and how many **cheese boxes** went through GCash, two counts apart, each at its own whole price (*amended v2.24.0* — from v2.7.0 to v2.23.1 this asked "how many, and of those how many cheese", which priced a GCash cheese box as a ₱15/₱20 add-on; see the v2.24.0 entry); **starts collapsed when everything is 0**, with `gcashConverted` at its bottom; **③ Sold with cash** — display only: the derived remainder with its arithmetic line ("6 regular × ₱50 + 2 cheese × ₱60 = ₱420"). Same four buckets, same payload keys, same sheet — presentation only. Excluded skus render in ① alone with their kept-separate money line. Invariants unchanged and enforced inline: `cheese ≤ sold`, `gcash ≤ sold`, `gcashCheese ≤ cheese made` (v2.24.0; it was `≤ min(gcash, cheese)` under the of-those reading), plus (7)'s bucket bound.

**(9) Stock this cutoff (v2.7.4).** The Cutoff screen shows the period's stock story below the excluded block — per product: what came in (StockDeliveries + legacy expense-attached arrivals dated in-period), what was opened (StockUsage), and the latest stocktake inside the period. It replaces the owner's paper "Last Cutoff supplies count". Display only: no money, no server round trip, in no figure above it, absent from the note. Products with no movement are left out. A period the phone cannot fully see (start before `window_start`) shows NOTHING rather than partial sums — the same rule the money preview follows.

### v2.7.5 — the sheet protects itself, and can be audited

**Weekly backups live in their OWN Apps Script project** (`standalone-scripts/Backups.gs`), never in the sheet's bound script. This separation is load-bearing, not tidiness: Apps Script grants permissions **per project**, and the bound project is what serves the phones. Copying files needs Drive permission and a schedule needs trigger permission; adding either to the bound project grows the permission set the LIVE web app runs under, and until the owner re-authorises it in the editor an ordinary night's save can fail. `run-tests.js` therefore asserts Code.gs contains no `DriveApp`, `ScriptApp`, `MailApp`, `GmailApp` or `UrlFetchApp` at all — a permanent fence. The standalone project reaches the sheet as a **Drive file** — `DriveApp.getFileById(SPREADSHEET_ID)`, whose `getName()` is all it needs, so it never asks for permission to read spreadsheet content at all — pins its weekly hour with `.inTimezone(TZ)` (a fresh project inherits whatever zone Google gives it, rarely Manila), `Logger.log`s its result because the editor never displays a return value, refuses to arm while that id is still the placeholder, replaces its own trigger rather than stacking a second, makes at most one dated copy per day, and trashes copies beyond the newest 8 (Drive's trash is the second net).

**`sheetCheck`** (action, pure read, no lock — it calls only read paths) audits the whole sheet for the damage a hand-edit can do and answers `{findings:[sentence…], checked_rows}`; the phone surfaces it as **More → "Check the sheet"** and escapes every finding exactly once (they carry sheet data). It reports: **a date cell that is not a date** (v2.7.5 — `asDateStr` normalises the shapes it knows and returns anything else verbatim, so a hand-retyped `28-07-2026` survives into every reader AS a date and, because period filters are string compares, that row's money falls outside every cutoff forever with no total complaining; checked across all eight date-bearing tabs); stray duplicate rows in any upsert-keyed tab (readers keep the FIRST, so a duplicate is data the owner sees but the app ignores); an active price of 0 (or a box's cheese price of 0); an excluded `group=box` sku; expense categories the note does not know, backlog payments pointing at no Backlogs row, and non-positive amounts; DailyCounts rows whose day is missing from DailyLog (a half-died save, since DailyLog is written LAST); stock rows naming products the StockItems list does not have; and a DailyLog row whose stored Total ≠ Cash + GCash. Finding nothing is the expected answer and is SAID, not left blank.

### v2.7.6 — the Cutoff screen says what is MISSING, not just what is there

A note is built from the days that exist, so an unlogged night reads as a lean night rather than as absent work: the owner's own Aug 7–15 (nine days, no entry at all) made a fortnight preview say **Short** with nothing on screen explaining why. The Cutoff screen therefore names the two silences before the figures:

- **`missingDaysInPeriod(per)`** — dates in the period with no DailyLog row at all, each offered as **"Enter it"** (opens that date on the Sales screen) or **"Was closed"** (queues a closed day for it, after a confirm). A day marked **closed is entered** — "the stall was dark" is an answer, not a gap. It never looks past **today**, and returns nothing at all when `previewIncomplete(per)` — outside the snapshot window the phone would be inventing gaps from history it does not hold. It is **advisory and never blocks the note**: an unlogged day may be perfectly deliberate, which is exactly why it is said rather than enforced.
- **A period with no purchases at all** gets one quiet line, because "no expenses" and "expenses not yet entered" look identical in a total.

`addDays` (parts-based, so month/year/leap rolls cannot drift with a timezone) does the walk.

### v2.8.0 — "What it costs": the costing the owner asked for, computed by the app

The owner's question (2026-08-19): *"Costing of the current setup, how much should the price be in correlation with the daily expenses."* Answered by hand once from nine nights; this makes it permanent and self-maintaining, so every cutoff answers it from what was actually logged. **Baseline starts 2026-08-16** — earlier days are incomplete by the owner's own account ("the user is just getting around for it").

**Two cost sources, never mixed** — this is the load-bearing rule:
- **Consumption** for the things he buys in bulk and opens: `Σ StockUsage.qty × StockItems.unit_cost` (new append-only column, seeded with his figures: Takoyaki Flour ₱120, Takoyaki Sauce ₱490, Japanese Mayo ₱300, Bonito ₱900, Aonori ₱550, Togarashi ₱320 — each *per the unit it is counted in*).
- **Money out** for everything else that becomes a ball: `Expenses` in category `Supplies` or `Octopus`, **minus every row this ledger already prices per unit**. The mapping is **DECLARED, not guessed** — Settings **`costed_buckets`** (seeded "Flour, Sauce, Mayo, Bonito, Aonori, Togarashi, Box") lists the expense-form bucket names whose money is counted per unit elsewhere. A row is set aside when (1) its item is one of those buckets, (2) its item IS a tracked product name (hand-typed), or (3) it carries a legacy `stock_product`. The set-aside total ships as `variable.counted_per_unit` so the subtraction is visible rather than a figure that silently disagrees with the Expenses screen.
  > **Why declared and not inferred.** The first version matched an expense's `item` against StockItems product names only — but the expense form writes BUCKET names ("Flour", "Box") and no bucket equals a product ("Takoyaki Flour"), so the guard could never fire on anything the app itself wrote: flour counted twice (paid AND opened), boxes twice (the Box bucket AND boxes sold × `box_cost`), reading ~30–60% too dear. Inference was rejected because guessing wrong in the other direction removes real money from the cost, and an under-stated cost is what makes a price look safe to cut.
- **Containers**: `Σ per-sku boxes sold × Prices.box_cost` (new append-only column; seeded Box 4 ₱0.375, Box 6 ₱3.00, Box 10 ₱4.60 = his bundle prices ÷ bundle counts; a `simple` sku may be 0).
- **Fixed, not per ball**: each open day's snapshotted `salary`, plus `mama_per_cutoff` + `electric_per_cutoff` spread across the period's open days.

**CAVEATS, and the one thing they switch off.** The figures are only as complete as the logging, and an **under-stated** cost is the dangerous direction — it makes a price look safe to cut. Proven on the owner's real Aug 16–31: with no purchases logged yet, cost per ball read ₱1.57 instead of ~₱5.80 and the targets advised dropping Box 10 from ₱105 to ₱83. So `costing` returns **`caveats:[sentence…]`**, of two kinds:
- **Cost is a floor** (`no purchases logged in the period`; a used product with no `unit_cost`; or — v2.9.2 — **money set aside on a promise that was not kept**: paid on a `costed_buckets` row for STOCK while nothing was logged as opened in the period, so that money is counted nowhere at all. The set-aside ships split as `counted_as_stock` / `counted_as_boxes`, because a CONTAINER promise keeps itself the moment a box sells while a stock promise needs an opening logged, and the old single floor gate could not see the difference: one octopus purchase made `moneyCost` positive and stood the whole warning down) → biases advice DOWN → **`targets` is emptied**. Advice computed from data known to be incomplete is worse than no advice, and the screen says so where the table would have been.
- **Thin period** (days with nothing entered) → the per-cutoff shares land on fewer nights, biasing cost per night UP → conservative, so the advice **stays** with its warning attached.
Blank days are counted only up to **yesterday**: tonight has not happened at nine in the morning, and calling that a gap would cry wolf every single day. The screen renders the caveats **above** every figure they qualify, and its wording follows whether the advice is off or merely cautious.

New action **`costing`** payload `{start, end, targetPerDay?}` → `{days_open, balls, revenue, caveats, variable:{stock, money, boxes, per_ball}, fixed:{salary, shares, per_day}, per_sku:[{sku, label, sold, price, cost_per_box, margin_per_box, margin_per_ball}], break_even_balls, per_day:{revenue, cost, left}, targets:[{per_day, prices:[{sku, price}]}], unpriced:[…]}`. Pure read, same 1–15 / 16–end periods as the note, and it **never touches the note or any cutoff figure** — costing is management information, not money that has moved.

Honesty rules, all load-bearing:
- A tracked product with **no `unit_cost`** is listed in `unpriced` and its consumption is left OUT of the total rather than silently costed at 0 — a cost that is quietly too low is worse than one that is visibly absent.
- **Balls** come from the sold counts × each sku's `size` (a `simple` sku has no size and contributes none), and excluded skus (nori) are out of both revenue and cost — its money was never in the cutoff either.
- Zero balls or zero open days ⇒ every per-ball figure is `null`, never a division by zero dressed as ₱0.
- The screen states its window and says plainly which figures are *money paid this period* rather than *consumed this period*, because over a short window those differ.
- **Target prices are advice, never applied**: the action returns what each price *would* need to be for a chosen nightly take; nothing writes to Prices. The factor scales the **scalable** takings only — revenue less the typed custom-order money, which no menu price can move (`custom_orders_held` says when that applied) — and is applied to each sku's **cheese price as well as its plain price**, because both are part of that same scalable total. Getting this wrong made the advice under-deliver by ₱542 a night on a cheese-heavy fortnight; the test now SETS the advised prices, replays the identical mix and asserts the night really leaves the figure asked for.
- **A cost cell is a usable figure or it is blank.** `costCell` reads it: anything that is not a finite figure ≥ 0 (a typed "₱120", "12,50", "-5") reads exactly like blank — reported in `unpriced`, left out, shown empty so it gets retyped. Zero is an answer (nori's box costs nothing). Coercing junk to 0 was silently costing at nothing with every guard quiet.

UI: **More → "What it costs"**, Nayt's screen (Mama never needs it) — the per-ball stack, per-box margins, break-even, and the target table. `unit_cost` and `box_cost` are editable under Maintenance beside the figures they belong to.

### v2.9.0 — "Read it from the paper": the photo of Mama's log fills the form

Owner, 2026-08-22: *"Able to take and analyze the photo of the paper being used as sales log … then the app analyzes the picture and input the corresponding numbers to their respective places, and the user will just validate what has been entered."*

His paper is more structured than it looks — a real row reads `B4 | 31-28 | 1c = 60 | 2 = 100`, i.e. SOD 31, EOD 28, one cheese at ₱60, two regular at ₱50; `Gc` marks GCash; `B10 | 55-34 … 14 = 1470` is 14 × ₱105; and the crossed-out `2735 → 2605` is the night's own total. Every one of those already has a field in this app. Handwriting at that level needs a vision MODEL, not OCR with rules, so:

**A THIRD, SEPARATE project** (`standalone-scripts/Vision.gs`, deployed as its own web app, owner's choice 2026-08-22) holds the Gemini API key and does the reading. The tracker's bound script is not touched and **gains no permission** — the same fence as the backups, for the same reason: the project that serves the phones must not grow the ability to make internet requests. The vision app has its own token (never the sheet's), its own deployment, and its own Drive folder.

- Action **`readSheet`** payload `{token, imageBase64, mimeType, date, skus:[{sku,label,size,price,cheesePrice,inCutoff}]}`. The phone sends its OWN sku vocabulary, so the vision app never reads the sheet and "B4" maps to `box4` by the owner's own labels.
- It **saves the photo first** (Drive folder `Octogo Sales Photos`, named by date) so a reading can always be traced back; if that save fails the reading still returns, saying the photo was not kept.
- It calls Gemini with a structured-output schema and returns a **reading**: `{date, counts:[{sku, sod, eod, cheese, gcash, gcash_cheese, confidence}], custom_amount, custom_gcash, total_on_paper, notes, unread:[…], photo_url, photo_id, model}`.
- **Anything it could not read is BLANK, never 0**, and named in `unread`. A zero it did read is a zero; a field it could not see is empty and says so.

**The page's OWN date, and why it is read (v2.9.1).** The reading carries `date_on_paper` — what the pen wrote, kept verbatim, never normalised and never guessed. It decides nothing: the night saved is always the one on screen. It exists because an old page is otherwise invisible — its figures agree with its own total perfectly, so the cross-check blesses them and May's night saves onto an August day with nothing objecting. When the page's date cannot be the night on screen (checked both ways round, since the pen writes no year and no agreed order, and silence for anything unparsable), the card says so ABOVE every figure it qualifies and offers to move the form to the night the page IS.

**THE CROSS-CHECK, and the reason this can be trusted:** the paper carries its own total in Mama's hand. The phone computes the day from the parsed counts and compares it against `total_on_paper`. Agreement is real evidence the reading is right; a mismatch names the gap in pesos and asks him to look before saving. Two independent sources agreeing is the same principle as every other figure in this app.

**Nothing auto-saves, ever.** The reading pre-fills the Sales form for that date, marked as unconfirmed and showing what was read (with a link to the photo); the night is committed by the ordinary **Save day**, so every existing validation, refusal and snapshot rule applies unchanged. The phone resizes the photo before sending (long edge ~1600px, JPEG) and the vision app refuses an image over ~4 MB in one plain sentence.

The tracker's own script gains exactly one thing: DailyLog appends **`photo_url`** and `saveDay` accepts an optional `photoUrl` (absent means blank), so a night can point at the paper it came from. No new scope, no new behaviour in any figure.

Failure modes all speak plainly: no key configured, quota exhausted, an unreadable photo, a model reply that is not a reading — each says what happened and that typing the night by hand is always still there.

Everything above obeys the standing rules: snapshots travel with the money; the server recomputes and is authoritative; requests camelCase, responses snake_case, both directions pinned in contract.test.js; migration is append-only; every new behaviour gets a biting test and a scratch-copy mutation revert.

Tab **StockItems** (product | unit | active | sort | **opening_qty** | **opening_date** | **reorder_at**) — `opening_qty`/`opening_date` are the one-time starting baseline; `reorder_at` is the low-stock threshold (0 or blank = no warning). A **blank** `reorder_at` ships blank (`''`), not 0: it is the one figure in this row read raw, because 0 is a legitimate threshold and a coerced blank comes straight back on the next `saveStockItems` and fills the owner's untouched cells with literal 0s.

**Seed all six items with `opening_qty` 0 and a blank `opening_date`** (owner's decision, 2026-08-01: he will set real figures via "Correct the count" after his first stocktake rather than typing them up front). A blank `opening_date` must mean *count the whole history* — comparisons are lexicographic on `yyyy-MM-dd` strings and `'' < any date`, so this falls out naturally, but it has to be deliberate rather than accidental: a blank baseline date must never be coerced to today, or every delivery already logged would be silently excluded. `reorder_at` seeds blank, and then the v2.7.0 backfill (item 1 above) immediately fills the three named products — Flour 5, Sauce 1, Mayo 1 — so a fresh sheet warns on those from day one; everything else stays blank (no warning) until the owner sets a threshold.

Because the seeded baseline is 0, on-hand can legitimately read **negative** before the first stocktake (usage logged against stock that was delivered before tracking began). Show it plainly rather than clamping to zero — a negative figure is honest information that a count is needed, and silently clamping would hide it.

Tab **StockCounts** (date | product | counted_qty | entry_id | updated_at) — a physical stocktake, which **becomes the new baseline**. This is what stops estimation drift accumulating forever: spoilage, breakage and miscounts are absorbed the next time something is counted, instead of skewing on-hand indefinitely.

On hand is **computed, never stored** (same principle as backlog balances):

```
baseline   = latest StockCounts row for the product (by date, then updated_at)
             else { date: opening_date, qty: opening_qty }
delivered  = Σ StockDeliveries.qty  ("Stock came in", v2.6.0 — the only door
             new arrivals use)
           + Σ Expenses.stock_qty   (LEGACY pre-2.6.0 rows, kept counting
             forever) — both for the product, date > baseline.date
used       = Σ StockUsage.qty       for the product, date > baseline.date
on_hand    = baseline.qty + delivered − used
low        = reorder_at > 0 && on_hand <= reorder_at
```

Deliveries and usage are counted **strictly after** the baseline date, so a stocktake is understood as an end-of-day figure that already reflects that day's activity. The UI must say so where a count is entered.

`bootstrap` returns each stock item with `on_hand`, `low`, `baseline_qty`, `baseline_date`, `delivered_since` and `used_since` so the phone can show the figure and explain it without recomputing history it doesn't have.

New action **`saveStockCount`** payload `{date, product, qty, entryId}` → upsert by `entry_id` into StockCounts. Returns `{entry_id, on_hand}`.

### v2.9.3 — the screen she reads, and the wait that used to have no end

Two things this release, both found by measuring rather than looking.

**The palette is now checked by arithmetic.** The design above is unchanged in intent, but two of its colours were doing a job they could not carry at the brightness this app is actually used at — outdoors, at night, on a phone left on low, by a woman in her sixties. Measured against WCAG: the hairline `--line` on `--bg` is **1.25:1** where a boundary that tells her which box a figure belongs to needs **3:1**, and `--accent` used as *text* is **4.04:1** where text needs **4.5:1**. So the palette gains exactly two tokens — `--line-strong` (#9C8465, 3.36:1) for the borders of `.card`, `.input`, `.chip`, `.step-btn`, `.step-val`, and `--accent-text` (#9C4A07, 5.83:1) for accent-coloured *text*. `--accent` itself is untouched wherever it **fills** (primary button, pressed chip) — white on it still passes. The selected tab, which said which screen she was on **in colour alone**, now also carries a 3px bar (`box-shadow:inset`). And the page finally **declares its scheme** (`<meta name="color-scheme" content="light">` plus `color-scheme:light`): without it, Android's forced-dark is free to invent its own inversion of a design that has one intended appearance, and money is what turns unreadable. Dark mode is still not required — declaring light is how we say so.

These ratios are **recomputed from the shipped file on every test run**, so the palette cannot quietly drift back.

**Nothing waits forever.** `fetch()` has no timeout of its own. A phone holding a socket open against a tower that has gone away — the ordinary way mobile data fails, mid-request, with no error — left the promise pending for as long as the OS allowed. The queue drains strictly in order, one item at a time, so that single pending promise froze the pill at *Syncing…* and blocked **every night behind it** until the app was closed and reopened, with nothing on screen to say so. Now every wire call goes through `fetchWithTimeout` (**30s** for the tracker, **75s** for the photo reader, which has to upload as well as read). The deadline is a **race**, not a callback on the abort signal: the abort is still sent so a cooperating platform drops the socket, but the caller is released whether the platform honours it or not — some old Android WebViews accept a signal and ignore it, and `AbortController` itself is guarded in case the constructor is missing.

Giving up early is safe here **because every queued action upserts on a key it carries** (a day by its date, everything else by `entry_id`/sku/product): a deadline that fires after the sheet was already written means the retry rewrites the same row rather than adding a second one. The message says so — *"did not answer within 30 seconds. Nothing is lost — it will try again."* — because a timed-out save may in fact have landed, and telling her it failed would be a lie.

Separately, `syncing` is now released in a **`finally`** rather than on the line after the loop. Every `api()` throw was already caught, but the catch itself runs code that can throw (`noteAttention`, `persistQueue` on a full localStorage, `toast`), and an escape from there left `syncing` stuck `true` — which makes `drainQueue` return at its own front door forever.

### v2.9.4 — the costing window: one lump per cutoff, and a cutoff that says it is still running

`mama_per_cutoff` and `electric_per_cutoff` are lumps **per period**. `fixed.shares` took them **once**, however long the window — so a 16 Jul – 22 Aug range owed three cutoffs' shares and was charged one. The phone only ever asks for a single period, so nothing on screen was ever wrong, but understating fixed cost is the **dangerous direction** (it makes a price look safe to cut) and the API takes any range it is given. `shares` is now `perCutoff × the number of 1–15 / 16–end periods the window touches` (`periodsTouched_`), and the response carries `fixed.periods`.

The reachable half is the **default view**: the screen opens on the cutoff he is living in. The lumps are charged whole — that money is owed for the period however far into it you are — so seven nights into a sixteen-night cutoff they land on 7 nights instead of 16 and the cost per night reads high, with **nothing on screen saying so**. There is now a caveat that counts the nights (`7 of its 16`), names the direction (**HIGH**), and says what to do; `fixed.period_finished` ships the underlying date fact. It is an *upward* bias, so by the rule already stated above the advice **stays on screen with its warning** rather than being withheld — this is the default view, and withholding here would mean the screen usually says nothing.

The caveat ends by naming the last finished cutoff as the one to price from, so the phone offers that as one tap (`cost-last-done`). It **walks** back until it finds a cutoff whose end has passed, rather than assuming the previous one — which is wrong whenever he has arrowed forward past today — and throws away the answer that belonged to the old window.

### v2.9.5 — the model retired, and a refusal that says what to change

The first real photograph of Mama's page came back refused: `404 — This model models/gemini-2.5-flash is no longer available to new users. Please update your code to use models/gemini-3.6-flash`. Nothing was wrong with the app; a model was withdrawn on Google's schedule. Everything the v2.9.0 design promised held — the photograph was filed in Drive before the model was called, **not one figure was filled in**, and the night stayed enterable by hand.

`MODEL` is now `gemini-3.6-flash`. That constant is still the only line in `Vision.gs` that knows a model's name, and the reading shape the phone consumes does not change with it.

The lasting fix is the **refusal**. A retired model is weather, not a bug, and it will happen again. The old generic 4xx branch pasted Google's sentence and cut it at 160 characters — landing mid-word exactly where it named the replacement (`...for the latest features and im...`). A 404 from this endpoint means the model, because the endpoint carries the model in its URL, so 404 now gets its own branch that says what Mama needs (nothing was filled in, the night can be typed by hand) **and** what he needs: the model that was asked for, the project to open, and the name to type. The suggestion is read out of the **untruncated** message (`rawGeminiMessage_`), because Google puts it near the end of the sentence; it is identified as *the model named here that is not the one we asked for*, so the wording of that sentence is not something this app depends on. With no suggestion offered, none is invented.

### v2.9.6 — a typed delivery counts

Owner, 2026-08-27: *"theres a bug in stock came in, when I input the number, it doest register, the plus sign must be used in order to count."*

Dispatch order, not arithmetic. The arrival quantity boxes are `id="in-arr-<i>"`, and the document-level `input` listener tests `id.startsWith('in-')` for the **Sales** steppers before reaching them. That branch claimed the event, found no `data-sku` on the arrival stepper, and fell through its own `if` doing nothing — so the dedicated `in-arr-` branch further down the same `else if` chain was **unreachable from the day it was written**. Worse than ignoring the keystroke: with state still `0`, typing `10` and then tapping **+** read `1`, so a ten-pack delivery could be logged as one.

Three ids share the `in-` prefix and each is now addressed by its own attribute, the way the Sales *stock* rows always were: `data-sku` (sales counts), `data-stk` (sales stock), **`data-arr`** (arrivals). The arrival rows are read from that attribute at the **top** of the listener, before any id is examined, and the dead id branch is deleted rather than reordered. The Sales branch now requires `st.dataset.sku`, so the next box whose id begins with `in-` cannot be swallowed the same silent way.

### v2.9.7 — an unsaved night must not freeze the version

Owner, 2026-08-27, after v2.9.6 went live: *"still .5"*.

`applyUpdateIfSafe` refused **flatly** while `benta.dirty`, and `applyBentaDraft` sets `benta.dirty = true` on **every load** — correctly, because a restored draft genuinely is unsent work. So a phone holding one unsaved night held its update back at every resume, for as long as that night stayed unsaved: stuck on old code indefinitely, with nothing on screen saying so. That is a fault that hides every later fix, which makes it worse than the bugs it hid.

What the gate is actually for is not yanking the screen out from under her fingers, and not losing typing. Neither needs a permanent hold. The draft store round-trips every field on the form — `closed`, `staff`, the custom pair, the conversion and its direction, lids, wage, notes, the photo link, every count row and every stock line — so the update now **stashes the night first and then reloads**, and the restored draft announces itself on screen exactly as it always has. The hold that remains is narrow and honest: `isTypingNow()` (a focused field), a request in flight, or a photograph being read. `reloadingForUpdate` still bounds it to one reload per page load, which matters because `location.reload()` does not stop the world — a second worker can claim the page before it unloads.

### v2.10.0 — "Does this night look right?": tonight judged against the other nights

Every other guard in this app judges tonight against **itself** — the arithmetic must hold, a start count needs an end count, a bucket cannot exceed what sold. None of them can see the failure that actually happened twice in one week: a figure that is perfectly self-consistent and simply **wrong**. nori read "nothing sold" for weeks (v2.9.8) with every internal check satisfied throughout; a ten-pack delivery logged as one (v2.9.6) passed every rule too. Neither was caught by the app — the owner caught them by eye.

So this compares tonight with the **nights before it**. It is the plain-language form of what stock systems call exception reporting, and the textbook signal is precisely the one that bit: *an item that normally sells, suddenly selling none, while the stock says it was there.*

**Three observations**, computed on the phone from history it already holds — no schema change, no new permission, no server call:
1. a sku with **no counts at all** tonight that is normally counted (reachable via a photo reading that returns a sku with neither figure read);
2. the **nori signature** — the shelf had stock and none of it moved, for a sku that sold on most recent nights;
3. the night's **take far outside** the usual: below `NIGHT_LOW_BAND` (0.4×) or above `NIGHT_HIGH_BAND` (2.5×) of the median of the last ten open nights.

**It is built to stay quiet**, because the one failure mode of this kind of feature is becoming noise nobody reads:
- it **never refuses and never changes a figure** — `Save day` is untouched, and the card says out loud that it is not a blocker;
- it says nothing until there are `NIGHT_MIN_HISTORY` (6) genuinely comparable nights — an opinion from thin history is a guess;
- **a blank is never evidence**: a night counts as comparable only when *both* of that sku's figures were entered;
- it appears **only once the night is otherwise savable**, so the specific complaint always speaks first and it cannot nag mid-entry;
- an **empty shelf is not an anomaly** (`sod > 0` is required), and a **closed night is never judged** — nor does a closed night drag the usual take down.

Every claim it makes is **auditable against her own paper** ("sold on 9 of the last 10 nights", "all 20 are still there"), because a warning she cannot check is a warning she has to take on faith.

### v2.10.1 — given away or ruined: what left the tray unpaid is not revenue

Owner, 2026-08-28, asked directly: takoyaki **does** get given away and **does** get ruined.

`sold` is `sod − eod` — which is what left the **tray**, not what was paid for. So every freebie and every dropped box was being booked at full menu price: money the app claimed and the tin never saw, and a cost-per-ball comparison flattered by revenue that never existed.

DailyCounts appends **`free_qty`** (append-only; blank reads 0, and a row written before the column meant exactly that). `sold` keeps its plain physical meaning, so **stock usage and the balls the costing counts are unchanged** — a ball given away ate its ingredients like any other. Only the **priced** quantity shrinks, extending the subtraction v2.7.0 already established for special orders:

```
regular_qty = sold − custom_qty − free_qty
```

The four buckets describe **paid** sales, so they bound against `sold − custom_qty − free_qty`, and the refusal names *which* reason shrank the room — both, when both apply. *(Since v2.29.0 the phone derives `sold` from the buckets plus these two, so the bound holds by construction and a give-away or an order's box ADDS to Sold; the server still enforces it for payloads an older phone queued.)* `free_qty` is refused when it is not whole, is negative, or exceeds what actually left the tray (less whatever the special order took), and the phone refuses in the server's own words beside its own stepper, so an impossible figure never queues.

On screen it is one small question on **every** sku card — nori is ruined as readily as a box is — deliberately not folded into the cheese/GCash card, because those describe how paid sales were *paid* and this is the opposite of a paid sale. The receipt says it out loud: `Box 4 ×20, less 2 given away or ruined`, so the tin can still be reconciled by eye. *(Moved in v2.24.0: the same question for every sku now lives in its own collapsible **"Given away or ruined"** card between Box counts and Sold with GCash — closed on an ordinary night, its count in the head. The figure, the payload key and the money are unchanged.)*

### v2.10.2 — how long what is on the shelf will last

The reorder point is the owner's own fixed figure — *"buy more at 2 packs or less"* — and it cannot know that two packs is four nights of flour and half a night of gas. He buys when things run out, so the useful sentence is not "you are low" but **"this runs out in about three nights"**: early enough to buy on the way home rather than on the night it stops him selling.

Each stock item now carries one more line: *"About 3 nights left, at 2 packs a night over the last 10 nights."* Computed on the phone, from figures `bootstrap` already returns — **no schema change, no server call**.

It is measured from the **same baseline the on-hand figure is measured from**, so the two can never disagree: `used_since` spread over the OPEN nights since that count. Three exclusions, each load-bearing: the **count day itself** (a stocktake is an end-of-day figure that already reflects it), **closed nights** (nothing was opened, and counting them would make the shelf look longer-lasting than it is), and **tonight** (not finished — the same line the costing draws at yesterday, so one system gives one answer).

It stays quiet where it would only be noise: fewer than `RUNWAY_MIN_NIGHTS` (5) measured nights, nothing opened since the count, or an on-hand figure of zero or below — that last case already has its own louder sentence ("count it again"), and a runway would be arithmetic built on the very figure that is wrong. The nights left are **floored**, because "about 3" when it is 3.8 is the safe direction to be wrong in, and less than one night is said as itself rather than as "about 0 nights". A rate reads as a **count**, not as money: `0.2 of a gallon`, never `0.20`.

### v2.11.0 — "How the nights compare"

The Cutoff screen settles up with his partner; the costing screen prices a ball. Neither answers the two questions a stall owner actually asks in between: **which nights are worth opening**, and **what is actually earning**. Both were already answerable from figures on the phone, so this is a new section under More — computed **entirely on the device**, which means it opens instantly and works with no signal, unlike the costing.

Three blocks:

1. **Average take, by night of the week** — sorted best first, because that is the question. Every average prints the **count behind it** (`Saturday (5 nights) ₱2,500`), since an average of three nights and an average of twelve are not the same claim. A weekday with fewer than `TREND_MIN_WEEKDAY` (3) finished nights is left out, and the card **says how many it left out** rather than quietly showing a partial week. It also states plainly that this is what the nights *have* done, not what they will do — a fiesta or a downpour is not in the figures.
2. **What earned, last 30 open nights** — units and money per sku, money taken from each row's **own stored `amount`**, so this can never disagree with the receipt that night printed. Give-aways (v2.10.1) are shown apart rather than folded in. **Every active sku appears, including one that sold nothing** — a product earning zero is the most useful line on the list, and leaving it out for lack of a row would hide exactly that.
3. **The last two finished cutoffs** — like for like. A cutoff still running is never set beside a whole one (the v2.9.4 lesson, in the one other place it applies), and when the two have different night counts the card says the take *per night* is the fairer figure.

Same discipline as the rest: only **open** nights (a closed night is not a slow night), never **tonight** (not finished — the same line the costing and the stock runway draw at yesterday), and **silence** rather than an average drawn from two nights. Below `TREND_MIN_NIGHTS` (8) it says how many nights are logged, how many are needed, and that it will fill in on its own. Nothing is computed until the section is opened.

### v2.12.0 — where the money came from, and what should be in the tin

Owner, 2026-08-28, asked whether the tin keeps a float overnight: **"its collected until every cutoff."** So the tin is not a nightly drawer — cash accumulates across the fortnight and is collected at settlement — and Mama buys supplies out of that same tin. What the tin should hold at any point in a cutoff is therefore **its cash sales less the cash she took back out of it**, and until now no row said which expenses those were.

Expenses append **`paid_from`**: `tin` | `gcash` | `own`, or **blank**. The Expenses screen gains a second chip row — **[From the tin] [GCash] [My own money]** — defaulting to the tin, because that is what actually happens there, and the choice is remembered for the next entry so a run of tin purchases stays one tap each. A value outside the three is **refused**, never coerced: quietly filing an unknown source as "the tin" would invent a shortage.

**Blank is a real and permanent answer here.** Every row written before the column says nothing about where its money came from, and nothing can honestly be inferred for it. So the Cutoff screen's new card subtracts only what *says* it came from the tin, and **names** the rest: *"₱500 of this cutoff's payments do not say where the money came from, so it is NOT subtracted above. If any of it came out of the tin, the real figure is lower by that much."* The direction of the doubt is stated, which is the difference between a figure he can act on and one he has to trust.

The card stays away entirely until something has been marked, because before that it would be the day's cash restated under a new heading. It ends by asking for the count — *"Count the tin before you collect it"* — which is the half this release does not yet do.

**Known gap, stated on the card itself:** the Cutoff screen's own one-tap doors (the Mama and Electric chips, "Pay a backlog") do not yet say where their money came from, so they land blank and show up in that unknown total.

### v2.12.1 — counting the tin

The other half of v2.12.0. The app can say what the tin **should** hold; this is the figure that says what it **really** held, so the two sit side by side before the money is collected.

New action **`saveTinCount`** `{start, end, counted, entryId}`. It lives on the **same `CutoffInputs` row as the split**, keyed on `(start, end)`, and writes only its own cell — `buildRow` starts from the existing row, so saving a count can never disturb a split already entered, or the reverse. The **local mirror had to be taught the same rule**: both appliers now merge instead of replacing, or saving one would have dropped the other on the phone while the sheet kept both. Centavos are kept, unlike the split: a tin holds coins, and rounding her count would manufacture the very difference this screen exists to find. A negative count is refused rather than clamped.

**Uncounted is `null`, never `0`.** `tin_counted` is carried RAW from the sheet, so "nobody has counted this cutoff" and "counted it and found nothing" stay distinguishable — coercing a blank to zero would report a shortage of the entire tin on every cutoff nobody got round to counting. A counted **zero** is a real answer and reads as a full shortage.

The verdict is one sentence with the peso figure, the direction, and where to look — *short*: "a wrong change given, a purchase nobody wrote down, or a count that slipped"; *over*: "usually a sale that never got written down, or a purchase entered twice". A shortage is shown in the alert colour. When unknown-source money exists in the cutoff, the verdict **says so and refuses to blame a difference it cannot account for**.

### v2.13.0 — asking whether the supplies were logged

Owner, 2026-08-28: *"my moother forgot to log used supplies"* — a fortnight of it. A night saved perfectly well with the stock card untouched, and **nothing ever asked**. The shelf figures drifted from what was really there, and the costing had no supplies to price. He found out by looking in the tray.

Two surfaces, from the owner's own design (*"make the nudge every time she saves the logging for the day, check if she logs used supplies, if yes then no need for nudging, if no logs for the supplies, only then we need the nudge"*):

**1. At the save, every night.** `saveBenta` asks one plain question when the night logs nothing as opened — the same shape and the same rule as the no-sales question directly above it: *one plain question, then her word is final.* It is the **`else`** of that question, so a night with nothing on it gets one dialog rather than two in a row. It **never refuses**: a night where genuinely nothing was opened is a real night. Not asked on a closed night (which opens nothing by definition), nor when no product on the stock list is active (the question would be unanswerable). A logged **zero is not a figure** — a stepper left at 0 is the absence of an answer, here as everywhere. When a run already exists the question counts it, so a habit reads as a habit.

**2. On the card, for the drift already there.** The "Stock used today" card names a run of `OPENED_RUN_MIN` (5) or more consecutive open nights with nothing logged, from the oldest such night, and **opens itself** — a warning behind a collapsed header is not a warning. The run counts backwards from **yesterday** (tonight is not finished), skips closed nights without breaking the run, and stops at the first night that did log something: the question is whether the habit has lapsed, not how many nights are empty in total.

**Logging tonight does not erase the nights behind it.** Six nights of flour really were opened and never written down; the shelf is still drifting by that much and the costing still has nothing to price for them. The banner clears the way a real backlog clears — when those nights get their figures.

### v2.13.1 — catch up what was opened, from what is left on the shelf

Owner, 2026-08-28, after a fortnight nobody logged: he counted the tray — batter 2, mayo 1, sauce 1 — and *"with the remaining supplies, we should see the supplies cost for this cutoff."*

He was right to refuse a stocktake for this. A count **re-baselines**: the consumption it absorbs never reaches `StockUsage`, so the costing prices nothing and the supplies cost stays at zero. What the costing prices is what was logged as **opened**, so that is what has to be written.

The arithmetic is not a guess:

```
used = on_hand (baseline + delivered − logged usage) − what is really there now
```

**More → Stock on hand → "Catch up what was opened"** takes the count per product and shows, live, the units opened and the peso cost — his figures came to **₱2,600** — before anything is saved.

What it deliberately does **not** do:

- **It does not know which night each unit was opened on, and does not pretend to.** It fills ONE night's stock card, names that night on the button, and says plainly that *the cutoff total is right, the night-by-night is not.*
- **It saves nothing.** It fills the card, opens it, moves her to that night's Sales screen, and leaves the last word on `Save day` — where every other figure's last word is.
- **It adds to what that night already holds**, never replacing it: `saveDay` rewrites a night's whole usage block, so an existing figure has to survive.
- **A count HIGHER than expected is not negative usage** — it is a delivery nobody logged. Said as itself, pointed at "Stock came in", and left out of the total.
- **A product with no unit cost is counted but not costed**, and listed — the same rule the costing screen follows for an unpriced item.
- The night is chosen as the most recent open night **in the current cutoff** that logged nothing, falling back to tonight. It never reaches into an earlier cutoff: that fortnight has very likely been settled, and putting supplies into it would restate money that has already moved.

### v2.13.2 — typing never rebuilds the screen under her

Owner, 2026-08-28: *"whenever I type the page goes up."* My own bug, shipped hours earlier: v2.13.1's catch-up field called `renderIbapa()` on every keystroke, which replaced the whole More panel — **including the input being typed into**. The caret went, the keyboard could close, and the page jumped to wherever the rebuilt panel put it.

Fixed the way every other typed field in this app already works: the derived text is **patched in place** (`updateCatchUp`, alongside `updateSplitLive` and `updateStockCard`), with stable ids on the per-product line, the total, the hint and the button, and `textContent` rather than `innerHTML` — `innerHTML` on a container holding the inputs is the same bug wearing a different hat. The summary block is now rendered **unconditionally** and its button disabled when there is nothing to catch up, because a block that appears and disappears can only be rebuilt, not patched.

Pinned across the **whole input listener**, not just this field: no typed field may call `renderIbapa` / `renderGastos` / `renderCutoff` / `renderBenta` / `renderPanel`. This is a shape of mistake, not a single bug.

### v2.13.3 — an escape hatch when the app will not update itself

Owner, 2026-08-28: *"its not updating."*

This app updates itself: a new version is downloaded in the background and swapped in at a moment where nothing can be lost. When that gets stuck there was **no way out from the phone** — a phone that resumes instead of reopening, an update held back for an unsaved night on a build too old to know better (pre-v2.9.7), a worker that never finished installing. The only advice left was "clear the site data", which throws away every unsent night with it.

**More → About** now shows **where the page came from** — straight from the internet, a saved copy, or a saved copy with a newer one downloaded and waiting — so a version that will not move can be *seen* rather than guessed at from another room. Beneath it, **"Get the latest version"**:

- clears **every cache** and unregisters the worker, then reloads once;
- **never touches `localStorage`** — the queue, the drafts, the config and the needs-attention list all live there, and that is precisely why this is safe to put in front of Mama instead of "clear site data";
- **refuses while anything is unsent**, naming how many entries and pointing at *Sync now*. A reload is safe for a draft (it comes back); a queued mutation that has not reached the sheet is work this phone is the only copy of;
- refuses mid-send;
- sets `reloadingForUpdate` so the ordinary update path cannot fire a second reload behind it.

Verified beforehand that all six shell files serve HTTP 200 — a single failing file makes `cache.addAll` reject, the install fail, and a phone stay pinned to its old version indefinitely. They were fine, which is what ruled that cause out.

### v2.13.4 — the page is fetched, not remembered

The root cause of *"its not updating"*. The service worker served **every** same-origin GET cache-first **with no revalidation**, the page included. So the cached page was returned forever, and a newer worker only took over if the page it was serving chose to reload — meaning any hiccup in that handshake froze the app on whatever version it happened to hold, silently, with no way out from the phone.

A **navigation** is now network-first: it asks the network, waits at most `NAV_TIMEOUT_MS` (2500ms), and falls back to the saved copy on failure or timeout. A fresh page also **replaces** the cached copy, so the next offline open is the new one too. Everything else — icons, the manifest — stays cache-first: they are large, they almost never change, and they are not what carries the version. Non-GET requests are still never intercepted, so the API always reaches the wire.

Offline is unchanged and was verified as a real navigation with the server stopped: the whole app booted from cache. That mattered more than version freshness — this app lives at a stall with poor signal.

### v2.14.0 — the supplies cost, on the Cutoff tab, and what two counts prove

Owner, 2026-08-28/09-01, after correcting the count: *"now how to know how much stocks ive used"*, then *"I want to see the supplies cost thats been used in the cutoff tab, I want to see it in realtime."*

**Nothing is lost when a count re-baselines.** The earlier count, the deliveries after it and the new count are all still on the sheet, and between two counts consumption is a **fact**, not an estimate:

```
used = earlier count + what arrived after it − the new count
```

That is more reliable than nightly logging, because it is measured rather than remembered. Each product now carries that line — with the whole working, so it can be checked against the paper — plus how much of it is **already logged** and therefore how much the costing is still missing, in pesos. It **refuses to answer** when the span reaches back before `window_start`: this phone does not hold those rows, and a figure built on rows it cannot see would be a guess wearing a fact's clothes. It points at the sheet instead.

The date window is the same strict rule the on-hand figure follows: a delivery dated **on** the earlier count day is excluded (a count is an end-of-day figure), one dated on the later count day is included.

**A below-zero figure now explains itself.** It used to say only that the starting figure was out of date and point at *"Correct the count"* — the door that **absorbs** the difference and takes the supplies cost with it. It now names the arithmetic and the rule that most often causes it.

**And the Cutoff tab shows the money.** A card above the settlement figures: *Value opened*, per product, priced at each unit's own cost, recomputed on every render so it is current the moment a night with stock on it is saved. A product with no cost on file is **listed, not costed at nothing**.

It is **display only, and says so**: the "Supplies" line below it is money **paid**, this is the value of stock **opened**, and a sack bought this fortnight may be opened across the next two. Nothing here enters any total, and the guardrail test now proves it explicitly — every allocation compared key by key, and the note his partner receives asserted byte-identical either way.

### v2.14.1 — the catch-up can target a cutoff that has ended

Owner, 2026-09-01: *"wheres the value of the used supplies last cutoff"*. The fortnight nobody logged had **ended**, and v2.13.1's night-picker deliberately stayed inside the current cutoff — so the value could never land where he needed it.

**That guard was over-cautious.** It was justified as *"putting supplies into a settled cutoff restates money that has moved"*, and for this figure that is simply not true: the value of stock opened is **display only** — in no total, in no allocation, and `buildNote` ignores it entirely (pinned byte-for-byte in the contract suite). Re-saving a past night re-prices nothing either, because `apiSaveDay` reuses that date's own stored price snapshots.

So the automatic pick becomes the **default** rather than a prohibition. The catch-up now carries **"Which night should these go on?"** — a date field, defaulting to the automatic pick, capped at today. A future date or nonsense falls back to the automatic pick rather than being taken.

Beneath it, the app says exactly where the value will land and what that does:

> The value lands in the August 16–31 cutoff, which has already ended. It changes what that cutoff says under "Supplies used" and what the costing prices. It changes no total, no share, and nothing in the note — the note is built from money PAID, not from stock opened.

The chosen night is cleared afterwards, so a fortnight that has ended never becomes the silent default for the next catch-up.

### v2.14.2 — three things his live sheet exposed

Read directly from the owner's sheet on 2026-09-01, at his invitation (*"cant you get it on your own? we have a sheet right?"*). Reading it found more than any amount of asking would have.

**1. The catch-up doubled what it filled — my bug.** `StockUsage` for 2026-08-31 held Flour **34**, Sauce **6**, Mayo **4**: exactly double the 17 / 3 / 2 his counts work out to. It is also what produced the negative on-hand he reported — before his Aug 31 count, flour read `10 + 10 − 35 = −15`.

The mechanism was not the obvious one. `catchUpFill` ADDED to whatever the row held; `loadBentaForm` reloads that row from the night's **saved** usage, which would have been safe — but it then re-applies the **draft**, and the first fill had been stashed as one. So the second fill found 17 sitting there and added another 17. Adding was simply the wrong shape: the row is now **SET** to that night's saved history plus what the counts say is missing. Idempotent by construction, nothing remembered between taps, and a figure already saved on the night still survives as the base.

**2. Two counts on one day that disagree are now named.** His sheet has Bonito counted **2** and then **0** on 2026-08-31, five seconds apart. The app takes the later one — deterministic and right — but said nothing, so any figure built on the 0 looked unexplained. The product card now says both figures, which one is being used, and what to do if that is wrong. The same figure twice is not a disagreement and stays quiet.

**3. "No cost on file" no longer reads as "nothing was used".** Every product in his `StockItems` has a blank `unit_cost`, so the Cutoff card headlined **Value opened ₱0** — which reads as a fortnight that consumed nothing of value. When *nothing* can be priced it now says so instead: the quantities are real, the money is not worked out at all, and here is where to set it.

### v2.15.0 / v2.15.1 — the supplies used, in the note

Owner, 2026-09-01: *"theres a breakdown in the cutoff, but its still not shown in note."* Then, on where it belongs: *"I just want to see it in the supplies section in the cutoff notes, ill handle the deduction for now."*

The note carries the value of what was **opened**, directly beneath the Supplies line it belongs with:

```
Split - 3,000(1,500 each)
Supplies - 5,440
Supplies used (opened) - 2,940
Octopus -
```

v2.15.0 put it in a **footer** below the residual, on the reasoning that a non-allocation line inside the block that sums would make the arithmetic look wrong. He asked for it in the supplies section instead, and that is where it is. Two things keep the arithmetic honest anyway: the line **enters no sum** (`remaining` still comes from the seven allocations alone), and it is **always present** — blank when there is nothing, exactly as an empty category prints `Octopus - `. One shape all fortnight.

`apiCutoff` returns `supplies_used` and `supplies_used_unpriced` beside `excluded`, on the same display-only footing.

Written by **both** note builders — `buildNoteText` in Code.gs and `buildNote` on the phone — byte for byte, from a figure each computes independently from its own copy of the data. The contract suite pins that they agree. `noteUsedVal` reads **either casing** (`suppliesUsed` and `supplies_used`), because the phone's builder is also handed the server's figures.

A product with **no cost on file** is not priced at nothing: it is left out of the money and the line says how many it could not price (`- 720 + 1 with no cost set`), so the figure is never quietly understated.

**Two named fences were moved, deliberately and with their reasons recorded.** *"THE FENCE: the cutoff note and its figures are byte-identical with and without costs"* (v2.8.0) and *"stock never reaches the cutoff figures or the note"* both asserted the opposite of what he has now asked for twice. Neither was deleted: each now compares the note through `noteSums()`, which strips the supplies-used line **by name** and asserts every other line is byte-identical — plus the allocations key by key. The one line is all either may change.

### v2.16.0 — supplies in two lines, in his words

Owner, 2026-09-01: *"we need to add one more line to the total card in the cutoff tab / supplies(major) this consists of the supplies used this cutoff card / supplies(minor) this totalts the things inputted daily, eggs, flour, veggies, etc."*

The Cutoff tab's total card no longer has one `Supplies` row. It has two:

| | what it is | in the arithmetic? |
|---|---|---|
| **Supplies (minor)** | money **paid** — `Expenses` where category = `Supplies`, which is every picklist bucket, i.e. the daily buying | **yes** — it is one of the seven allocations |
| **Supplies (major)** | the value **opened**, priced at `unit_cost` | **no** — in no total, on either side |

**Why major can never be added.** The same bag of flour is *minor* the night it is bought and *major* the night it is opened. Summing both charges the business twice for one bag. So `suppliesSplit(f)` returns `major` apart from the allocations, the row is drawn as a `.co-row.aside` (indented, muted, off the column of bold values), and it says **"not in the total"** in words — a visual cue alone is not a statement. The identity `total = mama + split + supplies + octopus + salary + other + electric + remaining` still closes with the row on screen, and the contract suite pins that it does.

**Blank is never zero, again.** `majorKnown` is false when the quantities are real but no product has a cost on file, and the row prints **—**, not ₱0. A ₱0 there would read as a fortnight that consumed nothing, which a fortnight of takoyaki never does. Three states, three sentences: nothing logged as opened; nothing priced (with the door that fixes it); priced, with any unpriced product **named** rather than folded in at nothing.

### v2.17.0 — the Expenses screen can go back

Owner, 2026-09-01: *"its hard to backtrack in the app"*, then *"for the 8/16 delete my prior entry, use the one I typed here."*

It was not hard, it was **impossible**. `renderGastos` listed `currentPeriod(todayStr())` and nothing else, and the delete button only exists on a row the list draws. So an expense in a cutoff that had ended could not be seen, corrected or deleted from the app at all — the only way to fix a mistyped figure from last fortnight was to open the sheet on a phone.

The screen now carries the **same period stepper the Cutoff screen has** (`gastosPer`, `gastos-prev` / `gastos-next`, null meaning "the one we are in"), and with it four rules that only matter once a screen can lie about which fortnight it is showing:

| rule | why |
|---|---|
| `gastosFor(per)` decides the list | one testable rule for what belongs on the screen; newest first, `updated_at` breaking ties within a date |
| `gastosWords(per)` decides the wording | every "this cutoff" is a claim that can be **false**. `No expenses yet this cutoff` printed over a fortnight that had plenty is a lie about the business, not about the screen |
| `cutoffExpenseDate(per)` dates a new entry | an entry typed while August is on screen must land in August, or it saves correctly and vanishes from the list it was saved on |
| `previewIncomplete(per)` warns | for a cutoff older than the phone's window an empty list is **not** evidence there were no expenses |

A cutoff that has **not begun** is offered no form at all, because `cutoffExpenseDate` returns `''` for it and the server would refuse the entry anyway — refusing before asking rather than after.

`gxElsewhere` ("Saved to July 16–31") is now measured against the cutoff **on screen**. Measured against the current one it would either hide a row that really did land elsewhere, or cry "saved elsewhere" about a row sitting right there in the list.

`periodLabel` moved to sit with the other period helpers so `gastosWords` can reach it under test, and the `S_PREVINC` test slab grew by exactly one function to bring in `cutoffExpenseDate`, which had been sitting in the gap between two slabs and so had never been lifted or tested at all.

### v2.18.0 — a list of dated amounts, typed once

Owner, 2026-09-01: *"can you add the supplies I sent to you, I dont want to input manually"* — after writing ten back-dated expenses out in one message rather than making ten trips through a date picker.

The Expenses screen gains **Add several at once**: one textarea, one bucket, one "where did the money come from", and a preview. It parses the shape he actually wrote:

```
8/16 - 244        8-16 244        2026-08-16 244        16 - 244
```

A bare day, or a month/day with no year, resolves **inside the cutoff on screen** — which is why v2.17.0's stepper had to come first.

**Five rules, each of them load-bearing:**

1. **Nothing is guessed.** A line that does not parse is quoted back with its own text, and the batch **refuses to save while any line is bad**. Half a list of money, saved silently, is the worst outcome available here.
2. **A date outside the cutoff is an error**, never quietly filed elsewhere. The one thing worse than retyping ten expenses is ten of them landing in a fortnight already settled with his partner.
3. **The entry id is derived from (bucket, date)** — `bulk-veggies-2026-08-16`. A second tap of Save, or a corrected list pasted again, **upserts**. The one irreversible mistake this feature could make is double-charging a fortnight, and a deterministic id makes that impossible by construction rather than by being careful. The preview says `replaces ₱244` per line, so an overwrite is never a surprise.
4. **The Save button does not exist** while any line is unreadable — absent, not disabled — and it lives **inside** the region typing patches, or he pastes a perfect list and finds nothing to tap.
5. **`isRealDate`** joins `isDateStr`: the latter only checks the *shape*, so `2026-13-15` and `2026-02-30` both pass it and would come back as "not in this cutoff", sending him after the wrong problem.

The hyphen alternative in the date pattern is **unspaced on purpose**: `16 - 244` is a bare day and an amount, and letting a spaced hyphen be a date separator read it as month 16, day 24, amount 4.

### v2.19.0 — four guards, after a real loss

2026-09-01. Following my own wrong instruction, the owner opened "Catch up what was opened", typed **0 in every box**, and tapped Fill in. The boxes ask what is *really left on the shelf*; he read them as *how much to log*. The plan therefore claimed his entire shelf had been opened in one night — 12 kg flour, 4 gal sauce, 3 kg mayo, 1 bonito — wrote it into 2026-09-01, and his Stock-on-hand screen read **zero everywhere** afterwards. Every individual figure was legal. Nothing warned him.

Four guards, none of which refuses anything outright — every one is a question whose safe answer is "no".

**1. A day save says what it would destroy** (`daySaveRisk`). A day save REPLACES its date's `StockUsage` rows (`rewriteDateBlock`) rather than merging. That is correct — it is how a corrected night corrects — but it means the card must be showing what the sheet holds, and two things silently break that:

- **The phone has no copy of the day.** It has not synced since that day was saved, so the form loads blank and Save writes that blankness over the sheet — *the sales and the wage included* — and the server answers `ok`. The phone cannot see what it is about to overwrite; the only signal available is that it holds no record of the date at all. So that is what it says, and it points at **Sync now**.
- **The card drops rows the phone itself holds** (a stale draft restored over a loaded night). Here it *can* name them, with quantities, so the size of the loss is visible.

Asked **first**, before "no sales are entered" and "nothing is logged as opened" — behind those it would be second in a queue of dialogs, which is how dialogs stop being read. Adding to a night, or sending everything back unchanged, is silent.

**2. The catch-up challenges a plan that empties the shelf** (`emptiesEverything`, `catchEmptyWarning`). Suspect when it leaves nothing of **every** product it touches *and* touches more than one — one product going to zero is an ordinary last-bag-of-bonito night and must not be challenged, or the warning becomes noise. The message names every quantity, says which way round the box is, and tells him a box left **empty** is skipped. Blank was never treated as zero (`catchUpPlan` already skipped it); the bug was that an explicit 0 is legal and its consequence invisible.

**3. The app re-reads the sheet on resume** (`maybeRefresh`). On-hand is **not** what the server sent — the phone discards that and recomputes from its own mirror — so the screen is only as fresh as the last bootstrap. And a bootstrap almost never happened: `onAppResume` called `drainQueue`, which returns at its own front door on an empty queue, and the re-bootstrap inside it only fires when something *landed*. An installed app resumed rather than cold-started, with nothing waiting to send, **never refreshed at all** — it could sit on mid-August figures for a fortnight and look normal doing it. Throttled at 5 minutes, guarded on `syncing`, a non-empty queue and `isTypingNow`, silent on failure, and the stamp is set only on a bootstrap that **landed**.

**4. A false reassurance removed.** `catchLandsText` promised the value "changes no total, no share, and **nothing in the note**". v2.15.0 made that false by putting the supplies-used line *in* the note. It is the sentence that tells him a settled cutoff is safe to touch, so it now admits the note line moves and says what still cannot: no total, no share.

### v2.20.0 — Supplies (minor) is every entry, whatever bucket was tapped

Owner, 2026-09-01, after ₱3,957 of daily buying went in under the **Other** bucket and so never reached the Supplies line: *"supplies minor must sum all the entries, regardless of what it is, the only things that are not included in the minor are the major."*

**`supplies_minor` = Supplies + Octopus + Other** — every category the Expenses screen can file — and it **replaces** those three lines rather than joining them, because printing both would show the same money twice and stop the block adding up.

The note goes from seven allocation lines to five:

```
Mama - 500
Split - 3,000(1,500 each)
Supplies (minor) - 4,452
Supplies used (opened) - 7,740
Salary - 2,800
Electric bill - 500

Remaining - 12,933
```

**Mama and Electric keep their own lines.** They are not entered on the Expenses screen — they are one-tap chips on the Cutoff screen — and a partner reads them individually.

**`remaining` does not move by a centavo.** It was already `total` minus all seven, and `supplies + octopus + other` is exactly the part being renamed. Both identities now hold, and the tests assert both — which is the proof this was a rename and not a re-derivation:

```
total = mama + split + supplies_minor + salary + electric + remaining
total = mama + split + supplies + octopus + salary + other + electric + remaining
```

**Nothing is lost.** The three parts stay on the figures object and keep their own `Cutoffs` columns, so the archive holds the detail the note no longer prints. `supplies_minor` is computed, never stored — which is why `minorVal` / `noteMinorVal` fall back to summing the three parts when handed a figures object that has no merged field (an archived row, an older cached reply). Both sides share one precedence, pinned on both: the merged field wins, an explicit `0` is a figure, a blank falls back.

### v2.21.0 — the opening balance, and a count you can date

Owner, 2026-09-02: *"how to correct the count of bonito, it says 1 bag came in 2 bags opened."*

**Nothing needed correcting.** He had a bag already, from the Aug 15 count: 1 on the shelf, +1 arrived Aug 27, −2 opened = the 0 that was counted on the 31st. The row simply never said so, and *"1 came in, 2 opened"* against *"counted 0"* reads as impossible without it.

**1. The cutoff stock block shows what the period started with.** `openingCountFor(product, per)` is the latest count strictly BEFORE the period, so the row is arithmetic he can check on its face:

```
Bonito · counted 0 Bags on August 31
  1 Bag at the start, 1 Bag came in, 2 Bags opened
```

`null`, never `0`, when nothing was counted before the period — "started with 0" is a claim this cannot support, and blank is never zero. Two counts on the opening day resolve by `updated_at`, the same rule the baseline uses, so the block and the on-hand figure cannot disagree.

**2. "Correct the count" can be dated.** It was hard-wired to `todayStr()`, so a count typed wrong on the 31st could never be put right from the app — while the server has always accepted a backdated count (`reqEntryDate` on the payload). Only this screen refused to offer one.

It is also the **only** way to settle two counts of one day that disagree: a newer count for that date wins on `updated_at`, on the phone and on the sheet alike, so re-counting the date replaces the answer without needing a delete this app does not have.

The sentence under the field changes with the date, because what a count MEANS depends on it: a count is an end-of-day figure, so anything delivered or opened after that day still counts on top of it. A backdated one says so, and says it replaces a day already counted. Bounded at today; refused in the server's own words via `entryDateError` so a half-typed year never queues.

### v2.22.0 — the opened value is an allocation

Owner, 2026-09-02: *"all has been paid and I still got 12,933 remaining? thats impossible, because where will I get the money for supplies major?"* Then: *"just focus on the front numbers, from mama to the bottom of the list, the total should be the total sales."* And, after seeing the figure: *"ship the deduction, ill handle the cold cash and gcash on my own, i just want to see the breakdown."*

He was right. His suppliers deliver on credit, so stock he has **opened** is a cost the fortnight has already run up whether the bill is paid or not. Leaving it out made `remaining` read as money he was free to take when part of it was already spoken for.

**`supplies_used` is now subtracted in `remaining`**, on both sides:

```
total = mama + split + supplies_minor + supplies_used + salary + electric + remaining
```

Every line from Mama to the bottom of the note adds to Total — which is what makes the note checkable by hand, and was the thing he actually wanted. For Aug 16–31: `500 + 3,000 + 4,452 + 7,740 + 2,800 + 500 + 5,193 = 24,185`.

**Remaining is not cash in hand.** It reconciles to it — liquid (tin + GCash) less everything still to go out (the split, the wage, the supplier) — but it is a *value* figure. He handles the cash side himself.

**A double-count, reported rather than fixed.** A `Backlog` payment folds into `other`, and so into `supplies_minor`. If the backlog being paid is for bulk stock whose consumption is already in `supplies_used`, that money is deducted twice, in two different cutoffs. His instruction was *"dont touch the backlogs I tell when to pay backlogs"*, so the behaviour is unchanged and `backlog_in_minor` is returned so a screen can say so. Clean fix, when he wants it: bulk-supplier settlements as `Backlog` payments **excluded** from the note's arithmetic, since the cost was already recognised when the stock was opened.

**The stakes of a missing cost changed.** An unpriced product used to shrink a display figure; it now shrinks the *deduction* and inflates Remaining. `suppliesSplit`'s sentences say that consequence — *"the deduction is short by whatever that was worth"*, *"Remaining is too high"* — not merely the gap.

**The cutoff card's "Supplies (major)" row** is an ordinary summing row now: no aside styling, no "not in the total". The card above it stops promising *"nothing here is added to any total"*.

**Thirteen fences turned around, none deleted.** Every test named for the old rule — *"moves nothing"*, *"byte-identical with and without costs"*, *"stock never reaches the cutoff figures"* — now asserts the new one more tightly than it asserted the old: a cost may move `remaining` and nothing else, by **exactly** the value opened, to the centavo. `noteFixed()` compares every note line except the two a cost is allowed to touch.

**The snapshot, found by the adversarial review.** Making the opened value an allocation exposed a restatement path: `apiCutoff` priced usage at the **current** `unit_cost`, so correcting Flour 120 → 130 under Maintenance moved a *generated* period's Remaining, and Generate overwrote the archive — reproduced against the real code. That is the class of restatement every other snapshot (`price`, `cheese_price`, `salary`, `in_cutoff`) exists to prevent. So **StockUsage gains `unit_cost`** (append-only; `readTabForWrite` migrates it on first write, so an un-migrated sheet cannot break): `apiSaveDay` writes the cost on file at save time, `apiCutoff` prices **per row** at the row's snapshot, falling back to the current cost only for rows that carry none (written before the column existed, or before a cost was set — so pricing stock later still values it). The phone mirrors all of it in `applyLocalDay` and `computeCutoff`. **Correcting a wrong cost on a saved night means re-saving that night**, exactly as it does for a wrong price. A product is *unpriced* if any of its rows could not be priced; money from its priced rows still counts.

Three smaller review findings closed alongside: a cost edit now drops the note on screen (`applyLocalStockItems` clears `lastNote` when a cost actually changes — the figures card was showing one Remaining over a "saved" note showing another); the phone's "priced" test is now `usableCostVal` — non-blank, finite, **≥ 0** — matching the server's `usableCost`, where it used to require > 0 and a cost of exactly 0 made the two notes disagree on the *"with no cost set"* suffix; and the fallback lookup case-folds the product name as the server does, since `apiSaveDay` does not validate product names against StockItems and a hand-edited row could otherwise price on one side only. `catchLandsText` tells the truth again: a night logged into a finished cutoff changes that cutoff's opened line **and its Remaining**; what cannot move is the Total and the Split.

### v2.22.1 — a sentence in a money column cost a tab

Owner, 2026-09-03: *"if I tap cutoff, there are only 3 available tabs at the bottom."*

The tab bar is `position:fixed` at 100% width, so it is exactly as wide as the **layout** viewport. Anything that overflows the page sideways widens that viewport past the visible screen, the bar stretches to match, and the rightmost tab is drawn off the edge where no finger can reach it.

What overflowed: the **"Stock this cutoff"** block put its per-product sentence in the `.co-row .v` column, which is `white-space:nowrap` — right for `₱1,200`, wrong for *"2 kgs at the start, 10 kgs came in, 9 kgs opened"*. v2.21.0's *"at the start"* took that sentence to ~390px, wider than a phone. Reproduced in the preview: document 498px wide in a 467px viewport, the `.v` span's right edge at 498.

Two fixes, one structural. The sentence now has its own wrapping line under the product name (`.stk-line` / `.stk-line-what`, `overflow-wrap:anywhere`), and `.co-row .v` stays `nowrap` because money must never wrap mid-figure. And **`main` now carries `overflow-x:hidden; min-width:0`**, so no future element in any panel can widen the layout viewport — wide content scrolls inside its own container or wraps; the page itself never scrolls sideways. Verified at 467px and 375px: document width equals viewport width, all four tabs on screen.

### v2.23.0 — five things the week asked for, and a browser in CI

Owner, 2026-09-03, shown what the week's incidents pointed at: all of them, plus a decision on the backlog double-count v2.22.0 had left standing.

**Backlog payments are in no allocation.** A `Backlog` payment used to fold into `other`, and so into `supplies_minor` and the note — money deducted twice when the debt was for bulk stock already costed under `supplies_used`. His decision: *"Keep backlog payments out of the note."* `apiCutoff` and `computeCutoff` now report it as its own figure, **`backlog_paid`**, in **no** allocation: `other` and `supplies_minor` no longer contain it, the note never prints it, and **Remaining does not move when a backlog is paid** — the cost was taken when the stock was opened. The Cutoff screen says what went out; that is all.

**Who saved this.** Every writer stamps a new append-only **`entered_by`** column (DailyLog, StockUsage, StockCounts, StockDeliveries, Expenses) from `enteredBy`, which rides beside the token in every request envelope. The name is **per phone** — *"This phone is used by"* under More → API setup, in `config_v1`, never in the shared Settings tab — because the question it answers is *which phone typed the Sept 2 numbers*.

**The card that was read as a shelf count.** Twice in two nights the person closing typed what was *left* into the Sales card that asks what was *opened*. The card is titled **"Opened today"**, its hint says outright that it is not what is left on the shelf, and the save asks first when a night's opened figure equals the whole shelf for **two or more** products (`shelfAsUsage` / `shelfAsUsageWarning`). One product going to zero is an ordinary last-bag night and is never challenged.

**"Out" is a badge, when it is known.** `out = on_hand ≤ 0 AND (a baseline or some movement exists)`; `low = out OR (reorder_at > 0 AND on_hand ≤ reorder_at)`. A product nobody has ever counted or moved reads 0 by *absence* of data, and badging it "Out" would assert what nobody knows — so a fresh install stays quiet, and nori counted at zero says "Out".

**A phone-size smoke test in CI** (`tests/smoke/phone.js`, job `smoke`; both deploy jobs need it): headless Chromium at 375×812 and 360×740 loads every tab and fails the deploy on sideways overflow, a tab off the screen, a console error or an empty panel — the class of bug v2.22.1 was, which 483 Node tests could not see.

### v2.23.1 — the Pay-a-backlog card offers what is left

Owner: *"under the cutoff tab, the pay a backlog card, auto place the value equal to the remaining."*

The amount field is **pre-filled with what this cutoff still has to pay with** — `backlogPayable(figures, balance)`:

```
payable = remaining − backlog_paid          ('' when that is not > 0)
          capped at the chosen backlog's balance, when one is chosen and it is > 0
```

Not plain Remaining, on purpose: since v2.23.0 a payment moves no figure above, so a card offering Remaining would offer the same ₱5,193 again the moment he had paid it. Less what has already been paid down this cutoff, it offers what is *still* there — and after a payment is logged the card resets and offers the new figure. The cap means nobody pays more than is owed by default; choosing a backlog re-draws the panel so the cap follows the choice (a select is a tap, not typing, so nothing is lost). A short cutoff offers **blank**, not ₱0 — blank is never zero.

**Her figure always wins.** `payBl.touched` is set the moment she types in the amount; from then on no re-render puts a figure back into the field, and the pre-fill hint disappears. "Log this payment" reads `payBl.amount`, which is exactly what the field shows, filled or typed. The card's hint now says *"₱X remaining, ₱Y of it already paid down"* and that a payment settles the debt and is not in the note — replacing the pre-v2.23.0 sentence that promised it would show under "Other payments". Verified in the preview: untouched pre-fill equals Remaining; choosing a ₱135 debt caps it to 135 with the *"capped at what is owed on Mayo"* hint; a typed ₱1,000 survives a re-render; after logging it the card offers Remaining − 1,000.

### v2.24.0 — a cheese box paid by GCash is worth its whole price

Owner, 2026-09-08: *"When sold by gcash cheese only the addon to cheese is computed, it should be the whole price of the item, also wrong in the breakdown, see sept 5 and sept 6 whenever there is a gcash cheese added."*

**What was wrong.** Nothing in the arithmetic: `gcash_amount = gcash_qty × price + gcash_cheese_qty × cheese_price` on both sides, and every stored row obeys it. The fault was the *question* the GCash card asked. Since v2.7.0 it read "Sold with GCash: how many — and of those, how many cheese", so "how many" **included** the cheese boxes, and a press on "of those" only reclassified a regular GCash box as a cheese one: GCash rose by the add-on (₱15 on a Box 6, ₱20 on a Box 10), never by the box. He enters GCash the way his own Sales Calculator and the sheet keep it — regular and cheese apart. Read that way, Sept 5 (Box 6: 1 cheese, 2 regular by GCash, 1 cheese by GCash) and Sept 6 (Box 10: 5 cheese, 4 regular by GCash, 2 cheese by GCash) both give exactly the Totals the sheet holds (535 and 2,620) and a GCash short by exactly one regular price per GCash cheese box — 145 stored against 210, 460 against 670. A Total that agrees while GCash disagrees is the signature of a payment-split misread, and the cutoff's Cash/GCash inherited it.

**The card now counts the two apart.** Under "Sold with GCash", per box size: **Regular boxes** and **Cheese boxes** — two independent counts, each worth its own whole price, the cheese ones already part of ①'s "how many were cheese". The map: `C = cheese + gcashCheese` (all cheese made), `G = gcash` (regular by GCash — no longer `gcash + gcashCheese`), `GC = gcashCheese`; back to the buckets: `gcashCheese = GC`, `cheese = C − GC`, `gcash = G`. A press on Cheese boxes moves a **whole** cheese box from cash to GCash (GCash +₱80, Cash −₱80, Total unchanged) and refuses, pointing at ①, once every cheese box counted is GCash already (`GC ≤ C`). Regular boxes never touch the cheese figures in either direction. Room for either count is `sold − custom − free − the other` — the server's bound, now including given-away units on this screen too. A typed figure follows the same map: regular GCash moves nothing else; cheese by GCash is capped at the cheese counted. The paper-reading review prints "GCash regular N · GCash cheese N" in place of "Sold with GCash N · Of those, cheese N"; the reading's own mapping was already this one.

**Nothing stored changes meaning.** The sheet, the payload and every queued mutation keep the four exclusive buckets exactly as before, so a night saved by the old card loads back showing what the sheet holds (Sept 5, Box 6: cheese 1, regular 1, cheese by GCash 1) and a re-save with nothing touched sends it back unchanged. **Correcting Sept 5 and 6 is his to do**: open each night, set Regular boxes to what the paper says (one press on Box 6 for the 5th and two on Box 10 for the 6th, if the paper reads as above), Save day. The Totals will not move; GCash will. No server change beyond the version.

**What the review found, before it shipped.** Six independent readings of the change, each finding reproduced against the real functions by two verifiers. Two touched money. *(a)* Lowering "How many were cheese" below the GCash-cheese count by a **press** moved the box to regular GCash — raising "Regular boxes", his own count, and adding one regular price to GCash — while **typing** the same lower figure left it cash. One visible answer, two payloads, ₱65 apart. Both paths now agree: the box is simply no longer cheese, and "Regular boxes" is never bumped for him. *(b)* `stashBentaDraft` had never written `free` (since v2.10.1), though both readers accepted it: a give-away typed and then interrupted by a date change came back as 0 and those boxes were priced at menu price under *"your unsent numbers were kept"*. The draft carries it now. Smaller: a refused press no longer marks the night dirty; a simple sku's refusal says *"Sold with GCash"*, as its card does; the card head never shows *"1.5 units"* (only figures the save accepts are summed); the paper review's Cheese figure follows the card's own blank rule; the vision prompt now states that `gcash` counts the plain boxes only; SETUP.md's daily flow no longer says *"of those"*.

**"Given away or ruined" is its own collapsible card** (owner, same day: *"separate the given away or ruined as its own card, and make it collapsable, these things doesnt always happen but it was nice to have"*). The per-sku question of v2.10.1 leaves the Box-counts cards for one card between ① and ②, built on the same collapse machinery as the GCash card: one row per sku on the form — nori included, as before — closed on an ordinary night with its count in the head (*"1 unit"*, *"3 units"*, blank when none), opening itself when the night holds a count (`freeHeld`, read in the three places `gcashHeld` is) and when a save finds an error inside it (`saveBenta`, before the scroll). The head figure refreshes with every press or typed figure through `updateReceipt`, like the GCash card's. The row field is still `free`, the payload key still `freeQty`, the money untouched: `sold` keeps it, no peso is added for it, the receipt still says *"less N given away or ruined"*.

### v2.25.0 — the conversion looks at the cutoff, not the day

Owner, 2026-09-11: *"cash to gcash vice versa, looks at the overall total not just the day."*

"Converted during the day" was bounded by the **day's** cash going one way and the day's GCash going the other, so moving three nights' worth of tin cash into GCash on the fourth night — to pay a supplier, say — was refused: *"cannot be more than the day's cash"*. The tin holds every night's cash since the cutoff began, and the GCash balance likewise, so that is the money a conversion can move.

**The bound is now the cutoff's figure up to and including the day**, on both sides: every other saved day in the cutoff with a date up to this one, as the sheet (or the phone's mirror) holds it — its own conversions already inside its cash and GCash — plus this day's two sides as just computed. `conversionRoom_` (server) and `conversionRoom` (phone) compute it identically; the day being saved is excluded **by date**, so a re-save never counts its own stored row twice, and days after it are not in the tin yet. Refused in one sentence on both sides, byte for byte: *"The cash converted to GCash (901) cannot be more than the cash this cutoff has taken in so far (900 up to July 31)."* / *"The GCash taken out as cash (101) cannot be more than the GCash this cutoff has taken in so far (100 up to July 31)."* The server reads DailyLog once per save for it.

**A day's own Cash (or GCash) may now go below zero.** `Total = Cash + GCash` still holds by construction; the cutoff's Cash and GCash cannot go negative because that is exactly the bound. The receipt says so when it happens — *"₱800 of the cash was converted to GCash — more than tonight's cash; the rest came out of earlier nights' cash this cutoff"* (and the mirror sentence for GCash) — so a negative Cash line reads as what it is, not as a mistake. `computeDay` returns `cashBefore` and `gcashSales` (the day's two sides before the conversion) for it.

**Stated as an invariant, so it survives edits to other nights.** The first cut checked only the night that converted, and the release review found the hole at once: re-saving an *earlier* night smaller — or closing it — after a later night had converted against its cash left the cutoff short with no refusal, and the note printed *"Cash - -200"*. So the rule is: **for every converting night L in the cutoff on or after the night being saved, the cutoff's cash (if L moved cash into GCash) or GCash (if L cashed out) summed over every night up to L must not be below zero.** Checked on **every** save, both sides, with the night being saved standing in for its stored row. When L is the night itself this is the bound above; when L is a later night the refusal names it: *"Saving this would leave the cutoff short: the 350 converted to GCash on July 30 would be more than the cash taken in up to that day (250). Lower that conversion first, or check these counts."* (`cutoffConversionCheck_` / `cutoffConversionCheck`; a closed-day save is judged too, on the date slot). The sheet audit (`sheetCheck` 6b) names the same state when a hand edit produces it.

**A period the phone cannot fully see is not judged by the phone.** If a server is configured and the phone has never synced (no `window_start` yet), or the cutoff started before `window_start`, `cutoffOtherNights` returns null: nothing is clamped or refused on the phone, and the server — which sees every day — decides. A night the server **refused** (`dateNotInSheet`) is left out of the phone's sum: it sits in `state.days` so the red card can name it, but the sheet does not hold its cash. In demo mode (no API) the phone's own days are the whole story and it judges by them.

**One edge left open, on purpose.** Offline, if a later night is queued first and an earlier night is then backfilled, the queue keeps its order (a re-save coalesces into its original slot), so a conversion on the later night that leans on the backfilled one reaches the server before the night it leans on: the server refuses it in the sentence above, the night lands on the needs-attention list, and re-saving it once the backfill has landed succeeds. The phone had validated it clean, because its mirror already held both nights. Reordering the queue for this would touch the one part of the sync engine that must stay simple; the red card and a second tap are the cost of a rare sequence.

**Expenses are not part of the bound, and the sentences say "taken in", not "in the tin".** The figure is the sales-side cash and GCash the cutoff has taken in, the same Cash and GCash lines the Cutoff screen shows — not the tin after Mama, the electric bill or tin-paid expenses. That is a deliberate looseness: `paid_from` is blank on most rows, and a refusal that blocks a true conversion is worse than a bound that admits one the tin could not physically make.

### Editable Split per cutoff

Tab **CutoffInputs** (start | end | split_amount | entry_id | updated_at | tin_counted | reconciliation_json) — upsert by (start, end). `split_amount` is blank on a row a tin count or a checklist created, until the Split field enters one or a generated note records the figure it used (v2.28.0); blank is never 0. New action **`saveCutoffSplit`** payload `{start, end, amount, entryId}`. `apiCutoff` reads the row's split when entered, else the archived split of a note already generated, else Settings `split_default`; `per_partner = split / 2`. The Cutoff screen shows Split as an editable amount pre-filled from whichever applies, and the residual (`Remaining`/`Short`) updates live as it is changed. Two rules keep that field honest, because the NOTE is built from the saved row and nothing else: an **empty** field means the default (`splitFieldAmount`), never ₱0 — otherwise the headline residual swings by the whole split and flips its label; and while the field differs from what is saved, **"Generate cutoff note" refuses** and says to save the split first (`pendingSplit`). A note that contradicts the figures printed directly above it is worse than no note.

### Maintenance screen (More → Maintenance)

One place to change the constants without opening the sheet on a phone (owner asked, 2026-08-03). Edits **Prices** (per sku: price, cheese price, active, and **"Counts in the cutoff"** — the `in_cutoff` flag, off for nori; the cheese-price field is shown only for `group=box`, because a `simple` sku has no cheese version and must keep its 0), **Settings** (`daily_salary`, `split_default`, `mama_per_cutoff`, `electric_per_cutoff`, `branch`, `staff`, `supply_picklist`) and **StockItems** (`unit`, `reorder_at`, `active`).

New actions **`savePrices`** payload `{rows:[{sku, price, cheesePrice, active, inCutoff}]}` (see the API contract entry for the omitted-means-leave-alone rule), **`saveSettings`** payload `{settings:{…}}` (whitelisted keys only — **never** `token`), and **`saveStockItems`** payload `{rows:[{product, unit, reorderAt, active}]}`. All upsert by natural key, all under the script lock, all leaving unlisted rows and unknown keys untouched.

Price edits apply to **future days only** — historical DailyCounts keep their snapshotted amounts, which is the whole point of computing money at save time. The screen must say so plainly next to the price fields.

**HISTORY (v2.3.0–v2.5.1, RETIRED by v2.6.0):** `saveExpense` used to take optional `stockProduct`/`stockQty` so a delivery rode on its purchase row. That forced a price onto unpaid goods — his suppliers deliver on credit — so v2.6.0 split the two events (see "Receiving stock is its OWN action" above): `saveExpense` now **refuses** any non-blank stock field in one plain sentence, and quantities enter only through `saveStockDelivery`. Rows already carrying `stock_qty` keep counting into on-hand forever. `saveStockCount`'s `qty` (and `saveStockDelivery`'s): whole units, refused in the same words `saveDay` uses.

UI: the expense form carries **money only** (a hint under it points deliveries at "Stock came in"); **More** gets a "Stock on hand" card listing each item with its unit, a low badge, a "Stock came in" action for arrivals, and a "Correct the count" action; the Sales screen shows a single quiet line when anything is at or below its reorder point — never a modal, never blocking the day's entry.

> **Double-counting hazard, now closed by design:** a purchase belongs in exactly one place, and since the daily-supplies card was retired (2026-08-03) there *is* only one place — `Expenses` (category `Supplies`, or `Octopus`). Nothing else feeds the `Supplies` note line.

### Schema migration (his sheet is already live with data)

`setupSheet()` must be a safe migration, not just a creator: for every tab in SCHEMA it **appends missing header columns to the right** and never reorders, renames or deletes an existing column, and it creates any missing tab. Consequently **all tab readers must map columns by header NAME, not by fixed index** — a sheet created before this change has 9 DailyCounts columns, one created after has 12, and both must read correctly.

Tab **Expenses** (date | category | item | amount | backlog_ref | notes | entry_id | updated_at | stock_product | stock_qty) — append/upsert by entry_id. Categories: `Supplies`, `Octopus`, `Electric`, `Mama`, `Backlog`, `Other`. The last two columns are **legacy** (v2.3.0–v2.5.1 expense-attached deliveries): existing values keep counting into on-hand forever and an upsert never touches those cells, but `saveExpense` refuses to write new ones — arrivals go through StockDeliveries now (v2.6.0).

Tab **Backlogs** (name | description | total_amount | start_date | active) — registry. Balance is computed = total_amount − Σ(Expenses.amount where category=Backlog and backlog_ref=name). Never stored.

Tab **Cutoffs** (start | end | total | cash | gcash | mama | split | per_partner | supplies | octopus | other | electric | note_text | generated_at) — archive of generated notes, upserted by (start, end). `split` here is the ENTERED amount. Salary and Remaining have no columns of their own: the archived `note_text` carries them, and both are recomputed from DailyLog + Expenses + CutoffInputs whenever the period is asked for again.

## API contract (Apps Script `doPost`)

Transport: `POST` with `Content-Type: text/plain;charset=utf-8` (avoids CORS preflight — Apps Script cannot answer OPTIONS), body = JSON `{token, action, payload}`. Response: `ContentService` JSON `{ok:true, data}` or `{ok:false, error}`. `doGet` returns `{ok:true, data:{name:"octogo-api", version}}` for connectivity tests (no token needed for doGet ping only).

**Key casing is deliberately asymmetric — do not "tidy" either side:**

- **Requests (client → server) are camelCase**: `cheeseQty`, `customAmount`, `entryId`, `backlogRef`, `stockProduct`, `stockQty`, `cheesePrice`, `reorderAt`, `dryRun`. This is what `doPost` parses; changing it breaks every queued mutation already sitting in a phone's `queue_v1`.
- **Responses (server → client) are snake_case**: `cheese_price`, `custom_amount`, `entry_id`, `updated_at`, `cheese_qty`, `regular_qty`, `backlog_ref`, `total_amount`, `start_date`, `per_partner`, `note_text`, `generated_at`, `counted_qty`, `split_amount`, `stock_product`, `stock_qty`, `on_hand`, `reorder_at`, `baseline_qty`, `baseline_date`, `delivered_since`, `used_since`. snake_case is canonical for stored/returned data because it matches the sheet's own column headers and the shape the PWA persists in `state_v1`. The only camelCase names a response may carry are the container keys `stockItems`, `stockUsage`, `stockCounts`, `stockDeliveries`, `cutoffInputs` and `lastCutoff`.

A response key that drifts to camelCase fails **silently**: the PWA reads `undefined` and renders it as 0 (this is exactly how the "cheese total is 0" bug shipped). The PWA's normalizers therefore read snake_case first and fall back to the legacy camelCase spelling, so a phone on new code talking to an older still-deployed Apps Script degrades safely instead of zeroing money. The cross-seam integration test is what keeps both ends honest.

Actions (all validate token first):
- `ping` → `{version}`
- `bootstrap` → `{settings, prices, stockItems, backlogs:[{...,paid,balance}], window_start, days, counts, stockUsage, stockCounts, stockDeliveries, expenses, cutoffInputs, lastCutoff}`
  **One 90-day date window for all six row collections** (days, counts, stockUsage, stockCounts, stockDeliveries, expenses) and `window_start` states it explicitly. Asymmetric windows were a bug: a row-capped `days` beside a 90-day `expenses` made an older cutoff preview show expenses with no sales behind them. And the phone needs the boundary stated, because inferring it from the dates present cannot tell "older than this reply covers" from "deleted in the sheet" — inside the window the snapshot is authoritative and a row it omits must be dropped locally; outside it the phone keeps its own history. Queued work is re-applied on top either way — **and so is the needs-attention list**, which is not optional: a mutation the server REFUSED leaves the queue (it would jam every later item) and lives only in `attention_v1`, so replaying the queue alone let the snapshot delete the one and only copy of a rejected day while the red card still told the user to go and fix it. The appliers are idempotent; the queue is replayed first and keeps the last word for any target it also carries.
  `stockItems` is **not** windowed and its ledger figures are computed over the WHOLE history (a delivery from six months ago is still on the shelf). `cutoffInputs` is period-keyed, not date-keyed: every row whose `end` falls inside the window ships, so the phone can pre-fill and preview the entered Split offline. `supplyItems` and `dailySupplies` are **gone** with the retired path.
- `saveDay` payload `{date, closed, staff, customAmount, customGcash, gcashConverted, lidBoxes, customBoxes:[{sku, qty}], salary, notes, counts:[{sku, sod, eod, cheeseQty, gcashQty, gcashCheeseQty}], stock:[{product, qty}], entryId}` — the three v2.7.0 keys are optional; absent means 0/none and the money computes exactly as before → server computes sold, the derived `regular_qty`, per-sku `amount` and `gcash_amount` from Prices (pricing `sold − custom_qty` per item 7), then `total`/`gcash`/`cash` per the roll-up above with `gcash_converted` inside `gcash`; upserts DailyLog by date and rewrites that date's DailyCounts and StockUsage. Returns computed `{total, cash, gcash, salary, excluded_total, gcash_converted, lid_boxes, dropped_skus, lines:[{sku, sold, cheese_qty, gcash_qty, gcash_cheese_qty, regular_qty, amount, gcash_amount, in_cutoff, custom_qty}]}`. Closed day: counts/stock empty, total 0, salary 0 and `excluded_total` 0 (stock is still cleared for that date).
  **An excluded sku (`in_cutoff=FALSE`) has no payment split at all**: a non-zero `gcashQty` on one is **refused**, naming the item and asking for a 0. Its money is out of `total`, so feeding its GCash into the day's `gcash` would break `Total = Cash + GCash`, and quietly keeping it inside `excluded_total` instead would leave the day's GCash figure silently short of the GCash app — which is the one thing that figure exists to be reconciled against. The Sales screen therefore shows no GCash stepper on an excluded sku.
  `salary` is optional: omit it (or send blank) and the server snapshots the current Settings `daily_salary`; send a figure for a half day; an explicit `0` is honoured. It is stored per day, never recomputed.
  Validation, each with a plain-English message: `sod`/`eod`/all quantities ≥ 0; `eod ≤ sod`; `cheeseQty + gcashQty + gcashCheeseQty ≤ sold`; `cheeseQty`/`gcashCheeseQty` = 0 for `group=simple`; `customGcash ≤ customAmount`; `salary` ≥ 0; stock quantities ≥ 0 **and whole numbers** (units opened). The StockItems list is advisory here — a renamed product must never make a day of sales un-saveable.
  **Note:** `gcash` is no longer accepted from the client — it is computed. Same for `supplies`, which a phone queued before the retirement still carries. Both are ignored rather than rejected, so old queued work cannot write a bogus figure or resurrect a dead tab.
- `saveExpense` payload `{date, category, item, amount, backlogRef, notes, entryId}` → upsert by entry_id; the upsert never touches a legacy row's `stock_product`/`stock_qty` cells. A payload carrying a NON-BLANK `stockProduct` or `stockQty` (an older phone's queued delivery) is **refused** with exactly: "Deliveries are recorded under Stock on hand now, so this expense should carry money only." — blank/absent stock keys are fine, every ordinary queued expense carries them as `''`. Returns `{entry_id, updated}`.
- `deleteExpense` payload `{entryId}` → remove row. Returns `{deleted}`.
- `saveStockCount` payload `{date, product, qty, entryId}` → upsert by entry_id into StockCounts. Returns `{entry_id, product, on_hand}` — `on_hand` **recomputed**, not echoed, so a backdated count lands on the arithmetic.
- `saveCutoffSplit` payload `{start, end, amount, entryId}` → upsert by (start, end). Returns `{entry_id, start, end, split_amount, per_partner}`.
- `savePrices` payload `{rows:[{sku, price, cheesePrice, active, inCutoff}]}` → upsert by sku; only those fields are written, and a sku the sheet does not have is **refused** (a price row also needs a group and a size, and guessing them would misprice cheese). A zero or blank `price` on a sku whose `active` is true is **refused too**, in a message naming the sku: ₱0 on a selling item silently books every future sale at nothing, and a cleared field arrives as 0. `cheesePrice` is a price by the same argument, so it is refused at 0 as well **when the sku's `group` is `box`** — a `group=simple` sku has no cheese version and must keep its 0. An **inactive** sku may keep a 0 — it sells nothing, and switching the sku off is how you stop selling it. The Maintenance screen enforces the identical rule inline (`priceRowError`) so the phone never queues a batch the server will refuse. `inCutoff` is **optional and only written when the payload explicitly carries it**: omitted (or blank) leaves that cell exactly as it is, blank included. Defaulting it would let one ordinary price save — or one batch queued by an older phone — switch every takoyaki sku out of the cutoff.
- `saveSettings` payload `{settings:{…}}` → whitelisted keys only (`branch`, `staff`, `daily_salary`, `split_default`, `mama_per_cutoff`, `electric_per_cutoff`, `supply_picklist`); **never `token`**; anything else is ignored. Returns `{saved:[keys], ignored:[keys]}`.
- `saveStockItems` payload `{rows:[{product, unit, reorderAt, active}]}` → upsert by product; `sort`, `opening_qty` and `opening_date` are never touched here. A product that does not exist yet IS created (it carries no money). Returns `{saved}`.
- `range` payload `{start, end}` → `{days, counts, stockUsage, stockCounts, expenses}` for the period (same row shapes as `bootstrap`).
**When the server refuses to make the note** (negative category, unsaved split), the phone must NOT offer its locally-built note as a fallback — the local copy would contain exactly the line the refusal exists to prevent. It shows the server's sentence and stops; demo/offline mode applies the same refusals locally before building anything.

**Stock on-hand on the phone (v2.5.1):** the server ships each product's delivered/used totals SPLIT at `window_start` (`delivered_before`, `used_before`); the phone adds its OWN local rows for dates inside the window. A local correction, deletion or closed day therefore moves on-hand immediately — the old "carry floor" (topping local figures back up to the server total) could not tell "rows I cannot see" from "rows I just corrected" and silently undid every downward fix.

**Excluded skus at the cutoff.** `figures` gains `excluded` (the period's total from `in_cutoff=FALSE` skus) and `excluded_lines` (`[{sku, label, qty, amount}]`). These are **display only**: they never enter `total`, `cash`, `gcash`, `supplies`, `remaining` or any other figure, and **the note text does not change at all** — the owner chose "Cutoff screen only" so what his partner receives is untouched. The Cutoff screen shows them as a clearly separate block below the note, labelled as not part of the cutoff.

**On the day's receipt** an excluded sku gets its own line *below* TOTAL/GCash/Cash — visible, never added in. This matters physically: nori cash sits in the same tin, so the tin equals `Cash + excluded_total`. The receipt must make that obvious or the tin will never appear to reconcile.

Show that block **only when there is excluded money that night** — a zero row and a tin line that restates Cash unchanged ("₱825 + ₱0 = ₱825") is noise on every ordinary night, and noise on the one screen used daily is a real cost. When there IS excluded money, the sticky day strip must show the tin figure too: the strip exists because the receipt is several screens down, so it is where the reconciliation actually gets read.

- `cutoff` payload `{start, end, dryRun}` → computes all note figures from DailyLog + Expenses + CutoffInputs in period; builds note_text in the exact format; if !dryRun upserts into Cutoffs by (start, end). Returns `{figures:{start, end, total, cash, gcash, gcash_out, gcash_expected, mama, split, per_partner, supplies, octopus, salary, other, electric, supplies_minor, supplies_used, supplies_used_unpriced, backlog_paid, excluded, excluded_lines, remaining}, note_text}`. Every request body is `{token, action, payload, enteredBy}` — `enteredBy` is the phone's chosen name (v2.23.0), copied onto the payload by `doPost` and written as `entered_by` by every writer. **`supplies` = Σ Expenses(category=Supplies) alone**, `octopus` and `other` likewise; **`supplies_minor` = supplies + octopus + other** (the one line the note prints, v2.20.0); **`supplies_used`** = Σ over StockUsage rows in period of `qty × (row.unit_cost if set, else the product's current unit_cost)`, and `supplies_used_unpriced` counts products with any row nobody could price (v2.22.0); **`backlog_paid`** = Σ Backlog payments in period — settled debt, in **no** allocation and not in the note (v2.23.0), reported so the screen can say what went out; `split` is the entered amount for the period else Settings `split_default`, `per_partner = split / 2`; `salary` = Σ each day's salary over non-closed days (a blank counts at the current `daily_salary`); **`remaining = total − mama − split − supplies_minor − supplies_used − salary − electric`** and may be negative. `excluded` / `excluded_lines` are display only and in no figure.

Row shapes returned by `bootstrap`/`range` mirror the sheet headers exactly: prices `{sku, label, group, size, price, cheese_price, active, in_cutoff}` — `in_cutoff` is the resolved boolean, so a blank or missing cell arrives as `true`; days `{date, closed, salary, staff, gcash, total, cash, custom_amount, custom_gcash, excluded_total, notes, entry_id, updated_at, gcash_converted, lid_boxes}` — `salary` is the EFFECTIVE figure (0 when closed, the day's snapshot, else the current rate), so the phone and the note can never disagree about it; `gcash_converted`/`lid_boxes` (v2.7.0) read 0 from a blank legacy cell; counts `{date, sku, sod, eod, sold, cheese_qty, regular_qty, amount, entry_id, gcash_qty, gcash_cheese_qty, gcash_amount, in_cutoff, price, cheese_price, custom_qty}` — `price`/`cheese_price` are the RESOLVED per-row snapshots (v2.5.0: the stored cell, else the sku's current price), so the phone shows a loaded day's arithmetic at the money it was saved at, and `custom_qty` (v2.7.0) is the special-order draw, 0 on a blank legacy cell; expenses `{date, category, item, amount, backlog_ref, notes, entry_id, updated_at, stock_product, stock_qty}` — the stock keys ship blank (`''`/0) on every post-2.6.0 row; stockUsage `{date, product, qty, entry_id, updated_at}`; stockCounts `{date, product, counted_qty, entry_id, updated_at}`; stockDeliveries `{date, product, qty, entry_id, updated_at}` (v2.6.0); cutoffInputs `{start, end, split_amount, tin_counted, reconciliation_json, entry_id, updated_at}` — `split_amount` and `tin_counted` arrive as `''` when blank, never 0 (v2.28.0); stockItems `{product, unit, active, sort, opening_qty, opening_date, reorder_at, on_hand, low, baseline_qty, baseline_date, delivered_since, used_since, delivered_before, used_before}` — `delivered_before`/`used_before` are the pre-window parts split at `window_start` (v2.5.1, both delivery doors included); backlogs `{name, description, total_amount, start_date, active, paid, balance}`; lastCutoff `{start, end, total, cash, gcash, mama, split, per_partner, supplies, octopus, other, electric, note_text, generated_at}`.

Idempotency: every mutation carries client-generated `entryId` (uuid). Replaying the same saveDay/saveExpense/saveStockCount/saveCutoffSplit must not duplicate rows. Concurrency: use `LockService.getScriptLock()` around mutations.

Also in Code.gs: `setupSheet()` — run manually from the editor once; creates all tabs + headers + seed rows only if missing (idempotent), generates token, sets date columns to plain-text format, freezes header rows. `VERSION` constant. Script timezone must be set to Asia/Manila (note in file header: appsscript.json `"timeZone": "Asia/Manila"`).

## PWA

Files in `pwa/`: `index.html` (single-file app: all CSS/JS inline), `sw.js`, `manifest.webmanifest`, `logo.png` (header mark), `icon-192.png` / `icon-512.png` (home-screen icons, cropped from the Octogo Takoyaki Marikina logo — mascot on cream, padded so Android's maskable crop never clips the torii). No frameworks, no build step, vanilla JS. Works on Android Chrome + iOS Safari (Add to Home Screen).

Self-updating: on `controllerchange` from a new service worker the app reloads itself so a published update lands on the FIRST open, not the second — but it holds the reload while the day is half-entered (`benta.dirty`) or a request is in flight, applying it after the save or on next open. It must never block on a non-empty queue (queued work is persisted and replays after reload; blocking there would strand demo-mode or offline phones on an old build forever).

Screens (bottom tab bar, thumb-reach). Internal ids stay `benta`/`gastos`/`ibapa` (renaming them would break saved data); the visible labels are English:
1. **Sales** (daily entry, default; panel id `benta`): date header (default today, tappable to backfill); "Closed today" toggle; staff chips; then **Boxes sold** (v2.29.0): one card per active sku — for a sku in the cutoff, *"How many were sold?"* as a payment × variant grid (rows Cash / GCash, columns Regular / Cheese; one column, labelled *sold*, for a simple sku), the derived Sold and the card's own money line ("Cash: 6 regular + 2 cheese = ₱420 · GCash: 2 regular = ₱100 · Total ₱520") so a stepper never looks like it did nothing; for a sku kept out of the cutoff, one Quantity sold field — then the collapsible "Given away or ruined" card (v2.24.0: one `free` count per sku, nori included; closed when empty, its count in the head; a give-away adds to Sold), then the collapsible **Converted between cash and GCash** card (the signed conversion alone; closed unless it holds a figure). Then custom order amount **+ how much of it was GCash** + the order's boxes + lid boxes + note. **No typed GCash total** — it is computed and shown on the receipt for reconciling against GCash history.
   Below that, **two collapsible cards**, both saved with the same "Save day" action. The nightly screen is already ~4.5 phone-screens tall with "Save day" at the bottom, so a card that is right almost every night starts CLOSED — with its figure in the card's head, so it can be read without opening anything. A card holding a non-default or non-empty value starts OPEN: nothing already entered is ever hidden, and a validation error inside a closed card opens it before scrolling to the message.
   - **Wage for this day** — the day's salary, pre-filled from Settings `daily_salary` and snapshotted on save. Closed when it is simply the usual rate; open for a half day or a day nobody was paid (0 is a figure, not "empty").
   - **Stock used today** — StockItems with a **whole number of units opened** each, and its unit ("2 packs", "1 gallon"). Explicitly labelled as not money. Closed when nothing was opened. The unit is free text from Maintenance, so the row's own line is plain text escaped exactly ONCE (`stockRowSaid`) — escaping it twice printed the entity itself.
   (The old **Supplies bought today** card is RETIRED — see the DailySupplies note above. Purchases go under Expenses, which is now the only place they can be.)
   An **excluded sku** (`in_cutoff=FALSE`, i.e. nori) renders as a plain quantity card — one Quantity sold field since v2.26.0 (start/end counts before that), ONE price, its own money line — marked with one short badge ("Not in the cutoff") and one short line ("Count it as usual — its money is kept separate."; the Cutoff screen's excluded block says "It is sold and counted, and you settle it yourself."). It has **no bucket steppers at all** and no cheese price on it: no cheese and no GCash, because an excluded sku has no variant and no payment split, and the server refuses every one of the three. That holds **even if the sheet says `group=box`** — a hand-edited row is rendered plain rather than showing cheese figures a save is about to refuse. `bentaPayload` and `computeDay` therefore treat all three of that row's buckets as `0`.
   `validateBenta` normally stays silent about a figure with no field to fix it (a cheese count on a `simple` sku is simply sent as 0), but a non-zero bucket on an EXCLUDED sku is the one exception: it can only exist because the sku used to count in the cutoff, or was hand-edited, so zeroing it silently would move money she has already read out of the day's GCash. It is **refused inline in the server's own words** — byte-identical to the message `saveDay` would return — and so is `in_cutoff=FALSE` on a `group=box` sku, which the Maintenance screen refuses to create for the same reason (`priceRowError`, mirroring `savePrices`).
   Live **receipt strip** (signature element): line items, then TOTAL / GCash / Cash (GCash directly under the total, since it is now computed and is the figure worth checking against GCash history); then, **below those and never inside them, and only on a night that has excluded money**, one line per excluded sku plus a single tin line ("Cash in the tin: ₱500 + ₱75 Nori = ₱575") — the excluded sku is kept out of the line items above too, so what is listed always adds up to TOTAL. `excludedTonight()` is the one rule for "is there excluded money tonight", read by the receipt AND the sticky strip so the two can never disagree; the strip adds one short "Tin ₱575" item beside Cash and GCash, and nothing at all when there is none. Save button = "Save day". Editing an already-saved day loads all of it back, including the stock card.
2. **Expenses** (panel id `gastos`): list grouped by date for current cutoff; add form (v2.7.1): ONE chip row [Octopus][…`supply_picklist`…][Other] + amount + date — no item box, no category chips; a named chip files as Supplies with that name as the item; Mama, Electric and backlog payments enter on the Cutoff screen. Categories remain the stored values, never translated, date defaults today. Tap to delete own entries.
3. **Cutoff**: period picker (defaults to current cutoff; prev/next arrows); live preview computed from local data: Total/Cash/GCash + expense category sums + Split (per partner); pre-fills Mama & Electric from settings as suggested expenses if none logged (one-tap "add ₱500"); **Generate cutoff note** → calls API `cutoff`, shows exact note text with **Copy** and **Share** (Web Share API) buttons. **Below the note block** (and below the Generate button when no note has been made yet) sits a dashed **"Not part of this cutoff"** card: one line per excluded sku (label × qty and its money) and a "Total kept out" line, with the copy saying plainly that this money is in none of the figures above and in none of the note. It is absent entirely when nothing excluded was sold. `computeCutoff` returns `excluded` / `excludedLines` for it — computed after the residual, read by nothing else, and `buildNote` never sees them.
4. **More** (panel id `ibapa`): backlogs with computed balances and a "Total remaining" line; sync status + pending queue count + "Sync now"; API setup (URL + token fields, "Test connection"); staff list comes from settings; version; link to open the Google Sheet.

Offline-first: service worker caches app shell (cache-first, versioned). All mutations go into a localStorage queue (`queue_v1`) with entryId; optimistic local state (`state_v1` mirror of bootstrap) updates immediately; background sync drains queue on `online`/`visibilitychange`/app start/after save; per-item retry, keep order; status pill: "Synced" (green) / "N waiting" (amber) / "Offline" (gray), matching the More screen's "Waiting to send" row. Demo mode: if no API URL configured, app is fully usable locally and banner says data is on this phone only until API is set up.

Resilience: `state_v1`/`queue_v1`/`config_v1` are always merged over complete defaults and element-wise sanitized on load, so a partial, truncated or non-JSON value can never blank the app; well-formed queued mutations always survive. **Data arriving from the API must go through the same sanitizers as data read from storage** — a malformed row in the sheet must never discard an otherwise-good bootstrap, and must never reach the DOM unescaped. Every render is wrapped so a thrown renderer shows a recovery message instead of an empty screen.

Error copy: never surface raw browser/network strings ("Failed to fetch") to the user — always translate to plain English with a next step.

API client: `fetch(url, {method:'POST', body: JSON.stringify(...)})` with **no custom headers** (text/plain default → no preflight), `redirect:'follow'`.

Number formatting: `toLocaleString('en-PH')`, ₱ sign in UI, none in note text. Peso amounts may have centavos; display without decimals when whole.

### Design direction (from design pass — follow exactly)

- Palette: rice-paper bg `#FBF8F2`; soy ink `#2B1D12`; takoyaki-sauce accent `#C25E0A` (primary actions); deep sear `#8F3D0C` (pressed/depth); nori `#3E5C3A` (success/synced); GCash functional blue `#1B6DE0` (GCash amounts only); alert `#B3402E`. Dark mode not required for MVP.
- Type: display/numerals **"Baloo 2"** (Google Fonts, SW runtime-cached, fallback `system-ui` rounded stack) — totals, tab labels, headings; body: `system-ui, -apple-system, "Segoe UI", Roboto`. Big type: day TOTAL is the largest thing on screen.
- Signature: the **receipt strip** — perforated bottom edge (CSS zigzag), tabular numerals, prints line items as they're entered; on save, a brief tear-off animation (respect `prefers-reduced-motion`).
- Everything else quiet and disciplined: generous spacing, 48px+ touch targets, steppers with giant +/− buttons (mama-friendly), visible focus rings, sentence case.
- **Interface language: English** (owner's request, 2026-07-31 — the app was originally built in Taglish and converted). Keep it simple, warm and unambiguous: short concrete words, active voice, no jargon. Proper nouns stay as-is (Octogo, Tañong, Octobits, Chizubits, GCash, Mama). Display dates render via `en-PH`, timezone always Asia/Manila. The generated cutoff note was always English and is unaffected.
- No hero sections, no marketing copy — this is a tool. Empty states instruct ("No expenses yet this cutoff. Tap + to add one.").

## Repo layout

```
/apps-script/Code.gs        (+ appsscript.json)
/pwa/index.html  sw.js  manifest.webmanifest  logo.png  icon-192.png  icon-512.png
/tests/run-all.js  run-tests.js  contract.test.js  gas-stubs.js
/.github/workflows/deploy.yml   (test -> Pages + clasp deploy)
/SETUP.md                   (owner setup guide, click-by-click)
/SPEC.md                    (this file)
```
