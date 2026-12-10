# Tyndal Bake – Christmas Scratch & Win

A one-page scratch-card game for the Tyndal Bake Christmas stall. Every card wins.

## How it works at the stall

1. Staff tap **Next customer**. The customer enters **name**, **mobile number** and **bill amount**, and can tick the box to get offers on WhatsApp / SMS.
2. **Spend more, scratch more:** ₹299+ = 1 card, ₹599+ = 2 cards, ₹999+ = 3 cards. The customer scratches every card and keeps the **best** prize.
3. Each mobile number can play **once**.
4. The customer shows the code (e.g. `TB-7KQX`) at the counter. Staff find it under **Staff → Customers and codes** and tap **Redeem**.

## Staff panel (default PIN `1225`, change it first)

- Search by code, name or mobile and redeem codes
- **Send code on WhatsApp** to the customer
- **Download / Copy CSV** of all customers (name, mobile, consent, bill, cards, prize, code, time, redeemed)
- Prize names, odds (weight), stock limits
- Spend tiers, banner text, small print, PIN

## Prizes (defaults)

| Prize | Weight | Stock |
|---|---|---|
| 10% off | 30 | – |
| 15% off | 22 | – |
| 20% off | 15 | – |
| 25% off | 8 | – |
| 30% off | 4 | – |
| Buy 1 Get 1 | 12 | – |
| Free Gift (cookie pack) | 8 | 50 |
| Golden Ticket (free plum cake) | 1 | 3 |

A lower weight is rarer, and counts as the better prize when a customer has several cards.

## Important

- Data is stored **only in the browser of the device running it** (localStorage). Use **one phone/tablet** for the stall and **export the CSV every evening**.
- Message only customers who ticked the offers box (consent under India's DPDP Act).

## Hosting on GitHub Pages

Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
The game will be live at `https://murthyvinaykumar.github.io/tyndalscratchcard/`.

`index.html` is fully self-contained (logo embedded). `logo.png` is the transparent logo on its own.
