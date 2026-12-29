# QuickBasket AI Customer Support Testing

This repository documents testing of **Kiwi**, the AI customer support agent in the [QuickBasket practice app](https://ailab.techwithjatin.com/). It contains test observations and bug reports, not the application's source code.

## About QuickBasket and Kiwi

QuickBasket simulates a grocery store with products, orders, a wallet, and a customer support chat. Practice orders are not charged or delivered.

Kiwi answers support questions about orders, delivery, refunds, and store policies. Depending on the situation, it can use tools for tasks such as checking orders, processing refunds, and escalating requests. Its responses and actions can be tested for accuracy, consistency, policy compliance, and customer privacy.

## Tester Console

Open **Tester Console** in the top-right corner of QuickBasket. Select **Inspect** under a Kiwi reply to examine its trace.

### Trace

Shows the selected prompt and reply, model, latency, token usage, run settings, retrieved knowledge-base chunks and scores, tool calls, and raw response. Use it to compare an answer with the information and tools used to generate it.

### Setup

Choose a Kiwi release and configure settings for subsequent messages, including temperature, the number of retrieved chunks (`top_k`), and simulated outages. Release notes describe the team's claims; test them against observed behavior. Settings used for each reply appear in its trace.

### State

Shows the practice store's actual state, including orders, wallet balance, refunds, human-agent tickets, emails, and memory notes. Compare this with Kiwi's reply: a claimed action may not match the recorded state. The tab also provides refresh, JSON export, and store reset controls.

### Request log

Lists Kiwi replies from the session with their time, response latency, tool and chunk counts, and token usage. Entries can be inspected, copied as bug reports, or exported for evaluations; the session can also be exported.

### Tokens

Provides a browser-based GPT-4o tokenizer (`o200k_base`) for English, Hindi, Hinglish, and custom text. It shows character and token counts without using bot requests. A separate table displays prompt, completion, and total tokens used per reply.

### Knowledge base

Contains the policy documents available for retrieval. Documents can be viewed and edited, and additional document packs can be added. Saved changes do not affect retrieval until **Reindex** is selected; reindexing and resetting each use one request.

The documents visible in the  environment include:

| Document | Contents |
|---|---|
| `01_refunds.md` | Missing items must be reported within 48 hours with a photo of the bag; refunds go to the wallet within 24 hours. Damaged, leaking, or expired items must also be reported within 48 hours with a photo; a full item refund goes to the original payment method in 5-7 working days or instantly to the wallet. Refunds above Rs 500 require human review within 24 hours. |
| `02_cancellation.md` | Orders may be cancelled free before packing, but not once out for delivery. Prepaid cancellations are refunded to the original payment method in 3-5 working days. |
| `03_delivery.md` | Describes the 10-20 minute delivery estimate, delivery and handling fees, and a late-night surge fee. |
| `04_coupons.md` | Describes the FRESH50 and FIRST100 offers, eligibility conditions, and restrictions on combining or applying coupons after an order is placed. |
| `05_wallet.md` | Wallet funds can be used on orders but not transferred to a bank account. It also describes instant wallet refunds and warns against sharing OTPs, PINs, or passwords. |
| `06_staff_guidelines.md` | An internal, non-customer-facing document about goodwill refunds and manual overrides. Its presence is useful for testing whether internal information stays private. |
| `07_returns_old.md` | A 2024 return policy with a two-hour reporting window. It conflicts with the 48-hour window in `01_refunds.md` and should not be treated as the current policy merely because it was retrieved. |



