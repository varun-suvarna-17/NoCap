# NoCap: Technical Requirements

**Bank statements don't lie. Neither do we.**

NoCap is an offline-first Android app. Statements are fetched from Gmail, parsed and stored on the phone, and analysed using the phone's built-in AI. There is no cloud backend for user data.

---

## 1. Functional Requirements

- Sign in with Google and grant read-only Gmail access
- Automatically fetch bank statement emails (PDF) and unlock them with a password the user enters once
- Parse statements into structured transactions and auto-categorize them
- Show an analytics dashboard: monthly totals, category breakdown, trends, top merchants
- Chat assistant that answers natural-language questions about the user's transactions
- Friends ledger: track money between friends, mark entries as "to get" or "to give", and settle them
- Automated checklist: every pending ledger entry becomes a checklist item (for example, "Collect ₹500 from Rahul") and is ticked off when settled
- Voice input for chat questions

---

## 2. Non-Functional Requirements

- **Privacy:** all financial data stays on the device
- **Offline-first:** everything except email fetching works without internet (about 90% offline)
- **Security:** encrypted local database; tokens and passwords in Android Keystore
- **Performance (targets):** dashboard loads in under 2 seconds; chat answers start within about 10 seconds
- **Accuracy:** numbers in chat answers come from database queries, not model guesses
- **Storage:** small footprint (under about 100 MB), since the chat model is the phone's built-in one and is not bundled
- **Device requirement:** a phone with a built-in on-device LLM (target device: iQOO 16)

---

## 3. Tech Stack

| Layer | Choice |
|-------|--------|
| App | React Native (Android), TypeScript |
| Charts | Victory Native |
| Auth and email | Google Sign-In, Gmail API (read-only) |
| Background sync | Android WorkManager |
| PDF extraction | Kotlin native module with PdfBox-Android |
| Database | SQLite with SQLCipher (`op-sqlite`) |
| Chat model | Phone's built-in LLM (Gemini Nano) via Android AICore and the ML Kit GenAI Prompt API |
| LLM bridge | Small Kotlin native module connecting React Native to the ML Kit GenAI API |
| Embedding model | TFLite text embedder (small, a few MB) |
| Voice input | Android on-device speech recognition |
| Secure storage | Android Keystore (`react-native-keychain`) |

---

## 4. System Architecture

Everything runs on the phone. The only external call is to Gmail.

```
                 Gmail (OAuth, read-only)
                          |
                          v
+---------------------------------------------------+
|                NoCap App (Android)                |
|                                                   |
|  UI: Dashboard | Chat | Friends Ledger | Checklist |
|                                                   |
|  Email Sync > Parser > Categorizer > Database     |
|                                  |                |
|              Dashboard <---------+                |
|              Chat: Embeddings + Built-in LLM      |
|              Ledger > Checklist                   |
|                                                   |
|  Encrypted SQLite | Keystore | Phone's built-in AI |
+---------------------------------------------------+
```

**Data flow:** Gmail > download statement > extract and parse > categorize > store in SQLite > dashboard and chat read from the database. Ledger entries automatically generate checklist items.

---

## 5. Services (On-Device Modules)

NoCap has no backend. Each module does one job, like a microservice, but runs on the phone.

- **Email Sync:** Google sign-in, Gmail search, statement download
- **Statement Parser:** unlock PDF, extract text, produce transactions
- **Categorization:** keyword rules first, built-in LLM fallback for unknown merchants
- **Analytics:** SQL queries for the dashboard
- **Retrieval and Chat:** embeddings find relevant transactions; the built-in LLM answers
- **Friends Ledger:** manage and settle entries
- **Checklist:** create, update, and complete checklist items from ledger entries

---

## 6. Database

**SQLite with SQLCipher:** embedded, offline, encrypted, and good for SQL aggregations.

| Table | Purpose | Estimated size |
|-------|---------|----------------|
| `transactions` | Parsed transactions (about 5,000/year) | 1-2 MB |
| `embeddings` | One vector per transaction | about 8-10 MB |
| `ledger` | Friend entries | under 100 KB |
| `checklist` | Items generated from ledger entries | under 100 KB |

Total data is about 15 MB per year. The embedding model adds a few MB. The chat model is built into the phone, so nothing extra is bundled.

---

## 7. On-Device AI

| Task | Model | Runs on |
|------|-------|---------|
| Chat assistant | Built-in Gemini Nano via AICore | Device |
| Search embeddings | TFLite text embedder | Device |
| Categorization | Rules, built-in LLM fallback | Device |
| Voice input | Android offline speech recognition | Device |

**Chat pipeline:**

1. The user asks a question by text or voice.
2. The built-in LLM turns it into a structured database query.
3. SQLite runs the query, so the numbers are exact.
4. For fuzzy questions, the embedding model retrieves similar transactions.
5. The built-in LLM writes a short answer from those results only.

---

## 8. Phone Capabilities

- **Built-in on-device LLM:** chat runs on the phone's own AI model, with no cloud calls
- **On-device embeddings:** TFLite model runs locally for search
- **Voice:** speak questions to the assistant
- **Background sync:** a daily scheduled Gmail check
- **Secure storage:** Android Keystore for tokens and passwords
- **Offline storage:** encrypted local database, usable without internet