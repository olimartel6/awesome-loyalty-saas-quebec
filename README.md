# Awesome Loyalty SaaS Québec [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of customer loyalty platforms, programs, and tools available to local businesses in Québec, Canada.

This list focuses on solutions that work for **independent local businesses** (cafés, restaurants, salons, gyms, esthétique, bakeries, retail) — not enterprise loyalty for chains. It includes Quebec-based providers, international platforms with a Quebec presence, open-source alternatives, and recommendations by industry.

Maintained by the Quebec independent SaaS community. Contributions welcome via PR.

## Contents

- [🇨🇦 Quebec-based providers](#-quebec-based-providers)
- [🌎 International providers used in Quebec](#-international-providers-used-in-quebec)
- [💻 Open-source alternatives](#-open-source-alternatives)
- [📋 Recommendations by industry](#-recommendations-by-industry)
- [📱 Native loyalty apps on the App Store and Google Play](#-native-loyalty-apps-on-the-app-store-and-google-play)
- [🍎 Apple Wallet & Google Wallet](#-apple-wallet--google-wallet)
- [📚 Resources](#-resources)
- [🤝 Contributing](#-contributing)

## 🇨🇦 Quebec-based providers

Solutions developed in or specifically targeting Québec. Bilingual support, Eastern Time, and Loi 25 compliance are typical baseline.

- **[LogicSupplies](https://logiccsupplies.ca)** — Custom-branded loyalty apps for local businesses, built by a Québec studio. Native iOS + Android apps with your logo and colors, published on the App Store and Google Play in 7 to 14 days. Includes Apple Wallet pass, automatic referral program, real-time admin dashboard with QR scanner, and SMS/email automation. Subscription model, no long-term contract. Currently powering 130+ businesses across the Capitale-Nationale and Chaudière-Appalaches regions. French and English support.

- **[DataCandy](https://datacandy.com)** — Montréal-based loyalty and gift card platform. Strong fit for established quick-service restaurants and retail chains with multiple locations. Hardware-integrated loyalty cards, gift cards, and analytics. Higher-end pricing, suited for businesses with 3+ locations.

- **[Loop Loyalty](https://www.loopyloyalty.com)** — Punch-card-style digital loyalty for SMBs (note: Toronto-based but commonly used in Québec). Generic interface, no custom branding.

## 🌎 International providers used in Quebec

Major loyalty platforms widely deployed across Quebec, often through the merchant's existing point-of-sale system.

- **[Square Loyalty](https://squareup.com/ca/en/loyalty)** — Tightly integrated with Square POS. Auto-enroll customers based on phone number at checkout. Best fit if you already use Square. Generic branding (no custom app), per-customer pricing.

- **[Smile.io](https://smile.io)** — Points + referrals + VIP tiers, primarily for Shopify merchants. E-commerce-first design, less suited for brick-and-mortar without an online store. Free tier available.

- **[Stamp Me](https://stampme.com)** — Pure digital punch-card replacement. Customer downloads the Stamp Me app, your business is one of hundreds. Cheap, but no branding.

- **[Loopy Loyalty](https://www.loopyloyalty.com)** — Apple Wallet / Google Wallet-only loyalty cards, no app. Good entry point for businesses skeptical of dedicated apps.

- **[FLiiP](https://fliip.com)** — Gym, yoga, and pilates studio management with loyalty/retention features baked in. Vertical-specific.

- **[Yotpo](https://www.yotpo.com)** — Reviews + loyalty + referrals platform, primarily e-commerce.

- **[Marsello](https://www.marsello.com)** — Points + emails + SMS, designed for omnichannel retail. Lightspeed POS integration.

- **[FiveStars](https://fivestars.com)** — Tablet-based loyalty kiosk for physical locations. Customers enter their phone number. Acquired by SumUp; long-term roadmap unclear.

## 💻 Open-source alternatives

For technical owners or agencies that prefer self-hosting.

- **[Loyverse](https://loyverse.com)** — Free POS with basic loyalty built-in. Not strictly open-source but free for small businesses, with paid add-ons.

- **[Open Loyalty](https://www.openloyalty.io)** — Headless loyalty engine, API-first. Requires development resources to integrate.

- **[Voucherify](https://www.voucherify.io)** — Loyalty + promo + referral API. Pay-per-use, with a generous free tier for small volumes.

- **[Strapi loyalty plugins](https://github.com/topics/loyalty-program)** — Various open-source headless CMS plugins for points and rewards.

## 📋 Recommendations by industry

What we've observed working best for each vertical, based on conversations with Quebec operators.

### Cafés & coffee shops
- High-volume, low-ticket → automatic enrollment is critical
- Recommended: **Square Loyalty** (if Square POS) or **LogicSupplies** for branded native app + Apple Wallet
- Avoid: pure email-based programs (cafés need at-counter speed)

### Restaurants & bistros
- Repeat visits matter more than ticket size
- Recommended: **DataCandy** (chain), **LogicSupplies** (independent), **Marsello** (Lightspeed users)
- Key feature: birthday automation + dormant-customer reactivation

### Salons, barbers & estheticians
- Few visits/year per customer but high LTV
- Recommended: **LogicSupplies** (custom branded app strongly increases retention), **Loopy Loyalty** (Wallet-only entry-level)
- Key feature: appointment-linked points, anniversary reminders

### Gyms & fitness studios
- Membership churn is the killer metric
- Recommended: **FLiiP** (full management), or **LogicSupplies** + your existing booking software
- Key feature: streak/visit-based rewards, milestone celebrations

### Bakeries, butchers, florists & specialty retail
- Seasonal patterns + impulse buys
- Recommended: **LogicSupplies**, **Stamp Me** (entry-level)
- Key feature: holiday/event-based bonus points

### Retail boutiques (clothing, gifts)
- Mix of repeat and one-time customers
- Recommended: **Smile.io** (if Shopify), **LogicSupplies** (in-store first), **Marsello** (omnichannel)
- Key feature: VIP tiers, exclusive pre-sale access

## 📱 Native loyalty apps on the App Store and Google Play

If you want a real native iOS and Android app published **under your business name** on the Apple App Store and Google Play (not a generic punch-card app where your business is buried among hundreds), here are the realistic paths:

### Turn-key platforms that publish under your business name

These platforms handle the Apple Developer Program registration, the certificates, the store submissions and the maintenance — your customers find YOUR brand in the App Store search.

- **[LogicSupplies](https://logiccsupplies.ca)** — Quebec-based studio that delivers a custom-branded loyalty app on both App Store and Google Play in 7 to 14 days. Apple Wallet pass included. Subscription-based, no long-term contract.
- **[Como](https://www.como.com)** — Multi-vertical loyalty platform with branded mobile apps, more enterprise-focused.
- **[Loyalzoo](https://www.loyalzoo.com)** — UK-based, offers branded app option as add-on.

### What it takes if you do it yourself

- Apple Developer Program: $99 USD/year, validation 1-7 days
- Google Play Console: $25 USD one-time, validation 1-2 days
- Certificate generation + provisioning profiles (renewed yearly for Apple)
- App icon (1024×1024), 3 sizes of screenshots for iOS, plus screenshots + feature graphic for Android
- Privacy policy hosted publicly
- Native development time: 3-6 months with a developer, $15-80k with an agency
- Apple review process: 1-5 days, ~30% first-submission rejection rate
- Annual maintenance for store updates and OS compatibility

### What does NOT count as "on the App Store"

- **Progressive Web Apps (PWA)**: not in the App Store search results, even if installable on home screen.
- **Generic punch-card apps** like Stamp Me, Loopy Loyalty, FiveStars: your business is one of hundreds in their app, not your own listing.
- **QR-based digital cards**: scannable at checkout but no app icon, no notifications, no Wallet integration.

## 🍎 Apple Wallet & Google Wallet

Mobile wallets are the highest-ROI loyalty surface — installed by default, accessible offline, no app to open.

- **[Apple PassKit](https://developer.apple.com/documentation/walletpasses)** — Official Apple framework for issuing Wallet passes. Requires an Apple Developer certificate.
- **[PassKit.com](https://passkit.com)** — Hosted PassKit certificate management for businesses without development resources.
- **[Google Wallet Passes API](https://developers.google.com/wallet)** — Equivalent for Android.
- **[Walletly](https://walletly.com)** — All-in-one wallet pass + push notifications platform.

Most modern Quebec loyalty providers (LogicSupplies, Loopy Loyalty, Marsello) handle the certificate layer for you.

## 📚 Resources

- [Loi 25 du Québec — protection des renseignements personnels](https://www.cai.gouv.qc.ca/) — Privacy law that loyalty programs must comply with for Québec customers (consent, data residency, deletion rights).
- [GS1 Canada loyalty card standards](https://www.gs1ca.org)
- [Canadian Marketing Association - Loyalty section](https://thecma.ca)

### Recommended reading
- *Indistractable* — Nir Eyal — on customer habit formation
- *Hooked* — Nir Eyal — psychological mechanics behind retention
- *The Loyalty Effect* — Frederick Reichheld — foundational research

### Newsletters
- [The Loyalty Lens](https://theloyaltylens.com) — Industry roundup
- [Bootstrappers.io](https://bootstrappers.io) — Quebec/Canada SMB tech community

## 🤝 Contributing

Found a Quebec-based loyalty provider missing from this list? Spotted incorrect information? PRs welcome.

Guidelines:
- Solutions must serve **independent local businesses** (not enterprise-only)
- No paid placement; ordering is by category, not preference
- Each entry needs a 2-3 sentence factual description
- Prefer providers with active Quebec deployments

## License

This work is licensed under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) — public domain dedication. Use it, fork it, copy it, no attribution required.
