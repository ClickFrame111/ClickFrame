# Quote-email add-on setup ($150)

**What it does:** when someone emails the client asking for a quote or estimate, Gmail
instantly replies with a friendly message and a link to book an estimate on the client's
Google Calendar.

**What the client needs:** a Gmail or Google Workspace email, and Google Calendar.
All of it is free with a personal Google account (checked Dec 2026). A free account gets
**one** booking page, which is all this needs. Paid Google plans add extras like multiple
booking pages and automatic email reminders, but they're not required.

**Time:** about 45 minutes. Do it on a computer, not a phone (booking pages can only be
created on a computer).

You'll do this logged into the client's Google account with them (screen share or in person).
Don't ask for their password. Have them log in and you guide them.

---

## Part 1: Make the booking page (Google Calendar)

1. Go to calendar.google.com.
2. Click **Create** (top left) > **Appointment schedule**.
3. **Title:** "Free estimate with [Business]"
4. **Duration:** how long an estimate visit takes (often 30 or 60 minutes).
5. **General availability:** set the days and times they do estimates (intake form question 30).
   Set the time zone to Pacific.
6. **Scheduling window:** "Available now", and "maximum time in advance" about 30 days.
   "Minimum time before the appointment starts": at least 12 hours, so nobody books for 10 minutes from now.
7. **Adjusted availability:** block holidays if needed.
8. **Booked appointment settings:**
   - **Location:** "In person, at your home" (choose "In person", the customer adds their address)
   - **Booking form:** keep first name, last name, email. Add fields:
     **Phone number** (required), **Address** (required), **What do you need help with?**
9. Turn on **"Check calendar availability"** so it won't double-book their existing events.
10. Click **Save**.
11. Click the schedule on the calendar > **Open booking page**. Copy the link (looks like
    `calendar.app.google/...`). Paste it into `clients/<name>/notes.md`.
12. Test: open the link in a private browser window and book a fake appointment. Then delete it.

---

## Part 2: Turn on Gmail templates

1. Go to gmail.com. Click the **gear** (top right) > **See all settings**.
2. Click the **Advanced** tab.
3. Next to **Templates**, choose **Enable**.
4. Scroll down, click **Save Changes**.

---

## Part 3: Write the reply template

1. Click **Compose**.
2. **Subject:** `Thanks for your quote request, [Business]`
3. **Body** (edit to fit the client):

   > Hi,
   >
   > Thanks for reaching out to [Business]. We got your request.
   >
   > The fastest way to get your estimate is to pick a time that works for you here:
   > [Booking link]
   >
   > If you'd rather talk first, call or text us at [Business phone].
   > We usually reply within [timeframe] during business hours.
   >
   > Thanks,
   > [Owner first name]
   > [Business]
   > [Business phone]

4. Click the **three dots** (bottom right of the compose window) > **Templates** >
   **Save draft as template** > **Save as new template**. Name it "Quote auto-reply".
5. Close the draft (don't send it).

---

## Part 4: Make the filter that sends it

1. In the Gmail search bar, click the **filter icon** (right side of the search bar).
2. Fill in **one** of these, depending on how quotes arrive:
   - **From their website contact form:** "From" = the form's sender address, or "Subject" = the form's subject
     (e.g. `New quote request`). Best option, very few false matches.
   - **General emails:** "Subject" = `quote OR estimate`
3. Click **Search** first to check which past emails it matches. If it would catch the
   wrong emails (suppliers, invoices, newsletters), narrow it.
4. Click the filter icon again > **Create filter**.
5. Check **Send template** > pick "Quote auto-reply".
6. Optional: check **Apply the label** > New label "Quote requests", and **Star it**.
7. Click **Create filter**.

Note: the filter replies every time a matching email comes in, even if it's the same person
twice. That's why narrow criteria matter.

---

## Part 5: Test it

| # | Test | What should happen | Pass | Fail |
|---|---|---|---|---|
| 1 | From a different email, send "Quote request for AC" (or submit their website form) | Auto-reply arrives within a few minutes | [ ] | [ ] |
| 2 | Read the reply | Correct name, phone, working booking link, no typos | [ ] | [ ] |
| 3 | Click the link and book a test slot | Appointment shows on the client's calendar with phone and address | [ ] | [ ] |
| 4 | Send a normal email that is NOT a quote request | No auto-reply | [ ] | [ ] |
| 5 | Delete the test booking and test emails | Calendar and inbox are clean | [ ] | [ ] |

All pass? Tell the client it's live and show them where new bookings appear.

---

## Handing off

- Show the client how to change their availability (Calendar > click the schedule > Edit).
- Show them how to edit the template (Compose > three dots > Templates).
- Show them how to turn the filter off (Settings > Filters and Blocked Addresses).
