<p align="center">
  <img src="assets/thrifty_noBG.png" alt="Thrifty Money logo" width="160">
</p>

# Thrifty Money

A personal budgeting app for Android and iOS, built with **Flutter** and **Dart** (2023).

Thrifty Money helps you manage your money in one place: add to your balance, track what you must pay and what you'd like to buy, put money into savings, and keep an eye on debts. Amounts are in Philippine pesos (₱).

## What it does

| Screen | What you can do |
|---|---|
| **Overview** | See your total balance and a summary of where your money goes, as a pie chart or bar chart |
| **Balance** | Add money to, or take money out of, your balance |
| **Expenses** | Add, pay and delete needs (bills, food, transport). Paying an expense takes it out of your balance |
| **Wants** | Add, pay and delete things you'd like to buy, kept apart from needs |
| **Savings** | Deposit from your balance or withdraw back to it, with a sample yearly interest rate shown |
| **Debts** | Record what you owe and mark debts as paid |

It also guards against simple mistakes:
- It won't let you pay or save more than your balance ("Not Enough Balance").
- It asks "Are you sure?" before a payment, a deposit or a withdrawal.

## How it's built

- **Flutter + Dart**: one codebase for Android and iOS, with a layout that adjusts to the screen size (`lib/responsive.dart`).
- **Saved on the phone, no server.** Expenses and wants are saved as JSON files in the app's documents folder (`path_provider`). Simple settings use `shared_preferences`.
- **Charts** with `pie_chart` and `d_chart`.
- **Navigation**: an animated bottom navigation bar. Fonts come from Google Fonts.

```
lib/
  main.dart          app start and the overview with charts
  login.dart         welcome screen
  addmoney.dart      add or remove balance
  expenses.dart      needs
  wants.dart         wants
  savings.dart       deposit and withdraw
  debts.dart         debts
  functionn/         state and saving for expenses and wants (JSON files)
  theme/colors.dart  app colours
```

## Run it

Written for Flutter 3.x with Dart 2.19 (`sdk: '>=2.19.6 <3.0.0'` in `pubspec.yaml`).

```bash
flutter pub get
flutter run
```

## About

A school project by [Christian Rosales](https://github.com/CPR03), built in 2023 while studying BS Information Technology (Web and Mobile Development) at Manuel S. Enverga University Foundation.
