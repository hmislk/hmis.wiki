# Depositing Funds and Withdrawals

## Introduction

During or at the end of a shift, cashiers deposit accumulated cash to the safe or bank, and supervisors may withdraw funds for operational needs. All deposit and withdrawal transactions are formally recorded and create cashbook entries.

## Navigation

Main Menu → Financial Transaction Manager → **Drawer** tab

## Depositing Funds to Safe or Bank

1. In the Drawer tab, click **Deposit to Safe/Bank**.
2. The system navigates to `cashier/deposit_funds.xhtml`.
3. Enter the deposit amount. Deposits are restricted to **cash only** — other payment methods are not permitted for deposits.
4. Check the **Cashbook**. It is set to your logged department's cash book; pick another department's cash book if the money belongs there.
5. Select the destination (**Deposit To**): safe or bank account.
6. Add optional comments.
7. Click **Deposit**. The deposited amount is taken out of your drawer and out of the selected cash book.

![Deposit Funds page with the Cashbook already set to the logged department](images/24627-deposit-default-cashbook.png)

*Deposit Funds: the Cashbook starts on the logged department's cash book (here Main Pharmacy) and can be changed before depositing.*
8. The deposit print page opens for printing a receipt.

### Fields on the Deposit Page

| Field | Description |
|---|---|
| Amount | Cash amount to deposit |
| Destination | Safe or specific bank account |
| Denomination breakdown | Quantities of each note/coin |
| Memo/Reference | Optional description |
| Date/Time | Auto-set to current time |

> **Note:** Cheque realization also uses this page. Select **Realize Cheques** in the Drawer tab to process a cheque that has cleared the bank.

## Fund Withdrawal

1. In the Drawer tab, click **Withdrawals**.
2. The system navigates to `cashier/fund_withdrawal_bill.xhtml`.
3. Select the payment method, enter the amount and click **Add**.
4. Check the **Cashbook**. It is set to your logged department's cash book; pick another if needed.
5. Click **Withdraw**. A withdrawal bill is created and the amount is added to the selected cash book.
6. Print the withdrawal receipt from `cashier/fund_withdrawal_bill_print.xhtml`.

### Fields on the Withdrawal Page

| Field | Description |
|---|---|
| Amount | Amount to withdraw |
| Payment Method | Cash, Cheque, etc. |
| Reason | Purpose of withdrawal |
| Authorized by | Supervisor reference if required |

## Cashbook Impact

The cash book shows what a department, site and institution has in hand. A deposit **reduces** the selected cash book, and a withdrawal **increases** it, for the payment method used. Both appear in the cash book entries and the daily cash book summaries, so the balance can be reconciled against the safe and bank records.

## Technical Reference

| Item | Detail |
|---|---|
| Controller | `FinancialTransactionController` |
| Deposit method | `navigateToFundDepositBill()` |
| Withdrawal method | `navigateToCreateNewFundWithdrawalBill()` |
| Deposit page | `cashier/deposit_funds.xhtml` |
| Deposit print | `cashier/deposit_funds_print.xhtml` |
| Withdrawal page | `cashier/fund_withdrawal_bill.xhtml` |
| Withdrawal print | `cashier/fund_withdrawal_bill_print.xhtml` |
