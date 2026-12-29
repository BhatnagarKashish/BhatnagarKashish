<p><a href="https://github.com/BhatnagarKashish">← Back to profile</a></p>

# WhatsApp Payments

**Case Study** · Increasing first-30-day payment retention on WhatsApp Pay in India

> **In one line:** WhatsApp has the reach, but fewer than 1 in 4 WhatsApp Pay users are still paying after 30 days. This case study finds where they drop off and proposes an MVP to bring them back.

---

## At a glance

| | |
|---|---|
| **Product** | WhatsApp Pay (UPI payments inside WhatsApp), India |
| **Goal** | Increase first-30-day payment retention |
| **Type** | Group case study (Group 3) |
| **Methods** | Funnel benchmarking, user journey mapping, personas, RICE, MVP design, metrics |
| **North Star** | Successful repeat merchant transactions per active user per month |

## Problem

More than 500 million people in India are eligible for WhatsApp Pay, but only about 51 million actively use it, and under 25% are retained at 30 days. Leading UPI apps retain roughly 60%. We estimated the churn costs WhatsApp about **$21.6B in GMV a year**.

<details>
<summary>How we sized it</summary>

- 51M active users × 75% churn ≈ 38M users lost each month
- 38M users × 20 transactions a month ≈ 760M lost transactions
- 760M × ₹200 average value ≈ ₹152B (~$1.8B) a month, or ~$21.6B a year

The transaction count and average value are assumptions, so treat this as an order-of-magnitude estimate.

</details>

## Where users drop off

| Funnel stage | WhatsApp Pay | PhonePe | Google Pay | Paytm |
|---|---|---|---|---|
| Discovery | **41%** | ~60% | ~58% | ~56% |
| Bank linking | **77%** | ~90% | ~92% | ~88% |
| First payment attempt | **53%** | >75% | ~74% | ~69% |
| Repeat payment, day 7 | **22%** | ~40% | ~38% | ~33% |
| Repeat payment, day 30 | **23–24%** | 55–76% | 52–61% | 35–42% |
| Merchant QR presence | **12%** | 65–70% | 64–71% | 55–63% |

**The takeaway:** most users do link a bank account. They leave because payments are hard to find, there are few places to pay, and nothing gives them a reason to return.

## Who we designed for

| Persona | Needs | What gets in the way |
|---|---|---|
| **Priya, 31**, urban professional | Convenience, rewards, bill payments | Hidden payments option, security worries |
| **Ravi, 45**, semi-urban shop owner | Fast, reliable merchant payments | Unclear merchant onboarding, low QR presence |
| **Sunita, 38**, rural homemaker, new to UPI | Trust, local language, simple flows | Complex onboarding, few billers |

## What we prioritised

We scored 17 ideas with RICE. The top six:

| Rank | Solution | RICE score |
|---|---|---|
| 1 | WhatsApp Status updates that build awareness and trust | 243 |
| 2 | Banner nudging users towards WhatsApp Pay | 216 |
| 3 | Favourite merchants and scheduled payments | 175.5 |
| 4 | Cashback on the first transaction | 162 |
| 5 | Step-by-step guided onboarding | 151.9 |
| 6 | Persistent, upfront payment option | 134.4 |

We deferred gamified onboarding (4.7) because it took high effort for little impact.

## The MVP

1. **Onboarding:** a visible progress bar, security reassurance upfront, automatic bank suggestion and a welcome reward.
2. **Payment:** a home-screen banner, nudges for upcoming bills, suggested amounts and a clear success or failure message.
3. **Retention:** a rewards centre, a merchant catalogue, favourites and scheduled payments.

## How we would measure success

| Stage | Key metric | Guardrail |
|---|---|---|
| Onboarding | Bank linking success, setup time | Onboarding drop-off |
| First payment | Payment success rate | Abandonment before confirming |
| Repeat use | Day-30 retention, transactions per user | Cashback cost per transaction |
| Support | Issues resolved within 24 hours | Escalation rate, churn |

The guardrails are there so that adoption is not bought at the cost of trust or runaway cashback.

---

<sub>Academic case study based on public information and stated assumptions. Not affiliated with WhatsApp or Meta.</sub>
