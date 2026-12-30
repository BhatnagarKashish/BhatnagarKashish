<p><a href="https://github.com/BhatnagarKashish">← Back to profile</a></p>

# Technical Product Learnings

**Learnings** · Engineering concepts behind better delivery decisions

> **In one line:** You don't need to write production code to work on a technical product, but you do need to know enough to ask the right question before a decision becomes expensive.

---

## Overview

These are the technical concepts that come up most often in product work, each paired with a question worth asking.

## Core concepts

| Concept | In plain words | Question to ask |
|---|---|---|
| **API** | A contract for how two systems talk | What happens to our users if this API is slow or down? |
| **Synchronous vs asynchronous** | Wait for the answer, or carry on and get told later | Does the user need this result right now? |
| **Webhook** | One system alerts another when something happens | What if the alert arrives late, or twice? |
| **Idempotency** | Repeating a request has the same effect as sending it once | Can a double tap charge the customer twice? |
| **Caching** | Keeping a copy close by for speed | How out of date can this information safely be? |
| **Latency** | How long the user waits | How slow is it for our slowest users, not only on average? |
| **Feature flag** | Switching a feature on or off without a new release | Can we roll this out gradually and turn it off quickly? |
| **Technical debt** | A shortcut today that costs time later | What will this slow down next quarter? |

## Concepts for AI products

| Concept | In plain words | Question to ask |
|---|---|---|
| **LLM** | A model that generates text from patterns it has learned | Is a confident wrong answer acceptable here? |
| **RAG** | Giving the model relevant documents before it answers | Are our source documents accurate and current? |
| **Evals** | Repeatable tests of the quality of AI output | How do we know this version is better than the last? |
| **Agent** | A model that can take steps and use tools | Which actions need a person to approve them? |

## A quick check before writing a PRD

1. What data does this need, and who owns it?
2. Which other systems does it depend on?
3. What does the user see when something fails?
4. How many people will use it at the busiest moment?
5. How will we know it is working after launch?
6. How do we undo it if it goes wrong?

## The main lesson

Most technical decisions are trade-offs between speed, cost, quality and risk. Engineering can explain the options, and the program and product side brings the customer and business context that makes one of them right.
