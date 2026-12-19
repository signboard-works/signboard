# Pricing

| | |
|---|---|
| **Status** | In review |
| **Proof of concept version** | V2.17 |
| **Last reviewed** | 2026-12-18 |

How the proof of concept prices a quote line, and the catalogue behind it. This bears directly on the [pricing engine](../../engineering/design/pricing-engine.md).

The proof of concept began by copying the business's current system. Every quote has a **calculation mode**:

- **Reference** copies the current system's behaviour, worked out from screenshots.
- **Improved** is the owner's corrected version, and the default for new quotes.

Two faults the owner found in the current system:

- printing charged once per line instead of per piece;
- contour cutting charging only its setup fee.

## The catalogue

| Record | Fields |
|---|---|
| **Material** | Type, which decides where it can be chosen: rigid sheet, roll, laminate, adhesive, accessory or ink. Also a free-text category, purchase size (sheet size or roll width and length, in mm), buy price, purchase area, cost per m², sell per m² and markup. A helper works out cost and sell per m² from the buy price, purchase area and markup. |
| **Labour rate** | Cost and sell, per hour or fixed. Six in the sample data: pre-press and job setup, artwork design, two kinds of production labour, field installation, and an installation call-out fee. |
| **Machine rate** | Charged by area, or by time. A time-based rate has a machine cost per hour (depreciation, power, tooling, maintenance), an operator cost per hour, a sell rate per hour, a setup fee, default setup minutes, default operator attendance % and a minimum charge. Its cost per hour is machine cost plus operator cost. |
| **Product** | A template for a kind of quote line. Category, minimum line charge, production labour hours per m², default pre-press hours, whether it is offered in the online shop, and for installation an hourly rate per staff member. Eight in the sample data: printed rigid sign, printed decals, custom item, field installation, CNC cutting, laser cutting or engraving, plain material cut to shape, and design services. |

Ink is not charged separately. Its cost is part of the printer's machine rate, and the two are kept in step.

Each product type has its own code in the proof of concept. A "formulas and modifiers" page lists the formulas the owner expects (area, perimeter, width, height, volume, fixed charge) and modifiers (complexity, double-sided, pre-press time, eyelets). It is a reference page only: nothing uses it yet. It shows the owner thinks of a product as formula-driven components plus named modifiers, which is the current system's model.

## Line types

A quote line is one product. It bundles all its components into one line on the customer's document, except installation, which is pooled (see [Installation](#installation)).

### Printed products (rigid signs, decals)

Inputs:

- width, height (mm) and quantity
- the materials: rigid sheet, print film, laminate (gloss or matt) and mounting adhesive
- cutting method
- double-sided
- complexity
- pre-press hours

```text
area      = width × height ÷ 1,000,000           (m² per piece, net: no bleed or waste)
faces     = 2 if double-sided, otherwise 1
sheet     = area × qty × sheet rate
film      = area × qty × faces × film rate
laminate  = area × qty × faces × laminate rate
adhesive  = area × qty × adhesive rate
pre-press = pre-press hours × setup labour rate     (once per line)
labour    = area × qty × labour hours per m² × complexity × production labour rate
            (hours × 1.5 if double-sided)
printing  = area × qty × faces × print rate + print setup fee
cutting   = time-based machine price, or area × qty × cutting rate + cutting setup fee
line      = the sum, raised to the product's minimum line charge if below it
```

- Each component has a cost and a sell; the line's cost and sell are their sums.
- There are **no quantity breaks**: the price rises in a straight line with quantity until the minimum applies.
- There is **no wastage, sheet yield or nesting**: material is charged on net area, so offcuts are not costed.
- The labour hours per m² are marked provisional: worked out from a one-square-metre example, not confirmed settings.

### Time-based machining (CNC and laser)

On a CNC or laser line, or as the cutting method of a printed or plain line. Minutes are entered for the **whole batch**, not per piece.

```text
hours = minutes ÷ 60 × complexity
cost  = hours × (machine cost + operator cost × attendance %)
        + setup minutes ÷ 60 × operator cost
sell  = the greater of the minimum charge, and setup fee + hours × sell rate
```

- The setup fee can be switched off per line; the setup minutes are still costed.
- Laser attendance is always 100%, for safety.
- A laser line needs a person to confirm "material and coatings are laser-safe". The confirmation is cleared whenever the material or operation changes.
- Some materials can't be lasered at all (PVC, vinyl, composite panel, polycarbonate and others), and the confirmation is blocked for them.
- The help text warns not to count the operator's time again as production labour.

### Plain material cut to shape

Unprinted rigid sheet, cut on the CNC or laser:

- the sheet charged by area × quantity;
- the cutting charged as above;
- the product's minimum line charge.

A line can't be sent until it has a material, a size, a cutting method and cutting time.

### Design services

Four time allowances:

- creative design;
- technical files for CNC;
- print-ready files;
- layout.

Each is rounded up to the next 30 minutes and charged at the artwork rate × complexity. A design line needs at least 30 minutes in total. Quantity is always 1. The customer's document lists the services, not the minutes.

### Custom item

A free-form line with cost and sell per unit, entered by hand, × quantity × complexity.

### Installation

- The installation product has a **call-out fee that includes the first hour on site**, and an hourly rate for each staff member after that.
- Any product line can say "installation required", with hours for the whole batch and a number of staff. Those hours are **pooled into one installation line per quote**: one visit, one call-out.
- The included first hour is shared across the pooled tasks in a fixed order. Reordering the lines doesn't change the price.

```text
sell = call-out fee
       + (total staff-hours − included staff-hours) × complexity × hourly rate
       + access equipment hire
```

- Access equipment (a choice of scissor lifts) is charged per day and passed on at cost.
- Complexity affects only the hours after the first. It never affects the call-out fee or the hire.
- A second installation line on the same quote is an "additional installation", with no call-out fee.
- The customer sees only standard wording ("minimum call-out fee includes the first 60 minutes on site, then per hour"), never the hours or crew.

### Complexity

Complexity is an internal multiplier from 0.01 to 3 that is never shown to the customer. It affects labour and machine time, plus both prices on a custom item. It never affects materials, setup fees, call-outs or hire.

## Totals and tax

- Line prices are before tax.
- The quote's subtotal is the sum of its lines.
- GST is 10% of the subtotal, calculated once rather than per line.
- The staff screen also shows the estimated cost, gross profit and gross margin % of each line and of the quote. These are never shown to the customer.
- A line priced below its cost shows a warning.

## Overrides and explanations

- Each line has a "pricing breakdown": every component with its quantity basis, cost and sell, then the total.
- Staff can override any component's cost or sell, or the whole line total. A component override is an absolute amount, so it stays the same when the size or quantity changes.
- Only an explicit line override can go below the minimum charge.
- Prices are recalculated from the catalogue every time a draft quote is opened, so a rate change reprices every draft. Converting a quote to a sales order freezes each line's price breakdown and description.

## Online shop preview

A configurator for customers, labelled demo only:

- **Inputs:** product, size, quantity, laminate and double-sided.
- **Price:** an instant price including GST, from the same pricing as staff quotes, with costs and rates hidden.
- **Products:** printed rigid signs and decals only.
- **Output:** a draft quote, with no checkout.

## What it means for the pricing engine

- **Products are templates made of components.** Each component is a rate (material, labour or machine) times a quantity formula, such as area, area × faces, area × hours per m², entered minutes, or a fixed amount.
- **Modifiers** such as complexity and double-sided change chosen components.
- **Minimums** apply at two levels: a machine's minimum charge and the product's minimum line charge. The two can both apply to one line.
- **Template-defined checks**, such as the laser-safe confirmation or the 30-minute design minimum, stop a line being sent.
- **Pooling installation across lines** is the one rule that doesn't fit a price worked out line by line. It needs its own design.

## Raised by this page

- Open questions [1](../../engineering/requirements/open-questions.md) (pricing methods), [2](../../engineering/requirements/open-questions.md) (overrides), [3](../../engineering/requirements/open-questions.md) (design billed separately), [5](../../engineering/requirements/open-questions.md) (installations), [7](../../engineering/requirements/open-questions.md) (online orders), and [14](../../engineering/requirements/open-questions.md) to [19](../../engineering/requirements/open-questions.md).
