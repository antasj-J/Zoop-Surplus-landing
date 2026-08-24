# Zoop — Branded Surplus Landing Page
### Product Requirements Document v1.0

---

## 0. The one thing this page has to do

Not sell discounts. **Kill the counterfeit suspicion.**

Every Indian 18–35 year old has seen "Nike 70% off" and mentally filed it under "first copy." Your discount is not the differentiator — the *believability* of your discount is. If a visitor leaves thinking "sounds fake," nothing else on the page mattered.

So the page is structured as a **proof chain**, not a sales funnel:

> Big brands, small prices → *here is exactly why it's cheap* → *here is why sizes are weird (and that's the proof)* → *here is why it has to be live* → *here is how you get in*

Discount is the hook. Provenance is the product. Exclusivity is the close.

**Second framing rule that must hold across every line of copy:** Zoop does not own this inventory. Zoop finds, verifies, and stages the vendors who do. We are the floor, the lights, and the distribution — not the warehouse. This is a trust asset, not a disclaimer. "We vet the vendor, you watch the stock" is more credible than "trust us, we sell real Nike."

---

## 1. Positioning shift from the current site

| | buyer.zooplive.com (current) | New page |
|---|---|---|
| Category | Sarees, kurtis, jewellery, home décor | Branded apparel, sneakers, fragrance |
| Audience | Value shopper, broad, family | 18–35, brand-fluent, self-buying |
| Buying reason | Price + variety | Brand access + scarcity |
| Trust question | "Will it look like the video?" | "Is this real?" |
| Tone | Warm marketplace | Drop culture / members-only |
| Hero proof | 50,000+ buyers, 100% free | Provenance and scarcity |

Treat this as a **different brand voice on the same logo**. Do not carry over the old site's copy, layout, or stock imagery. The one thing you should carry over: real buyer-count and order-count numbers, if they're strong — they cost nothing and they're the cheapest trust you own.

---

## 2. Success metrics

**Primary:** CTA conversion (app install *or* WhatsApp community join) — target ≥8% of sessions, ≥12% of sessions that scroll past Section 3.

**Secondary:**
- Scroll depth to Section 4 (Why Live) ≥ 55%
- Median time on page ≥ 45s
- Hero video/3D asset load < 2.5s on 4G

**Guardrail:** Bounce under 55%. If the hero is heavy and bounce climbs, the 3D is costing you more than it earns — ship the static fallback.

**The diagnostic metric that actually matters:** drop-off between Section 2 (why it's cheap) and Section 4. If people bail there, your provenance story isn't landing and no amount of design polish will fix it.

---

## 3. Audience notes

18–35, tier 1 and tier 2, phone-first, brand-literate. They know what a Lacoste croc costs at Select Citywalk. They also know Instagram is full of replica sellers with slick pages.

Three objections in their head, in order:

1. **"This is fake."** → Section 2 and 3 exist for this.
2. **"Even if real, it won't be my size / it'll be some ugly leftover."** → Own it. Turn it into the scarcity mechanic instead of hiding it.
3. **"Why do I have to watch a live? Just show me a catalogue."** → Section 4. The honest answer — limited, non-repeating stock — is also the most persuasive one.

Copy register: English-lead with Hinglish texture in CTAs and community-facing lines only. Do not write the hero in Hinglish for this TG — it reads down-market against premium brand names. Save "bhaiya price kya hai" energy for the WhatsApp funnel, not the landing hero.

---

## 4. Design direction

### 4.1 Colour system

Sampled from your logo file:

| Token | Hex | Role |
|---|---|---|
| `ink` | `#000000` | Dominant surface. ~70% of page area. |
| `zoop-yellow` | `#FFE039` | Signature accent. Highlight, price strikes, light pools, CTA. |
| `zoop-blue` | `#006EE5` | Secondary accent, links, badges on light surfaces. |
| `blue-lift` | `#4D9DFF` | Blue *only* for text/icons on black (see contrast note). |
| `smoke` | `#141414` | Section separation without leaving black. |
| `bone` | `#F2F0EA` | Rare light-section inversion. Use at most once. |

**Recommendation: go black-dominant.** Yellow-dominant reads playful and cheap — wrong for a page whose job is credibility. Black-dominant with yellow as a scarce, high-voltage accent reads like a drop. It also makes product photography pop, and you're going asset-heavy.

**Contrast constraints — hard rules, these will bite you:**
- `#FFE039` on `#000000` = **15.98:1**. Excellent. Use freely.
- `#FFE039` on white = **1.31:1**. Illegible. Never yellow text on white, ever. Yellow background + black text only.
- `#006EE5` on `#000000` = **4.36:1**. Fails AA for body text. Use `#4D9DFF` instead for any blue text on black.
- `#006EE5` on `#FFE039` = **3.66:1**. Large display text only, never body copy.

Give these to Stitch/Claude Design explicitly, or it will generate blue body copy on black and you'll only notice in a Lighthouse audit.

### 4.2 Typography

Deliberate contrast: your logo mark is round and playful. Let the page type be hard and mechanical. The tension is the identity.

- **Display:** a tight, expanded grotesque with weight. `Archivo Expanded` (700/800, free on Google Fonts) or `PP Neue Machina` / `Monument Extended` if you'll pay. Set in **sentence case, tight tracking (-2 to -3%)**, very large. Avoid `Anton` and `Bebas Neue` — every discount site in India uses them.
- **Body:** `Inter Tight` or `Satoshi` (Fontshare, free). 16–18px, 1.55 line height.
- **Utility / data:** `Space Mono` or `JetBrains Mono`. **This is the important one.** Set every size run, stock count, timer, MRP, and vendor ID in mono. Inventory that looks like *data* reads as real inventory. Prices that look like marketing read as marketing. This single choice does more authenticity work than a paragraph of copy.

### 4.3 Signature element — "The Tag"

Pick one memorable device and use it consistently. Recommendation: **the swing tag.**

A real brand tag — the cardboard hangtag with the barcode, the style code, the original MRP — is the most credible object in this entire business. It is physical evidence. So make it the page's structural motif:

- Section eyebrows render as small tag shapes, not plain labels.
- Product cards carry a tag in the corner: original MRP struck through in mono, Zoop price in yellow.
- On hover/tap, the tag lifts and rotates slightly (2–3°), the way a real tag hangs.
- One full-bleed macro photograph of an actual tag — barcode, style code, "MADE IN VIETNAM," original MRP — anchors Section 2.

That macro shot is worth more than any copy you can write. Budget for it.

### 4.4 Motion

Spend it in two places only, or the page starts feeling AI-generated:

1. The hero float and light pool (ambient, continuous, subtle).
2. Scroll-triggered reveal in Section 2, where the surplus explanation builds step by step.

Everything else: fast, functional, ≤200ms. Respect `prefers-reduced-motion` — swap the float for a static composite and the scroll builds for simple fades.

---

## 5. Section-by-section spec

---

### S1 — Hero

**Job:** Land the hook in 3 seconds, establish premium-not-cheap, get the CTA on screen.

**Headline direction.** Your line — "Never pay full price for your favourite brands again" — is good but long and negatively framed. Options to test:

- `Real brands. Surplus prices. Live only.` ← recommended, does all three jobs in six words
- `Never pay full price again.`
- `The brands you want. The prices nobody advertises.`
- `Factory surplus. Straight to your screen.`

**Subhead:** one sentence that pre-empts the fake question before they even ask it.
> Genuine factory surplus from verified vendors. Past seasons, limited sizes, sold live.

**Trust strip** — this needs care, because your strongest-sounding numbers are from a different business.

You have, at platform level: 50,000+ app downloads, 5,000+ orders delivered, 1,500+ sellers. You have, in surplus specifically: one verified partner doing crores in annual revenue.

**Split these into two tiers and never blur them.**

*Tier 1 — Zoop the platform (answers "will my order actually arrive?")*
`50,000+ downloads` · `5,000+ orders delivered` · `Ships pan-India`

These are logistics and scale claims. They're true regardless of category, and they answer the delivery objection cleanly. Frame them as **Zoop has been running since [year]** — an established platform entering a new category, not a new site with a big promise.

*Tier 2 — the surplus operation (answers "is this real?")*
`1 verified surplus partner` · `₹X crore of inventory` · `Every piece sourced from a single verified export surplus house`

**Do not put the 1,500 sellers number on this page.** It is the most dangerous figure you own here. It directly contradicts Section 6's verification story — nobody believes 1,500 vendors were individually authenticity-checked, and a reader who does the arithmetic concludes your vetting is theatre. It's also a fundamentally different vendor pool (ethnic wear sellers, not surplus houses). Leave it on the ethnic-wear site where it's a genuine strength.

**One partner is a better story than 1,500.** This is the same logic as the size runs in Section 3: constraint reads as credibility. "We work with one export surplus house we've verified, and everything you see comes from there" is a *stronger* authenticity claim than any large number, because it's specific and checkable. Lean into the singularity. Name the partner if they'll allow it. Photograph their warehouse. Put the owner on camera. A named, singular, visible source is the most persuasive thing you can offer a buyer who suspects counterfeits — and it costs you nothing you don't already have.

**CTA:** primary yellow button + secondary ghost. See Section 6 for which is primary.

**Visual — see Section 8 for the full build method.**

> **Important recommendation:** float **products**, not brand logos. Three or four hero objects — a sneaker, a perfume bottle, a folded shirt on its side, a pair of jeans — rendered/shot on black with a yellow light pool beneath each. Then run brand *wordmarks* as a small, single-colour, slow marquee at the base of the hero, framed as "brands that have come through Zoop."
>
> This is better design (product beats logo, always — you're selling objects not trademarks) *and* it's the version that survives Meta ad review and brand legal. See Section 9.

---

### S2 — Why it's this cheap

**Job:** Answer the fake question with a mechanism, not a promise.

Nobody believes "we get great deals." Everybody believes a supply chain. Show the chain.

**Format:** a three-beat scroll-triggered build. Minimal text, one strong visual per beat.

| Beat | Line | Visual |
|---|---|---|
| 1 | A brand orders 100,000 units from a factory in Tirupur or Vietnam. | Factory floor / cut-and-sew, real photography |
| 2 | The brand takes what it needs. Overruns, cancelled orders, and last season's stock stay behind. | Stacked cartons, brand markings visible |
| 3 | That surplus is legally sold on. Same factory. Same product. No retail markup. | The macro tag shot — barcode, style code, original MRP |

**The one paragraph of copy on this whole page** goes here, and it should be plain and unhurried:

> This isn't a discount. It's what happens to inventory that never reached a store. Same factories, same materials, same product — just made in a quantity the brand didn't end up needing, or in a season that's already passed. It never got a shelf, so it never got a retail price.

**Do not:** use stock photos of generic warehouses. Do not use illustration. This section lives or dies on real photography. If you cannot shoot it, licence real editorial images of garment factories — the specificity is the point.

---

### S3 — Limited sizes as proof

**Job:** Turn your biggest apparent weakness into your strongest authenticity signal.

**The insight to build around:** a counterfeiter can make any size you want, infinitely. A surplus vendor cannot. **Incomplete size runs are something only real surplus has.**

Say that out loud. It's the smartest thing on your page.

> **Headline:** We don't have your size in everything. That's the proof.
>
> **Body:** Counterfeits come in every size, always in stock. Surplus comes in whatever the factory had left. Some drops are all L and XL. Some have one pair of UK 9 and nothing else. We can't restock, because there's nothing to restock from.

**Visual:** a size-run grid in mono type. Available sizes in yellow, unavailable struck through in grey. Let it look like an inventory readout, not a size selector.

```
  S      M      XL     XXL
 ─╳─    ─╳─    ██     ─╳─          2 left
```

**Also fold in here — set expectations honestly:**
- Past-season and non-current styles
- Occasional minor factory marks on some pieces (state it — vendors should be disclosing this on-live anyway, and saying it upfront buys you enormous credibility)
- Not every brand every drop

Understating what you have makes the real stuff more believable. This section should feel like it's talking you *out* of buying, which is exactly why it works.

---

### S4 — Why it has to be live

**Job:** Justify the format. Convert "why can't I just browse" into "I need to be there."

Four beats, four reasons, presented as short cards with a supporting visual each. Recommended order — quality first, scarcity last, because scarcity lands harder once trust is established:

1. **See it before you buy it.** The vendor holds up the actual piece. Stitching, tag, sole, fabric, under a real camera. No catalogue photo can be doctored if you're watching it live.
2. **Ask anything, right now.** Fit, fabric, is it true to size — answered on-air by the person holding it.
3. **One piece, one buyer.** Most items are single-quantity. Whoever calls it, gets it.
4. **When it's gone, it's gone.** No restock, no waitlist, no "back in stock" email. It was never mass-produced for retail.

**Visual:** a mocked-up live screen — vendor mid-frame holding a shoe to camera, live chat scrolling, a stock counter ticking down, a "SOLD" stamp animating in. Make it feel like a real broadcast, not a UI mock. If you have real stream footage, use it.

---

### S5 — What comes through

**Job:** Show range without promising specific brands are always available.

Category rail, not a product grid — you're not selling from this page. Big photographic tiles:

`Men's shirts & tees` · `Jeans & trousers` · `Men's sneakers` · `Women's sneakers` · `Women's apparel` · `Fragrance`

Under it, the brand marquee if it wasn't in the hero. Phrase it as history, not inventory: **"Brands that have come through Zoop"** — past tense protects you when Nike isn't in this week's drop, and it's simply true.

---

### S6 — How Zoop works (the aggregator story)

**Job:** Explain the model in a way that makes the marketplace structure a trust feature.

This is the section most easily written wrong. Wrong: "we source the best deals for you." That makes you the seller and puts the counterfeit risk on your head. Right: you are the filter and the stage.

Three steps, in mono-numbered order (this is one of the few places where numbering is genuinely earned — it's a real sequence):

1. **We find the vendors.** Surplus houses, export units, and liquidators across India. Most of them have real stock and no way to reach buyers.
2. **We verify before they ever go live.** Sourcing documentation, physical stock check, sample verification. Vendors who can't show provenance don't get a stream.
3. **We give them the audience and handle the rest.** Streaming, payments, shipping pan-India, and support. You buy from a verified vendor, backed by Zoop.

Then the trust block. **Since the full authenticity guarantee isn't committed to yet, don't write it.** A promise you won't honour is worse than no promise — the first refund you refuse becomes a screenshot in a WhatsApp group, and in a business where the core objection is "this is fake," one credible accusation of bad faith is fatal.

Use a **process claim** instead. Process claims are cheaper to honour and, written concretely, are nearly as persuasive:

> **We know exactly where this comes from.**
> Every piece on Zoop's surplus drops comes from one verified export surplus partner. We've been to the warehouse. We've checked the sourcing documentation. We've verified stock against original factory records. Nothing goes live until we've seen it ourselves.

The specificity is what does the work. "We've been to the warehouse" is more convincing than "100% genuine guaranteed," because guarantees are what fakes advertise too.

**The commitment ladder — pick the highest rung you'll actually stand behind:**

| Rung | Claim | What it costs you |
|---|---|---|
| 1 | Verified sourcing, documented provenance | Nothing — you already do this |
| 2 | Not as described → replacement or credit | Low, bounded |
| 3 | Not authentic → full refund | Moderate |
| 4 | Not authentic → full refund + vendor delisted | The strong version |

**Worth reconsidering rung 3 or 4 now rather than later.** Counter-intuitively, the guarantee is *cheapest to offer today* — you have one vendor, known provenance, and controlled volume, so your exposure is bounded and you can actually predict it. It gets expensive and unpredictable later, at fifty vendors you know less well. If you're ever going to make the promise, making it while the risk is this containable is the moment. Model the downside on your current partner's return rate before ruling it out.

Whatever rung you choose, put your returns and refund policy behind a real, linked page. Given that no-returns was already your biggest conversion blocker on the ethnic-wear side, silence on this page will be read as the same answer.

**Consider a secondary vendor CTA here.** You need supply as much as demand, and surplus vendors will land on this page. A quiet "Have surplus stock? List with Zoop →" link serves that without competing with the buyer CTA.

---

### S7 — Getting access

**Job:** The velvet rope. This is your conversion moment — everything above was setup.

Frame membership, not download. Sell the *notification*, not the app.

> **Headline:** Drops aren't announced publicly.
>
> **Body:** Stock is limited enough that we tell the community first. Join, and you'll know what's dropping, which brands, and when the stream starts — before anyone else.

**Structure:**
- What you actually get, three lines, concrete: drop alerts before they go live · early access to selected drops · vendor and brand line-up in advance
- Primary CTA button
- Secondary CTA
- Live proof under the button: `2,847 members` / `Next drop: Thursday 8:30 PM` — a real countdown to a real scheduled drop is worth more than any copy here.

**Design note:** this is where the yellow should be at maximum intensity. If you've been disciplined with black everywhere else, a full yellow block here will feel like a door opening. That's the payoff of restraint.

---

### S8 — Reviews

**Job:** Third-party proof that the product arrives and it's real.

**Curate for the objection, not for the praise.** A review saying "loved it, great quality" is worthless here. A review saying "checked the tag and barcode against Nike's site, it's legit" is worth ten of them. Prioritise reviews that mention: verifying authenticity, unboxing, comparing to retail price, fit accuracy.

**Format:** UGC-first. Real screenshots, real unboxing photos, real WhatsApp messages (masked numbers), first name + city + what they bought. Buyer photos beat studio photos here — the slight amateurishness *is* the credibility.

Under it: aggregate rating, order count, delivery-time average.

---

### S9 — Sticky CTA + footer

Sticky bar appears after ~60% scroll. Single yellow button. Dismissible.

Footer: contact, WhatsApp, return/refund policy (link it, and make sure it exists — this page promises a refund guarantee), vendor onboarding, and the trademark line from Section 9.

---

## 6. Which CTA is primary?

Two candidates. Pick one, make the other visually subordinate — two equal CTAs converts worse than one.

- **App download** — higher LTV, push notifications, the drop happens in-app anyway, feeds your MMP attribution. But it's a heavier ask from a cold visitor.
- **WhatsApp community** — near-zero friction, works instantly on mobile, and the community itself becomes the scarcity engine. But you'll need a second conversion step to the app later.

**Answer this first, and it decides for you: does the surplus experience exist in the current app yet?**

You have 50,000 downloads of an app built for ethnic wear. If a 24-year-old comes for discounted Nike, installs, and opens to sarees and kurtis, you've spent your hardest-won conversion on a bad first impression — and you'll never get that install back. An app install is only valuable if the thing you promised is behind it.

So:

- **Surplus drops are already a distinct, findable surface in the app** → app can be primary.
- **Not yet, or it's mixed in with ethnic wear** → WhatsApp primary, unambiguously. Send them to the app only once there's something there for them.

**Second factor: drop frequency.** With one partner store, your cadence is probably weekly or slower. Push notifications are worth having only if you have something to push. An install that receives nothing for two weeks is a dead install — uninstalled or notification-muted, and you've burned the acquisition. WhatsApp holds a cold list far better than a dormant app does.

**Recommendation for launch: WhatsApp primary, app secondary and visually subordinate.** It gives you a warm, messageable list from day one, it's near-zero friction on mobile, and the community itself becomes the scarcity engine — the drop announcement lands somewhere people already are.

Then convert to app installs *from inside the community*, timed to a live drop, when the reason to install is concrete and immediate ("drop starts in 10 minutes, watch in the app"). That converts far better than a cold landing-page install button, and you keep the list either way.

Revisit once the community is a few thousand strong and drops are frequent enough to justify notifications.

---

## 7. Building the levitating hero — full method

Three viable routes. Read all three before choosing; route C is what I'd ship first.

### Route A — Spline (best quality-to-effort ratio)

Browser-based 3D, no Blender learning curve, exports straight to web.

1. **Get clean vectors.** Product silhouettes or logos as SVG. (If floating actual products, you'll instead import a 3D model — Sketchfab and Poly Haven have sneaker/bottle models, or photogrammetry-scan a real shoe with Polycam on your phone. Scanning your own product is both cheaper and more honest.)
2. **Extrude.** Import the SVG, apply Extrude (depth 15–30px), then Bevel (2–4px). The bevel is what catches light and reads as "3D" rather than "thick sticker." Without it everything looks flat.
3. **Material.** Metalness 0.3–0.6, Roughness 0.2–0.4. Glossy but not chrome — chrome looks cheap.
4. **The lighting rig.** This is the part that makes or breaks it:
   - **Rect Area Light below**, pointing up, colour `#FFE039`, high intensity. This is your "light from below" — it creates the yellow rim on the underside of each object.
   - **Directional light top-front**, cool white, low intensity, for form.
   - **Rect Area Light behind**, blue `#006EE5`, low intensity, for a rim separation against black.
   - **Emissive floor plane** in yellow at low opacity, so light appears to originate from the surface. Add a slight fog/haze for atmosphere.
   - Set the world background to `#000000` and turn ambient occlusion on.
5. **Float animation.** Spline's States + Transition. Object at Y and Y+20, loop, 4–6s ease-in-out, each object offset by ~0.8s so they don't bob in sync. Synchronised bobbing looks like a toy; offset looks like weightlessness.
6. **Interactivity.** Mouse-follow event with a small rotation range (±8°) and slight parallax. Restrained. Anything more and it feels like a demo, not a page.
7. **Export.** Either the Spline React/embed component (interactive, heavier) or — better — a rendered video/image sequence you composite yourself.

**Time:** 4–8 hours if you've never used it. **Cost:** free tier is workable.

### Route B — Three.js / React Three Fiber

Full control, real code, integrates cleanly with Antigravity. Same lighting logic, written by hand: `RectAreaLight` below, `MeshStandardMaterial`, `EffectComposer` with a `Bloom` pass on the yellow to make the light pool glow. Use `drei`'s `<Float>` helper for the bob and `<Environment>` for reflections.

Do this if you want the objects to react to scroll position, or if you'll reuse the scene across pages. Otherwise it's overkill for one hero.

### Route C — Fake it in CSS (fastest, most performant — start here)

The honest truth: on mobile, most visitors cannot tell a real 3D canvas from a well-composited PNG, and the PNG loads five times faster. Ship this first, upgrade to A or B if the metrics justify it.

1. **Bake the lighting into the images.** Render each object once in Spline/Blender with the rig above, export as transparent PNG at 2× with the yellow underlight already in the pixels. Or shoot the real products against black with a yellow-gelled strip light below and cut them out in Photoroom.
2. **Build the light pool in CSS.** Absolutely positioned div beneath each object:
   ```css
   .light-pool {
     background: radial-gradient(ellipse 60% 100% at 50% 50%,
       rgba(255,224,57,.55) 0%, rgba(255,224,57,.12) 45%, transparent 75%);
     filter: blur(48px);
     transform: scaleY(.35);
   }
   ```
3. **Add the contact shadow.** A second, smaller, darker ellipse. **This is the trick most people miss:** as the object floats up, the shadow must get *bigger and fainter*; as it descends, *tighter and darker*. Without that inverse relationship the object looks pasted on, not floating. Animate both in the same keyframe loop.
4. **Float.**
   ```css
   @keyframes float {
     0%,100% { transform: translateY(0) rotate(-1.5deg); }
     50%     { transform: translateY(-22px) rotate(1.5deg); }
   }
   ```
   Different `animation-duration` per object (5s / 6.5s / 7.2s) so they never sync up.
5. **Depth via parallax.** On mouse move, translate each layer by a different multiplier (0.02 / 0.045 / 0.07 of cursor delta). Different speeds = depth. Disable on touch.
6. **Glow.** `filter: drop-shadow(0 0 40px rgba(255,224,57,.25))` on the object itself.

**Time:** 2–3 hours. **Cost:** zero. **Performance:** excellent.

### Mobile rule, whichever route

Never ship a live 3D canvas to mobile on a page whose primary metric is conversion. Breakpoint it:
- **≥1024px:** interactive scene (A or B) or full CSS parallax
- **<1024px:** pre-rendered `webm` loop (~300KB) or static composite with CSS float only, no parallax
- **`prefers-reduced-motion`:** static composite, no animation at all

Preload the hero image with `fetchpriority="high"`. Target LCP under 2.5s.

---

## 8. Brand marks — the practical constraint

You're planning to render Adidas, Nike, CK, and Lacoste logos as large 3D hero objects. Worth knowing what that runs into before you build it, because it's cheaper to design around now than to rebuild after an ad account gets restricted:

**What's generally fine.** Naming brands to describe genuine goods you actually sell is normal retail practice — "Nike sneakers available in this drop" on a product listing is descriptive use, the same way any reseller operates.

**What draws fire.** Large, prominent, stylised logos in hero position read as *affiliation* rather than description. Two concrete consequences, both of which will cost you real money:
- **Meta and Google ad review.** Third-party trademarks in creative are a common disapproval trigger, and repeat flags escalate to account-level restrictions. Given you're running Meta CAPI and paid acquisition, this is the risk that actually bites — losing the ad account is worse than any legal letter.
- **Brand enforcement.** These specific brands run active monitoring on surplus and grey-market resale in India. A takedown notice is survivable; a payment-processor or app-store complaint is more disruptive.

**The design fix, which also happens to be the better design:**
- **Hero:** float the *products* — sneaker, perfume bottle, shirt, denim. Objects are more evocative than logos, they photograph better under your yellow underlight, and they carry zero trademark exposure.
- **Brand names:** a small, single-colour, low-prominence marquee, set in your own typeface as **wordmarks rather than official logo lockups**, framed in past tense — "brands that have come through Zoop."
- **Footer line:** *All products are genuine surplus sourced from verified vendors. Brand names and trademarks are the property of their respective owners. Zoop is not affiliated with, authorised by, or endorsed by these brands.*

Worth a short conversation with a trademark lawyer before you spend on paid acquisition — an hour of advice is cheap relative to a restricted ad account. Not legal advice on my end, just the operational pattern.

---

## 9. Asset checklist

**Highest-leverage thing in this entire document: get the assets before you design.** A visually-heavy page designed around placeholders and then filled with mediocre vendor photos will look worse than a text-heavy page designed honestly. Shoot first, design second.

### Must-have (page doesn't work without these)
- [ ] **Macro tag shot** — real brand hangtag, barcode, style code, original MRP legible. Section 2's anchor. Shoot on black, hard light, shallow depth of field.
- [ ] **3–4 hero product cutouts** — sneaker (3/4 view), perfume bottle, folded shirt, jeans. Black background, yellow strip light below, transparent PNG.
- [ ] **Factory / warehouse photography** — 3 images for Section 2's build. Real, not stock-generic.
- [ ] **Live stream stills or footage** — vendor holding product to camera. Section 4's proof.
- [ ] **6 category tiles** — real products, consistent lighting.
- [ ] **UGC reviews** — 6–8 real buyer photos with permission.

### Nice-to-have
- [ ] 10–15s hero loop video for mobile
- [ ] Unboxing clip
- [ ] Vendor portrait shots (huge for the aggregator story — a face makes a vendor real)

### Sourcing
- Half-day shoot with a product photographer: ₹15–30k in Delhi, and it will be the highest-ROI money you spend on this page.
- Cutouts: Photoroom or remove.bg, then clean edges manually — auto-cutouts leave halos on black backgrounds and it's very visible.
- Upscaling vendor-supplied images: Upscayl (free) or Topaz.
- **Never** use generic marketplace stock imagery. This audience has seen it and it signals dropshipper instantly.

---

## 10. Build pipeline

Your plan — Stitch/Claude Design → AI Studio → Antigravity — is sound. Refinements:

**Step 0 — Assets and copy first.** Lock the six must-have assets and the final copy before opening any design tool. Design tools generate around what you give them; give them real content and you get a real page.

**Step 1 — Design comp.** Stitch or Claude Design. Feed it: the exact hex tokens from §4.1, the type pairing from §4.2, the section list from §5, your real copy, and the reference sites. Be explicit that it's black-dominant, mobile-first, and that yellow is a scarce accent. Generate the mobile layout first — 90%+ of your traffic is mobile and desktop-first designs degrade badly.

**Reference sites worth feeding it:** Nike SNKRS (drop mechanics, scarcity UI), END. Clothing (product-led premium), Represent (black-dominant with a single accent), Superplastic (3D hero float). Don't reference discount marketplaces — you're deliberately not one.

**Step 2 — The hero is built outside all of these.** No AI design tool will produce the levitating scene. Build it in Spline (or render the PNGs) in parallel with Step 1, and drop it in at Step 4.

**Step 3 — Refinement in AI Studio.** Fix spacing, type scale, contrast violations. Check every blue-on-black instance against §4.1.

**Step 4 — Antigravity build.** Ask for:
- Each section as an independently rendered component, so you can reorder or A/B without a rebuild
- `next/image` or equivalent, AVIF + WebP, explicit width/height on everything to prevent layout shift
- GSAP ScrollTrigger + Lenis for the smooth-scroll and reveal work (this is what makes a page feel expensive)
- The hero fallback ladder from §7
- Analytics events wired from the start, not bolted on (§11)

**Step 5 — Audit before launch.**
- Lighthouse mobile ≥ 85 performance, 100 accessibility
- Real 4G test on a mid-range Android, not just your phone on wifi
- Every contrast pair checked
- Keyboard nav and visible focus states
- OG image and meta rewritten — the current site's meta still says sarees and kurtis

### Additional tooling

| Need | Tool |
|---|---|
| 3D scene | Spline (free tier) |
| Scan real products to 3D | Polycam (phone) |
| Micro-interactions | Rive or Lottie |
| Scroll animation | GSAP ScrollTrigger + Lenis |
| Cutouts | Photoroom |
| Image compression | Squoosh, or Cloudinary for delivery |
| Fonts | Fontshare (Satoshi free for commercial), Google Fonts |
| Contrast check | WebAIM Contrast Checker |
| Behaviour analytics | PostHog — session replay and scroll heatmap on this page from day one |
| Attribution | Meta CAPI + deep links (already in your stack) |
| Error monitoring | Sentry |
| Hosting | Vercel or Netlify |

---

## 11. Analytics events

Wire during the build. Name them consistently.

```
landing_view                { variant, referrer, device }
hero_cta_click              { cta_type: 'app'|'whatsapp', position: 'hero' }
section_view                { section_id, scroll_depth }   // fire once per section
surplus_explainer_complete                                 // finished the S2 build
size_grid_interact
live_demo_play
review_expand
access_cta_click            { cta_type, position: 'section7'|'sticky'|'footer' }
whatsapp_redirect
app_store_redirect
vendor_cta_click
exit_intent                 { max_scroll_depth }
```

The one funnel to watch daily: `landing_view` → `section_view[s2]` → `surplus_explainer_complete` → `access_cta_click`. If the drop-off is at the third step, your provenance story needs rewriting, not your CTA.

---

## 12. Copy bank

**Hero**
- Real brands. Surplus prices. Live only.
- Never pay full price again.
- Factory surplus. Straight to your screen.

**Provenance**
- It never got a shelf, so it never got a retail price.
- Same factory. Same product. No retail markup.
- This isn't a discount. It's a supply chain.

**Scarcity as proof**
- We don't have your size in everything. That's the proof.
- Counterfeits come in every size. Surplus doesn't.
- We can't restock. There's nothing to restock from.

**Live**
- One piece. One buyer.
- See it before you buy it — held up, on camera, right now.
- When it's gone, it's gone.

**Access**
- Drops aren't announced publicly.
- Join before the doors open.
- Community pehle, drop baad mein. *(Hinglish reserved for community-facing surfaces only)*

**Guarantee**
- Genuine, or your money back. Every piece, every vendor.

---

## 13. Open questions

Flagged inline above; the ones that materially change the build:

**Blocking — these gate the build:**

1. **Is surplus a distinct surface in the current app yet?** Decides the CTA (§6) and therefore the shape of Section 7. If the answer is no, WhatsApp is the only honest launch option.
2. **Which rung of the commitment ladder** (§S6) will you stand behind? Model it against your partner's actual return rate before defaulting to rung 1.
3. **Will the partner let you name and film them?** A named, visible source is the single most persuasive authenticity asset available to you, and you already have it. This is the highest-leverage yes in the document.

**Shapes the design:**

4. **Brand marks** — floating products (recommended) or floating logos? See §8.
5. **Drop cadence** — fixed schedule or opportunistic? A live countdown in Section 7 is worth far more than static copy, but only if it's real.
6. **Vendor CTA** — supply-side conversion on this page, or buyer-only? With one partner, a second surplus house is arguably worth more to you right now than another thousand buyers.

**Sequencing:**

7. **Asset budget and timeline.** Still the constraint that determines everything else — see §9.

**Resolved:**

- Trust strip numbers → two-tier structure, 1,500 sellers figure excluded (§S1)
- Guarantee → process claim for launch, commitment ladder for later (§S6)
- CTA → WhatsApp primary pending Q1 (§6)
