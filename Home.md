Welcome to the daily-money wiki!

## Concepts
Since it is an android application, the concepts of daily-money below are kept as simple as possible.

The basic idea is money was transferred from one account to another, user record the detail for each transfer with android phone. This application helps user to record detail, shows weekly/monthly/weekly report and mails csv through the android phone.

### Account Type
There are 5 types of account type:

- Income
- Expense
- Asset
- Liability
- Other

### Account
User can create multiple account with a name , initial value, account type and initial value(money) for total balance counting.

### Detail/Transaction
For each daily-money detail record, user have to fill following data:

- date
- from account
- to account
- value (money)
- note

### Rules of single month/year balance counting

    INCOME = ΣFrom Detail.value
    EXPENSE = ΣTo Detail.value
    ASSET = ΣTo Detail.value - ΣFrom Detail.value
    LIABILITY = ΣFrom Detail.value - ΣTo Detail.value
    OTHER = = ΣTo Detail.value - ΣFrom Detail.value
    Rules of total balance counting
    INCOME = Σinit + ΣFrom Detail.value
    EXPENSE = Σinit + ΣTo Detail.value
    ASSET = Σinit + ΣTo Detail.value - ΣFrom Detail.value
    LIABILITY = Σinit + ΣFrom Detail.value - ΣTo Detail.value
    OTHER = = Σinit + ΣTo Detail.value - ΣFrom Detail.value

All archived Details are not editable and not included in total balance counting.
The initial value of Asset type account will be updated after Details archived.
