# PakkaProof — Was That Scratch Already There?

**Track:** Open Innovation · **Event:** [iQOO Builders Cup – India Edition](https://iqoobuilderscup.reskilll.com/)

**Core Claim:** A small Indian laptop-rental shop operator using a single shop-owned Android phone can capture repeatable checkout photos of laptop lids, trigger return realignment only when a mark is disputed, verify spatial correspondence using AI feature matching and change classification, and **conclusively and correctly resolve more disputed marks per total staff-hour** than both existing shop practice and standardized gallery zoom—weighted across the shop's real mix of clean and disputed rentals, excluding refusals from successful resolutions, without increasing false accusations or exceeding acceptable checkout overhead.

---

## 1. The Problem & Target User

**Primary user:** Small laptop-rental shop operators in India handling counter checkouts and returns on a single shop-owned Android phone.

When a rented laptop returns with a mark on the lid, counter disputes turn into guesswork: *"Was this scratch already there?"* Today, staff shoot quick gallery photos or long clips under shop lighting, then spend minutes hunting through files—often finding blur or ceiling glare hiding the spot.

Crucially, **every checkout adds work**, whereas **only some returns involve disputes**. An inspection workflow only delivers net value if time saved and errors prevented on disputed returns outweigh any extra seconds added across clean checkouts.

---

## 2. Scope & Product Boundaries (V1)

* **Single device:** One shop-owned Android phone used at both checkout and return.
* **Single surface:** **Laptop lids only** in the initial prototype (full laptop bodies, cameras, lenses, and broader rental gear sit on the post-V1 roadmap).
* **Dispute-triggered return capture:** Every rental gets a guided checkout photo; **return alignment and recapture run only when a staff member notices or disputes a mark at return** (unless a shop's own baseline policy requires photographing every return, in which case both arms follow that policy). Clean returns pay zero return-capture overhead.
* **Human operator decides:** PakkaProof surfaces side-by-side original evidence, spatial correspondence confidence, and explicit uncertainty. It never issues autonomous liability verdicts or claims cryptographic proof of real-world ownership.

---

## 3. How PakkaProof Works & What AI Contributes

PakkaProof pairs phone-guided repeatability with **explicit AI inference** rather than relying solely on classical image heuristics:

1. **Guided Checkout Capture (On-Device Gate):**
   At checkout, the live camera screens for gross motion blur, severe full-frame glare, and lid framing before saving. Overall acceptance still permits localized specular highlights (e.g., under counter lights) so clean rentals are not bogged down in endless retakes.
2. **Dispute-Triggered Ghost-Overlay Realignment (Phone-Guided Viewpoint):**
   Only when a return triggers a mark check, the operator pulls up that rental's checkout photo on the same shop phone. A translucent outline overlays the camera preview to guide matching viewpoint and distance for the return capture.
3. **AI Region Correspondence & Nearby-Mark Disambiguation (AI Inference #1):**
   The operator taps the disputed mark at `(x, y)` on the return photo:
   * *Inputs:* Checkout lid image, return lid image, and tapped return coordinates `(x, y)`.
   * *AI Mechanism:* Learned local visual feature matching (lightweight keypoint/patch descriptors with geometric verification, running on-device or hybrid) maps `(x, y)` to `(x', y')` on the checkout lid, produces a spatial correspondence confidence score, and evaluates nearby similar marks to prevent conflating distinct scratches.
   * *Decision Impact:* If geometric correspondence fails or nearby features remain genuinely indistinguishable, PakkaProof refuses a false match via `Insufficient evidence` rather than locking onto a neighboring scratch.
4. **AI Usability & Visual-Change Classification (AI Inference #2):**
   * *Inputs:* The aligned unedited Before/After crop pair plus local glare/contrast readings around `(x', y')`.
   * *Outputs:* Side-by-side original crops classified under three states:
     * **Previously visible** — matching mark corroborated at the aligned checkout coordinates.
     * **Possible new change — review required** — aligned checkout location is clear and unobstructed; human review requested.
     * **Insufficient evidence — cannot determine** — localized glare, micro-blur, low contrast, or spatial ambiguity prevents reliable confirmation.

---

## 4. Three-Part Live Demonstration Plan (A/B + Refusal Centerpiece)

The live demonstration on a physical phone centers on the **nearby-scratch A/B challenge** plus an explicit refusal case:

1. **Tap existing scratch A** (on a return lid with visually similar new scratch B nearby under changed lighting) → recovers A's exact checkout coordinates (`Previously visible`).
2. **Tap adjacent new scratch B** → flags `Possible new change — review required` and **never presents A as evidence that B previously existed**.
3. **Inspect genuinely obscured corner** (accepted checkout photo with localized specular reflection over the disputed region) → refuses an unsupported conclusion (`Insufficient evidence — cannot determine`).

---

## 5. Why Phone-First & iQOO 16 Fit

* Inspections happen physically over the counter device, not at a desktop.
* Live capture checks and ghost-overlay viewpoint guidance depend directly on the Android camera; per official FAQ, AI inference may execute on-device, in cloud, or hybrid, shifting heavy feature matching/inference on-device where helpful for offline speed and HackTracker efficiency at the Final.

---

## 6. Real Counter Baseline

For a small Indian laptop-rental shop, the sharpest practical alternative to beat is **standardized checkout photography inspected with ordinary phone gallery pinch-to-zoom** (alongside the shop's current photo/video habits). PakkaProof does not rely on claims about distant enterprise fleet software; our validation gate tests directly whether **automated spatial correspondence + explicit refusal on localized glare/ambiguity** beats both existing habits and standardized gallery zoom on conclusive dispute throughput per staff-hour.

---

## 7. Pre-Code Validation Plan (Gate Before Building Round 2 App)

**Round 2 Android app coding is held until a controlled, blinded operator trial passes** at a real laptop-rental counter (uncoached operator, physical Android phone, test laptops, reversible marks) comparing **three arms**:
1. **Existing shop practice** (timed: capture, storage, retrieval, gallery search/video scrubbing, decision)
2. **Standardized checkout photography + gallery zoom** (timed: framing, retakes, retrieval, manual zoom, locating region, decision)
3. **PakkaProof manual simulation** (timed: record association, capture gate & retakes, retrieval, dispute-triggered ghost realignment & recapture, **operator's own manual region positioning using a standard grid/overlay tool**, refusal handling, decision — **all preparation and alignment seconds counted, zero pre-cropped shortcuts**)

**Blinding, Clean-to-Disputed Mix & Counterbalancing:**
* **Empirical rental mix (direct or weighted):** Record the participating shop's observed clean-to-disputed return ratio and maximum acceptable checkout overhead per clean rental **before** the trial begins. If disputes are rare enough that replicating the exact ratio physically would consume the short prototype window (Dec 16–20), measure clean-rental checkout/return times and disputed-rental resolution times separately and weight total elapsed staff time by the shop's observed clean-to-disputed ratio.
* **No cross-arm memory leakage:** Rotate distinct matched mark sets and lid assignments across the three comparison arms (counterbalanced order, blinded rental IDs) so the operator cannot memorize scratch positions from earlier arms.

**Disputed & Ambiguity Test Cases Mixed into the Trial:**
* `3` cases: existing mark, changed lighting
* `3` cases: existing mark, changed camera angle
* `3` cases: newly introduced reversible mark
* `3` cases: accepted overall checkout image whose disputed corner has localized specular glare / insufficient detail
* `2` decisive **nearby-scratch A/B disambiguation pairs**: checkout contains scratch **A**; return retains **A** plus a visually similar nearby mark **B** with independently recorded ground-truth coordinates:
  * Tap **B** → must never cite **A** as evidence that **B** existed previously (`0` wrong-mark conflations).
  * Tap **A** (under clear conditions) → must positively recover **A**'s original location (`Previously visible`), proving real correspondence rather than blanket `Insufficient evidence` refusals.

**Strict Go/No-Go Criteria:**
1. **Conclusive throughput per staff-hour (refusals excluded from numerator):** Record the **operator's final determination** (not merely the AI's `Possible new change — review required` recommendation). Count **only correct, conclusive operator determinations** in the resolved-disputes numerator; unresolved human reviews and `Insufficient evidence` refusals must stay inside **total elapsed staff time** (denominator), with correct refusals reported separately as a safety metric. PakkaProof must achieve **strictly more conclusive, accurate resolutions per total staff-hour** than **both** baselines, **with zero accuracy deterioration** and **within the shop's pre-agreed checkout overhead ceiling**.
2. **Zero false accusations & zero wrong-mark matches:** `0` unchanged lids flagged as new damage; `0` new marks falsely called `Previously visible` (including nearby-mark **B** never matched to **A**); at least one clear nearby-mark **A** positively recovered; `3/3` localized-glare cases classified `Insufficient evidence` (reported as safety refusals, not conclusive resolutions); `100%` of unambiguous answerable cases resolved accurately.

**Telemetry Collected Later on Real Android Hardware (Round 2):**
* Repeat the controlled comparison with the automated Android pipeline during Round 2, measuring automated spatial registration error, nearby-mark discrimination, inference latency, real checkout rejection/retake burden, and end-to-end decision accuracy on physical Android hardware.

---

## 8. Unverified Hypotheses & Roadmap

* **Unverified hypotheses (not claimed as proven):** Capture speed, automated registration accuracy, small-shop willingness to pay / monthly pricing, operator adoption, and net dispute savings.
* **Post-V1 Roadmap:** Expand from laptop lids → full laptop surfaces → cameras, lenses, and general rental equipment; evaluate optional local tamper-evident metadata once counter repeatability is proven.
