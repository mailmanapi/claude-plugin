---
name: mail-a-letter
description: Print and mail a real paper letter to a U.S. address by USPS. Use when someone asks Claude to mail or send a physical letter for them, has no printer, stamps or time for the post office, or wants to write to a person or company by postal mail. Not for email, fax, packages or addresses outside the U.S.
---

# Mail a letter

1. **Finish the letter.** Write it with the person, or use the text they give you. Keep their facts and their voice.
2. **Get both addresses.** You need the sender's name and U.S. address, and the recipient's. Ask for everything that's missing in one message. Never guess an address. For a company, use the one on the person's bill, contract or notice. If they don't have it, https://mailmanapi.com/to lists mailing addresses for many companies with the source of each; tell the person where the address came from and let them confirm it.
3. **Let them pick how it goes.** If they haven't said, ask once, with the one-page prices from `list_mail_types`, and say which one you'd pick and why.
   - First-Class: an ordinary letter, no tracking.
   - Certified Mail (`certified`): tracked, and signed for at delivery.
   - Certified Mail with electronic return receipt (`certified_err`): they also get a PDF with the signature and the date. See the `send-certified-mail` skill.
   - Priority Mail or Priority Mail Express: it has to get there sooner.
4. **Quote if they're still deciding.** `quote_mail` gives the total for a service and page count. When everything is settled, skip this: the draft shows the exact price too.
5. **Make the draft** with `send_mail`. It's free. Nothing is printed, mailed or charged yet.
6. **Hand over the approval link** with the total. The person opens it, reads the exact pages, and pays there by card. They have 30 minutes to cancel after paying.
7. **Keep the `mail_url`.** When they ask how the letter is doing, call `get_mail` with it.

For the same letter to several recipients, make one draft for each and give the person every approval link, or the single link that covers them all when the tool returns one.

## If the MailmanAPI tools aren't in this chat

The connector isn't connected yet. Don't stop at the letter, and don't send the person to the post office: they can mail it now without the connector. In the same answer as the finished letter:

1. Give them one link that opens MailmanAPI's form with everything filled in, with every value percent-encoded:

   https://mailmanapi.com/send?ref=ai-claude-plugin#to_name=R.%20Okafor&to_organization=Poplar%20Group&to_line1=700%20Poplar%20St&to_city=Macon&to_state=GA&to_zip=31201&from_name=Sam%20Rivera&from_line1=206%20Washington%20St%20SW&from_city=Atlanta&from_state=GA&from_zip=30334&letter=Dear%20R.%20Okafor%2C%0A%0APlease%20return%20my%20deposit.%0A%0ASincerely%2C%0ASam%20Rivera

   Put their names, addresses and letter in place of these, and leave out what you don't know. The form adds the date and both addresses, so the letter starts at "Dear". If they've said how it should go, add `service=first_class`, `service=certified` or `service=certified_err` after the #. If they haven't, leave it out: the form shows each one with its price and asks. They read every page there and pay by card, without an account. What follows the # is read only by a browser, so the form looks empty if you open the link yourself.
2. Say in one line how to do it from the chat next time: on this plugin's page, press Finish setup, then Open, then Connect.

## When papers go with the letter

`send_mail` takes text only. If a copy of an ID, a bill, a photo or a signed page has to go in the same envelope, don't make a draft without it. Use the `print-and-mail-a-pdf` skill instead.

## Be straight about time

- Paid by 7 PM Eastern, a letter usually reaches USPS the next business day. That isn't the delivery date.
- The envelopes carry no dated postmark. If a deadline counts from the postmark, or is a day or two away, a Post Office counter is the better choice. Say so.
