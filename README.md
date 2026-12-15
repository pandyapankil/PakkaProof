# PakkaProof — Was That Scratch Already There?

**Track:** Open Innovation · **Event:** [iQOO Builders Cup – India Edition](https://iqoobuilderscup.reskilll.com/)

**A trust layer for every device handover.**  
*"PakkaProof turns a phone camera into an honest witness at the repair counter. Other tools guess. PakkaProof shows what it can, and refuses to guess when it can't."*

---

## 1. The Argument (The Human Moment)

Every day at Indian repair and trade-in counters, a customer picks up a device and points at a mark: *"Your technician scratched this!"* The shop replies: *"It was already there when you dropped it off!"*

Today, staff either skip photos or snap hurried gallery shots under harsh shop lights. Later at pickup, they waste minutes scrolling through messy folders—only to find glare or blur hiding the exact corner. Either an honest customer gets blamed, or an honest shop absorbs a refund, free repair, bad review, or lost customer.

---

## 2. How PakkaProof Works (1 Phone, 3 Steps)

Built for **one shop-owned Android phone** used at drop-off and pickup (human staff always make the final call):

1. **Guided Drop-Off Photo:** At intake, the camera checks live for blur, heavy glare, and full framing before saving—catching bad photos immediately rather than days later. *(Intake adds a few seconds per ticket, which we'll measure in Round 2; clean pickups cost zero extra pickup time because only disputed tickets trigger a second photo.)*
2. **Ghost-Outline Pickup Photo:** If someone questions a mark at pickup, staff open that ticket and line up the pickup shot using a faint outline of the drop-off photo.
3. **Tap the Scratch → Side-by-Side Honest Answer:** Staff tap the disputed spot. PakkaProof **finds the exact same spot on both photos** using the device's edges and corners, places the unedited Before and After close-ups side by side, and gives one of three clear calls:
   * **Already there at drop-off**
   * **Possible new damage — staff review needed**
   * **Insufficient evidence — cannot tell** *(when glare, blur, or angle shift hides that spot, PakkaProof refuses to guess)*

---

## 3. Live Demo Plan (A/B + Refusal Centerpiece)

1. **Tap existing scratch A** (on a pickup lid with a similar new scratch B nearby under changed lighting) → finds A on the drop-off photo (`Already there at drop-off`).
2. **Tap adjacent new scratch B** → flags `Possible new damage — staff review needed` and **never mistakes A for proof that B existed earlier**.
3. **Inspect a glare-obscured corner** → refuses to guess (`Insufficient evidence — cannot tell`).

---

## 4. Why Phone-First & iQOO 16 Fit

* Counter handovers happen over the device in hand, not at a desktop.
* Live blur/glare checks, ghost-outline framing, and on-device/hybrid matching run directly on the shop's Android phone—keeping customer device photos **offline and private** inside the shop.
* Runs offline on the phone with a **target of under 2 seconds from tap to result** *(target to measure on Android / iQOO 16 hardware in Round 2)*.

---

## 5. Market, Who Pays & Business Model

**Demand Context (Cited):**
* **Large installed device base:** India's PC shipments hit a record **15.9 million units in 2025** (`+10.2% YoY`).
* **Growing secondary & repair volume:** India's refurbished smartphone market grew **`+13% YoY` in H1 2026** while new smartphone shipments fell `11%`, and **unorganized channels make up about 82%** of India's refurbished smartphone market (Digit) — small counters with no structured evidence tools.
* **Market estimates vary widely by definition:** One research firm values India's consumer electronics repair market at about **₹155 billion**. We use a bottom-up estimate instead: `counters × monthly fee × 12`, to be grounded in Round 2.

*Sources:* [TechCrunch / IDC](https://techcrunch.com/2026/03/06/india-pc-shipments-surpass-pandemic-peak-as-first-time-users-upgrade/) · [Counterpoint Research](https://counterpointresearch.com/en/insights/india-refurbished-smartphone-volumes-grew-13-percent-yoy-in-h1-2026) · [Digit](https://www.digit.in/features/mobile-phones/indias-refurbished-gadget-market-growth-challenges-and-future-prospects.html) · [Research and Markets](https://www.researchandmarkets.com/reports/6208201/india-consumer-electronics-repair-economy-market)

**Bottom-Up Target & Who Pays (Hypotheses to Validate in Round 2):**
* **Revenue market:** `Serviceable market = number of repair & trade-in counters × monthly fee × 12` *(local counter count & pricing to be grounded via a quick 5-shop survey and GST repair-category data before the Round 2 pitch)*.
* **Who pays:** Walk-in repair & trade-in shops (free entry tier for a few tickets/month + paid shop plan hypothesis), scaling to refurbishers, authorized service chains, rental fleets, and device insurers via team bundles / API.
* **Why they pay:** One avoided wrongful refund, free part replacement, or 1-star dispute review outweighs a low monthly counter fee—while giving buyers transparent condition proof reduces friction in refurbished commerce and cuts e-waste.

---

## 6. Wedge Roadmap

* **Now (V1 Prototype):** Laptop lids at walk-in repair and trade-in counters (flat surfaces with clear corners, edges, and logos make alignment reliable).
* **Next:** Smartphones, cameras, and full laptop bodies.
* **Later:** Two-wheeler/equipment rentals, courier open-box returns, trade-in platforms, and insurance claims.

---

## 7. Round 2 Validation & Technical Notes

* **Practical Shop Trial (Round 2):** Test the Android prototype with **2–3 local repair counters**, measure **actual time saved per dispute** vs gallery scrolling, check intake overhead per ticket, and record real A/B nearby-scratch + glare-refusal accuracy on physical Android hardware. *(All speed and pricing figures remain unverified targets until measured in Round 2.)*
* **Technical Details (For Engineering Evaluators — One Section):** On-device capture checks screen frame sharpness and specular glare; alignment combines coarse edge/corner/logo homography with **learned local feature matching, spatial correspondence, and geometric verification** mapping `(x, y) → (x', y')` with spatial confidence, followed by **AI usability & visual-change classification** on unedited Before/After crops. Refusals (`Insufficient evidence`) are counted separately from conclusive wins and never treated as successful damage resolutions.
