# NoCap

**Bank statements don't lie. Neither do we.**

---

## 1. Problem Statement

UPI and digital banking have made spending effortless: a single tap or scan completes a payment. As a result, people make frequent small purchases without noticing how much they spend over time. At the end of the month, bank statements arrive as dense tables of entries that are hard to read and harder to learn from. Users struggle to see where their money goes, spot spending patterns, and remember money lent to or borrowed from friends. They have their complete financial history, yet no simple way to understand it.

**Key pain points**

- Statements are cluttered, technical, and difficult to interpret
- No clear picture of spending habits or category-wise expenses
- Money lent to or borrowed from friends is easily forgotten
- Existing finance apps demand manual entry or share sensitive data with the cloud

---

## 2. Proposed Solution

Gen Z and digital banking users often struggle to track their spending and understand complex bank statements. Our mobile AI application automatically retrieves statements from email, converts transactions into interactive dashboards, and provides a conversational AI assistant for personalized insights, powered primarily by on-device AI for privacy and offline accessibility.

---

## 3. Key Features

- **Automatic statement fetching:** bank statements are retrieved directly from the user's email, with no manual uploads.
- **RAG-based chat assistant:** a small language model (SLM) answers natural-language questions about transactions using retrieval over the user's own data.
- **Friends ledger:** tracks transactions between friends so users can see who owes whom and mark each entry as money to get or money to give.
- **Analytics dashboard:** interactive charts, statistical summaries, and categorized spending insights.
- **Offline-first design:** around 90% of the app runs offline using on-device AI; only statement fetching (about 10%) needs internet.

---

## 4. Differentiators

- **Privacy-first:** financial data is processed and stored on the device instead of being sent to the cloud.
- **Zero manual entry:** statements flow in automatically from email.
- **Chat with your money:** a conversational assistant replaces digging through tables.
- **Built for friends and UPI culture:** the friends ledger turns shared expenses and informal lending into tracked records.
- **Gen Z-first experience:** a casual, friendly tone in insights and chat, matching the NoCap brand.
- **Works anywhere:** useful even without internet once statements are fetched.

*Possible additions:* auto-detection of friend transactions from UPI payment narrations, recurring subscription detection, unusual spending alerts, and a shareable monthly spending summary.

---

## 5. Scope

NoCap can be extended and integrated with:

- **Mobile AI assistants:** ask about spending through the phone's built-in assistant.
- **Reminder apps:** nudges to settle dues with friends or pay upcoming bills.
- **Checklist apps:** turn pending payments and budget goals into actionable to-dos.