# The 12 Days of AI · Day 10 Lab Guide
## Checkout and Terms: Be Ready to Be Paid
*"On the tenth day of AI: ten checkouts a-leaping."*

- **Date & Time:** Tuesday, December 22, 2026 · 8:00–9:00 PM ET
- **Track:** Members Track
- **Host:** Noelle Russell · AI Leadership Institute
- **Today's Goal:** Use AI to finalize your checkout flow, order confirmation and plain-English customer terms and refund policy in your own words, then run a first-dollar test.
- **File to Save:** `checkout.md` (a `SKILL.md` file — includes your checkout flow, order-confirmation message, and plain-English customer terms and refund policy in your own words; or save in your pinned Brand Foundation Google Doc).
- **Today's Skill:** Prepare Your Checkout and Terms *(Also helpful: Track pricing and revenue.)*
- **Stacks On:** Day 2 `offer.md` and payment link. Products from Day 2 sell through the Day 3 funnel with Day 6 follow-up.
- **Golden Rule:** AI drafts, you decide. Write terms you would feel great reading as your own customer.

---

### Quick Workspace Readiness Check
- [ ] **GoHighLevel Open:** https://www.gohighlevel.com/?fp_ref=aili
- [ ] **Student Resources GitHub Repo:** https://github.com/unitygirl/12-days-of-ai
- [ ] **All GHL Snapshots Hub:** https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md
- [ ] **Skool Community:** https://skool.com/iloveai (ready to share `#Day10Win`)
- [ ] **Files Open & Ready to Paste:** `brand-and-buyer.md` and `offer.md`
- [ ] **Real Payment Card Ready:** In hand for your live First-Dollar Test

### Tonight's 60-Minute Lab Roadmap
1. **Min 00–12 · Part 1 — Flow & Order Bump:** Map your 4-stage checkout journey and choose one obvious Order Bump.
2. **Min 12–32 · Part 2 — GHL Setup (Steps A–E):** Connect Stripe/GHL Payments, create products, attach Order Bump, publish `/terms`, and wire your confirmation workflow.
3. **Min 32–45 · Part 3 — `checkout.md` & AI Prompts:** Run the Starter Prompt, personalize every word in your voice, and save `checkout.md`.
4. **Min 45–60 · Parts 4–5 — First-Dollar Test & `#Day10Win`:** Run a real $1 card checkout + refund, check off Done When, and share `#Day10Win` in Skool.

---

## Lab Part 1 — Map Your Checkout Flow & Order Bump Strategy

### The 4-Stage Checkout Flow
1. **Buy Button / Funnel Page:** Your Day 3 offer page clearly states what they get, the exact price, and one primary CTA button leading straight to checkout.
2. **Order Form + Payment:** Short form (Name, Email, Payment Card), optional 1-click **Order Bump** checkbox, and a visible link to your plain-English `/terms` page.
3. **Instant Order Confirmation Page + Email:** Immediate Thank-You page plus an automatic Order-Confirmation Email stating what they bought, how to access it, and who to contact for help.
4. **Access Delivery + CRM Tag / Day 6 Follow-Up:** Customer gets immediate access (link, download, or booking calendar), receives CRM tag `12d-Day10-Customer`, and enters your Day 6 follow-up.

### How to Pick One Order Bump (+ Optional Next-Step Upsell)
An **Order Bump** is a small, obvious companion add-on priced **well below your main offer** (typically 15%–35% of the main price) — e.g., templates, a quick-start checklist, or a bonus mini-workshop.

| Your Main Offer | Smart Order Bump (Small Add-On) | Optional Next-Step Upsell | Why Buyers Tick the Box |
| :--- | :--- | :--- | :--- |
| **$47–$97 Workshop or Guide** | **$17–$27** Fill-in-the-Blank Templates or Quick-Start Checklist | **$97–$197** Live Implementation Q&A or Group Audit | Saves hours immediately for a small extra click. |
| **$297–$497 Course or Kit** | **$37–$49** Swipe File, Prompt Pack, or Bonus Mini-Workshop | **$297–$497** 1:1 Setup Review or Private Strategy Call | Makes finishing the main offer twice as fast. |
| **$500+ Service / Coaching** | **$47–$97** Prep Toolkit, Audit Scorecard, or Priority Kickoff | **Monthly Retainer** or Ongoing Support Plan | Helps them show up prepared and get wins sooner. |

---

## Lab Part 2 — Click-by-Click GoHighLevel Checkout Setup (Steps A–E)

### Step A: Connect Stripe / Payments
- Go to **Payments → Integrations** in GoHighLevel.
- Click **Connect with Stripe** (or enable **GHL Payments**) and complete your payout profile.
- Confirm the provider shows **Connected** and is set as your **Default Provider** in Live Mode.

### Step B: Create Your Main Product & Order Bump Product
- Go to **Payments → Products → + Create Product**.
- Add your **Main Offer** (name matching `offer.md`, short description, exact price, One-Time or Recurring) and click **Save**.
- Click **+ Create Product** again to create your **Order Bump** add-on (priced well below your main offer) and click **Save**.

### Step C: Attach Products & Order Bump to Your Day 3 Funnel Order Form
- Go to **Sites → Funnels** → open your Day 3 Funnel → select your Checkout step.
- Click the **Products** tab → **+ Add Product** → add your Main Offer as the **Main Product**.
- Click **+ Add Product** again → add your Order Bump product → toggle **Bump Product** ON and click **Save**.
- Open the page editor → click your **Order Form** element → **Advanced** → toggle **Enable Order Bump** ON and paste your 2-sentence bump blurb. Click **Save & Publish**.

### Step D: Publish Your Plain-English Terms & Refund Policy Page
- Go to **Sites → Funnels** (or **Websites**) and create a clean page at `/terms`.
- Paste your customer-friendly Terms & Refund Policy (in your own words) covering what is included, pricing/billing clarity, refund rules, and support contact. Publish the page.
- Link `/terms` right beside the Order Form submit button (opening in a new tab).

### Step E: Wire Your Order-Confirmation Message & Fulfillment Tag
- Go to **Automation → Workflows → + Create Workflow** (`Day 10 — Order Confirmation & Access`).
- **Trigger:** `Order Form Submission` filtered to your Day 3 Funnel.
- **Action 1:** `Add Contact Tag` → `12d-Day10-Customer` (connecting cleanly to Day 6 follow-up).
- **Action 2:** `Send Email` → paste your plain-English Order-Confirmation Email (what they bought, exact access link/next step, and who to contact).
- Toggle the workflow to **Publish** and click **Save**.

---

## Lab Part 3 — Ready-to-Save `checkout.md` Template & Copy-Paste AI Prompts

### Copy-Paste `checkout.md` Template
```markdown
# checkout.md — Checkout Flow, Confirmation & Plain-English Customer Terms

## 1. Checkout Flow & Live Links
- **Main Offer & Price:** [Offer Name — $Price, One-Time or Recurring]
- **Live Checkout URL:** [https://yourdomain.com/checkout]
- **Plain-English Terms URL:** [https://yourdomain.com/terms]
- **CRM Tag on Purchase:** `12d-Day10-Customer`  |  **Support Email:** [you@yourdomain.com]

## 2. Order Bump & Optional Upsell
- **Order Bump:** [Add-on Name — $Price] — [2-sentence checkbox blurb]
- **Optional Next-Step Upsell:** [Upsell Name — $Price, or "None for launch"]

## 3. Order-Confirmation Message (Thank-You Page + Email)
- **What You Bought:** [Offer Name (+ Order Bump if selected)]
- **How to Get Access:** [Direct link / login steps / calendar booking link]
- **Need Help?** Reply to this email or write to [you@yourdomain.com] (response within [1 business day]).

## 4. Plain-English Customer Terms & Refund Policy (In My Own Words)
- **What's Included:** [Clear bullet list of deliverables, timeline, and access length]
- **Billing & Pricing:** [Exact charge today; if recurring, exact renewal date and how to cancel]
- **Refund Policy:** [Clear window & simple way to request — e.g., "14-day no-hassle refund: email us and we refund promptly."]
```

### Prompt 1 — Starter Prompt (Participant Guide v5 — Verbatim)
> You are a clear, customer-friendly business writer helping me draft plain-English checkout terms and a refund policy in my brand voice. My offer is [paste offer.md] and my voice is [paste brand-and-buyer.md]. Draft a short order-confirmation message, then short, friendly terms and refund policy. Ask me a question for anything you are unsure about.

### Prompt 2 — Order Bump & Optional Upsell Brainstormer
> Using my offer [paste offer.md] and my buyer profile [paste brand-and-buyer.md], brainstorm 3 small, obvious Order Bump ideas priced well below my main offer (15%–35% of the main price) that help my buyer get results faster—such as templates, a quick-start checklist, or a bonus mini-workshop. For each idea, give me: (1) a clear title and suggested price, (2) a friendly 2-sentence checkbox blurb I can paste into my GoHighLevel Order Form, and (3) one optional next-step Upsell idea I could offer later.

### Prompt 3 — Order-Confirmation & Access Welcome Email
> Write a warm, crystal-clear Order-Confirmation & Access Welcome Email in my brand voice [paste brand-and-buyer.md] for a customer who just purchased [Offer Name] at [Price]. Include: (1) an upbeat subject line, (2) a 1-sentence celebration of their decision, (3) a clean bulleted recap of what they bought, (4) the exact next step and access link [paste access or calendar link], and (5) a friendly support contact line using [support email] so they always know a real human is here to help. Keep it under 180 words.

---

## Lab Part 4 — The First-Dollar Test Protocol

Never launch a checkout tested only in Preview Mode. Run a real **$1 card test** end-to-end and refund it so you confirm payments, delivery, tags, and refunds all work smoothly:

1. **Create a $1 Test:** Create a temporary $1.00 test product (in `Payments → Products`) OR a 99% / $1-final test coupon (in `Payments → Coupons`).
2. **Check Out on a Real Card:** Open your **live** checkout URL in an Incognito/Private browser window and complete checkout using a real payment card (not Preview Mode).
3. **Verify Payment:** Open `Payments → Transactions` in GoHighLevel and confirm the $1.00 charge appears as **Succeeded**.
4. **Verify Order-Confirmation Email:** Check your test inbox, confirm the email arrived, and click every access link and your `/terms` link.
5. **Verify CRM Tag & Day 6 Follow-Up:** Open `Contacts`, locate your test contact, and confirm the `12d-Day10-Customer` tag was applied and your Day 6 follow-up triggered.
6. **Issue the $1 Refund & Restore Live Price:** In `Payments → Transactions`, click `⋮ → Refund` on the $1.00 charge to confirm refunds work cleanly. Then remove or deactivate your $1 test product/coupon so only your real offer price is live.

---

## Lab Part 5 — Responsible AI at Checkout, Checklist & Resources

### Responsible AI at Checkout (`AI drafts, you decide`)
1. **Plain-English Honesty:** Write in clear, everyday words that match your brand voice—skip confusing jargon or copy-pasted fine print.
2. **Transparent Pricing:** State the exact price, what is included, and any recurring billing dates upfront—zero hidden charges.
3. **Clear Refund Rules:** Write a refund policy you would feel genuinely happy reading as a customer, and make requesting a refund simple and prompt.
4. **Real Human Review:** Read every word AI drafted out loud before publishing, and verify every price, link, and support email yourself.

### Day 10 Completion Checklist
- [ ] Stripe or GHL Payments connected in Live Mode
- [ ] Main product + optional Order Bump attached to Day 3 funnel
- [ ] Plain-English `/terms` & refund policy published and linked beside the Order Form submit button
- [ ] Order-Confirmation Email + `12d-Day10-Customer` tag workflow published
- [ ] `checkout.md` saved (or added to your pinned Brand Foundation Google Doc)
- [ ] First-Dollar Test completed on a real card and cleanly refunded

### Done When
**Your checkout, confirmation and customer terms are ready in your own words, and the first-real-sale window is open.**

### `#Day10Win` Share Template (Post in Skool: https://skool.com/iloveai)
```
#Day10Win — Checkout Live & First-Dollar Test Passed!
• Offer Ready to Buy: [Your Main Offer + Price] (+ Order Bump: [Your Bump or "Keeping it simple"])
• What I Tested Live: Ran a real $1 card checkout, verified my confirmation email + access link, confirmed the 12d-Day10-Customer tag, and tested the $1 refund!
• Saved & Ready: Plain-English /terms page published and checkout.md saved. My doors are ready to open!
```

### Quick-Reference Resource Directory
- **Student Resources GitHub Repo:** https://github.com/unitygirl/12-days-of-ai
- **All GHL Snapshots Hub:** https://github.com/unitygirl/12-days-of-ai/blob/main/ghl-snapshots.md
- **GoHighLevel (Required Lab Platform):** https://www.gohighlevel.com/?fp_ref=aili
- **Skool Community:** https://skool.com/iloveai

---

### Tomorrow Preview — Challenge Finale (Wednesday, December 23, 2026 · 8:00–9:00 PM ET)
**Challenge Finale: Traffic, Scoreboard & Launch** — Measuring what pays, setting up your business scoreboard, officially opening your doors, and celebrating *The 12 Days of AI* together.
