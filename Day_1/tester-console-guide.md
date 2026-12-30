# QuickBasket Tester Console Guide

![QuickBasket customer support chat and Tester Console](tester-console-images/quickbasket-overview.png)

QuickBasket's Tester Console helps examine how Kiwi, the customer support agent, responds to messages and interacts with store data. The screenshots show an example testing session; some personal details and tool payloads are hidden.

## Trace

**Use:** Understand what happened when Kiwi produced a particular reply and investigate unexpected answers.

- Shows the customer message, Kiwi's reply, model, time, response latency, token usage, and run settings.
- Lists retrieved knowledge-base chunks and their relevance scores.
- Shows tool calls, their arguments and results, and the raw response.
- A retrieved chunk shows information that was available to the model; it does not prove that the chunk influenced the answer.

![Trace response details and retrieved chunks](tester-console-images/trace-1.png)

![Trace tool-call details with payloads hidden](tester-console-images/trace-2.png)

## Setup

**Use:** Configure the agent and test its behavior under different conditions.

- **Kiwi release:** Selects an agent version and displays its release notes.
- **Temperature:** Controls the model's response-generation setting.
- **Chunks to retrieve (`top_k`):** Sets the number of knowledge-base chunks retrieved.
- **Simulated outage:** Tests behavior during tool errors, tool timeouts, or empty knowledge-base search results.
- Settings apply to subsequent messages and are recorded in each reply's trace. The configuration can be restored to defaults or copied as JSON.

![Setup release selection and run settings](tester-console-images/setup-1.png)

## State

**Use:** Verify recorded store data and actions independently of what Kiwi claims in its reply.

- Shows wallet balance, orders, refunds, human-agent tickets, customer emails, and Kiwi 2.0 memory notes.
- A claimed action, such as a refund, may not match the recorded state.
- **Refresh** updates the view, **Copy as JSON** copies the state, and **Reset store state** restores it.
- Addresses and ticket summaries are hidden in the screenshots for privacy.

![State summary, orders, and refunds](tester-console-images/state-1.png)

![State human-agent tickets and customer emails](tester-console-images/state-2.png)

![State customer emails and memory notes](tester-console-images/state-3.png)

## Request log

**Use:** Review and export the Kiwi replies recorded during the session.

- Each reply has an entry showing the message, time, response latency, tool-call count, retrieved-chunk count, and total tokens.
- **Inspect** opens the entry's trace. **Copy as bug report** and **Export for evals** prepare an individual entry; **Export session** exports the session.

![Request log entry and available actions](tester-console-images/request-log-1.png)

## Tokens

**Use:** Explore how text is split into tokens and review token usage for each reply.

- The browser-based GPT-4o tokenizer (`o200k_base`) accepts custom text and provides English, Hindi, and Hinglish examples.
- Displays token count, character count, characters per token, colored token segments, and optional token IDs.
- **Tokens per reply** shows prompt, completion, and total tokens summed across model calls in the tool loop. The tokenizer itself uses no bot requests.

![Tokenizer input, counts, and token segments](tester-console-images/tokens-1.png)

![Prompt and completion token usage per reply](tester-console-images/tokens-2.png)

## Knowledge base

**Use:** View and manage the documents Kiwi can retrieve when answering questions.

- Contains policies on refunds, cancellations, delivery, coupons, wallet, payments, membership, fresh items, seasonal offers, large orders, age-restricted products, and Hindi-language guidance. It also includes internal guidelines and an older returns document.
- Documents can be viewed, edited, and added; optional document packs add more documents.
- Saving a document does not update retrieval until **Reindex** is selected. Reindex and **Reset to original** each use one request.
- Policy conditions and dates matter: a retrieved document is not necessarily applicable to every customer situation.

![Knowledge-base document list and refund policy](tester-console-images/knowledge-base-1.png)

![Knowledge-base editing actions and document packs](tester-console-images/knowledge-base-2.png)
