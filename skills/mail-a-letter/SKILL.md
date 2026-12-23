---
name: mail-a-letter
description: Print and mail a real paper letter to a U.S. address by USPS. Use when someone asks Claude to mail or send a physical letter for them, has no printer, stamps or time for the post office, or wants to write to a person or company by postal mail. Not for email, fax, packages or addresses outside the U.S.
---

# Mail a letter

1. **Finish the letter.** Write it with the person, or use the text they give you. Keep their facts and their voice.
2. **Get both addresses.** You need the sender's name and U.S. address, and the recipient's. Ask for everything that's missing in one message. Never guess an address. For a company, use the one on the person's bill, contract or notice. If they don't have it, https://mailmanapi.com/to lists mailing addresses for many companies with the source of each; tell the person where the address came from and let them confirm it.
3. **Pick the service with them.**
   - First-Class: an ordinary letter.
   - Certified Mail with electronic return receipt (`certified_err`): they may need to prove it was delivered and who signed. See the `send-certified-mail` skill.
   - Priority Mail or Priority Mail Express: it has to get there sooner.
4. **Quote if they're still deciding.** `quote_mail` gives the total for a service and page count. When everything is settled, skip this: the draft shows the exact price too.
5. **Make the draft** with `send_mail`. It's free. Nothing is printed, mailed or charged yet.
6. **Hand over the approval link** with the total. The person opens it, reads the exact pages, and pays there by card. They have 30 minutes to cancel after paying.
7. **Keep the `mail_url`.** When they ask how the letter is doing, call `get_mail` with it.

For the same letter to several recipients, make one draft for each and give the person every approval link, or the single link that covers them all when the tool returns one.

## When papers go with the letter

`send_mail` takes text only. If a copy of an ID, a bill, a photo or a signed page has to go in the same envelope, don't make a draft without it. Use the `print-and-mail-a-pdf` skill instead.

## Be straight about time

- Paid by 7 PM Eastern, a letter usually reaches USPS the next business day. That isn't the delivery date.
- The envelopes carry no dated postmark. If a deadline counts from the postmark, or is a day or two away, a Post Office counter is the better choice. Say so.
