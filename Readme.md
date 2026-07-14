# Foldable Portable Gantry Crane — 80 lb Humanoid Robot Service Crane

<!-- After uploading assets/gantry_crane_demo.mp4 via a GitHub issue/PR comment, replace the line below with the real CDN URL (e.g. https://github.com/user-attachments/assets/xxxxxxxx-...) -->

https://github.com/user-attachments/assets/REPLACE-WITH-REAL-URL

> [View CAD on Onshape](https://cad.onshape.com/documents/eab738cb09512112b942656b/w/6f2362a4873288566e4dc33d/e/5185ef7a138574192b09f543?renderMode=0&uiState=6a55a86cb4b1578a86c90bdb)

CAD: `gantry_crane.py` (parametric build123d source) → `gantry_crane.step`
Pose as modeled: beam underside at 1900 mm (mid setting).

## 1. Ratings and key specifications

| Item                           | Value                                                                        |
| ------------------------------ | ---------------------------------------------------------------------------- |
| Payload (robot)                | 80 lb (36 kg)                                                                |
| Rated working load limit (WLL) | 300 lb (136 kg) — ≥ 5:1 margin over payload; matches trolley/hoist class     |
| Under-beam hook height         | 1600–2200 mm, 13 positions, 50 mm pitch                                      |
| Clear span between masts       | 1306 mm (mast centers 1370 mm)                                               |
| Overall footprint              | 1600 mm (along beam) × 1211 mm (transverse)                                  |
| Trolley travel                 | ≈ 920 mm between bolt-on end stops                                           |
| Estimated total weight         | ≈ 38 kg; heaviest single module ≈ 13 kg (one mast unit, folded)              |
| Fabrication                    | Laser-cut flat/bent plate + drilled tube + Grade 5 hardware. **No welding.** |

**Folding / transport:** pull 2 web bolts per head → lift beam out of the cheek plates.
Pull one detent pin per leg and per brace → legs fold flat against the mast. Retract inner
tube. Result: one 1.6 m beam (with trolley) + two ≈ 1.25 m mast bundles. Fits a car trunk/back seat.

## 2. Structural verification (hand calculations)

Material: 6061-T6, Fy = 240 MPa, E = 68.9 GPa. Loads at WLL = 300 lb (1334 N) unless noted.

**Beam bending (AA I-beam 3.00 × 2.50, Ix = 1.71 in⁴ = 71.2 cm⁴, S = 18.7 cm³):**
center point load, span L = 1370 mm: M = PL/4 = 457 N·m → σ = 24.5 MPa → **SF = 9.8 on yield
at WLL** (SF ≈ 7.3 at 5× the 80 lb payload). Deflection δ = PL³/48EI = **1.5 mm at WLL**
(0.4 mm, L/3400, at the 80 lb payload). Lateral-torsional buckling is not governing at this
stress level and span; the trolley loads the bottom flange (stabilizing).

**Telescoping column (inner tube 2×2×1/8):** I = 23.0 cm⁴. Euler load with conservative
pinned-pinned L = 1000 mm: Pcr ≈ 156 kN vs. 0.8 kN per mast at WLL → not a governing mode.
Minimum tube engagement is 400 mm (6.3× tube width) at full height.

**Height pin (3/8" Grade 5, double shear through both tubes):** per-mast load ≈ 820 N
(WLL/2 + frame). Pin double-shear capacity ≈ 54 kN. Wall bearing: 820 N / (9.5 × 3.18 × 2) mm²
= 13.6 MPa vs. ≈ 360 MPa bearing allowable → **SF > 20**.

**Leg bending (1.5×1.5×1/8, S = 4.78 cm³):** leg is pinned at the gusset pivot, positively
locked at r = 150 mm, and braced at r = 400 mm. Cantilever below the brace ≈ 162 mm:
M ≈ 420 N × 0.134 m = 56 N·m → σ = 11.7 MPa → **SF > 20**; with 2× dynamic factor still > 10.

**Transverse tipping:** wheelbase 1101 mm. With load on the beam centerline, the lateral
force at hook height (1.9 m) needed to reach the tipping line is ≈ 480 N (≈ 110 lbf) at full
WLL — do not side-pull; lift with casters locked (see §6).
**Longitudinal tipping:** the load always stays between the mast caster lines (end stops
prevent the trolley from passing the heads).

**Head joint:** vertical load bears directly on the inner-tube top face (metal-to-metal);
the four 3/8" bolts per head (2 through the mast, 2 through the beam web, 170 mm × 85 mm
bolt-group spread) carry only moment/uplift — bolt shear utilization < 5% at WLL.

## 3. Bill of materials (est. 2026 US prices, with sourcing links)

Metal stock: McMaster-Carr carries every profile but at a 30–50% premium; the metals
distributors linked below (Online Metals, FastMetals, or a local supplier / Coremark /
Midwest Steel & Aluminum) are cheaper for full sticks. Hardware and pins: McMaster is the
easy one-stop shop. McMaster part pages are dynamic, so links go to the filtered category —
apply the size filter listed in the Spec column.

| #   | Item                  | Spec                                                                                                                                               | Qty | Est.       | Source                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --- | --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Beam                  | 6061-T6 Aluminum Association I-beam 3.00" × 2.50" × 0.15", 6 ft, cut 1600 mm                                                                       | 1   | $85        | [Online Metals #13207](https://www.onlinemetals.com/en/buy/aluminum/3-x-2-5-x-0-15-aluminum-i-beam-6061-t6-extruded-aluminum-association/pid/13207) · [McMaster 6061 I-beams](https://www.mcmaster.com/products/i-beams/material~6061-aluminum/)                                                                                                                                                                                                                                                        |
| 2   | Outer masts           | 2.5" × 2.5" × 1/8" 6061-T6 sq. tube, 2 × 1200 mm (one 8 ft stick)                                                                                  | 2   | $58        | [Online Metals #18018](https://www.onlinemetals.com/en/buy/aluminum/2-5-x-0-125-aluminum-square-tube-6061-t6-extruded/pid/18018) · [McMaster 6061 rect. tube](https://www.mcmaster.com/products/rectangular-tubing/material~6061-aluminum/)                                                                                                                                                                                                                                                             |
| 3   | Inner masts           | 2" × 2" × 1/8" 6061-T6 sq. tube, 2 × 1000 mm (one 7 ft stick)                                                                                      | 2   | $50        | [FastMetals 2×2×.125](https://fastmetals.com/products/2-x-2-x-125-wall-square-tube-6061-t6) · same McMaster category                                                                                                                                                                                                                                                                                                                                                                                    |
| 4   | Legs                  | 1.5" × 1.5" × 1/8" 6061-T6 sq. tube, 4 × 620 mm (one 9 ft stick)                                                                                   | 4   | $40        | [Online Metals sq. tube 6061](https://www.onlinemetals.com/en/buy/aluminum-square-tube-6061) (pick 1.5" × .125")                                                                                                                                                                                                                                                                                                                                                                                        |
| 5   | Diagonal braces       | 1" × 3/16" 6061 flat bar, 4 × 450 mm                                                                                                               | 4   | $12        | [McMaster aluminum bars](https://www.mcmaster.com/products/aluminum-bars/) or any distributor above                                                                                                                                                                                                                                                                                                                                                                                                     |
| 6   | Gusset plates         | 1/4" 6061 laser-cut, 480 × 220 mm octagon — top corners cut 70 mm parallel to the braces, bottom corners 30 mm (limited by lock-pin edge distance) | 4   | $68        | [SendCutSend](https://sendcutsend.com) or [OSH Cut](https://oshcut.com)                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 7   | Cheek plates          | 1/4" 6061 laser-cut, 240 × 230 mm, 60 mm chamfered bottom corners                                                                                  | 4   | $36        | same laser vendor, nest with #6                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 8   | Foot brackets         | 3/16" mild steel laser-cut + one 146° brake bend (R6)                                                                                              | 4   | $36        | SendCutSend/OSH Cut with bending service                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| 9   | Casters               | 4" total-lock (wheel + swivel brake) plate casters, ≥ 300 lb each                                                                                  | 4   | $32        | [McMaster locking casters](https://www.mcmaster.com/products/locking-casters/) (pricier) · [ServiceCaster total-lock 4"](https://shop.servicecaster.com/4-inch-bolt-hole-Total-Lock-Caster-poly-wheel-p/scc-bhttl20s414-ppub-m.htm)                                                                                                                                                                                                                                                                     |
| 10  | Beam trolley          | 1100 lb (0.5 t) push trolley, adjustable 2.5"–5.5" flange                                                                                          | 1   | $33        | [VEVOR 0.5 t trolley](https://www.vevor.com/push-beam-trolley-c_10446/vevor-manual-trolley-1100-lbs-0-5-ton-load-capacity-push-beam-trolley-with-dual-wheels-adjustable-for-i-beam-flange-width-2-5-to-5-5-heavy-duty-alloy-steel-garage-hoist-for-straight-curved-i-beam-p_010185852115) · [Home Depot listing](https://www.homedepot.com/p/VEVOR-0-5-Ton-Manual-Trolley-1100-lbs-Load-Capacity-Beam-Trolley-2-5-in-to-8-in-Adjustable-Width-Push-Beam-with-Dual-Wheels-STXCBSFZDB0-5MX7PV0/323144485) |
| 11  | Detent pins           | 3/8" ball-detent quick-release: 2 × 4" (height), 4 × 3.5" (leg lock), 4 × 2.75" (brace)                                                            | 10  | $38        | [McMaster steel quick-release pins](https://www.mcmaster.com/products/steel-quick-release-pins/) / [detent pins](https://www.mcmaster.com/steel-detent-pins)                                                                                                                                                                                                                                                                                                                                            |
| 12  | Bolt kit              | 3/8"-16 Grade 5 zinc (×24, lengths 2.75"–5") + nylock nuts + washers; 16 × 5/16"-18 × 1" for casters                                               | —   | $42        | [McMaster hex head screws](https://www.mcmaster.com/products/hex-head-screws/)                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 13  | Spacers               | 3/4" OD × 3/8" ID aluminum unthreaded: 8 × 7.1, 8 × 30.6, 8 × 12.7, 4 × 19.05, 2 × 63.5 mm                                                         | 30  | $18        | [McMaster spacers](https://www.mcmaster.com/products/spacers/) (or part off tube stock)                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 14  | UHMW wear tape        | 3 mm (1/8") adhesive-backed slippery tape, inner-tube glide pads                                                                                   | 1   | $10        | [McMaster UHMW tape](https://www.mcmaster.com/products/uhmw-polyethylene-tape/)                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 15  | Fold-retention straps | Velcro cinch straps                                                                                                                                | 2   | $4         | any hardware store                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|     | **Total**             |                                                                                                                                                    |     | **≈ $512** |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

Prices assume distributor stock for items 1–5; an all-McMaster order is more convenient but  
lands roughly $600–650 (their cut-stock premium applies to every stick).

## 4. Cut/drill list (fabrication)

All holes Ø10.0 mm for 3/8" hardware unless noted. All coordinates are in the CAD  
the STEP is the drilling master. **In the easy-build**  
**configuration (§3), everything below except the 6 beam-web holes is done by the tube**  
**laser vendor — this list then serves as the receiving-inspection checklist.**

- **Beam 1600:** 4 web holes at ±600/±770 from center (head bolts), 2 web holes at ±540 (end-stop bolts).
- **Outer tube 1200 (×2):** pin bore 50 mm below top (through both walls); 4 through-holes at
  y=±15, 450/530 mm above floor datum = 50/130 mm above tube bottom (gusset bolts).
- **Inner tube 1000 (×2):** 13 pin holes, 350–950 mm from bottom, 50 mm pitch (through both
  walls); 2 cross-holes 45/130 mm below top on the perpendicular axis (cheek bolts). Apply
  UHMW tape pads at inner-tube bottom and outer-tube mouth.
- **Legs 620 (×4):** one end mitered 34.1° from square; pivot, lock, and brace holes at
  r = 0/150/400 mm from the pivot hole; 2 foot-bracket holes at r = 460/515 normal to the
  mitered face.
- **Plates:** profiles + holes per STEP/DXF (gusset: pivot ±85, lock ±209, brace ±150, mast
  4×; cheek: 2 mast + 2 web holes; foot bracket: 2 leg holes + 4 × Ø8.4 caster holes, 76 × 45 pattern).

## 5. Assembly sequence (per mast, ≈ 20 min with two wrenches)

1. Bolt both gusset plates to the outer tube (4 × 3/8" × 4.5" through-bolts). These bolts sit
   below the inner tube's lowest travel — the telescope never hits them.
2. Pin each leg between the gussets: pivot bolt with two 12.7 mm spacers, then swing down and
   insert the deploy-lock detent pin.
3. Bolt the brace upper ends through the gusset pair (with the 63.5 mm gap tube), pin the
   lower ends to the legs through the 19 mm standoffs.
4. Bolt foot brackets to the mitered leg ends (2 bolts each), bolt on the casters (4 × 5/16").
5. Slide the inner tube in, set height, insert the height detent pin.
6. Stand both masts, drop the beam between the cheek plates so it seats on the inner-tube top
   faces, install 2 web bolts + spacers per end. Slide the trolley on first, then install the
   end-stop bolts.

## 6. Safety checklist (post in shop)

- WLL 300 lb. Never lift more. Inspect pins, bolts, and welds-free joints before each lift.
- Lock **all four** total-lock casters before lifting. Move the crane only with the load
  removed or the robot within 50 mm of the floor.
- Keep the load between the masts. No side-pulling (< 45° from vertical is still forbidden;
  hoist chain must be plumb). End-stop bolts must be installed whenever the trolley is on the beam.
- Both height pins fully seated (ball detent past both tube walls) and at the **same** hole
  index on both masts before lifting.
- Never stand under the suspended robot; use a spottersling rated ≥ 500 lb.

## 7. FEA validation plan (model is FEA-ready: closed solids, no welds to idealize)

1. **Beam + head case:** WLL point load at mid-span via the trolley wheel patches; constrain
   caster plate bolt circles. Verify σ_vm < 80 MPa (SF 3 on 6061-T6 yield) and δ < L/500.
2. **Racking case:** 0.15 × WLL lateral at hook height, along beam then transverse — checks the
   cheek bolt group and gusset sandwich; bolted joints as beam/fastener connectors, friction ignored.
3. **Leg/foot case:** 2× single-caster reaction (840 N) at one foot bracket, others free —
   checks leg bending below the brace and the bent-bracket knee.
4. **Buckling case:** linear eigenvalue on the inner tube at full 2200 mm extension; expect λ > 20.

Suggested acceptance: SF ≥ 3 on yield at WLL everywhere, first buckling λ ≥ 8, beam δ ≤ L/500.

## 8. Deviations / assumptions

- Casters and trolley are generic purchasable items modeled as dimensionally-correct
  envelopes (mounting pattern, wheel size, flange range verified); no vendor STEP files used.
- Bend radius on the foot bracket modeled sharp; specify R6 internal bend at fabrication.
- The trolley must be a screw-adjustable-width type to clamp the 63.5 mm flange securely.
