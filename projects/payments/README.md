<p><a href="https://github.com/BhatnagarKashish">← Back to profile</a></p>

# Payments

**Domain** · Payment flows and platforms

> **In one line:** A payment looks like one tap to the customer, but several parties have to agree within seconds. This page explains how it works and what a product manager should watch.

---

## Overview

Payments sit at the point where intent becomes revenue. A confusing step or an unexplained failure loses a customer who had already decided to buy, so small improvements here can matter more than new features elsewhere.

## Who is involved

| Player | Role |
|---|---|
| **Customer** | Starts and approves the payment |
| **Merchant** | Sells the product and receives the money |
| **Payment gateway** | Securely passes payment details from the checkout |
| **Acquirer** | The merchant's bank or processor |
| **Network** | Connects the banks, such as Visa, Mastercard or RuPay for cards, and NPCI for UPI |
| **Issuer** | The customer's bank, which approves or declines |

## How a card payment flows

~~~mermaid
flowchart LR
    A[Customer pays] --> B[Gateway]
    B --> C[Acquirer]
    C --> D[Card network]
    D --> E[Issuer]
    E -->|Approve or decline| A
~~~

1. **Authentication:** is this really the customer? For example, an OTP.
2. **Authorisation:** the issuer checks funds and risk, then approves or declines.
3. **Capture:** the merchant confirms the amount to collect.
4. **Settlement:** the money moves between banks, usually later than the approval.

**UPI works differently.** The customer approves with a UPI PIN and money moves directly between bank accounts through NPCI, with no card network involved.

## What good looks like

- **Clear status:** success, failure and pending each need their own message. "Pending" is where trust is most easily lost.
- **Safe retries:** a repeated request must never charge the customer twice.
- **Useful failure messages:** say what went wrong and what to do next.
- **The right default:** show the method the customer is most likely to complete.
- **Refunds as a journey:** tell people when the money will arrive, not only that it was sent.

## Metrics that matter

| Metric | What it tells you |
|---|---|
| Payment success rate | Overall health of the flow |
| Drop-off by step | Where the experience loses people |
| Failures by reason | Whether to fix the design, the bank route or the risk rules |
| Fraud and chargeback rate | The cost of approving too easily |
| Refund turnaround time | Trust after the purchase |

**The core trade-off:** stricter checks reduce fraud but also block genuine customers. Success rate and fraud rate should always be read together.

## See it applied

[WhatsApp Payments case study](../whatsapp-payments) · finding where users drop off and designing an MVP to improve 30-day retention.
