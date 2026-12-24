# 002 - Battery

## Context

which battery fits under the pcb and how long it might last

## Alternatives

- AA or AAA, cylindrical lithium ion, coin cell
    - either too big, too little capacity or need replacing

## Decision

one Adafruit 258 (PKCELL LP-503562) per half. $19.90 for two before DigiKey ground shipping and tax.

## Rationale

- 3.7 V and 1,200 mAh nominal
- The manufacturer specifies 1,140 mAh minimum using a 4.2 V charge, 12 mA termination and 3.0 V discharge cutoff
- Allow up to 62.3 x 35.3 x 5.3 mm for the body, plus the 100 mm nominal lead and plug. The pack weighs 23 g
- Charge at 4.2 V CC/CV, up to 500 mA, within 0-45 deg C. The pack PCM provides cell protection
- measure usable capacity and runtime on the keyboard.

[Pack drawing and limits](https://cdn-shop.adafruit.com/product-files/258/C101-_Li-Polymer_503562_1200mAh_3.7V_with_PCM_APPROVED_8.18.pdf) | [Adafruit](https://www.adafruit.com/product/258) | [DigiKey](https://www.digikey.com/en/products/detail/adafruit-industries-llc/258/5054544)
