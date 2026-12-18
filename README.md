# YatraGo — Travel Booking App UI Concept for India

> **Concept work / portfolio project.** YatraGo is a fictional brand invented for this
> UI/UX case study. All hotels, prices, ratings, reviews and bookings in the prototype
> are made up for design demonstration. This is not client work, nothing here can be
> booked or paid for, and no real company is represented.

A mobile-first, single-file interactive prototype of a travel booking app designed
around how people in India actually plan trips: weekend getaways, family holidays,
UPI-first payments, and a strong dislike of surprise charges at checkout.

**Live prototype:** open [`index.html`](./index.html) in any browser — no build step,
no server, no internet needed.

---

## 1. The problem

Booking a domestic trip in India today usually means fighting a cluttered interface:

- **Hidden pricing** — a ₹1,999/night room becomes ₹2,800 at checkout after taxes and
  "convenience fees" appear on the last screen. Trust dies right there.
- **Filter fatigue** — budget and rating filters are buried behind multiple taps, so
  users scroll endless irrelevant listings.
- **Desktop-first design squeezed into a phone** — most Indian travellers book on a
  mid-range Android phone, often one-handed, often on patchy data.
- **Decision overload** — 40 near-identical hotel cards with no clear signals
  (rating, cancellation policy, total price) to choose between them.

**Design goal:** a traveller should go from "I want to go to Goa" to a confirmed
booking with a known total price in under two minutes, one-handed, without ever
being surprised by the bill.

## 2. Research assumptions

This is a concept project, so instead of claiming user research that never happened,
the design rests on explicitly stated assumptions (each is a hypothesis a real product
team would validate):

| # | Assumption | Design response |
|---|------------|-----------------|
| A1 | Most bookings happen on phones, one-handed, in short sessions | Mobile-first layout, thumb-reach bottom tab bar, large tap targets |
| A2 | Price surprise at checkout is the #1 trust killer | Full price breakdown (nights × rate, discount, 12% GST, total) shown **before** confirming |
| A3 | Travellers shortlist first, decide later | Wishlist hearts on every card, saved list in Profile, price-drop alert toggle |
| A4 | Budget is the primary filter for domestic trips | Price slider is a first-class control on the Stays screen, not hidden in a drawer |
| A5 | Free cancellation strongly influences choice | Labelled on cards, in detail view, and in the price summary |
| A6 | Users think in destinations & moods, not hotel names | Explore leads with destinations and mood chips (Beach, Mountains, Heritage…) |
| A7 | UPI is the default payment expectation | Checkout copy is UPI-first; mobile number collected for booking updates |
| A8 | Hindi/English mix is normal for the audience | Brand name "YatraGo" (yatra = journey) + plain, friendly English microcopy |

## 3. User flow

```
Explore ──► tap destination / mood / hero search ──► Stays (pre-filtered)
   │                                                    │
   │                                              search · price slider
   │                                              rating chips · sort
   │                                                    │
   └────────────── wishlist ♡ ◄──── hotel card ──► View ──► Detail sheet
                                                                │
                                        Step 1  Dates & guests  │
                                        Step 2  Review & confirm (full ₹ breakdown,
                                                guest name + mobile, offer code)
                                        Step 3  Success + Booking ID (YG-XXXXXX)
                                                                │
                                        Trips tab (view / cancel) ┘
Profile ──► wishlist, preferences (price alerts, weekend ideas), payment/language rows
```

Key flow decisions:

- **Search never dead-ends.** Hero search, destination cards and mood chips all land
  on the Stays screen with the query already applied and the result count announced.
- **Booking is a 3-step sheet, not 3 pages.** A bottom sheet (mobile pattern) keeps
  context — the hotel photo stays visible — with a progress bar and a Back button
  that preserves entered details.
- **Validation is inline and forgiving.** Check-out must be after check-in; the mobile
  field accepts a `+91` prefix; errors appear next to the action, in plain language.
- **Success gives a reference.** A booking ID (`YG-XXXXXX`) plus a summary, and the
  trip immediately appears under Trips with a cancel option.

## 4. Screens

| Screen | What it does |
|--------|--------------|
| **Explore** | Gradient hero with destination/date/guest search, mood chips, 8 trending Indian destinations (Goa, Jaipur, Manali, Alleppey/Kerala, Udaipur, Rishikesh, Coorg, Varanasi), offer banner with copyable code, top-rated stays, trust section |
| **Stays** | Live text search, max-price slider (₹999–₹12,000), minimum-rating chips (Any / 4.0+ / 4.5+), sort (recommended, price ↑, price ↓, rating), result count, empty state with reset |
| **Hotel detail / booking sheet** | Illustrated header, rating & reviews, amenities, then the 3-step booking flow: dates/guests → price summary with taxes & offer code (`YATRA40` = 10% off) → confirmation with booking ID |
| **Trips** | Confirmed bookings with dates, guests, total and cancel action; friendly empty state |
| **Profile** | Concept traveller profile, wishlist grid, preference switches (price-drop alerts, weekend ideas), payment/language/support rows |

Every hotel card shows: location, star category, rating pill + review count,
free-cancellation label, top amenities, struck-through original price, % off, and
per-night price — the decision signals from assumption A5/A2, without opening the detail.

## 5. Design decisions

- **Airy sky + sunset palette** (see design system below). Travel should feel like
  open sky and golden hour, not a banking app. Sky blue carries structure and trust;
  sunset orange is reserved for actions and offers, so the eye always knows what to tap.
- **Illustration over photography.** All scenery is inline SVG (beach, fort, houseboat,
  ghats, mountains…) over CSS gradients. Zero image downloads = instant load on slow
  networks, and the prototype works fully offline. Each destination/hotel scene type
  gets its own motif so cards are scannable by shape, not just text.
- **Bottom tab bar, floating.** Explore / Stays / Trips / Profile with live badges
  (wishlist count, trip count). Fixed within thumb reach on mobile; centred pill on desktop.
- **Cards with one job.** Destination cards navigate; hotel cards compare; trip cards
  manage. Consistent 20–22px radii and soft shadows keep the system calm.
- **Honest microcopy.** "Total to pay", "Free before check-in", "No hidden fees, ever"
  — and a visible concept disclaimer in the header, footer and checkout, because a
  portfolio piece should never pretend to be a real product.
- **Accessibility basics:** semantic landmarks, `aria-label`s on icon buttons,
  `aria-pressed` on wishlist hearts, labelled form fields, visible focus rings,
  `prefers-reduced-motion` support, and a live-region toast for feedback.

## 6. Design system

### Colour

| Token | Hex | Use |
|-------|-----|-----|
| `--sky` | `#0EA5E9` | Primary accents, links, focus rings |
| `--sky-dark` | `#0284C7` | Gradients, secondary buttons |
| `--sky-deep` | `#0C4A6E` | Headings, bottom nav, text emphasis |
| `--sky-soft` | `#E0F2FE` | Chips, amenity pills, input focus glow |
| `--sunset` | `#F97316` | Primary CTA, offers, active filter chips |
| `--sunset-2` | `#FF6B35` | CTA gradient start |
| `--sunset-soft` | `#FFF1E6` | Offer/disclaimer backgrounds |
| `--sand` | `#FFF7ED` | Price-summary panel |
| `--bg` | `#F2F9FD` | App background (pale sky tint) |
| `--ink` | `#0F2A3D` | Body text |
| `--muted` | `#5B7A8D` | Secondary text |
| `--line` | `#DCECF5` | Borders, dividers |
| `--green` | `#059669` | Ratings, free cancellation, success |
| `--gold` | `#F59E0B` | Star ratings |

### Typography

- **System font stack** (`-apple-system, "Segoe UI", Roboto, …`) — no web-font
  download, native feel on every device, instant render.
- Display headings: 800–900 weight, tight `-0.02em` tracking, fluid `clamp()` sizes.
- Labels/eyebrows: 700–800 weight, uppercase, `0.08em` letter-spacing.
- Prices use Indian digit grouping (`₹1,23,456` style via `en-IN` formatting).

### Components

- **Buttons:** sunset gradient primary (booking/search), sky gradient secondary,
  ghost outline tertiary; 14px radius, lift-on-hover.
- **Cards:** white, 20–22px radius, 1px pale border, soft sky-tinted shadow,
  `translateY(-4px)` hover.
- **Chips:** pill filters; filled deep-sky when active (moods), sunset when active (rating).
- **Inputs:** 1.5px border, 13px radius, sky focus ring; uppercase micro-labels above.
- **Bottom sheet modal:** slides up on mobile, centred dialog ≥700px; 3-step progress bar.
- **Badges & pills:** rating pill (green), offer tag (sunset), wishlist/trip count badges.
- **Toast:** deep-sky pill above the tab bar for save/copy/cancel feedback.
- **Empty states:** dashed-border panel, one clear recovery action (reset/explore).

### Layout

- Mobile-first single column; destination grid 2 → 4 columns, hotel grid 1 → 2 → 3
  columns at 760px / 1020px. Max content width 1120px.

## 7. Tech notes

- **One file:** `index.html` — HTML + CSS + vanilla JS, **zero external dependencies**
  (no CDN, fonts, images or libraries). Works offline by double-clicking the file.
- 12 fictional hotels across 8 Indian destinations; search/filter/sort/wishlist/booking
  all run client-side with in-memory state.
- Booking IDs are randomly generated (`YG-` + 6 chars); offer code `YATRA40` applies 10% off.
- Prices include a 12% GST line in the summary to model transparent Indian pricing.

## 8. What I would test next (if this were a real product)

1. Does showing the full total on the card (not just per-night) increase booking completion?
2. Price slider vs. preset budget chips ("Under ₹2,000") — which do users touch more?
3. Hindi language toggle placement and Hinglish microcopy comprehension.
4. Wishlist → booking conversion with price-drop alerts on vs. off.

---

*Designed and built as a UI/UX portfolio concept. Fictional brand, fictional inventory,
real interaction design.*
