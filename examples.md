# Sample input and real output

Inputs are invented. Outputs are what Gemini (gemini-3.5-flash-lite, free tier) returned in one test run on 9 December 2026. Your wording may differ.

| # | Input | Output | Review flag |
|---|---|---|---|
| 1 | Notwithstanding the foregoing, the Provider may, at its sole discretion, withhold settlement for a period not exceeding thirty days where a transaction is under dispute. | Even with the rules above, the Provider can choose to hold back payment for up to 30 days if a transaction is being disputed. | Yes |
| 2 | A fee of INR 25 shall be levied for each failed auto-debit, save where the failure is attributable solely to the Provider. | You will be charged a fee of INR 25 for every failed auto-debit, unless the failure is entirely the Provider's fault. | No |
| 3 | The Merchant shall raise any discrepancy within 7 business days of the settlement date, failing which the statement shall be deemed accepted. | The Merchant must report any errors within 7 business days after the settlement date. Otherwise, the statement is considered accepted. | No |
| 4 | Refunds, if approved, may be credited to the original payment instrument within five to ten working days, subject to the policies of the issuing bank. | If approved, refunds may be credited to your original payment method within 5 to 10 working days, depending on your bank's policies. | No |
| 5 | Either party may terminate this arrangement by giving 30 days' written notice, without prejudice to obligations accrued under Clause 9. | Either party may end this agreement by giving 30 days' written notice. This does not affect any duties built up under Clause 9. | Yes |

Note on 4: "the issuing bank" became "your bank", and nothing flagged it. Read every rewrite.

## Example Bank welcome kit (12 December 2026)

A second test on a made-up credit card Terms and Conditions with ten dense clauses, written in the style real banks use. Example Bank is invented. Same model, same free tier, outputs from one run. Your wording may differ.

| Clause | Original | Plain version | Review flag |
|---|---|---|---|
| 2 Finance Charges | Notwithstanding anything contained in Clause 1 or elsewhere in this Agreement, if the Total Amount Due is not paid in full on or before the Payment Due Date, the interest-free credit period shall stand forfeited in respect of all transactions of the relevant billing cycle, and Finance Charges at the rate of 3.6% per month (43.2% per annum) shall be levied on the outstanding balance from the date of each transaction until the date of realisation of full payment, and shall be compounded monthly. | Even if other parts of this agreement say otherwise, if you do not pay the full Total Amount Due by the Payment Due Date, you lose your interest-free credit period for all transactions in that billing cycle. You will be charged finance charges of 3.6% per month (43.2% per year) on your remaining balance, starting from the date of each transaction until the full amount is paid. These charges will be compounded every month. | Yes: "Check numbers missing from the rewrite: 1" and "The clause refers to text outside your selection." |
| 4 Cash Advances | Cash withdrawals made through ATMs, branches or any other channel shall attract a Cash Advance Fee of 2.5% of the amount withdrawn, subject to a minimum of INR 500, levied at the time of each withdrawal, and no interest-free credit period shall be available on cash advances, Finance Charges being payable from the date of withdrawal until the date of repayment in full. | When you withdraw cash using an ATM, branch, or any other method, you will be charged a Cash Advance Fee of 2.5% of the withdrawn amount, with a minimum fee of INR 500, charged for each withdrawal. Cash advances do not have an interest-free credit period, and finance charges apply from the withdrawal date until you fully repay the amount. | No |
| 6 Failed Auto-Debit | Where an instruction to auto-debit the Card Account from a bank account of the Cardmember is dishonoured for any reason other than a failure attributable solely to the Bank, a fee of INR 25 per instance shall be levied, in addition to any charge levied by the Cardmember's bank. | If an auto-debit instruction fails for any reason that is not entirely the Bank's fault, a fee of INR 25 per instance will be charged, plus any fee charged by your bank. | No |
| 8 Refunds and Reversals | Refunds and reversals in respect of merchant transactions, if approved, may be credited to the original payment instrument within seven to ten working days of receipt of the merchant's credit advice by the Bank, subject to the policies of the issuing and acquiring banks and the card network, and the Bank shall not be liable for any delay on the part of the merchant. | If approved, merchant transaction refunds and reversals may be credited to the original payment instrument within 7 to 10 working days after the Bank receives the merchant's credit advice. This timeframe depends on the policies of the issuing bank, acquiring bank, and card network. The Bank is not responsible for any delays caused by the merchant. | No |

Notes:

- Clause 2: "outstanding balance" became "remaining balance". The flag fired because the rewrite dropped the "1" from "Clause 1" and because the clause points at other text. It did not fire because of the changed word. Read every rewrite.
- Clause 8: this time "issuing and acquiring banks" survived. In row 4 of the first table, a shorter refund clause lost "issuing bank". Same tool, different wording, different result.
