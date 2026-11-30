# Launch messages (text + email to the client)

Approved by Jared, Nov 29, 2026. Sent from Luis (sender "Luis Vargas | Complete360", reply@mail.complete360.cloud), replies go to Luis.

**When they send**
- 9 recurring products: inside each [CS.CODE] review workflow, on the new-order branch (Onboarding Required = Yes), right after the build-complete tag is removed and before the review cards are created. The tag is added by [CS.01] when the Tech / Content / Build project card is set to Completed. Renewals get no launch message.
- LSAS and GBPS (one-time): [CS.LAUNCH.01] One-Time Setup Launch Message (`5e747102-e584-4e3e-acba-8f95d9b1d0d1`), triggered when the "LSAS Tech |" or "GBPS Tech |" project card is set to Completed.
- WEB: no automated message; Luis sends the live URL from his CSR card. WEBD: none.

**Shared pieces**
- Text: `Hi {{contact.first_name}}, it's Luis with Complete360. Good news: <line>!` then a blank line, then `I just emailed you what to expect next. Any questions, reply here or call me at (520) 556-7400.`
- Email: greeting, "Good news" paragraph, **What happens next**, **What helps us most** (or the soft offer for LSAS/GBPS), then "Any questions, just reply to this email or call or text me at (520) 556-7400.", signature (Luis Vargas / Complete360 / phone) and the address footer.

| Product | Text line | Email subject |
|---|---|---|
| GBPM | your Google Business Profile is optimized and live | {{contact.first_name}}, your Google profile is live |
| PLAT | your Google Platinum package is live | {{contact.first_name}}, your Google Platinum package is live |
| LSAM | your Google Local Services Ads are live | {{contact.first_name}}, your Local Services Ads are live |
| LSB | your business listings are live across the directory network | {{contact.first_name}}, your business listings are live |
| GADS | your Google Ads campaign is live | {{contact.first_name}}, your Google Ads are live |
| MADS | your Facebook and Instagram ads are live | {{contact.first_name}}, your Facebook and Instagram ads are live |
| SOCG | posting is live on your Google Business Profile | {{contact.first_name}}, your Google posts are live |
| SOCM | posting is live on your Facebook and Instagram | {{contact.first_name}}, your social posting is live |
| REV | your review requests are live | {{contact.first_name}}, your review system is live |
| LSAS | your Local Services Ads setup is complete | {{contact.first_name}}, your Local Services Ads setup is done |
| GBPS | your Google Business Profile setup is complete | {{contact.first_name}}, your Google profile is set up |

Full email bodies live in the workflows (step names `SMS | Launch | CODE Live` and `Email | Launch | CODE Live`; LSAS/GBPS use `… Complete`).

**Related changes**
- Luis's first review on each CSR onboarding review card is now "LAUNCH FOLLOW-UP" (confirm they got the message, answer questions, practical checks).
- [CS.01] "project complete" email to Luis now says the launch text and email went out automatically.
- [ORD.01] onboarding Tech / Content / Build cards (plus LSAS and GBPS Tech) say completing the card sends the launch message.
