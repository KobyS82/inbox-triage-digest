# Inbox triage + daily digest

An AI model reads each email, labels it lead, billing, support, newsletter or spam, and writes one digest per day:
what needs you today, what needs a reply, and what is just for your information.

All people, companies and emails in this repo are fake.

## Demo video

[Watch the demo (about 55 seconds)](video/demo.mp4)

<details><summary>Transcript (the video has captions and no sound)</summary>

- 0:00 Inbox triage: Claude labels each email and writes a daily digest
- 0:04 The prompt: five labels, needs a reply, urgent. Email text is treated as data
- 0:11 One run on 40 fake emails
- 0:14 Claude reads all 40 emails (sped up)
- 0:19 Three digests, one per day, are built and sent
- 0:26 Dec 14: urgent items first, including a real quote request written in all caps
- 0:32 Dec 15: an upset customer, a flooded break room and a quote deadline
- 0:39 Dec 16: a customer about to go to a competitor is flagged
- 0:46 Test run: 39 of 40 labels matched my answer key, after one prompt change tested on the same emails

</details>

## The problem
A small business owner's inbox mixes paying customers with bills, newsletters and scams. A new lead or an angry
customer can sit under the noise until it's too late. One short summary a day puts the urgent things first.

## How it works
```mermaid
flowchart LR
  A[Run by hand] --> B[Load 40 test emails] --> C[Claude labels each one] --> D[Check the answer] --> E[Build one digest per day] --> F[Email it]
```

1. A code step loads the 40 test emails.
2. Claude (`claude-haiku-5-5`) returns a label, "needs a reply", "urgent" and a one-sentence summary for each. The email
   is treated as data, so an email that tries to give the AI orders is marked spam.
3. A code step checks the answer. If it can't be read, the email is labeled `error` and marked "needs a reply", so it
   isn't lost.
4. A code step groups the emails by day, merges same-day replies from one sender on one subject, leaves spam and
   newsletters out of the list (they are still counted) and puts urgent items at the top.
5. Each digest is sent by email (SMTP).

## Example digest
Real output from the test run, for the third day.

```text
Subject: Inbox digest 2026-12-16: 12 emails

NEEDS YOU TODAY
- [support] Gloria Angrywell: Gloria Angrywell says two visits were missed and expects a credit on this month's bill, following up on her unanswered message from Dec 15, 2026.
- [billing] Vera Fictitious: Vera Fictitious of Restaurante Ficticio asks for a resend of the November payment receipt, needed by Friday, 2026-12-18.
- [lead] Tom Testerly: Tom Testerly of Testerly Dental is waiting for a reply about starting Monday at $1,150/month and will go with another company if he hasn't heard back by Friday, December 18.

NEEDS A REPLY
- [lead] Ann Onymous: Ann Onymous of Anonymous Bakery asks for a quote for 3 nights a week cleaning of about 1,400 sq ft starting Feb 1, with no rush, by the next couple of weeks.
- [lead] Eddie Example: Rita Madeup, forwarded by Eddie Example, needs 5-night-a-week cleaning for a 2,500 sq ft yoga studio opening January 10, with a budget of about $900/month; she asks to be called at 512-555-0146.
- [lead] Lena Lookalike: Lena Lookalike asks whether the company cleans carpets for a small office of about 800 sq ft.

FYI, NO REPLY NEEDED
- [billing] Fuel Card Services: Fuel Card Services sent the November statement for card ending 7720: 14 purchases totaling $638.45, to be drafted from the account on Dec 20.
- [billing] Example Bank Alerts: Example Bank alert: a $4,000.00 ACH deposit from MOCKUP PROPERTY MGMT posted to account ending 2209 on Dec 16, 2026.
- [billing] Pretend Paper Co Billing: Pretend Paper Co Billing corrected invoice #PP-20418 for December supplies to $398.30, due January 9, 2027, after double-charging one case of trash liners.

COUNTS
lead: 4, billing: 4, support: 1, newsletter: 2, spam: 1, error: 0
```

## Results on test data
40 fake emails over 3 days, including a lead that looks like spam, a fake invoice, an angry customer thread, a
forwarded referral, a Spanish email and one that tries to give the AI orders.

| Measure | First run | After one prompt change |
|---|---|---|
| Labels matching my answer key | 38 of 40 | 39 of 40 |
| "Needs a reply" matching | 40 of 40 | 40 of 40 |
| Urgent emails caught | 6 of 7 | 7 of 7 |
| Extra emails flagged urgent | 2 | 2 |

In the final run all 10 leads were labeled lead and all 8 spam emails were labeled spam. The daily label counts were
right on 2 of 3 days.

**What it got wrong:**
- A customer asking to have a receipt resent was labeled billing. My key says support.
- In the run shown in the video, one summary added the wrong year to a due date ("January 9, 2026"); the email only
  said "Jan 9".
- Two emails were flagged urgent that my key says are not: that receipt request (needed by Friday) and a customer who
  was happy again but expected a bill credit.

**What I changed:** the first run missed a real quote request marked urgent by the sender, in all capitals. I rewrote
the rule for "urgent" and ran it again **on the same 40 emails**. The second column is therefore not a test on unseen
mail, and new mail would likely score lower.

## Run it yourself
1. Self-hosted n8n (built on v3.6.4).
2. Import `workflows/inbox-triage-digest.json`.
3. Add your own Anthropic and SMTP credentials and pick them in the two nodes that need them. No keys are included.
4. In "Send digest", replace `you@example.com` with your address.
5. Run the workflow, then compare the results with `answer-key.md`.

The test emails are built into the "Load test emails" step. `test-emails.csv` is the same set in a readable form, with
the expected label.

## Changing it
- What the labels and "urgent" mean: the prompt in "Claude labels it".
- What the digest says and in what order: the code in "Build digest".
- Who gets it: the "To" field in "Send digest".

## Limits
- It is not connected to a live mailbox. It runs by hand on test emails and does not add labels in Gmail. Using it for
  real would mean swapping the first two steps for an email trigger and adding a daily schedule.
- One label per email, and attachments are not read.
- Summaries are in English.
- AI answers vary a little from run to run.
