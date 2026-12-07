# What to do if texts stop sending

Work down this list in order. Most problems are found in steps 1 to 3.
(Quo menu names checked against Quo's help pages, Dec 2026.)

## First, a 2-minute test

Call the client's number from a phone that is **not** a saved contact and hasn't gotten
an auto-reply in the last 3 hours. Let it ring out.

- **Text arrives?** It's working. The customer may have opted out (see step 5) or already got
  an auto-reply in the last 3 hours (Quo sends at most one per contact every 3 hours).
- **No text?** Keep going.

---

## 1. Number not registered, or registration rejected

**Signs:** no texts go to any US number. Messages show "Failed" or "Undelivered".

**Check:** Quo > Settings > **Trust**. Status should say **Approved**.

| Status | What it means | What to do |
|---|---|---|
| Pending | Still being reviewed (5 to 7 business days, sometimes 30+) | Wait. No texts go out to US numbers until it's approved. Tell the client the expected date. |
| Rejected | Carriers said no | Read the reason in Settings > Trust (also emailed to the account owner). Fix it and resubmit ($15 fee). Common causes: name or address doesn't match IRS records, EIN less than 30 days old, website doesn't match the business, caller ID name doesn't match the business name. |
| Not listed | The number was never added to the registration | Add the number to the registration in Settings > Trust. |

If the reason makes no sense, contact Quo support and ask them to get the details from the carrier.

## 2. Registration or account lapsed

**Signs:** it worked before, then stopped for every customer.

**Check:**
- Quo > Settings > **Billing**. Is the Quo subscription active? A failed card can pause the account.
  Only the client (account owner) can update the card.
- Quo > Settings > **Trust**. Did the status change from Approved? Registration also has a small
  monthly fee (about $1.50). If billing lapsed, the registration can be deactivated.
- Did the client change their business name, address or EIN? The registration may need updating.

**Fix:** client updates payment. If the registration was deactivated, resubmit it in Settings > Trust.

## 3. Auto-reply settings changed

**Check:** Quo > Settings > Phone Numbers > [number]:
- **Auto-replies**: are they still turned on, with the right messages?
- **Business hours**: right hours, right time zone (Pacific)? If hours are wrong, the after-hours
  message can send during the day, or the other way around.
- Did someone change the call flow (for example, turned on Quo's AI phone agent, Sona, to answer
  all calls)? Answered calls don't trigger a missed-call text.

## 4. Quo or carrier outage

**Signs:** everything looks right in settings, but nothing sends. Or texts are very delayed.

**Check:**
- Quo's status page (search "Quo status") and Quo's announcements.
- Hover over the **Undelivered** label on a message (web or desktop app) to see the exact error.
- Messages that say **Sent** (not Delivered) are still waiting at the carrier.

**Fix:** nothing to do but wait and tell the client. Outages are outside your control
(and covered in the service agreement). Once it's back, rerun the 2-minute test.

## 5. Only one customer isn't getting texts

- **They replied STOP.** Quo blocks all future texts to them and shows "Failed". Only the customer
  can undo it by texting START or UNSTOP. Don't try to work around it.
- **They texted from a short code** (a 5 or 6 digit number). Quo can't text those.
- **Carrier spam filter.** Some carriers silently filter messages. Avoid links in the first
  message, all caps, and lots of punctuation.

## 6. After porting a number

**Signs:** texts in or out are missing in the first days after a port.

- Wait up to 48 hours for texting to settle after a port.
- If the old number was used with an iPhone, it may still be registered with iMessage. Have the
  client remove it from iMessage (Apple's "deregister iMessage" page), then test again.

## 7. Forwarding setups only

**Signs:** calls aren't reaching Quo at all, so no missed-call text.

- Call the old number and see if it forwards. Carriers sometimes reset forwarding after a
  phone update, a plan change or a SIM swap.
- Turn conditional forwarding back on with the carrier.

---

## Still stuck?

1. Contact Quo support from inside the app. Give them the client's number, the time of a failed
   test, and the error text.
2. Tell the client what's happening and when you'll update them. Short and honest:

   > Hi [Owner first name], heads up: your missed-call texts aren't sending right now.
   > It's [a Quo outage / a registration issue / a setting I'm fixing]. I'm on it and will
   > update you by [time]. Levi from Clickframe

3. Write what happened and the fix in `clients/<name>/notes.md`, so it's faster next time.
