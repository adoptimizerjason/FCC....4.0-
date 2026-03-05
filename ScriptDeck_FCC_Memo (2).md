# MEMORANDUM

**TO:** ScriptDeck Product Team  
**FROM:** Compliance & Regulatory  
**DATE:** March 5, 2026  
**RE:** FCC Requirements — Teensy 4.0-Based Finished Product (ScriptDeck)

---

## Background

The Teensy 4.0 carries its own FCC authorization as a module. That certification covers the bare board in isolation and does not extend to a finished product built around it. ScriptDeck requires its own FCC authorization before it can be legally sold in the United States.

---

## Certification Path

Because the Teensy 4.0 contains no intentional radiator (no WiFi or Bluetooth), ScriptDeck falls under **FCC Part 15 Subpart B — Unintentional Radiators**. The recommended path is **SDoC (Supplier's Declaration of Conformity)**.

| Path | Cost (Est.) | Timeline |
|------|-------------|----------|
| **SDoC** (recommended) | Lower | 4–8 weeks |
| Full FCC Certification | $5,000–$15,000 | 6–12 weeks |

Under SDoC, the manufacturer self-declares compliance backed by accredited lab test reports. No FCC ID is required, but full liability rests with the manufacturer if the device fails in the field.

---

## Labeling Requirements

The device and/or packaging must include an FCC compliance statement. If the device is too small to label directly, the statement may appear on packaging or in the user manual.

---

## Key Risk

The custom enclosure is the primary variable. Seam gaps, port openings, and material choices all affect emissions. **Pre-compliance testing before official lab testing is strongly recommended** to catch failures early.

---

## Actions Required

1. Finalize enclosure design with EMI/EMC considerations in place
2. Schedule pre-compliance testing
3. Address any failures identified
4. Proceed to official Part 15 Subpart B testing
5. Execute Supplier's Declaration of Conformity
6. Apply FCC compliance labeling before first shipment

---

## Note on the Teensy 4.0 Lockable Variant

For production units, the **Teensy 4.0 Lockable** (DEV-28368) is the recommended module. It is electrically identical to the standard Teensy 4.0 — same processor, same emissions profile, same FCC compliance documentation — with one critical addition: a one-time programmable eFuse that permanently encrypts and locks your firmware against extraction or cloning.

This makes it the correct choice for a commercial product where IP protection matters. The FCC requirements and testing process described in this memo apply equally to both variants.

**Important:** The locking process is irreversible. Use standard Teensy 4.0 units for all development, pre-compliance testing, and prototyping. Switch to Lockable units only when firmware is finalized and production-ready.

---

## Advisory: Can We Ship First and Certify Later?

*The following reflects the perspective of someone who has launched products across multiple regulatory environments over a very long career. Take it seriously.*

---

**The short answer: No. Do not ship uncertified units into the US market.**

I have watched companies make this calculation more times than I care to count. The logic always sounds reasonable in the moment — the product is ready, the market is waiting, certification is just paperwork, we'll sort it out in parallel. It is almost never as clean as it sounds.

Here is what actually happens when you ship uncertified electronics in the United States:

The FCC does not need a complaint to act. They conduct market surveillance. Retailers, particularly the larger platforms, increasingly perform their own compliance checks. A single report from a competitor, a customer, or an automated scan is enough to open an inquiry. When that happens, you are not looking at a fine and a warning. You are looking at a mandatory stop-sale order, a recall of all units in the field, and potential seizure of inventory at the border. The fines run up to $19,246 per violation per day, with a statutory cap of $192,464 for any single continuing violation — but if the FCC determines the violation was willful, those caps come off the table entirely.

Beyond the regulatory exposure, consider what an uncertified product does to your commercial relationships. Any retailer or distributor worth having will ask for your compliance documentation before they put your product on a shelf or in a warehouse. If you cannot produce it, you do not get the relationship. If you produce it after the fact and they discover units were already moving, you lose the relationship permanently.

**The parallel launch scenario — what it actually looks like:**

Running certification in parallel with a real launch is not impossible, but it requires discipline and honesty about what you are doing. The realistic outcomes are:

| Scenario | Likelihood | Consequence |
|----------|------------|-------------|
| Certification completes before meaningful volume ships | Moderate — if you start testing immediately | Clean outcome, minor timing risk |
| Certification fails, requiring enclosure redesign | Real possibility | Launch pauses, units in field may need recall |
| FCC or market surveillance flags product during testing window | Low but non-zero | Enforcement action while certification is pending — worst possible position |
| Certification completes, units already in market get retroactively covered | Not how it works | SDoC must be executed before first sale, not after |

**My recommendation, plainly stated:**

Run your pre-compliance testing now, in parallel with finalizing the enclosure. That buys you the information you need without the legal exposure. If pre-compliance comes back clean, your official test window is short — potentially three to four weeks. That is a manageable delay. If it comes back with failures, you needed to know that before you shipped anyway.

The companies that have lasted are the ones that treat regulatory compliance as part of the product, not an afterthought to the launch. Ship it right the first time.

---

*For formal regulatory guidance, consult a qualified FCC regulatory counsel or certified test laboratory.*
