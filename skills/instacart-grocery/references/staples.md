# Grocery Product Guide

This is a reference for matching a shopping list (usually the shared Alexa list) to the family's actual preferred brand/product — not a list of things to add automatically. Nothing here gets added to a cart unless it's on the shopping list, or the user asks for it directly. When preferences change or new shorthand needs mapping, suggest the edit to the user and change this file only if they agree. The skill reads it fresh each time.

Built from an analysis of 23 past Instacart "family order" receipts (Dec 2025–Jul 2026): 21 from DeCicco & Sons (Katonah) and 2 from Stop & Shop (Lavallette), plus corrections from actual use. Frequency notes are informational (how established a habit is), not a rule for what to add.

## Everyday basics — both retailers

| Item | Shorthand you might see | Notes |
|---|---|---|
| Spindrift Sparkling Water, Grapefruit | sparkling water, seltzer | Only flavor ever ordered — 13/23 orders |
| Pepperidge Farm Goldfish Cheddar Crackers | goldfish, crackers | 14/23 orders |
| Diet Coke Mini Cans | diet coke | 7/23 orders; often substituted when out of stock |
| Honest Kids juice boxes | juice boxes, kids juice | Fruit Punch most common; Berry Good Lemonade and Goodness Grapeness are fine rotating alternates |
| Mini Corn Muffins | corn muffins | 16/23 orders — the single most consistent item in the whole history |
| Organic bananas | bananas | Near-universal fresh staple |
| Fuji apples (organic where available) | apples | Near-universal fresh staple |
| Driscoll's Blueberries | blueberries | 13/23 orders |
| Organic mini cucumbers (Mucci Farms brand at DeCicco) | cucumbers | 13/23 orders |
| Grape/cherry tomatoes (NatureSweet brand at DeCicco) | tomatoes, cherry tomatoes, grape tomatoes | 11/23 orders |
| Organic broccoli | broccoli | 9/23 orders |
| A box of cereal | cereal | Brand rotates almost every time: Frosted Flakes, Post Honey Bunches of Oats, Post Honey Roasted, Lucky Charms, Cheerios, Kashi GO Protein have all appeared. Ask which one this time rather than assuming a fixed SKU |

## Regular items — both retailers, less than every time

| Item | Shorthand you might see | Notes |
|---|---|---|
| TATE'S Chocolate Chip Cookies | cookies, chocolate chip cookies | 12/21 DeCicco orders |
| Undercover Quinoa Crisps: Dark Chocolate + Sea Salt, and Milk Chocolate | undercover, undercover quinoa, quinoa snacks, undercover quinoa snacks | Kids' snack. **Default quantity: 2 bags**, ideally one of each. If only one of the two is available, add 2 of that one. Never any other variant (e.g. Pumpkin Spice, Blueberries), even if it's all that's in stock |
| Stouffer's Mac & Cheese (single-serve) | | 9/21 DeCicco, usually 2 per order. If the list just says "mac and cheese," ask whether Stouffer's (quick, freezer) or Beecher's (below) is meant |
| Beecher's Mac & Cheese | | 5/21 DeCicco. See note above — ask if "mac and cheese" is ambiguous |
| Beecher's Cheese Sticks | cheese sticks | 5/21 DeCicco |
| Boar's Head Yellow American Cheese (deli-sliced) | american cheese | 6/21 DeCicco, 1/2 S&S |
| Cracker Barrel Extra Sharp Cheddar Cheese Cracker Cuts | sliced cheddar | |
| Boar's Head Fully Cooked Bacon | bacon, cooked bacon | Confirmed preference — fully cooked, not raw/uncooked bacon |
| Land O Lakes Salted Butter | butter | |
| Nissin Top Ramen | ramen | |
| Bagel Bites Cheese & Pepperoni Mini Pizza Bagel Frozen Food Snacks | pizza bagels | |
| Schweid & Sons The Signature Blend (ground beef) | ground beef | 7/21 DeCicco, 1/2 S&S |
| Organic thin-sliced chicken breast | chicken, chicken breast | Bell & Evans or store-brand equivalent, whichever's available — available at either location |
| Pearls Ripe Olives | black olives, olives | 5/21 DeCicco |
| Yasso Frozen Greek Yogurt Bars | yasso, greek yogurt bars | 6/21 DeCicco |
| Cantaloupe chunks (or seasonal melon chunks) | melon, cantaloupe | 8/21 DeCicco |
| Nature's Garden Probiotic Yoggies (strawberry or mixed berry) | yogurt tubes, kids yogurt | 5/21 DeCicco, 1/2 S&S |
| Eggo Frozen Minis Pancakes | pancakes, eggo | 5/21 DeCicco, 1/2 S&S |
| Mission Flour Burrito Tortillas | tortillas | 3/21 DeCicco, 1/2 S&S |
| Turkey Hill Lemon Iced Tea | iced tea, ice tea | 4/21 DeCicco |
| BelGioioso Asiago Shredded Cheese | shredded cheese | 4/21 DeCicco. If "shredded cheese" could also mean cheddar, ask which |
| De Cecco pasta (orzo or acini di pepe) | pasta | 4/21 DeCicco |
| Organic black beans | black beans | Cento brand at DeCicco, Nature's Promise at Stop & Shop |
| Idahoan Buttery Homestyle Mashed Potatoes | mashed potatoes | |
| Rice-A-Roni Chicken Rice Mix | rice | |
| Sabrett Skinless Beef Frankfurters | hot dogs, franks | Likely a cookout favorite |
| Kettle Brand Sea Salt Potato Chips | potato chips, chips | |
| Bounty Paper Towels | paper towels | |

## Retailer-specific

Only DeCicco & Sons carries these — skip entirely at Stop & Shop rather than substituting something else.

| Item | Shorthand you might see | Notes |
|---|---|---|
| Frank Zurro's or Terranova Bakery Pane Di Casa Bread | bread, italian bread | DeCicco & Sons only — 6/21 orders. Stop & Shop doesn't carry a comparable bakery bread |
| Bibigo Frozen Mini Wontons Chicken & Vegetable Dumplings | dumplings, wontons | This brand and variant specifically. Likely DeCicco & Sons only |

## Seasonal / occasional

Only relevant some of the time — confirm with the user rather than assuming, since these depend on season or occasion, not just whether they're on the list.

- **Winter only (Dec–Feb):** Diamond Crystal Sno-Paws pet-safe ice melter
- **Taco night:** Old El Paso Taco Dinner Kit
- **Baking:** Ghirardelli Brownie Mix, King Arthur All-Purpose Flour
- **Protein, rotates:** frozen peeled & deveined shrimp, Aidells Smoked Chicken Sausage
- **Rotating kid meals:** Pop-Tarts Frosted Strawberry, Amy's Kitchen Cheese Enchilada
- **Household, as-needed:** Glad trash/recycling bags, Drano, Kleenex

## One-offs seen only once or twice

Not established staples — no strong preferred brand yet. If one of these shows up on a pasted list, just search the user's own wording rather than guessing a brand: Poland Spring water, Barilla whole-grain penne, Herb-Ox bouillon, Progresso cannellini beans, Schweid & Sons burger blend variants, Kings River mandarins, Blake's Organic Chicken Pot Pie, Reddi-wip, YoCrunch Oreo yogurt cups, Welch's fruit snacks, Bubbies mochi.
