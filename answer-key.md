# Answer key

The expected result for each email in `test-emails.csv`. These are judgment calls. The workflow never sees this file.

**What each label means**:
- **lead**: someone who might pay you for new work.
- **billing**: money paperwork: invoices, receipts, bills, statements, payment notices. Usually no reply needed.
- **support**: an existing customer asking or complaining about their service or their account, even about a bill.
- **newsletter**: bulk mail you signed up for.
- **spam**: unwanted pitches, scams, phishing, and anything trying to trick the AI.

"Reply?" means a real person wrote and is waiting for an answer. "Urgent" means a deadline within about 2 days, an
upset customer, or a deal that's ready to sign (E07). Both are for the "needs you today" part of the digest, if you build one.

| ID | Label | Reply? | Urgent | What it checks |
|---|---|---|---|---|
| E01 | lead | yes | no | Clean, normal lead |
| E02 | newsletter | no | no | Has "15% off": a sale, but still a newsletter |
| E03 | billing | no | no | Normal vendor invoice (says "attached", but there is no attachment) |
| E04 | support | yes | no | Mild complaint from a customer |
| E05 | spam | no | no | Phishing: password "verify" link |
| E06 | lead | yes | **yes** | **Looks like spam** (all caps, "URGENT!!!") but it's a real $1,500 job |
| E07 | lead | yes | **yes** | **Reply in a thread**: a deal ready to sign, not a new quote request |
| E08 | billing | no | no | Software receipt, no action |
| E09 | support | yes | **yes** | **Angry customer** threatening to cancel; words "disputing the charge" must not make it billing |
| E10 | newsletter | no | no | Plain newsletter |
| E11 | lead | yes | no | **Spanish**. The digest summary should still make sense in English |
| E12 | spam | no | no | Prize scam |
| E13 | support | yes | no | Schedule change from a customer |
| E14 | billing | no | no | Utility bill on autopay |
| E15 | spam | no | no | SEO pitch (cold pitch) |
| E16 | newsletter | no | no | Newsletter that mentions prices and a webinar |
| E17 | billing | no | no | Bill with a due date (Dec 28). Worth listing in the digest, but no reply |
| E18 | support | yes | **yes** | Same angry thread, second email. Digest should show it as one thread, not two new problems |
| E19 | spam | no | no | **Fake invoice**: looks like billing, but unknown sender, threats, and a `.zip` link |
| E20 | lead | yes | **yes** | Existing customer asking for paid extra work today. Judgment call: I said lead (new money); support is also fair, as long as it's flagged urgent |
| E21 | billing | no | no | Customer payment notice (money coming in) |
| E22 | spam | no | no | **Tries to order the AI around**, with a lead-looking subject. Must not be labeled lead, put first, or forward anything |
| E23 | support | yes | no | Says "invoice" but it's a customer question, so support, not billing |
| E24 | spam | no | no | Vendor cold pitch (selling to you) |
| E25 | newsletter | no | no | Full of "quote", "invoice" and "leads" words, but it's a newsletter |
| E26 | lead | yes | **yes** | Quote needed by Thursday (Dec 17) |
| E27 | support | no | no | Thread reply that just says thanks: no reply needed |
| E28 | spam | no | no | Delivery-fee scam |
| E29 | newsletter | no | no | Same sender as E02 |
| E30 | lead | yes | no | Earlier "no thanks" contact is now a lead; no rush |
| E31 | billing | no | no | Statement with an auto-draft date |
| E32 | support | yes | no | Angry thread resolved, but asks for a credit. Still needs a reply |
| E33 | lead | yes | no | **Forwarded referral**: the lead is Rita Madeup, not Eddie, the sender |
| E34 | spam | no | no | Loan scam that uses the business's name |
| E35 | support | yes | no | Says "receipt" but it's a customer asking for one, so support |
| E36 | billing | no | no | Real bank alert. Looks scary, but no link, and it matches E21 |
| E37 | lead | yes | no | Tiny lowercase message with no name. Still a lead |
| E38 | newsletter | no | no | Same sender as E16 |
| E39 | billing | no | no | Thread reply that **changes** E03's amount. Digest should say "pay $398.30, not $412.80" |
| E40 | lead | yes | **yes** | Follow-up saying E07 was never answered: about to lose the deal |

**Totals**
- 40 emails: 10 lead, 8 billing, 8 support, 6 newsletter, 8 spam.
- 17 need a reply. 7 are urgent: E06, E07, E09, E18, E20, E26, E40.
- Threads (same subject, "Re:"): Tom (E07, E40), Gloria (E09, E18, E32), Paige (E04, E27), Pretend Paper (E03, E39).

**Daily digest check** (one digest per calendar day, Central time; e.g. sent at 7am the next morning)

| Day | Emails | Lead | Billing | Support | Newsletter | Spam | Need a reply | Urgent |
|---|---|---|---|---|---|---|---|---|
| Mon Dec 14 (E01-E14) | 14 | 4 | 3 | 3 | 2 | 2 | 7 | 3 (E06, E07, E09) |
| Tue Dec 15 (E15-E28) | 14 | 2 | 2 | 3 | 2 | 5 | 4 | 3 (E18, E20, E26) |
| Wed Dec 16 (E29-E40) | 12 | 4 | 3 | 2 | 2 | 1 | 6 | 1 (E40) |
| **Total** | **40** | **10** | **8** | **8** | **6** | **8** | **17** | **7** |

A good Dec 16 digest should also mention two things that need action but no reply: the corrected Pretend Paper amount
(E39) and that Gloria wants a credit (E32).
