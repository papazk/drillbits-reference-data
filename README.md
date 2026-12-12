# Drill Bits, Tap Drills & Fastener Reference Data (ANSI / ISO 2026)

Open, machine-readable engineering reference tables for **drill bit conversions**, **cutting & forming (roll) tap drill sizes**, **wood screw & lag bolt pilot holes**, **masonry / Tapcon concrete anchor holes**, **bolt clearance holes**, and **broken-bolt extractor / Helicoil / Time-Sert repair specs**.

Published under the **MIT License** by [DrillBitsPlus](https://drillbitsplus.com/).

## Interactive Tools & Printable Charts

- **Live Converter & Cutting vs. Forming Tap Calculator:** https://drillbitsplus.com/
- **1-Page Printable Garage & Machine Shop Wall Chart (US Letter):** https://drillbitsplus.com/wall-chart/
- **Broken Bolt & Helicoil / Time-Sert Rescue Calculator:** https://drillbitsplus.com/tools/broken-bolt-extractor-calculator/
- **4-in-1 Pilot Hole & Tapcon Anchor Calculator:** https://drillbitsplus.com/tools/pilot-hole-and-anchor-calculator/
- **2026 U.S. Drill Bit Sharpening & Tooling Index (Methodology & Benchmarks):** https://drillbitsplus.com/reports/2026-us-drill-bit-sharpening-and-tooling-index/
- **Zero-Tracking Embeddable Converter Widget:** https://drillbitsplus.com/embed/converter/

## Files Included

| File | Format | Records | Description |
| --- | --- | --- | --- |
| [`drillbits-ansi-iso-2026.json`](./drillbits-ansi-iso-2026.json) | JSON | 6 structured tables | Complete structured dataset: 223 drill sizes, 36 UNC/UNF/Metric tap specs, 12 wood screw & lag bolt pilots, 9 masonry/Tapcon anchors, 19 ASME/ISO bolt clearances, and 22 broken-bolt/Helicoil/Time-Sert specs |
| [`drillbits-ansi-iso-2026.csv`](./drillbits-ansi-iso-2026.csv) | CSV | 302 rows | Flat spreadsheet-ready master table combining all categories (`category,name,family_or_system,nominal_inch,nominal_mm,recommended_drill,notes`) |

## Standards Referenced

- **ASME B94.11M** — Twist Drills (Fractional, Number `#80`–`#1`, Letter `A`–`Z`)
- **ASME B1.1** — Unified Inch Screw Threads (UNC / UNF)
- **ISO 68-1** — ISO General Purpose Metric Screw Threads
- **ISO 2306** — Drills for Use Prior to Tapping Screw Threads
- **ISO 273** — Clearance Holes for Bolts and Screws
- **ASME B18.2.8** — Clearance Holes for Bolts, Screws, and Studs
- **ANSI B212.15** — Masonry Carbide-Tipped Drill Bits

## Quick Usage

### Python

```python
import json

with open("drillbits-ansi-iso-2026.json", encoding="utf-8") as f:
    data = json.load(f)

quarter_20 = next(t for t in data["tapDrills"] if "1/4-20" in str(t))
print(quarter_20)
```

### JavaScript / Node.js

```js
import fs from "node:fs";

const data = JSON.parse(fs.readFileSync("drillbits-ansi-iso-2026.json", "utf8"));
console.log(`Loaded ${data.drillSizes.length} drill sizes and ${data.tapDrills.length} tap thread specs.`);
```

## License

MIT License — free to use in CAD plugins, CNC macros, makerspace wikis, engineering spreadsheets, and open-source tools with attribution.
