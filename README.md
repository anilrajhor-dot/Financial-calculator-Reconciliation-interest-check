# Financial Calculator with Bank Interest Comparison (v8.24)

Developed by Anil Sharma, Former General Manager, Central Bank of India

A single-file, offline-first web app (no server, no build step) for:

- **Loan / EMI:** standard EMI, slab-wise term loan EMI with slab ledgers, quarterly / half-yearly interest debits, moratorium, floating-rate revision, part-prepayment, reverse check of bank-charged interest, penal charges and APR as in RBI's Key Facts Statement.
- **Deposits:** FD (cumulative, quarterly payout, discounted monthly payout, simple), recurring deposit (IBA method) and SIP.
- **Bank Statement Interest:** upload a savings, loan, OD or CC statement (Excel, CSV, PDF) and recompute interest on the daily product, by slab, counting only the account's own interest (not FD, RD, sweep or other deposit interest), against the bank's postings month by month and by application period.
- **Bank Reconciliation:** match your books with the bank statement and prepare the reconciliation statement.
- **Simple calculator, age calculator, SHG grading and an App Health Check with self-tests.**

## Files

| File | Purpose |
|---|---|
| index.html | The whole app |
| sw.js | Offline cache |
| manifest.json | Install to home screen |
| icon-192.png, icon-512.png | App icons |
| CHANGELOG.md | Version history |
| Sample_Savings_Statement.csv | Test file: savings, one slab at 3% |
| Sample_CC_Statement.csv | Test file: cash credit, one slab at 10%, interest monthly |
| Sample_Savings_Statement_Mixed_Interest.csv | Test file: savings with FD, sweep, MOD and loan-recovery interest entries that must not be counted, one slab at 3% |
| Sample_CC_Statement_Mixed_Interest.csv | Test file: cash credit with FD interest and subvention credits that must not be counted, one slab at 10% |
| Sample_Books_Bank_Ledger.csv | Test file: books kept as a bank ledger (Debit = money received) |
| Sample_Bank_Statement_for_Reconciliation.csv | Test file: bank statement for the reconciliation sample |

## Use offline

Open the app once with internet. The app and its libraries are then stored on the device and open without internet. Data stays in the browser on that device.

Results are for checking and planning. The bank's sanction letter, KFS and loan agreement govern the actual terms.
