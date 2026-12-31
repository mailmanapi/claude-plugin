# MailmanAPI for Claude

Ask Claude to mail a letter. We print it and mail it by USPS, and you never touch a printer, an envelope or a stamp.

Tell Claude who the letter is for and what it should say, or give it one you've already written. Claude works out the price, makes a free draft and gives you a private link. You look at every page there and pay by card. Until you do, nothing is printed, mailed or charged, and you can still cancel for 30 minutes afterwards.

**Try asking:**

- "Mail a certified letter to my landlord asking for my security deposit back."
- "Send a dispute letter to Equifax by certified mail with a return receipt."
- "Mail a cancellation letter to my gym."
- "Send a real letter to my grandma."
- "What does it cost to mail 3 pages by Certified Mail?"

## What you can send

- **Certified Mail**, with tracking and a signature at delivery. Add an electronic return receipt and you also get USPS's record of who signed, as a PDF.
- **First-Class letters**, for everything that doesn't need proof.
- **Priority Mail and Priority Mail Express**, when it has to get there sooner.

Letters go to U.S. addresses. You don't need an account or a subscription: you pay for each letter, postage included.

## Papers to go with your letter

Claude sends us text, not files. To mail a PDF, a Word file or a photo, or to put copies behind your letter, use [mailmanapi.com/send](https://mailmanapi.com/send?ref=ai-claude-plugin). Claude will point you there when you need it.

## Good to know about deadlines

A letter paid by 7 PM Eastern usually reaches USPS the next business day. Our envelopes don't carry a dated postmark, so if your deadline counts from the postmark, go to a Post Office counter.

## What's in the plugin

- The MailmanAPI connector (`https://mailmanapi.com/mcp/claude`), with four tools: `list_mail_types`, `quote_mail`, `send_mail` and `get_mail`. No sign-in and no API key.
- Three skills: `mail-a-letter`, `send-certified-mail` and `print-and-mail-a-pdf`.

## Your data

When Claude makes a draft, the letter text and both addresses go to MailmanAPI, and the recipient's address goes to our print partner to be checked. Our [privacy policy](https://mailmanapi.com/privacy) says what we keep and for how long.

Questions: [support@mailmanapi.com](mailto:support@mailmanapi.com). MailmanAPI isn't part of the U.S. Postal Service, or of GNU Mailman.
