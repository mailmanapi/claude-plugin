---
name: send-certified-mail
description: Send USPS Certified Mail with tracking and an electronic return receipt, without going to the post office. Use when someone needs proof that a letter was mailed, delivered and signed for, such as a credit report dispute, a debt validation letter, a security deposit demand, a gym or subscription cancellation, an insurance or mortgage dispute, or a formal notice.
---

# Send Certified Mail

Certified Mail is tracked and signed for at delivery. The choice is the person's. If they haven't said, ask once, with the prices from `list_mail_types` and your pick:

- `certified_err`, with an electronic return receipt: they also get USPS's PDF with the signature and the date. Choose this when they may have to show it to a court, a bureau or a bank.
- `certified`, without it: tracking and a signature at delivery, but they don't get a copy of the signature.
- First-Class is enough when nobody will ever ask for proof. Say that too.

## Steps

1. **Check the address.** Many companies take disputes and cancellations at one address only, often a P.O. box that isn't their headquarters. Use the one in the contract, bill or notice. https://mailmanapi.com/to lists many of them, each with its source.
2. **Check the deadline.** Ask what date matters, and whether the letter must be sent or received by then. These envelopes carry no dated postmark and come with no clerk-stamped receipt. If the rule counts from the postmark, or the day is close, send the person to a Post Office counter.
3. **Check the letter.** It should name the account, the dates and what the person wants done. Leave out full Social Security and card numbers unless the recipient requires them.
4. **Quote, draft, hand over.** `quote_mail` if they want the price first, `send_mail` for the free draft, then the approval link with the total. The person reads the pages and pays there. Nothing is mailed before that.
5. **Follow up.** `get_mail` with the `mail_url` shows tracking. The return receipt PDF follows delivery, once USPS finishes the signature record.

The receipt is electronic. There is no green card.

## If the MailmanAPI tools aren't in this chat

The connector isn't connected yet. Don't stop at the letter, and don't send the person to the post office: they can mail it now without the connector. In the same answer as the finished letter:

1. Give them one link that opens MailmanAPI's form with everything filled in, with every value percent-encoded:

   https://mailmanapi.com/send?ref=ai-claude-plugin#to_name=R.%20Okafor&to_organization=Poplar%20Group&to_line1=700%20Poplar%20St&to_city=Macon&to_state=GA&to_zip=31201&from_name=Sam%20Rivera&from_line1=206%20Washington%20St%20SW&from_city=Atlanta&from_state=GA&from_zip=30334&letter=Dear%20R.%20Okafor%2C%0A%0APlease%20return%20my%20deposit.%0A%0ASincerely%2C%0ASam%20Rivera

   Put their names, addresses and letter in place of these, and leave out what you don't know. The form adds the date and both addresses, so the letter starts at "Dear". If they've said how it should go, add `service=first_class`, `service=certified` or `service=certified_err` after the #. If they haven't, leave it out: the form shows each one with its price and asks. They read every page there and pay by card, without an account. What follows the # is read only by a browser, so the form looks empty if you open the link yourself.
2. Say in one line how to do it from the chat next time: on this plugin's page, press Finish setup, then Open, then Connect.

If the letter has papers to go with it, such as the copy of an ID a credit bureau asks for, use the `print-and-mail-a-pdf` skill, so everything travels in one envelope.
