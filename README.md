<div align="center">

# 🍗 FOODIE MANIAC

### A real shop. Real customers. One QR code. Zero middlemen.

**A live WhatsApp ordering system built for a small fast-food shop near
Saveetha Engineering College, Tamil Nadu — designed around how the shop
actually works, not how a tutorial thinks it should.**

[![Live Website](https://img.shields.io/badge/▶_Live_Website-foodie--maniac.web.app-d92b1f?style=for-the-badge)](https://foodie-maniac.web.app)
[![Firebase](https://img.shields.io/badge/Hosted_on-Firebase-ffb703?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![WhatsApp Orders](https://img.shields.io/badge/Orders_on-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/91XXXXXXXXXX)
[![Direct UPI](https://img.shields.io/badge/Payment-Direct_UPI-1a7f37?style=for-the-badge)](#-the-idea-no-middleman-anywhere)

**Open daily 11:30 AM – 11:30 PM** · Pickup · Nearby home delivery ·
College-gate delivery

</div>

---

## 📸 The shop behind the code

![Inside the shop](docs/screenshots/shop-interior.png)

> 🔒 Privacy note: the shop's phone/WhatsApp number is hidden in this
> repository. Customers see it only on the live website and printed poster.

---

## 💡 The idea: no middleman, anywhere

Most food-ordering projects copy Swiggy/Zomato: accounts, gateways,
commissions, dashboards. A small shop needs none of that — and cannot
afford most of it.

This system removes every middleman:

| Usually | Here |
|---|---|
| Payment gateway takes a cut + 1–2 day settlement | **Customer pays the shop directly by UPI** — exact total pre-filled, money lands instantly in the shop account |
| Owner must learn a new dashboard app | **Orders arrive on the owner's WhatsApp**, fully written out |
| New link/QR for every update | **One permanent link + one printed QR, forever** — updates ship behind it |
| Hosting bill every month | **₹0/month** on Firebase's free Spark plan |
| Guessing what customers want next | **“Coming back soon” voting** — customers vote, shop relaunches what wins |

## ✨ What makes it different

- 🚀 **Shipped, not simulated.** Live since December 2026, taking real
  orders through a printed QR poster at the shop counter.
- 💸 **Direct UPI Pay Now.** The exact cart total is generated into a
  `upi://pay` intent (plus QR/UPI ID fallback). Cash flow stays one tap.
  Cart + details survive the trip to the UPI app and back — a paid order
  can never be lost to a page reload.
- 📍 **Live location with the order.** Delivery customers share their live
  location in checkout; a Google Maps link and map preview travel with the
  WhatsApp order. The shop's own location is an embedded Google Map.
- 🔒 **Write-only database.** Firestore stores pageviews, orders, votes and
  reviews behind security rules that let the website *create* records but
  let nobody outside *read, edit or delete* them.
  See [`firestore.rules`](firestore.rules).
- 🗳️ **Demand discovery built in.** Grill, Shawarma, Quick Bites and Party
  Orders collect “Yes, I want this” votes before the shop invests in them.
- ⭐ **Reviews that can't be faked.** Ratings go to the shop on WhatsApp and
  are stored as *pending* — nothing auto-publishes.
- 📱 **Made for cheap phones and real users.** No framework, no login, no
  app install. Tap a photo to highlight it, double-tap to zoom. Features
  that confused real users (tracking codes, extra steps) were tested and
  deliberately removed — simplicity is a feature here.
- 🔄 **Always the latest version.** No-cache hosting headers + a version
  check mean a QR saved months ago still opens today's website.

## 🏗️ How it works

```mermaid
flowchart LR
    A[📷 Customer scans QR] --> B[🍔 Menu + cart]
    B --> C{Payment}
    C -->|UPI| D[💸 Pay Now — exact total<br/>directly to shop account]
    C -->|Cash| E[📝 Name · phone · address<br/>· live location]
    D --> E
    E --> F[💬 Order opens in WhatsApp<br/>ready to send]
    F --> G[👨‍🍳 Owner receives order<br/>prepares & delivers]
    B -.-> H[(🔥 Firestore<br/>visitors · orders · votes · reviews)]
```

## 🧰 Tech stack

| Layer | Choice | Why |
|---|---|---|
| Frontend | HTML · CSS · Vanilla JS | Fast on low-end phones, zero build step |
| Hosting | Firebase Hosting (Spark, free) | Permanent URL, instant deploys, ₹0/month |
| Database | Cloud Firestore (asia-south1) | Visitor counting + order/vote/review records |
| Security | Firestore write-only rules | Public can create, never read/edit/delete |
| Orders | WhatsApp deep links (`wa.me`) | Owner's existing phone is the dashboard |
| Payments | UPI intent links + QR | Direct to shop, no gateway, no commission |
| Location | Geolocation API + Google Maps | Live-location link inside every delivery order |
| SEO | Canonical, Open Graph, JSON-LD, sitemap | Findable by shop name on Google |

## 📂 What's in this repository

```
foodie-maniac-website/
├── public/
│   ├── index.html        # the complete website — menu, cart, checkout, photos
│   ├── version.json      # update check: saved QRs always load the latest build
│   ├── robots.txt
│   └── sitemap.xml
├── firebase.json         # hosting + Firestore configuration (no-cache headers)
├── firestore.rules       # write-only public security rules
├── docs/
│   └── screenshots/            # shop photos (number-bearing posters kept private)
└── README.md
```

## ▶️ Run it / deploy it

```bash
# preview locally — any static server works
npx serve public

# deploy (same permanent link, every time)
firebase deploy --only hosting,firestore:rules --project foodie-maniac
```

## 🧠 Engineering decisions worth noticing

1. **Payment honesty.** A plain UPI QR cannot auto-confirm payment, so the
   flow never pretends it can: orders are marked *UPI paid-claimed* with an
   auto-generated proof block, and the shop verifies the amount in
   Paytm/bank before cooking. No fake “payment successful” screens.
2. **Anti-cheat without friction.** Returning from the UPI app in under
   10 seconds does not unlock the paid-order button — but honest customers
   never see a form, a code, or a manual transaction-ID field.
3. **Data without exposure.** Every order/vote/review is recorded for
   weekly analysis (best sellers, repeat customers, visitor conversion),
   while public rules make that data unreadable from outside.
4. **Deletion as design.** Order tracking, delivery codes and status pages
   were built, user-tested with the owner, found confusing, and removed.
   The final flow is four steps a first-time customer cannot get wrong.

## 🗺️ Roadmap

- [ ] Admin dashboard with login + CSV data download for the owner
- [ ] Google Business Profile claim → website link on Google Maps
- [ ] Relaunch Grill / Shawarma / Party Orders based on vote results
- [ ] Weekly data report: visitors, best sellers, repeat customers

---

<div align="center">

**Built for a family shop, used by real customers.**
Scan the QR, order a biryani, and see the whole flow in under a minute. 🍗

[▶ Open the live website](https://foodie-maniac.web.app)

</div>
