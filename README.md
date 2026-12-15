# PakkaProof — Was That Scratch Already There?

**Track:** Open Innovation · **Event:** [iQOO Builders Cup – India Edition](https://iqoobuilderscup.reskilll.com/)

**Core Claim:** A walk-in Indian laptop and electronics repair/trade-in counter operator using a single counter-owned Android phone can capture repeatable drop-off intake photos of laptop lids, trigger pickup realignment only when a mark is disputed, verify spatial correspondence using AI feature matching and change classification, and **conclusively and correctly resolve more disputed marks per total staff-hour** than both existing shop practice and standardized gallery zoom—weighted across the shop's real mix of clean and disputed tickets, excluding refusals from successful resolutions, without increasing false accusations or exceeding acceptable intake overhead.

---

## 1. The Problem & Target User

**Primary user:** Walk-in Indian laptop and electronics repair shops, service centers, and used-device trade-in counters handling device intake and post-service pickup on a single counter-owned Android phone.

When a customer drops off a laptop for a battery, hinge, keyboard, or motherboard repair and returns to pick it up, disputes erupt over cosmetic damage: *"Your technician scratched this lid!"* versus *"It was already scratched when you dropped it off."* Today, busy technicians either skip photos or snap hurried gallery shots under counter lights—only to find at pickup that glare hid the corner, focus blurred, or scrolling through mixed gallery folders wastes minutes while the customer waits.

Crucially, **every intake ticket adds work**, whereas **only some pickups trigger cosmetic disputes**. A counter inspection tool only delivers net value if time saved and errors prevented on disputed pickups outweigh any extra seconds added across clean intakes.

---

## 2. Scope & Product Boundaries (V1)

* **Single device:** One shop-owned Android phone used at both drop-off intake and customer pickup.
* **Single surface:** **Laptop lids only** in the initial prototype (full laptop bodies, smartphone backs/screens, cameras, and rental equipment sit on the post-V1 roadmap).
* **Dispute-triggered pickup capture:** Every repair/trade-in ticket gets a guided intake lid photo; **pickup alignment and recapture run only when a customer or technician questions a mark at pickup** (unless a shop's own baseline policy requires photographing every ticket at pickup, in which case both arms follow that policy). Clean pickups pay zero pickup-capture overhead.
* **Human operator decides:** PakkaProof surfaces side-by-side original evidence, spatial correspondence confidence, and explicit uncertainty. It never issues autonomous liability verdicts or claims cryptographic proof of custody.

---

## 3. How PakkaProof Works & What AI Contributes

PakkaProof pairs phone-guided repeatability with **explicit AI inference** rather than relying solely on classical image heuristics:

1. **Guided Intake Capture (On-Device Gate):**
   At drop-off, the live camera screens for gross motion blur, severe full-frame glare, and lid framing before saving. Overall acceptance still permits localized specular highlights (e.g., under overhead counter LEDs) so routine repair intakes are not stalled by endless retakes.
2. **Dispute-Triggered Ghost-Overlay Realignment (Phone-Guided Viewpoint):**
   Only when a pickup triggers a mark dispute, the technician pulls up that job ticket's intake photo on the same counter phone. A translucent outline overlays the camera preview to guide matching distance and angle for the pickup capture.
3. **AI Region Correspondence & Nearby-Mark Disambiguation (AI Inference #1):**
   The operator taps the disputed mark at `(x, y)` on the pickup photo:
   * *Inputs:* Intake lid image, pickup lid image, and tapped pickup coordinates `(x, y)`.
   * *AI Mechanism:* Learned local visual feature matching (lightweight keypoint/patch descriptors with geometric verification, running on-device or hybrid) maps `(x, y)` to `(x', y')` on the intake lid, produces a spatial correspondence confidence score, and checks nearby similar marks to prevent conflating distinct scratches.
   * *Decision Impact:* If geometric correspondence fails or nearby features remain genuinely indistinguishable, PakkaProof refuses a false match via `Insufficient evidence` rather than locking onto a neighboring scratch.
4. **AI Usability & Visual-Change Classification (AI Inference #2):**
   * *Inputs:* The aligned unedited Before/After crop pair plus local glare/contrast readings around `(x', y')`.
   * *Outputs:* Side-by-side original crops classified under three states:
     * **Previously visible** — matching mark corroborated at the aligned intake coordinates.
     * **Possible new change — review required** — aligned intake location is clear and unobstructed; staff review requested.
     * **Insufficient evidence — cannot determine** — localized glare, micro-blur, low contrast, or spatial ambiguity prevents reliable confirmation.

---

## 4. Three-Part Live Demonstration Plan (A/B + Refusal Centerpiece)

The live demonstration on a physical phone centers on the **nearby-scratch A/B challenge** plus an explicit refusal case:

1. **Tap existing scratch A** (on a pickup lid with visually similar new scratch B nearby under changed lighting) → recovers A's exact intake coordinates (`Previously visible`).
2. **Tap adjacent new scratch B** → flags `Possible new change — review required` and **never presents A as evidence that B existed at drop-off**.
3. **Inspect genuinely obscured corner** (accepted intake photo with localized specular reflection over the disputed region) → refuses an unsupported conclusion (`Insufficient evidence — cannot determine`).

---

## 5. Why Phone-First & iQOO 16 Fit

* Repair intakes and customer pickups happen physically over the service counter, not at a desktop workstation.
* Live capture checks and ghost-overlay viewpoint guidance depend directly on the Android camera; per official FAQ, AI inference may execute on-device, in cloud, or hybrid, shifting heavy feature matching/inference on-device where helpful for offline speed and HackTracker efficiency at the Final.

---

## 6. Real Counter Baseline

For an Indian neighborhood laptop repair or trade-in shop, the sharpest practical alternative to beat is **standardized intake photography inspected with ordinary phone gallery pinch-to-zoom** (alongside the counter's current ad-hoc gallery photos or job-sheet notes). PakkaProof does not rely on claims about distant enterprise fleet software; our validation gate tests directly whether **automated spatial correspondence + explicit refusal on localized glare/ambiguity** beats both current habits and standardized gallery zoom on conclusive dispute throughput per staff-hour.

---

## 7. Pre-Code Validation Plan (Gate Before Building Round 2 App)

**Round 2 Android app coding is held until a controlled, blinded counter trial passes** at a real walk-in laptop/electronics repair shop (uncoached technician/operator, physical Android phone, test laptops, reversible marks) comparing **three arms**:
1. **Existing shop practice** (timed: photo capture or intake note, storage, retrieval, gallery search/video scrubbing, decision)
2. **Standardized intake photography + gallery zoom** (timed: framing, retakes, retrieval, manual zoom, locating region, decision)
3. **PakkaProof manual simulation** (timed: ticket association, capture gate & retakes, retrieval, dispute-triggered ghost realignment & recapture, **operator's own manual region positioning using a standard grid/overlay tool**, refusal handling, decision — **all preparation and alignment seconds counted, zero pre-cropped shortcuts**)

**Blinding, Clean-to-Disputed Mix & Counterbalancing:**
* **Empirical ticket mix (direct or weighted):** Record the participating shop's observed clean-to-disputed pickup ratio and maximum acceptable intake overhead per clean ticket **before** the trial begins. If disputes are rare enough that replicating the exact ratio physically would consume the short prototype window (Dec 16–20), measure clean-ticket intake/pickup times and disputed-ticket resolution times separately and weight total elapsed staff time by the shop's observed clean-to-disputed ratio.
* **No cross-arm memory leakage:** Rotate distinct matched mark sets and lid assignments across the three comparison arms (counterbalanced order, blinded job ticket IDs) so the operator cannot memorize scratch positions from earlier arms.

**Disputed & Ambiguity Test Cases Mixed into the Trial:**
* `3` cases: existing mark, changed lighting
* `3` cases: existing mark, changed camera angle
* `3` cases: newly introduced reversible mark
* `3` cases: accepted overall intake image whose disputed corner has localized specular glare / insufficient detail
* `2` decisive **nearby-scratch A/B disambiguation pairs**: intake contains scratch **A**; pickup retains **A** plus a visually similar nearby mark **B** with independently recorded ground-truth coordinates:
  * Tap **B** → must never cite **A** as evidence that **B** existed at drop-off (`0` wrong-mark conflations).
  * Tap **A** (under clear conditions) → must positively recover **A**'s original location (`Previously visible`), proving real correspondence rather than blanket `Insufficient evidence` refusals.

**Strict Go/No-Go Criteria:**
1. **Conclusive throughput per staff-hour (refusals excluded from numerator):** Record the **operator's final determination** (not merely the AI's `Possible new change — review required` recommendation). Count **only correct, conclusive operator determinations** in the resolved-disputes numerator; unresolved reviews and `Insufficient evidence` refusals must stay inside **total elapsed staff time** (denominator), with correct refusals reported separately as a safety metric. PakkaProof must achieve **strictly more conclusive, accurate resolutions per total staff-hour** than **both** baselines, **with zero accuracy deterioration** and **within the shop's pre-agreed intake overhead ceiling**.
2. **Zero false attributions & zero wrong-mark matches:** `0` unchanged lids flagged as new shop-caused damage; `0` new marks falsely called `Previously visible` (including nearby-mark **B** never matched to **A**); at least one clear nearby-mark **A** positively recovered; `3/3` localized-glare cases classified `Insufficient evidence` (reported as safety refusals, not conclusive resolutions); `100%` of unambiguous answerable cases resolved accurately.

**Telemetry Collected Later on Real Android Hardware (Round 2):**
* Repeat the controlled comparison with the automated Android pipeline during Round 2, measuring automated spatial registration error, nearby-mark discrimination, inference latency, real intake rejection/retake burden, and end-to-end decision accuracy on physical Android hardware.

---

## 8. Unverified Hypotheses & Roadmap

* **Unverified hypotheses (not claimed as proven):** Intake capture speed, automated registration accuracy, small-shop willingness to pay / monthly pricing, technician adoption, and net dispute savings.
* **Post-V1 Roadmap:** Expand from laptop lids → full laptop chassis/screens → smartphones, cameras, lenses, and rental equipment; evaluate optional local tamper-evident metadata once counter repeatability is proven.
