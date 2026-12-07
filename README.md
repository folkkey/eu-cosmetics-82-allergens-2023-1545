# EU Cosmetics 82 Fragrance Allergens Dataset & Python LIMS CLI (Commission Regulation (EU) 2023/1545)

[![PyPI CLI](https://img.shields.io/pypi/v/incishield?logo=pypi&label=pypi%3A%20incishield)](https://pypi.org/project/incishield/)
[![GitHub Release](https://img.shields.io/github/v/release/folkkey/eu-cosmetics-82-allergens-2023-1545?logo=github)](https://github.com/folkkey/eu-cosmetics-82-allergens-2023-1545/releases)
[![EU Regulation](https://img.shields.io/badge/EU%20Reg-2023%2F1545-059669)](https://inci.novaerp.vn/)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)](#python-lims-cli--library-incishield-on-pypi)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

Open, machine-readable JSON & CSV dataset of all **82 Annex III fragrance allergen labeling entries** under **Commission Regulation (EU) 2023/1545** (amending Regulation (EC) No 1223/2009) and companion zero-dependency Python LIMS CLI ([`incishield` on PyPI](https://pypi.org/project/incishield/)), maintained by **[InciShield](https://inci.novaerp.vn/)**.

## Free Browser-Local Compliance Tools (Zero Formula Upload)

Your cosmetic formulations and supplier SDS sheets never leave your browser RAM or local `IndexedDB`:

- **[82-Allergen Calculator & INCI Label Generator](https://inci.novaerp.vn/)** — Exact `%raw × %allergen / 100` math, automatic Annex III grouping summation, Leave-On (`0.001%` / 10 ppm) vs Rinse-Off (`0.01%` / 100 ppm) checks, and PIF Annex III CSV export.
- **[Essential Oil 82-Allergen Breakdown Calculator](https://inci.novaerp.vn/essential-oil-allergen-calculator/)** — Model natural essential oil dosages (Lavender, Sweet/Bitter Orange, Bergamot, Lemon, Peppermint, Tea Tree, Ylang-Ylang, Clove, Rose, Eucalyptus, Pine) with dual whole-extract + constituent terpene Annex III disclosure checks.
- **[PIF Annex III Allergen Declaration Generator](https://inci.novaerp.vn/pif-allergen-declaration-generator/)** — Generate Responsible Person & Safety Assessor CPSR/PIF Annex III allergen declaration tables and Art. 19(1)(g) compliant on-pack INCI ingredient blocks locally in browser RAM.
- **[Browser-Local Formula Vault (IndexedDB)](https://inci.novaerp.vn/vault/)** — Store cosmetic formulas privately in local browser storage with JSON backup/restore.
- **[EU 2026–2028 Deadlines Timeline](https://inci.novaerp.vn/timeline-2026-2028/)** — **July 31, 2026** (placing on EU market — already in force) & **July 31, 2028** (final shelf withdrawal).
- **[Compliance Playbooks (~9,200 words)](https://inci.novaerp.vn/guides/)** & **[LIMS Grouping Engineering Guide](https://folkkey.github.io/eu-2023-1545-82-fragrance-allergens-lims-guide/)** — Worked math for Lavender/Citrus/Pinene grouping rules, PIF checklists, and EU GPSR (Reg 2023/988).
- **6-Language Substance Pages (498 pages):** [English](https://inci.novaerp.vn/en/) · [Français](https://inci.novaerp.vn/fr/) · [Deutsch](https://inci.novaerp.vn/de/) · [Español](https://inci.novaerp.vn/es/) · [Italiano](https://inci.novaerp.vn/it/) · [日本語](https://inci.novaerp.vn/ja/)

## Python LIMS CLI & Library (`incishield` on PyPI)

Zero-dependency Python 3.9+ standard-library CLI embedding all 82 Annex III entries, isomer/botanical grouping aggregation (`Citral`, `Pinene`, `Rose Ketones`, `Terpineol`, `Camphor`, `Santalol`, `Citrus Aurantium Peel Oil`, `Lavandula Oil/Extract`, etc.), banned legacy `HICC / Lyral` detection, and JSON output for CI/PLM/LIMS pipelines.

Package on PyPI: **[https://pypi.org/project/incishield/](https://pypi.org/project/incishield/)**

```bash
# Run instantly with uvx (Astral uv) or pipx — zero dependencies
uvx incishield --product-type leave-on --formula "Aqua:85, Glycerin:5, Limonene:0.0025, Menthol:0.0015"

# Or install locally via pip
pip install incishield

# Leave-on facial serum audit (strict > 0.001% / 10 ppm threshold)
incishield --product-type leave-on --formula "Aqua:85, Glycerin:5, Niacinamide:4, Parfum:0.3, Limonene:0.0025, Menthol:0.0015"

# Rinse-off cleanser audit (strict > 0.01% / 100 ppm threshold) with JSON output
incishield --product-type rinse-off --formula "Aqua:82, Coco-Glucoside:12, Glycerin:4, Limonene:0.015, Citral:0.004" --json
```

## Files Included

- [`data/eu-2023-1545-allergens-82.json`](./data/eu-2023-1545-allergens-82.json) — Structured JSON of all 82 entries + 10 essential oil allergen composition presets.
- [`data/eu-2023-1545-allergens-82.csv`](./data/eu-2023-1545-allergens-82.csv) — Flat RFC 4180 CSV for Excel / Google Sheets / Python pandas / PIF checklists.

## All 82 Annex III Fragrance Allergen Entries

| Annex III Ref | INCI / Substance | Official Grouping Label | Primary CAS | Cohort |
| :--- | :--- | :--- | :--- | :--- |
| Annex III/45 | [Benzyl Alcohol](https://inci.novaerp.vn/en/allergen/benzyl-alcohol/) | `Benzyl Alcohol` | 100-51-6 | Legacy 26 |
| Annex III/67 | [Amyl Cinnamal](https://inci.novaerp.vn/en/allergen/amyl-cinnamal/) | `Amyl Cinnamal` | 122-40-7 | Legacy 26 |
| Annex III/69 | [Cinnamyl Alcohol](https://inci.novaerp.vn/en/allergen/cinnamyl-alcohol/) | `Cinnamyl Alcohol` | 104-54-1 | Legacy 26 |
| Annex III/70 | [Citral](https://inci.novaerp.vn/en/allergen/citral/) | `Citral` | 5392-40-5, 141-27-5 | Legacy 26 |
| Annex III/71 | [Eugenol](https://inci.novaerp.vn/en/allergen/eugenol/) | `Eugenol` | 97-53-0 | Legacy 26 |
| Annex III/72 | [Hydroxycitronellal](https://inci.novaerp.vn/en/allergen/hydroxycitronellal/) | `Hydroxycitronellal` | 107-75-5 | Legacy 26 |
| Annex III/73 | [Isoeugenol](https://inci.novaerp.vn/en/allergen/isoeugenol/) | `Isoeugenol` | 97-54-1, 5932-68-3 | Legacy 26 |
| Annex III/74 | [Amylcinnamyl Alcohol](https://inci.novaerp.vn/en/allergen/amylcinnamyl-alcohol/) | `Amylcinnamyl Alcohol` | 101-85-9 | Legacy 26 |
| Annex III/75 | [Benzyl Salicylate](https://inci.novaerp.vn/en/allergen/benzyl-salicylate/) | `Benzyl Salicylate` | 118-58-1 | Legacy 26 |
| Annex III/76 | [Cinnamal](https://inci.novaerp.vn/en/allergen/cinnamal/) | `Cinnamal` | 104-55-2 | Legacy 26 |
| Annex III/77 | [Coumarin](https://inci.novaerp.vn/en/allergen/coumarin/) | `Coumarin` | 91-64-5 | Legacy 26 |
| Annex III/78 | [Geraniol](https://inci.novaerp.vn/en/allergen/geraniol/) | `Geraniol` | 106-24-1 | Legacy 26 |
| Annex III/79 (Legacy; Prohibited Annex II/1380 via Reg 2017/1410) | [Hydroxyisohexyl 3-Cyclohexene Carboxaldehyde](https://inci.novaerp.vn/en/allergen/hydroxyisohexyl-3-cyclohexene-carboxaldehyde/) | `Hydroxyisohexyl 3-Cyclohexene Carboxaldehyde` | 31906-04-4, 51414-25-6 | Legacy 26 |
| Annex III/80 | [Anise Alcohol](https://inci.novaerp.vn/en/allergen/anise-alcohol/) | `Anise Alcohol` | 105-13-5 | Legacy 26 |
| Annex III/81 | [Benzyl Cinnamate](https://inci.novaerp.vn/en/allergen/benzyl-cinnamate/) | `Benzyl Cinnamate` | 103-41-3 | Legacy 26 |
| Annex III/82 | [Farnesol](https://inci.novaerp.vn/en/allergen/farnesol/) | `Farnesol` | 4602-84-0 | Legacy 26 |
| Annex III/84 | [Linalool](https://inci.novaerp.vn/en/allergen/linalool/) | `Linalool` | 78-70-6, 126-91-0 | Legacy 26 |
| Annex III/85 | [Benzyl Benzoate](https://inci.novaerp.vn/en/allergen/benzyl-benzoate/) | `Benzyl Benzoate` | 120-51-4 | Legacy 26 |
| Annex III/86 | [Citronellol](https://inci.novaerp.vn/en/allergen/citronellol/) | `Citronellol` | 106-22-9, 26489-01-0 | Legacy 26 |
| Annex III/87 | [Hexyl Cinnamal](https://inci.novaerp.vn/en/allergen/hexyl-cinnamal/) | `Hexyl Cinnamal` | 101-86-0 | Legacy 26 |
| Annex III/88 | [Limonene](https://inci.novaerp.vn/en/allergen/limonene/) | `Limonene` | 138-86-3, 7705-14-8 | Legacy 26 |
| Annex III/89 | [Methyl 2-Octynoate](https://inci.novaerp.vn/en/allergen/methyl-2-octynoate/) | `Methyl 2-Octynoate` | 111-12-6 | Legacy 26 |
| Annex III/90 | [Alpha-Isomethyl Ionone](https://inci.novaerp.vn/en/allergen/alpha-isomethyl-ionone/) | `Alpha-Isomethyl Ionone` | 127-51-5 | Legacy 26 |
| Annex III/91 | [Evernia Prunastri Extract](https://inci.novaerp.vn/en/allergen/evernia-prunastri-extract/) | `Evernia Prunastri Extract` | 90028-68-5, 68917-10-2 | Legacy 26 |
| Annex III/92 | [Evernia Furfuracea Extract](https://inci.novaerp.vn/en/allergen/evernia-furfuracea-extract/) | `Evernia Furfuracea Extract` | 90028-67-4, 68648-41-9 | Legacy 26 |
| Annex III/46 | [6-Methyl Coumarin](https://inci.novaerp.vn/en/allergen/6-methyl-coumarin/) | `6-Methyl Coumarin` | 92-48-8 | 2023/1545 |
| Annex III/109 | [Pinus Mugo](https://inci.novaerp.vn/en/allergen/pinus-mugo/) | `Pinus Mugo` | 90082-72-7, 8000-26-8 | 2023/1545 |
| Annex III/114 | [Pinus Pumila](https://inci.novaerp.vn/en/allergen/pinus-pumila/) | `Pinus Pumila` | 97676-05-6 | 2023/1545 |
| Annex III/122 | [Cedrus Atlantica Oil/Extract](https://inci.novaerp.vn/en/allergen/cedrus-atlantica-oil-extract/) | `Cedrus Atlantica Oil/Extract` | 92201-55-3, 8023-85-6 | 2023/1545 |
| Annex III/124 | [Turpentine](https://inci.novaerp.vn/en/allergen/turpentine/) | `Turpentine` | 8006-64-2, 9005-90-7 | 2023/1545 |
| Annex III/131 | [Alpha-Terpinene](https://inci.novaerp.vn/en/allergen/alpha-terpinene/) | `Alpha-Terpinene` | 99-86-5 | 2023/1545 |
| Annex III/133 | [Terpinolene](https://inci.novaerp.vn/en/allergen/terpinolene/) | `Terpinolene` | 586-62-9 | 2023/1545 |
| Annex III/154 | [Myroxylon Pereirae Oil/Extract](https://inci.novaerp.vn/en/allergen/myroxylon-pereirae-oil-extract/) | `Myroxylon Pereirae Oil/Extract` | 8007-00-9 | 2023/1545 |
| Annex III/157 | [Rose Ketones](https://inci.novaerp.vn/en/allergen/rose-ketones/) | `Rose Ketones` | 43052-87-5, 23726-94-5 | 2023/1545 |
| Annex III/175 | [3-Propylidenephthalide](https://inci.novaerp.vn/en/allergen/3-propylidenephthalide/) | `3-Propylidenephthalide` | 17369-59-4 | 2023/1545 |
| Annex III/196 | [Lippia Citriodora Absolute](https://inci.novaerp.vn/en/allergen/lippia-citriodora-absolute/) | `Lippia Citriodora Absolute` | 8024-12-2, 85116-63-8 | 2023/1545 |
| Annex III/324 | [Methyl Salicylate](https://inci.novaerp.vn/en/allergen/methyl-salicylate/) | `Methyl Salicylate` | 119-36-8 | 2023/1545 |
| Annex III/327 | [Acetyl Cedrene](https://inci.novaerp.vn/en/allergen/acetyl-cedrene/) | `Acetyl Cedrene` | 32388-55-9 | 2023/1545 |
| Annex III/328 | [Amyl Salicylate](https://inci.novaerp.vn/en/allergen/amyl-salicylate/) | `Amyl Salicylate` | 2050-08-0 | 2023/1545 |
| Annex III/329 | [Anethole](https://inci.novaerp.vn/en/allergen/anethole/) | `Anethole` | 104-46-1, 4180-23-8 | 2023/1545 |
| Annex III/330 | [Benzaldehyde](https://inci.novaerp.vn/en/allergen/benzaldehyde/) | `Benzaldehyde` | 100-52-7 | 2023/1545 |
| Annex III/331 | [Camphor](https://inci.novaerp.vn/en/allergen/camphor/) | `Camphor` | 76-22-2, 21368-68-3 | 2023/1545 |
| Annex III/332 | [Beta-Caryophyllene](https://inci.novaerp.vn/en/allergen/beta-caryophyllene/) | `Beta-Caryophyllene` | 87-44-5 | 2023/1545 |
| Annex III/333 | [Carvone](https://inci.novaerp.vn/en/allergen/carvone/) | `Carvone` | 99-49-0, 6485-40-1 | 2023/1545 |
| Annex III/334 | [Dimethyl Phenethyl Acetate](https://inci.novaerp.vn/en/allergen/dimethyl-phenethyl-acetate/) | `Dimethyl Phenethyl Acetate` | 151-05-3 | 2023/1545 |
| Annex III/335 | [Hexadecanolactone](https://inci.novaerp.vn/en/allergen/hexadecanolactone/) | `Hexadecanolactone` | 109-29-5 | 2023/1545 |
| Annex III/336 | [Hexamethylindanopyran](https://inci.novaerp.vn/en/allergen/hexamethylindanopyran/) | `Hexamethylindanopyran` | 1222-05-5 | 2023/1545 |
| Annex III/337 | [Linalyl Acetate](https://inci.novaerp.vn/en/allergen/linalyl-acetate/) | `Linalyl Acetate` | 115-95-7 | 2023/1545 |
| Annex III/338 | [Menthol](https://inci.novaerp.vn/en/allergen/menthol/) | `Menthol` | 89-78-1, 1490-04-6 | 2023/1545 |
| Annex III/339 | [Trimethylcyclopentenyl Methylisopentenol](https://inci.novaerp.vn/en/allergen/trimethylcyclopentenyl-methylisopentenol/) | `Trimethylcyclopentenyl Methylisopentenol` | 67801-20-1 | 2023/1545 |
| Annex III/340 | [Salicylaldehyde](https://inci.novaerp.vn/en/allergen/salicylaldehyde/) | `Salicylaldehyde` | 90-02-8 | 2023/1545 |
| Annex III/341 | [Santalol](https://inci.novaerp.vn/en/allergen/santalol/) | `Santalol` | 11031-45-1, 115-71-9 | 2023/1545 |
| Annex III/342 | [Sclareol](https://inci.novaerp.vn/en/allergen/sclareol/) | `Sclareol` | 515-03-7 | 2023/1545 |
| Annex III/343 | [Terpineol](https://inci.novaerp.vn/en/allergen/terpineol/) | `Terpineol` | 8000-41-7, 98-55-5 | 2023/1545 |
| Annex III/344 | [Tetramethyl Acetyloctahydronaphthalenes](https://inci.novaerp.vn/en/allergen/tetramethyl-acetyloctahydronaphthalenes/) | `Tetramethyl Acetyloctahydronaphthalenes` | 54464-57-2, 54464-59-4 | 2023/1545 |
| Annex III/345 | [Trimethylbenzenepropanol](https://inci.novaerp.vn/en/allergen/trimethylbenzenepropanol/) | `Trimethylbenzenepropanol` | 103694-68-4 | 2023/1545 |
| Annex III/346 | [Vanillin](https://inci.novaerp.vn/en/allergen/vanillin/) | `Vanillin` | 121-33-5 | 2023/1545 |
| Annex III/347 | [Cananga Odorata Oil/Extract](https://inci.novaerp.vn/en/allergen/cananga-odorata-oil-extract/) | `Cananga Odorata Oil/Extract` | 8006-81-3, 83863-30-3 | 2023/1545 |
| Annex III/348 | [Cinnamomum Cassia Leaf Oil](https://inci.novaerp.vn/en/allergen/cinnamomum-cassia-leaf-oil/) | `Cinnamomum Cassia Leaf Oil` | 8007-80-5, 84961-46-6 | 2023/1545 |
| Annex III/349 | [Cinnamomum Zeylanicum Bark Oil](https://inci.novaerp.vn/en/allergen/cinnamomum-zeylanicum-bark-oil/) | `Cinnamomum Zeylanicum Bark Oil` | 8015-91-6, 84649-98-9 | 2023/1545 |
| Annex III/350 | [Citrus Aurantium Flower Oil](https://inci.novaerp.vn/en/allergen/citrus-aurantium-flower-oil/) | `Citrus Aurantium Flower Oil` | 72968-50-4, 8028-48-6 | 2023/1545 |
| Annex III/351 | [Citrus Aurantium Peel Oil](https://inci.novaerp.vn/en/allergen/citrus-aurantium-peel-oil/) | `Citrus Aurantium Peel Oil` | 68916-04-1, 72968-50-4 | 2023/1545 |
| Annex III/352 | [Citrus Aurantium Bergamia Peel Oil](https://inci.novaerp.vn/en/allergen/citrus-aurantium-bergamia-peel-oil/) | `Citrus Aurantium Bergamia Peel Oil` | 8007-75-8, 89957-91-5 | 2023/1545 |
| Annex III/353 | [Citrus Limon Peel Oil](https://inci.novaerp.vn/en/allergen/citrus-limon-peel-oil/) | `Citrus Limon Peel Oil` | 84929-31-7, 8008-56-8 | 2023/1545 |
| Annex III/354 | [Lemongrass Oil](https://inci.novaerp.vn/en/allergen/lemongrass-oil/) | `Lemongrass Oil` | 8007-02-1, 89998-16-3 | 2023/1545 |
| Annex III/355 | [Eucalyptus Globulus Oil](https://inci.novaerp.vn/en/allergen/eucalyptus-globulus-oil/) | `Eucalyptus Globulus Oil` | 8000-48-4, 97926-40-4 | 2023/1545 |
| Annex III/356 | [Eugenia Caryophyllus Oil](https://inci.novaerp.vn/en/allergen/eugenia-caryophyllus-oil/) | `Eugenia Caryophyllus Oil` | 8000-34-8, 8015-97-2 | 2023/1545 |
| Annex III/357 | [Jasmine Oil/Extract](https://inci.novaerp.vn/en/allergen/jasmine-oil-extract/) | `Jasmine Oil/Extract` | 84776-64-7, 90045-94-6 | 2023/1545 |
| Annex III/358 | [Juniperus Virginiana Oil](https://inci.novaerp.vn/en/allergen/juniperus-virginiana-oil/) | `Juniperus Virginiana Oil` | 8000-27-9, 85085-41-2 | 2023/1545 |
| Annex III/359 | [Laurus Nobilis Leaf Oil](https://inci.novaerp.vn/en/allergen/laurus-nobilis-leaf-oil/) | `Laurus Nobilis Leaf Oil` | 8002-41-3, 8007-48-5 | 2023/1545 |
| Annex III/360 | [Lavandula Oil/Extract](https://inci.novaerp.vn/en/allergen/lavandula-oil-extract/) | `Lavandula Oil/Extract` | 8000-28-0, 90063-37-9 | 2023/1545 |
| Annex III/361 | [Mentha Piperita Oil](https://inci.novaerp.vn/en/allergen/mentha-piperita-oil/) | `Mentha Piperita Oil` | 8006-90-4, 84082-70-2 | 2023/1545 |
| Annex III/362 | [Mentha Viridis Leaf Oil](https://inci.novaerp.vn/en/allergen/mentha-viridis-leaf-oil/) | `Mentha Viridis Leaf Oil` | 8008-79-5, 84696-51-5 | 2023/1545 |
| Annex III/363 | [Narcissus Extract](https://inci.novaerp.vn/en/allergen/narcissus-extract/) | `Narcissus Extract` | 90064-25-8, 90064-26-9 | 2023/1545 |
| Annex III/364 | [Pelargonium Graveolens Flower Oil](https://inci.novaerp.vn/en/allergen/pelargonium-graveolens-flower-oil/) | `Pelargonium Graveolens Flower Oil` | 8000-46-2, 90082-51-2 | 2023/1545 |
| Annex III/365 | [Pogostemon Cablin Oil](https://inci.novaerp.vn/en/allergen/pogostemon-cablin-oil/) | `Pogostemon Cablin Oil` | 8014-09-3, 84238-39-1 | 2023/1545 |
| Annex III/366 | [Rose Flower Oil/Extract](https://inci.novaerp.vn/en/allergen/rose-flower-oil-extract/) | `Rose Flower Oil/Extract` | 8007-01-0, 90106-38-0 | 2023/1545 |
| Annex III/367 | [Santalum Album Oil](https://inci.novaerp.vn/en/allergen/santalum-album-oil/) | `Santalum Album Oil` | 8006-87-9, 84787-70-2 | 2023/1545 |
| Annex III/368 | [Eugenyl Acetate](https://inci.novaerp.vn/en/allergen/eugenyl-acetate/) | `Eugenyl Acetate` | 93-28-7 | 2023/1545 |
| Annex III/369 | [Geranyl Acetate](https://inci.novaerp.vn/en/allergen/geranyl-acetate/) | `Geranyl Acetate` | 105-87-3 | 2023/1545 |
| Annex III/370 | [Isoeugenyl Acetate](https://inci.novaerp.vn/en/allergen/isoeugenyl-acetate/) | `Isoeugenyl Acetate` | 93-29-8 | 2023/1545 |
| Annex III/371 | [Pinene](https://inci.novaerp.vn/en/allergen/pinene/) | `Pinene` | 80-56-8, 7785-70-8 | 2023/1545 |

## Disclaimer & License

Calculation and reference aid only; does not replace a Cosmetic Product Safety Report (CPSR) signed by a qualified Safety Assessor under Article 10 of Regulation (EC) No 1223/2009. Released under the MIT License.
