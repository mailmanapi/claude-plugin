---
name: send-certified-mail
description: Send USPS Certified Mail with tracking and an electronic return receipt, without going to the post office. Use when someone needs proof that a letter was delivered and who signed for it, such as a credit report dispute, a debt validation letter, a security deposit demand, a gym or subscription cancellation, an insurance or mortgage dispute, or a formal notice.
---

# Send Certified Mail

Certified Mail is tracked and signed for at delivery. Choose with the person:

- `certified_err`, with an electronic return receipt: they also get USPS's record of who signed and when, as a PDF. Choose this when they may have to show it to a court, a bureau or a bank.
- `certified`, without it: tracking and a signature at delivery, but they don't get a copy of the signature.
- First-Class is enough when nobody will ever ask for proof. Say that too.

## Steps

1. **Check the address.** Many companies take disputes and cancellations at one address only, often a P.O. box that isn't their headquarters. Use the one in the contract, bill or notice. https://mailmanapi.com/to lists many of them, each with its source.
2. **Check the deadline.** Ask what date matters, and whether the letter must be sent or received by then. These envelopes carry no dated postmark and come with no clerk-stamped receipt. If the rule counts from the postmark, or the day is close, send the person to a Post Office counter.
3. **Check the letter.** It should name the account, the dates and what the person wants done. Leave out full Social Security and card numbers unless the recipient requires them.
4. **Quote, draft, hand over.** `quote_mail` if they want the price first, `send_mail` for the free draft, then the approval link with the total. The person reads the pages and pays there. Nothing is mailed before that.
5. **Follow up.** `get_mail` with the `mail_url` shows tracking. The return receipt PDF follows delivery, once USPS finishes the signature record.

The receipt is electronic. There is no green card.

If the letter has papers to go with it, such as the copy of an ID a credit bureau asks for, use the `print-and-mail-a-pdf` skill, so everything travels in one envelope.
