# Case Study: Physical Soil Remediation in a Sloped Citrus Orchard (`citrus_slope`)

## 1. Abstract / 概要
20年以上にわたり鶏糞主体の有機肥料と表層混和竹炭で管理され、表層5〜8cmに固結層と細根枯死が生じていた傾斜地柑橘園において、無肥料化および縦穴グリッド打設（VGR-60）＋高温ポーラス竹炭充填を実施した観察記録。
介入から約29ヶ月後、処理区（グリッド内）と隣接する対照区（未施工）の間で、地表の指標植物の遷移および柑橘果実の形質に明確な差異が確認された。

## 2. Site & Baseline Conditions / 試験地前提・施工前状態
| Parameter | Description / Value |
| :--- | :--- |
| **Climate Zone** | Köppen `Cfa` (Warm-temperate coastal region, Honshu, Japan) |
| **Topography** | Sloped orchard |
| **Target Crop** | Late-maturing citrus (`Citrus sp.`) |
| **Management History** | >20 years of organic fertilization (poultry manure base) with surface-mixed bamboo charcoal |
| **Soil Degradation (Baseline)** | Compacted hardpan layer at **5–8 cm depth**; fine root dieback observed inside the compacted zone; buried charcoal trapped in compacted soil |
| **Dominant Indicator (Before)** | *Piper kadsura* (フウトウカズラ) dense monoculture cover correlating with the 5–8 cm compacted zone |

## 3. Intervention Protocol / 介入仕様 (`VGR-60`)
* **Start Period:** 2024-07 (`t00`)
* **External Fertilizer Input:** None (0% chemical, 0% organic)
* **Drilling Geometry:** Depth **60 cm** × Grid Pitch **60 cm** × Diameter **60 mm**
* **Infill Material:** High-temperature porous bamboo charcoal (See `../../protocols/biochar_spec.yaml`)
* **Calculated Physical Metrics** *(idealized flat-surface cylindrical estimate)*:
  * Volume per hole: ~1.70 L (~4.71 L/m²)
  * Surface disturbance ratio: ~0.79% (low-disturbance penetration; 7.5–12× deeper than the 5–8 cm hardpan)
  * Vertical interface area per hole: ~0.113 m²

## 4. Observational Results (`t29`: ~29 Months Post-Intervention) / 観察結果

| Layer | Control (Outside Grid / Unremediated) | Treatment (Inside Grid / VGR-60) | Media Reference |
| :--- | :--- | :--- | :--- |
| **Ground Vegetation** | Dense monoculture of *Piper kadsura* covering soil surface and trunk base | Breakup of monoculture; *Pteridium aquilinum* (ワラビ) and mixed herbaceous layer established | `t29_ctrl_ground.jpg` / `t29_trt_ground.jpg` |
| **Recovery Indicators** | Not observed in compacted monoculture zone | Coexistence of *Angelica keiskei* (アシタバ) and *Rubus buergeri* (フユイチゴ) within grid | `t29_trt_recovery.jpg` |
| **Crop Canopy & Fruit** | Smaller fruit, coarse/bumpy peel texture, delayed green-to-yellow maturation | Uniform fruit load, larger fruit size, smoother peel texture, timely seasonal coloring | `t29_trt_canopy.jpg` / `t29_cmp_fruit.jpg` |

* **Spatial Boundary Note:** Vegetation changes diffuse gradually beyond the grid perimeter, while the transition boundary remains visually traceable against the recorded grid layout.

## 5. Limitations & Data Scope / 限界と留意点
* **Qualitative & Visual Primary Data:** Soil chemical/physical lab measurements (e.g., EC, pH, ORP, penetration resistance, Brix/acidity of fruit) are not yet paired with this release (`v0.1`).
* **Single-Site Observational Study:** Findings represent an empirical field comparison within a single sloped orchard; spatial micro-variations in slope drainage and sunlight may partially interact with treatment effects.
* **Anonymization:** Exact coordinates, municipality name, cultivar trade name, and image Exif metadata are intentionally withheld for site privacy.

## 6. Related Files / 関連データ
* Raw observation log: [`observations.csv`](./observations.csv)
* Machine-readable metadata: [`metadata.yaml`](./metadata.yaml)
