# ⏰ Reminder Mail System using Google Sheet

> **n8n automation** — Checks Google Sheet daily, sends reminder emails when follow-up date is due. Never miss a buyer follow-up again.

---

## What This Does

```
Every day at 9 AM → Check Sheet for due follow-ups → Send reminder email → Update Sheet
```

---

## Features

- ✅ Daily check for overdue follow-ups
- ✅ Sends reminder to buyer AND to yourself (BCC)
- ✅ Different email templates: 1st follow-up / 2nd follow-up / Final follow-up
- ✅ Marks follow-up as Sent in Sheet
- ✅ Sets next follow-up date automatically (+7 days)
- ✅ Stops after 3 follow-ups (no spam)
- ✅ Weekend skip option

---

## Google Sheet Columns Required

```
A: Followup_Status       (Pending / Sent / Completed / Stop)
B: Row_Number
C: Buyer_Name
D: Company_Name
E: Country
F: Email_Address
G: First_Contact_Date
H: Next_Followup_Date    (YYYY-MM-DD format)
I: Followup_Count        (0, 1, 2, 3)
J: Last_Email_Subject
K: Last_Sent_At
L: Deal_Status           (Prospect / Interested / Negotiating / Closed / Lost)
M: Notes
```

---

## Setup

### Step 1 — Import Workflow
1. n8n → Import from file → `reminder_mail_workflow.json`

### Step 2 — Replace Placeholders

| Placeholder | Replace With |
|------------|-------------|
| `YOUR_SHEET_ID` | Google Sheet ID |
| `YOUR_GROQ_KEY` | Groq free API key |
| `YOUR_COMPANY_NAME` | Your company |
| `YOUR_FROM_NAME` | Your name |
| `YOUR_BCC_EMAIL` | Your email for BCC copy |

### Step 3 — Schedule Time
Default: 9 AM India time. Change in Trigger node if needed.

---

## Follow-up Logic

```
Followup_Count = 0 → Send "Initial Follow-up" email → Set count = 1, next date = today + 7
Followup_Count = 1 → Send "Second Follow-up" email → Set count = 2, next date = today + 10  
Followup_Count = 2 → Send "Final Follow-up" email → Set count = 3, status = Stop
Followup_Count = 3 → Skip (don't send anymore)
```
