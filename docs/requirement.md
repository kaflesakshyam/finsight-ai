# FinSight AI - MVP Requirements

## Problem
Many small business owners track money in notebooks or Excel. It is
hard to see where the money goes, how much is in each account, and
whether this month was better than last month.

FinSight AI keeps these records in one place and shows a clear picture
of the business's money. AI insights will be added after the core
system is reliable.

## Target users
- Small business owners without accounting knowledge
- Staff who record daily income and expenses

## Roles
- Owner: full access, including members, editing and voiding.
- Member: can record and view transactions.

## Functional requirements

### Users
- A user can register, log in and log out.

### Organisations
- A user can create an organisation and becomes its owner.
- An owner can add a registered user as a member, or remove them.
- A user can belong to more than one organisation.

### Accounts
- An owner can create accounts such as Cash or Bank, with an opening balance.
- An owner can rename or deactivate an account.
- Users can view each account's current balance.

### Categories
- Default income and expense categories are provided.
- An owner can add, rename or deactivate categories.

### Transactions
- Users can record income and expenses with an amount, date, account,
  category and optional description.
- Users can view, search and filter transaction history.
- An owner can edit a transaction.
- An owner can void a wrong transaction.

### Transfers
- Users can transfer money between two accounts.

### Summary
- Users can view monthly income, expenses and net cash flow.
- Users can view expenses grouped by category.

## Business rules
- Balance = opening balance + income - expenses
  + transfers in - transfers out.
- Amounts must be greater than zero.
- An income uses an income category, and an expense uses an expense category.
- A transfer needs two different accounts in the same organisation.
- A transfer is not income or expense.
- Voided records stay in history but do not affect balances or summaries.
- Inactive accounts and categories cannot be used for new records.
- A balance may go below zero, and the app shows a warning.
- The only currency is NPR.

## Non-functional requirements
- Money is stored as decimal, never float.
- One organisation can never access another's data.
- Every API checks login and permission.
- Passwords are hashed and secrets are kept in environment variables.
- Related database changes all succeed or all fail.
- Changes to financial records are logged: who, what and when.
- Important business rules and APIs have automated tests.

## Phase 2 (after the MVP)
- AI categorisation, insights and assistant
- Receipt and invoice reading
- Anomaly detection and risk analysis
- Charts, period comparison and PDF/CSV export
- Password reset, profile management and email invites

## Not planned
- Bank integration and payment processing
- Tax, payroll and inventory
- Double-entry accounting and multi-currency
- Mobile apps

## MVP is done when
- An owner can set up an organisation, accounts and a member.
- Income, expenses and transfers give correct balances.
- Monthly summaries match the transaction history.
- Users cannot see another organisation's data.
- Tests for these pass.