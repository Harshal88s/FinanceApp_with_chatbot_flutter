# FinanceGPT: Personal Finance Tracker with Chatbot (Flutter)

A cross-platform Flutter app for recording income and expenses, viewing daily spending as a bar chart, and asking a GPT-based assistant personal-finance questions. Transactions are stored in a Google Sheet, which keeps the backend free and easy to inspect.

> Team project. This repository is a fork of [yashmaheshwari10/FinanceApp_with_chatbot_flutter](https://github.com/yashmaheshwari10/FinanceApp_with_chatbot_flutter); the commit history is the original author's.

## Problem and motivation

Students and young earners often track spending in notebooks or not at all. The app aims to make logging a transaction a two-tap action, show where the money went this week, and give a place to ask simple budgeting questions.

## Features

| Feature | How it works | Code |
|---|---|---|
| Add income or expense | Dialog with amount, income/expense toggle and a category chosen from a list (Food, Housing, Entertainment, Luxury, Studies, Investments, Other) | `lib/navigation/bottomnavbar.dart`, `lib/pages/transacttrial.dart` |
| Transaction storage | Rows appended to and read from a Google Sheet through a service account (`gsheets` package) | `lib/Auth/googlesheet_api.dart` |
| Balance summary | Total income, total expense and balance computed from the sheet | `lib/Auth/googlesheet_api.dart`, `lib/pages/addspendd.dart` |
| Spending chart | Day-by-day spend for the current week (`fl_chart`) | `lib/bar_graph/`, `lib/pages/addspendd.dart` |
| Finance chatbot | Free-text questions sent to the OpenAI API, answers shown as a chat | `lib/pages/chatbotpage.dart` |

## Architecture

```mermaid
flowchart LR
    UI[Flutter UI<br/>pages, widgets] --> GS[GoogleSheetsApi]
    GS -->|service account| Sheet[(Google Sheet)]
    UI --> Chart[fl_chart bar graph]
    UI --> Bot[Chat page] -->|HTTPS| OpenAI[OpenAI API]
```

## Tech stack

Flutter (Dart SDK >= 3.0.6), Google Sheets API (`gsheets`), OpenAI API (`chat_gpt_sdk`), `fl_chart`, `google_fonts`, `velocity_x`, Firebase Core.

## Setup

1. Install Flutter 3.10 or later and run `flutter doctor`.
2. The app calls `Firebase.initializeApp()` at start-up, so create a Firebase project, add an Android app, and place its `google-services.json` in `android/app/` (this file is git-ignored).
3. Create a Google Cloud service account with the Sheets API enabled, download its JSON key, create a Google Sheet with a worksheet named `Sheet1`, and share the sheet with the service account's email.
4. Copy `secrets.example.json` to `secrets.json` and fill in your OpenAI key, the sheet ID and the service-account JSON (as an escaped string). `secrets.json` is git-ignored.
5. Run:

```bash
flutter pub get
flutter run --dart-define-from-file=secrets.json
```

Credentials are read at build time with `String.fromEnvironment`, so none are stored in the source code.

## Known issues

- **The chatbot calls the `text-davinci-003` completions model, which OpenAI has retired.** It needs migrating to the chat completions API (a commented-out example is in `chatbotpage.dart`) before it will answer again.
- Categories are chosen manually; there is no automatic categorisation.
- `lib/pages/signup.dart` is an empty placeholder; there is no sign-in flow yet.
- An API key bundled into a client app can be extracted from the build. A production version should call OpenAI through a small backend.
- The weekly chart's date arithmetic is hand-written and can mislabel days around month boundaries.
- No automated tests.

## Security note

Earlier commits in this repository's history contained an OpenAI API key, a Google service-account private key and a Firebase configuration. They have been removed from the current code; anyone who owns those credentials should treat them as exposed and revoke them.

## Possible improvements

- Migrate the chatbot to the chat completions API and give it the user's own spending summary as context.
- Suggest a category from the transaction description, with the user confirming or correcting it.
- Add Firebase sign-in and per-user sheets, or replace the sheet with Firestore or SQLite for offline use.
- Monthly budgets per category with alerts when a budget is close to being used up.
