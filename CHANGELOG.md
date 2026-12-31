# Changelog — Financial Calculator with Bank Interest Comparison

Developed by Anil Sharma, Former General Manager, Central Bank of India

## v8.24 — 31 December 2026

### Only this account's own interest is counted (Bank Statement Interest)
- **Savings / deposit accounts:** only interest credited on the savings account itself is taken as the bank's interest. Interest on FDs, RDs, term, sweep, MOD and flexi deposits, "interest on deposit" entries, FD/RD maturity or payout interest, and interest debits (usually loan interest recovered from the account) are now listed as "not counted". Earlier, MOD, F.D. payout, flexi and "interest on deposit" credits were counted, and loan interest recovered was deducted.
- **Loan / OD / CC accounts:** only interest debited (charged) on the account is counted, including an OD against FD ("Int on OD agst FD"), which v8.23 wrongly left out. FD or deposit interest credited into the loan account and subvention credits are not counted.
- Transfers, reversals, TDS and third-party payments mentioning interest stay excluded, as before. Every left-out entry still appears in the bank entries table with the reason.
- New sample files: Sample_Savings_Statement_Mixed_Interest.csv and Sample_CC_Statement_Mixed_Interest.csv. With them the app counts ₹1,964 (two SB credits) and ₹7,375 (two interest debits), and each period matches within ₹1.
- App Health Check has a 15th self-test for this rule.

## v8.23 — 30 December 2026 (audit release)

### Calculation fixes
- **Dates in CSV and Excel uploads (Bank Statement Interest and Reconciliation):** a CSV date such as 01/04/2026 was read as 4 January, and Excel's default short-date cells were read month-first, so any date with a day of 12 or less could move to the wrong month. Uploaded dates now keep the Indian day/month order. On the sample cash credit statement the old version showed ₹38,590 calculated interest against ₹7,401 charged; v8.23 shows ₹7,401.04.
- **Bank Reconciliation:** the column-guess function was missing, so a books or bank file with a header row (the default) failed to load. Fixed. Added a choice for books kept with Debit = money received (bank ledger / cash book, e.g. Tally).
- **Recurring Deposit:** every instalment in a quarter earned a full quarter's interest. Now each instalment earns from the month it is paid, compounded quarterly, matching the IBA formula. ₹1,000 a month for 12 months at 7% is ₹12,462.13 (was ₹12,534.27).
- **FD monthly payout:** the discount was a whole quarter's interest. Now the three monthly payouts re-valued to the quarter end equal one quarter's interest. ₹1 lakh at 7.25% pays ₹600.53 a month (was ₹593.41).
- **FD simple interest for months/years tenures:** now uses the actual days between deposit and maturity date instead of an average month.
- **Instalment due dates:** a loan starting on the 29th–31st jumped a month (31 Jan + 1 month gave 3 Mar). Due dates now fall on the last day of shorter months, as banks fix them.
- **Slab-wise EMI with moratorium and quarterly/half-yearly instalments:** each moratorium month charged 3 or 6 months' interest. Now one month's.
- **Part-prepayment (keep EMI, reduce tenure) and floating-rate Scenario B:** interest was worked out as EMI × whole instalments, overstating it by up to one EMI. Now each schedule is run month by month with the smaller last instalment. Example: ₹1 lakh prepaid after 12 EMIs on ₹10 lakh, 9.5%, 60 months saves ₹42,681.68 (v8.22 showed ₹26,011.17).
- **Equal-principal loans:** floating-rate and prepayment results now keep the principal instalment fixed instead of using EMI formulas.
- **Bank statement daily product:** interest or charges posted on a day are left out of that day's interest balance whatever their order, and are kept in the balance from the next day (earlier they could stay out until the next transaction).
- **Today's date and the reverse-check "From" date:** used the UTC date, a day behind in India before 5:30 AM, and the auto-filled From date was always a day early. Fixed.

### Improvements
- **Interest by application period** table in the Bank Statement Interest module: compares the calculated interest with the bank's posting quarter by quarter for savings and month by month for loans / OD / CC (setting: Bank applies interest).
- **Days in year** setting for statement interest: 365 fixed (default, as before) or actual (366 in a leap year).
- **APR (RBI Key Facts Statement)** card in the Loan / EMI module: processing fee and third-party charges, APR as monthly IRR × 12 (checks out at 17.07% on RBI's own KFS illustration), and the compounded annual cost.
- **Penal charges:** wording and note updated to RBI's Fair Lending Practice – Penal Charges in Loan Accounts (18 Aug 2023): charges, not penal interest; not capitalised.
- **Loan start date:** the date field is now labelled "Loan start / disbursement date"; the first instalment falls one period later (as the schedule always calculated).
- **App Health Check** now runs self-tests with known answers (EMI, month-end dates, FD, FD monthly payout, RD, APR, daily-product interest, reconciliation) instead of failing when dark mode is off.
- **Offline use:** service worker (sw.js) and manifest added; after one visit with internet, the app and its libraries open offline and can be installed to the home screen.
- Statement results no longer repeat the method note on every recalculation; month and period status treat a difference up to ₹1 as bank rounding. "Progressive slabs" no longer shows a ₹ sign.

### Not changed
- Saved slabs, scenarios, reverse-check figures and settings use the same storage keys, so saved data carries over.

## v8.22 and earlier
- Loan / EMI (standard, slab-wise, quarterly / half-yearly), deposits (FD, RD, SIP), simple calculator, age calculator, bank statement interest with deposit and loan polarity, reverse check, reconciliation and SHG grading.
