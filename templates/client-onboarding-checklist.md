# Client onboarding checklist

**Client:** [Business]  **Trade:** [Trade]  **Start date:** [Date]  **Go-live date:** [Date]

From the first call to "live and tested". Typical time: 1 to 3 weeks. Most of the waiting is
US texting registration (5 to 7 business days, sometimes 30+) and number porting (days to weeks).

Copy this file into `clients/<name>/` for each client and check boxes as you go.

---

## Step 0: Pick how they keep their number (decide on the first call)

| | **Port the number to Quo** (recommended) | **Forward missed calls to a new Quo number** |
|---|---|---|
| What happens | Their existing number moves into Quo | Their number stays with their current carrier. Unanswered calls forward to a new Quo number |
| Text comes from | **Their own business number** | A **different** (new Quo) number |
| Speed | Days to a few weeks | Same day |
| Good for | Most clients | A client who won't move their number, or a quick start while the port finishes |
| Watch out | Do **not** cancel the old service until the port is done, or the number can be lost. If it's also their personal cell, everything on it moves to Quo | Customers may not recognize the number the text comes from. Mention the business name at the start of every message |

Checked against Quo help, Dec 2026: Quo ports US and Canadian numbers. Calls and texts move. Texting can take up to 48 hours to settle after a port.

Chosen: [ ] Port  [ ] Forward  [ ] Forward now, port later

---

## Part A: What the client does

The client owns their Quo account and pays Quo directly with their own card. You never pay for it.

- [ ] **Signs the service agreement** (`templates/service-agreement.md`)
- [ ] **Pays the setup fee** ($300, or $150 founding client). Nothing starts until it's paid.
- [ ] **Fills out the intake form** (`templates/intake-form.md`)
- [ ] **Signs up for Quo** at quo.com with **their own email and card**. Starter plan is enough
      ($15/user/month billed yearly, $19 monthly, checked Dec 2026).
- [ ] **Invites you as an Admin**: Quo > Settings > Members > Invite, role **Admin**, your email.
      Note: in Quo every invited person takes a seat, so this may add one user to their bill
      (about $15 to $19 a month) until they remove you. Tell them this before they invite you.
- [ ] **Gives you their legal business name and EIN** exactly as on IRS paperwork
      (the IRS letter called CP 575 or 147C has both). Also their business address as on tax records.
      - The EIN must be at least 30 days old, or registration gets rejected.
      - No EIN? They can register as a sole proprietor instead (lower texting limits).
- [ ] **If porting:** gives you a recent phone bill, the account number and the port-out PIN
      from their current carrier. Keeps the old account open until the port finishes.
- [ ] **If forwarding:** turns on "forward when unanswered" with their carrier (or lets you walk them through it)
- [ ] **Approves the text messages** in writing (an email reply that says "approved" is fine)
- [ ] **Installs the Quo app** on their phone and logs in
- [ ] **Does the go-live test with you** (15 minutes, by phone or in person)

---

## Part B: What Levi does

### Before setup
- [ ] Send the service agreement and invoice (`templates/invoice-text.md`)
- [ ] Confirm payment received. Log it in `tracking/scorecard.csv` (Money in).
- [ ] Send the welcome email (`templates/welcome-email.md`) with the intake form
- [ ] Make `clients/<name>/` and copy this checklist into it
- [ ] Draft their 3 messages from `templates/text-messages.md`, fill in their details, and send them for approval

### Quo setup (after they invite you as Admin)
- [ ] Accept the invite. Log in.
- [ ] **Number:** start the port (Quo > Settings > Phone Numbers > Port a number) or get a new local
      Quo number in their area code (951 for most of Riverside County)
- [ ] **Carrier registration (US texting):** Quo > Settings > Trust. Enter the legal business name, EIN,
      address and website exactly as on tax records. Business name must match their caller ID name.
      Fee about $19.50 one time plus about $1.50 a month, paid by the client to the carrier registry
      (checked Dec 2026). **Do this on day one.** No texts go out to US numbers until it's approved.
- [ ] **Business hours:** Quo > Settings > Phone Numbers > [number] > Business hours.
      Set their real hours and the right time zone (Pacific). After-hours texts depend on this.
- [ ] **Auto-replies:** Quo > Settings > Phone Numbers > [number] > Auto-replies. Paste in the approved:
  - [ ] Missed call, during business hours
  - [ ] Missed call, after hours
  - [ ] Voicemail left (business hours and after hours)
- [ ] **Voicemail greeting:** record or set one that matches the texts
- [ ] **Team:** add anyone else who answers the phone (each person is a paid seat)
- [ ] **App:** make sure the owner gets notifications for calls and texts

### Waiting period
- [ ] Check registration status every 2 to 3 days (Settings > Trust: Pending / Approved / Rejected)
- [ ] If rejected: read the reason in Settings > Trust, fix it, resubmit ($15 fee)
- [ ] If porting: check port status. Tell the client the expected date.

### Go live
- [ ] Registration is **Approved**
- [ ] Port is **complete** (or forwarding is on)
- [ ] Run the **go-live test** below. Every line must pass.
- [ ] Tell the client it's live (only after every test passes)
- [ ] Ask the client to remove you as Admin if they're **not** on the care plan
- [ ] Founding client? Ask for the testimonial in 2 to 4 weeks (`templates/review-request.md`)
- [ ] Update `tracking/call-test.csv` Status to **Client** and `tracking/scorecard.csv`

---

## Go-live test

Use a test phone that is **not** saved as a contact in their Quo account, and that has
**not** gotten an auto-reply in the last 3 hours (Quo sends at most one auto-reply per
contact every 3 hours). Use a second test phone for repeat tests, or wait.

Write the time of each test. "Text arrives" means within 60 seconds.

| # | Test | What should happen | Pass | Fail |
|---|---|---|---|---|
| 1 | Registration check: Quo > Settings > Trust | Status says **Approved** | [ ] | [ ] |
| 2 | During business hours, call their number. Let it ring out. Don't leave a voicemail. | Business-hours missed-call text arrives on the test phone | [ ] | [ ] |
| 3 | Read that text | Correct business name, no typos, no emoji or long dashes, ends with "Reply STOP to opt out" | [ ] | [ ] |
| 4 | Reply to the text from the test phone: "Test reply, please ignore" | Reply shows in Quo and the owner's phone gets a notification | [ ] | [ ] |
| 5 | Owner replies from the Quo app | Test phone gets the reply from the business number | [ ] | [ ] |
| 6 | From a second test phone, call during business hours and leave a 5-second voicemail | Voicemail text arrives. Voicemail shows in Quo. | [ ] | [ ] |
| 7 | Call during business hours and have the owner **answer** | **No** text is sent | [ ] | [ ] |
| 8 | After hours (or temporarily set business hours to "closed" for the test), call and let it ring out | After-hours text arrives (not the business-hours one) | [ ] | [ ] |
| 9 | After test 8, **set business hours back** to their real hours | Hours are correct in Settings | [ ] | [ ] |
| 10 | Forwarding only: call their **old number** and let it ring out | Call forwards to Quo, text arrives on the **caller's** phone (not the owner's) | [ ] | [ ] |
| 11 | Port only: text the business number from the test phone | Text arrives in Quo (not on the old phone or carrier) | [ ] | [ ] |
| 12 | From a test phone, reply **STOP** | Confirmation text arrives. Then reply **START** to undo it. | [ ] | [ ] |
| 13 | Test with both an iPhone and an Android if you can | Both get the texts | [ ] | [ ] |

**All pass?** Tell the client it's live. **Any fail?** Fix it, rerun that test, and use
`templates/troubleshooting-texts-not-sending.md` if texts aren't arriving.

Tested by: Levi  Date: [Date]  Client present: [ ] Yes [ ] No
