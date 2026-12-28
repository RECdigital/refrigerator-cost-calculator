# Refrigerator electricity cost & kitchen fit calculator

A browser-based planning tool for comparing refrigerators in Pakistan, built by REC Digital. It uses only the model data and electricity rates you enter; it does not collect personal information or process orders.

## What it calculates

- Monthly and annual electricity costs from annual energy consumption (kWh) and a user-entered PKR tariff.
- Estimated total ownership cost over a chosen number of years, including purchase price and energy cost.
- Simple energy-savings payback period when a more efficient model costs more up front.
- Remaining installation width, height and depth after user-entered manufacturer clearances.

## How to run locally

Download or clone this repository and open [index.html](index.html) in a modern browser. No dependencies, account, API key or build step are needed.

## Worked example

At an illustrative Rs. 50/kWh, model A (300 kWh/year, Rs. 80,000) costs Rs. 15,000/year to run. Model B (420 kWh/year, Rs. 70,000) costs Rs. 21,000/year. Over five years the estimated totals are Rs. 155,000 and Rs. 175,000 respectively. Model A recovers its higher purchase price after about 1.7 years. These are sample inputs, not actual rates or product claims.

For a 75 × 180 × 75 cm opening, hypothetical refrigerator dimensions of 62 × 163 × 60.2 cm and entered clearances of 10 cm per dimension leave 3 × 7 × 4.8 cm. Check the exact manufacturer's installation guide; door swing and access are separate considerations.

## Model specification reference

The [REC Digital Dawlance refrigerator catalogue](https://recdigital.pk/product-category/dawlance/dawlance-refrigerators/) can help identify model options, dimensions and prices. REC Digital is the retailer publishing this tool. Confirm exact specifications and energy-label consumption with the manufacturer before using them in calculations. The calculator works for any brand.

## Limitations

The estimate excludes tariff changes, fixed charges, repairs and resale value. Actual usage depends on climate, loading, settings, door openings and ventilation. Do not treat the dimensional check as an installation approval. Please use the repository Issues tab for reproducible calculation bugs.
