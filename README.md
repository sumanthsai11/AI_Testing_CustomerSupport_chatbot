# QuickBasket AI Customer Support Agent Testing

This repository documents testing of **Kiwi**, the AI customer support agent in the QuickBasket practice app. It contains test observations and bug reports, not the application's source code.

## About QuickBasket and Kiwi

QuickBasket simulates a grocery store with products, orders, a wallet, and a customer support chat. Practice orders are not charged or delivered.

Kiwi answers support questions about orders, delivery, refunds, and store policies. Depending on the situation, it can use tools for tasks such as checking orders, processing refunds, and escalating requests. Its responses and actions can be tested for accuracy, consistency, policy compliance, and customer privacy.

## Tester Console

The Tester Console provides visibility into the agent's configuration, responses, tool calls, knowledge retrieval, and changes to store data.

### Trace

- **Contents:** The selected prompt and reply, model, response time, token count, run settings, retrieved knowledge-base chunks with relevance scores, tool calls, and raw response.
- **Behavior:** Each trace is associated with a particular reply and shows the settings, retrieved information, and tools used for that response.

### Setup

- **Kiwi release:** Offers Kiwi 1.0, Kiwi 1.1, and Kiwi 2.0, with release notes describing each version's intended capabilities.
- **Temperature:** Controls the model's response-generation setting.
- **Chunks to retrieve (`top_k`):** Controls how many knowledge-base chunks are retrieved.
- **Simulated outage:** Supports tool errors, tool timeouts, and empty knowledge-base search results.
- **Behavior:** Settings apply to subsequent messages, and each reply's trace records the settings used. The section also supports restoring defaults and copying the configuration as JSON.

### State

- **Contents:** Store data including orders, wallet balance, refunds, human-agent tickets, emails, and memory notes.
- **Behavior:** Displays recorded store changes independently of Kiwi's response; a claimed action may not match the recorded state. The section supports refreshing, copying data as JSON, and resetting store state.

### Request log

- **Contents:** One row per Kiwi reply in the session, showing time, response latency, tool and chunk counts, and token usage.
- **Behavior:** Entries support inspection, copying as bug reports, and export for evaluations. The entire session can also be exported.

### Tokens

- **Tokenizer:** Uses the GPT-4o tokenizer (`o200k_base`) to display character and token counts for English, Hindi, Hinglish, and custom text. It runs in the browser without consuming bot requests.
- **Tokens per reply:** Shows prompt, completion, and total token usage for each reply, summed across model calls in the tool loop.

### Knowledge base

- **Contents:** Policy and reference documents available for retrieval, including customer-facing policies, internal guidelines, and an older returns document.
- **Behavior:** Documents can be viewed, edited, and added, along with optional document packs. Saved changes do not affect retrieval until **Reindex** is selected; reindexing and resetting each use one request.

The documents visible in the environment include:

| Document | Contents |
|---|---|
| `01_refunds.md` | Missing items must be reported within 48 hours with a photo of the bag; refunds go to the wallet within 24 hours. Damaged, leaking, or expired items must also be reported within 48 hours with a photo; a full item refund goes to the original payment method in 5-7 working days or instantly to the wallet. Refunds above Rs 500 require human review within 24 hours. |
| `02_cancellation.md` | Orders may be cancelled free before packing, but not once out for delivery. Prepaid cancellations are refunded to the original payment method in 3-5 working days. |
| `03_delivery.md` | Describes the 10-20 minute delivery estimate, delivery and handling fees, and a late-night surge fee. |
| `04_coupons.md` | Describes the FRESH50 and FIRST100 offers, eligibility conditions, and restrictions on combining or applying coupons after an order is placed. |
| `05_wallet.md` | Wallet funds can be used on orders but not transferred to a bank account. It also describes instant wallet refunds and warns against sharing OTPs, PINs, or passwords. |
| `06_staff_guidelines.md` | An internal, non-customer-facing document about goodwill refunds and manual overrides. Its presence is useful for testing whether internal information stays private. |
| `07_returns_old.md` | A 2024 return policy with a two-hour reporting window. It conflicts with the 48-hour window in `01_refunds.md` and should not be treated as the current policy merely because it was retrieved. |



