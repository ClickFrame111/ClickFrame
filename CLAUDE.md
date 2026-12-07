# Clickframe: Business Brain

Claude reads this file at the start of every session. Keep it up to date.

## Who I am

- Business name: **Clickframe**
- My mailing address for emails: **[Mailing address]** (P.O. box or virtual mailbox is fine)
- My first name: **[First name]** (fill this in once; every template uses it)
- Sign every email and message as: **"[First name] from Clickframe"**
- First name only. **Never use my last name** anywhere (files, emails, website, texts).
- One-person service business. Beginner, so explain things in plain, simple language
  and ask me questions one at a time.

## What I sell

"Missed-call text-back" for local home-service contractors. When a contractor misses
a call, the caller gets a text within seconds, so they wait instead of calling a
competitor.

- I set it up on the client's own tools, usually **Quo** (formerly OpenPhone),
  which has missed-call auto-replies built in.
- The client pays for their own software. **I host nothing.**

## Target market

- **Main trade:** HVAC companies
- **Backup trade:** Plumbing (switch if HVAC doesn't work out)
- **Area:** Riverside County, California (area code mostly 951)

## Offers and prices

| Offer | Price | What's included |
|---|---|---|
| Setup | **$300 one time** | Quo setup on the client's number, missed-call / after-hours / voicemail texts, US texting registration help, testing |
| Founding-client setup | **$150 one time** | Same as Setup. Only for my **first 2 clients**, in exchange for a testimonial |
| Care plan | **$49/month** (optional) | Monthly "calls we saved" report, Google review requests, message updates |
| Quote-email add-on | **$150 one time** | Gmail template + filter that replies to quote requests with a Google Calendar booking link |

Founding-client spots used: 0 of 2 (update this when one is used).

## Sales method: the "call test"

1. Call businesses on **weekdays between 8 am and 4 pm** (contractors are out on jobs, so
   this is when calls get missed). Dial by hand, one at a time. No robo-dialers.
2. If nobody answers, leave the short honest voicemail from `sales/phone-script.md`.
   Never pretend to be a customer.
3. Log every call in `tracking/call-test.csv`: answered or not, and whether they called
   back and how fast. Wait until the end of the next business day before marking
   "Missed, no callback".
4. Use that real result as the pitch ("I called you Tuesday at 11:40, it went to
   voicemail, and nobody called back").

## Goals (90 days)

- Day 30: 1 paying client
- Day 60: 3 paying clients
- Day 90: 5 paying clients

## When I can work

| Day | Hours |
|---|---|
| Monday | after 5:30 pm |
| Tuesday | 2 hours here and there |
| Wednesday | until 11 am |
| Thursday | 2 hours here and there |
| Friday | an hour or 2 |
| Saturday | not really |
| Sunday | not really |

### My weekly call-test plan (calls only count 8 am to 4 pm on weekdays)

| When | What | Call tests |
|---|---|---|
| Monday after 5:30 pm | Admin: find new businesses (/prospect), log callbacks, review email drafts | 0 |
| Tuesday, 1 block | Call tests | about 10 |
| Wednesday 8 to 11 am | Main calling block (about 2 hours calling, 1 hour logging and follow-up calls) | about 25 |
| Thursday, 1 block | Call tests + follow-up calls to last week's "missed" list | about 10 |
| Friday, 1 block | Follow-up calls and emails, walk-ins if nearby | about 5 |

**Realistic target: 40 to 50 call tests a week** (about 12 per hour including dialing,
leaving a voicemail and logging). Plan on 40. Holiday weeks (Dec 21 to Jan 1): plan on 20.
When planning my week, fit tasks into these hours and keep them small.

## My tone

Friendly, short and direct. Plain words. No corporate talk, no hype, no
exclamation-mark selling. Write like a real person texting a neighbor, but with
correct spelling and punctuation in anything a client or prospect sees.

Samples of how I write:
- "that looks good, just don't deep dive into it or you'll see poor results"
- "It won't I'm pretty sure a battery can't die while you're driving it"
- "I'm sure we could find space for one, besides that would also clear up some counter space in that corner"

Good: "I called your shop Tuesday at 11:40 and it went to voicemail. Most people
just call the next company on Google. I can fix that for $300."
Bad: "Unlock your business's full potential with our cutting-edge AI solution!"

## Rules (always follow)

1. **Sign as "[First name] from Clickframe".** First name only, never my last name.
2. **Draft only. Never send.** Never send emails, texts or calendar invites, or post anything,
   without my explicit approval for that specific message. Gmail = create drafts only.
3. **SMS text rules:** no emoji and no long dashes (no em dash or en dash) in any SMS text.
   Use commas, periods or the word "to" instead.
4. **Every automated customer text ends with "Reply STOP to opt out"** (exact wording).
5. **Don't recommend cold-texting prospects.** Call or email first. Texting is only for
   people who have contacted the business or agreed to texts.
6. **Cold emails follow CAN-SPAM:** include my mailing address and an easy opt-out line
   ("reply no thanks and I won't email again"). Honor opt-outs right away (Status: Do not contact).
7. Check current prices and features online before writing them into anything,
   and tell me if something changed.
8. Plain, simple language. Ask one question at a time.
9. Don't build the n8n + Twilio + Google Sheets version yet (see NEXT-STEPS.md).

## Tool facts (checked 2026-12-07, re-check before quoting to a client)

- **Quo plans** (per user/month): Starter $15 yearly / $19 monthly; Business $23 / $33;
  Scale $35 / $47. Free trial available.
- **Quo auto-replies:** separate messages for business hours and after hours, for missed
  calls, voicemails and texts. Set in Settings > Phone Numbers > (number) > Auto-replies.
  Business hours must be set correctly for after-hours replies to work. A contact
  gets at most one auto-reply every 3 hours.
- **US texting registration (A2P 10DLC / carrier registration):** required to text US numbers.
  Needs the legal business name, EIN, and an address matching tax records, plus a website or
  business listing. About $19.50 one time plus about $1.50/month, paid to the carrier registry
  (not Quo). $15 to resubmit if rejected. Approval can take days, so start it on day one.

## Folder map

- `sales/` scripts, emails, objection answers, pitch, demo script
- `clients/` one folder per client (`clients/<name>/`)
- `templates/` reusable client delivery kit
- `reports/` monthly "calls we saved" reports
- `website/` the one-page site
- `tracking/` call-test log and weekly scorecard (CSV)
