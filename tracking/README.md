# tracking/

Your numbers. Two files, plus a Google Sheets version of both.

| File | What it is |
|---|---|
| `call-test.csv` | One row per business you call-test. Claude's commands (/prospect, /outreach) read and add to this file. |
| `scorecard.csv` | One row per week for 13 weeks (Dec 7, 2026 to Mar 7, 2027). Fill in every Sunday. |
| `clickframe-tracker.xlsx` | Both sheets in one file, **with dropdowns**, ready for Google Sheets. |

## Put it in Google Sheets (with the Status dropdown)

A plain CSV file can't hold a dropdown, so use the `.xlsx` file for this:

1. Download `clickframe-tracker.xlsx`.
2. Go to sheets.google.com, click **Blank spreadsheet**, then **File > Import > Upload**, and pick the file.
3. Choose **Replace spreadsheet**, then **Import data**.
4. You get three tabs: **Call test** (Status, Answered? and Called back? are dropdowns),
   **Scorecard** (with a totals row), and **Lists** (what each status means).

To change the status choices, edit the **Lists** tab. The dropdown updates by itself.

## Call test columns

- **Day/time called:** e.g. `Tue 12/8 11:40am`
- **Answered?:** Yes / No
- **Called back?:** Yes / No / Waiting (wait until end of the next business day, then pick Yes or No)
- **Time to callback:** e.g. `25 min`, `3 hr`, `next day`
- **Email:** needed so /outreach can draft follow-ups. Get it from their website or Google listing.

## Status options

| Status | Meaning |
|---|---|
| To call | Found, not called yet |
| Answered | They picked up on the call test |
| Missed - waiting | No answer, voicemail left, waiting until end of next business day |
| Missed - no callback | No answer and never called back. **Best prospects.** /outreach uses these |
| Missed - called back | No answer but they called back. Note how long it took |
| Followed up | Follow-up email or call done |
| Conversation | Real talk with the owner or decision maker |
| Demo | Showed them the demo video or a live demo |
| Client | Paid. Make a clients/ folder |
| Not interested | Said no. Try again in 6 months |
| Do not contact | Asked not to be contacted. Never contact again |

## Scorecard columns (fill in each Sunday)

- **Contacted:** businesses you reached out to this week (call tests, follow-up calls, emails, walk-ins)
- **Conversations:** real talks with an owner or decision maker
- **Demos:** times you showed the demo
- **New clients:** paid this week
- **Total clients:** paying clients so far
- **Money in:** cash actually received this week (not promised)
- **Goal:** your 90-day checkpoints (1 by week 5, 3 by week 9, 5 by week 13)
