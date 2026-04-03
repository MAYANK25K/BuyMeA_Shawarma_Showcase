# 🌯 Buy Me A Shawarma

> The ultimate direct-to-fan monetization engine. Zero middlemen. Zero nonsense. Secure the bag.

![Next.js](https://img.shields.io/badge/Next.js-15-black?style=for-the-badge&logo=next.js)
![MongoDB](https://img.shields.io/badge/MongoDB-Optimized-47A248?style=for-the-badge&logo=mongodb)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-Brutalist-38B2AC?style=for-the-badge&logo=tailwind-css)
![Razorpay](https://img.shields.io/badge/Razorpay-Integrated-02042B?style=for-the-badge&logo=razorpay)
![Upstash](https://img.shields.io/badge/Upstash-Redis-00E676?style=for-the-badge&logo=redis)

<div align="center">
  <img src="./assets/support-hub.jpeg" alt="Buy Me A Shawarma Support Hub" width="800"/>
</div>

## manifesto.txt

The creator economy is weighed down by platforms taking 10%, 15%, or even 20% cuts from the people actually doing the work. **Buy Me A Shawarma** was built as a brutalist, zero-compromise alternative. 

It is a highly scalable web application that allows creators to accept financial support directly from their audience. By leveraging dynamic Razorpay gateways and 100% fee-free direct UPI transfers, creators keep exactly what they earn. Wrapped in an unapologetic, high-contrast Euro-brutalist UI, the platform is designed to be as performant as it is striking.

---

## 🔴 LIVE TERMINAL

> **[ENTER THE PLATFORM ➔](https://buymeashawarma.vercel.app)**

*(Note: If interacting with the staging environment, please use Razorpay test credentials or the manual UPI flow. Do not use real credit cards unless in the production branch).*

---

## 📸 Platform Visual Tour

<details>
<summary><strong>👉 Creator Terminal & Dashboard (Click to expand)</strong></summary>
<br>

| System Dashboard | Analytics Engine | Campaign Management | Profile Overview |
| :---: | :---: | :---: | :---: |
| <img src="./assets/dashboard.jpeg" width="220"/> | <img src="./assets/analytics.jpeg" width="220"/> | <img src="./assets/campaigns.jpeg" width="220"/> | <img src="./assets/overview.jpeg" width="220"/> |

</details>

<details>
<summary><strong>👉 The Money Engine: Wallets & Moderation (Click to expand)</strong></summary>
<br>

| Wallet: Dynamic UPI | Wallet: Razorpay Keys | Fan Mail: Moderation | Fan Mail: Ledger Cleared |
| :---: | :---: | :---: | :---: |
| <img src="./assets/wallet-upi.jpeg" width="220"/> | <img src="./assets/wallet-razorpay.jpeg" width="220"/> | <img src="./assets/fan-mail-ledger.jpeg" width="220"/> | <img src="./assets/fan-mail-cleared.jpeg" width="220"/> |

</details>

<details>
<summary><strong>👉 Fan Experience & Discovery (Click to expand)</strong></summary>
<br>

| Public Support Hub | The Syndicate (Explore) | The Story (About) | Connect (Contact) |
| :---: | :---: | :---: | :---: |
| <img src="./assets/support-hub.jpeg" width="220"/> | <img src="./assets/explore.jpeg" width="220"/> | <img src="./assets/story.jpeg" width="220"/> | <img src="./assets/connect.jpeg" width="220"/> |

</details>

<details>
<summary><strong>👉 Authentication & Governance (Click to expand)</strong></summary>
<br>

| Claim Corner (Sign Up) | Enter Kitchen (Log In) | User Agreement | Privacy Protocol |
| :---: | :---: | :---: | :---: |
| <img src="./assets/signup.jpeg" width="220"/> | <img src="./assets/login.jpeg" width="220"/> | <img src="./assets/agreement.jpeg" width="220"/> | <img src="./assets/privacy.jpeg" width="220"/> |

</details>

---

## ⚡ Core Features

* **Direct-to-Wallet Routing:** Fans can pay via standard credit/debit gateways (Razorpay) or scan a dynamically generated, amount-locked UPI QR code for zero-fee transfers directly to the creator's bank.
* **Euro-Brutalist Interface:** A highly tactile, physics-based UI utilizing Framer Motion and Lenis smooth scrolling for a premium, native-feeling web experience.
* **Global Traffic Management:** Leverages an edge-distributed **Redis-backed rate limiting layer** (Upstash) to enforce stateful request quotas across all sensitive API primitives, ensuring 99.9% uptime even during automated abuse events.
* **Optimistic Dashboards:** Creator terminals use optimistic React state for instantaneous UI updates, completely masking network latency during ledger moderation.
* **Edge-Optimized Media:** Client-side image cropping and direct-to-Cloudinary uploads bypass the Next.js server entirely, eliminating bandwidth bottlenecks and server timeouts.

---

## 🏗️ The 5 Pillars of Architecture

This platform wasn't just built to look good; it was engineered to survive the internet. The backend adheres strictly to Enterprise/FAANG-level standards across five core pillars:

### 1. Fortress-Level Security
* **Cryptographic Webhooks:** Razorpay payment webhooks are verified using HMAC SHA-256 signatures, mathematically proving the origin of the request and blocking spoofed payment injections.
* **Defense-in-Depth XSS Prevention:** HTML sanitization isn't just handled on the frontend; it is enforced at the database layer using Mongoose setters (`stripHTML`), neutralizing stored Cross-Site Scripting attacks.
* **Redis-Orchestrated Sliding Window Protection:** Critical endpoints—including Payment Initiation, Signature Verification, and Profile Updates—are shielded by **Upstash Redis**. This prevents distributed brute-force signature guessing and mitigates the risk of "ledger flooding" by enforcing stateful request quotas.
* **Idempotent Ledgers:** The MongoDB schema utilizes unique sparse indexes on Transaction IDs to guarantee that duplicate webhooks cannot result in double-spending or inflated creator revenue.

### 2. Serverless Scalability
* **Optimized Connection Pooling:** The MongoDB connection manager is specifically tuned for Vercel's serverless environment (`maxPoolSize`, `minPoolSize`, `family: 4`), completely preventing connection exhaustion during traffic spikes.
* **Incremental Static Regeneration (ISR):** Public creator profiles utilize a 60-second `revalidate` window. If a creator goes viral and hits 100,000 concurrent viewers, the database is queried exactly once per minute.
* **Atomic Transactions:** Financial updates utilize MongoDB `$inc` operators and Mongoose Sessions (ACID compliance) to prevent race conditions when multiple fans tip at the exact same millisecond.

### 3. Ruthless Optimization
* **Zero-Bloat Memory Management:** Image processing utilizes `URL.createObjectURL` instead of Base64 FileReaders, preventing massive memory leaks and browser crashes on lower-end mobile devices.
* **Lean Queries:** Database calls aggressively use `.lean()` and `.select()` to minimize the RAM footprint of the Node.js server.
* **Edge Caching:** Next/Image is globally configured to optimize, compress (WebP/AVIF), and Edge-cache all external media from Cloudinary, Google, and GitHub.

### 4. Technical SEO
* **Dynamic OpenGraph:** Metadata and social sharing cards are generated dynamically per creator, natively adapting to the hosting domain.
* **Structured Data:** Automated injection of Schema.org `ProfilePage` JSON-LD data ensures creators are parsed correctly for Google Rich Snippets.
* **Canonical Routing:** Strict canonical URL enforcement prevents duplicate content indexing penalties.

### 5. Quality of Life (QoL) Payments
* **The Locked UPI Engine:** Instead of showing a static QR code where users can edit the price, the platform generates strict `upi://pay` URI codes on the fly. When a fan scans it, their banking app is force-locked to the exact calculated amount and the creator's safe username, eliminating human error and tip manipulation.

---

## 🛠️ The Tech Stack

* **Core:** Next.js 15 (App Router), React 19
* **Authentication:** NextAuth.js (OAuth + Bcrypt Credentials)
* **Database:** MongoDB Atlas & Mongoose
* **Styling:** Tailwind CSS (PostCSS engine)
* **Motion & Physics:** Framer Motion, Studio Freight Lenis
* **Payments:** Razorpay Node SDK, React-QR-Code
* **Infrastructure:** Vercel (Serverless), **Upstash Redis (Stateful Rate Limiting)**, Cloudinary (Media Storage)

---

## 🧠 What I Learned

Building this platform required shifting from a "standard CRUD" mindset to an enterprise-grade architectural approach. Key engineering takeaways include:

* **Serverless Database Management:** Learned the hard way that default MongoDB connections crash serverless functions (like Vercel) at scale. Implemented strict global caching and connection pooling (`maxPoolSize: 10`) to prevent cold-start exhaustion.
* **Cryptographic Security:** Mastered the implementation of HMAC SHA-256 signatures to mathematically verify webhook origins, preventing malicious actors from spoofing successful payment payloads.
* **Memory Profiling in React:** Discovered that using `FileReader` to convert heavy 20MB+ images to Base64 strings causes massive UI lag and memory leaks on mobile devices. Refactored to use `URL.createObjectURL()` with strict garbage collection for buttery-smooth image cropping.
* **Fintech Idempotency:** Learned how to design database schemas for financial ledgers. By combining Mongoose ACID transactions with `sparse` and `unique` indexes on Transaction IDs, I guaranteed that a duplicated webhook could never double-credit a creator.
* **Defense-in-Depth:** Realized that frontend validation is never enough. Built XSS (Cross-Site Scripting) protection directly into the Mongoose schema setters to sanitize malicious HTML before it ever touches the database.
* **Stateful Rate Limiting at the Edge:** Discovered that standard in-memory rate limiting fails in serverless environments due to stateless execution. By implementing a **Redis-based sliding window algorithm**, I achieved a unified global state across all Vercel edge nodes, allowing for precise, user-scoped throttling that persists across separate function invocations.

---

## 🚀 Future Roadmap

The core routing engine is live, but Phase 2 is already in architectural review. Upcoming features include:

* **OBS / Streamlabs Integration:** A WebSocket-powered `/overlay` route that streamers can plug into OBS for real-time, brutalist-styled tip alerts on their live streams.
* **Recurring Hustle (Subscriptions):** Expanding the Razorpay integration to support E-Mandates for monthly, recurring fan support.
* **Global Routing:** Implementing Stripe alongside Razorpay to allow creators to seamlessly accept international fiat without manually managing currency conversions.
* **Creator Analytics:** Moving from basic ledger fetching to complex MongoDB `$group` pipelines to provide creators with 30-day rolling graphs of their conversion rates and top supporters.

---

## 🛡️ License

This is a proprietary codebase engineered for private production use and portfolio demonstration.