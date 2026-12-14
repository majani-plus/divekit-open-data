# Dive Kit Open Datasets Documentation

Welcome! This guide will help you understand and contribute to the Dive Kit Open diving certification datasets. No technical expertise required!

## Table of Contents

- [What are these datasets?](#what-are-these-datasets)
- [Understanding the Data](#understanding-the-data)
  - [Agencies Dataset](#agencies-dataset)
  - [Standards Bodies Dataset](#standards-bodies-dataset)
  - [Certifications Dataset](#certifications-dataset)
  - [Cylinders Dataset](#cylinders-dataset)
  - [Dive Signals Dataset](#dive-signals-dataset)
  - [Checklists Dataset](#checklists-dataset)
  - [Translations](#translations)
  - [References Dataset](#references-dataset)
- [How to Read the Data](#how-to-read-the-data)
- [How to Contribute](#how-to-contribute)
- [Examples](#examples)
- [Common Questions](#common-questions)

## What are these datasets?

The Dive Kit Open project maintains these main datasets:

1. **Agencies** - A list of all scuba diving certification agencies (like PADI, SSI, NAUI)
2. **Certifications** - A comprehensive list of diving certifications offered by these agencies
3. **Cylinders** - Specifications for common scuba cylinders (volume, pressure, buoyancy)
4. **Dive Signals** - Diver communication signals (hand, light, and buddy-contact signals) with openly licensed illustrations
5. **Checklists** - The Dive Kit app's checklist presets (predive, rebreather build, post-dive), step by step
6. **References** - Vetted papers, books, standards and articles behind Dive Kit's calculators and guide, each tagged with what it is authoritative for

These datasets help developers, dive shops, and diving platforms standardize diving information across the industry.

## Understanding the Data

### Agencies Dataset

The agencies dataset (`datasets/agencies.json`) contains information about diving certification agencies.

Each agency entry includes:

- **id**: A unique identifier (e.g., "agency-padi")
- **name**: The official agency name (e.g., "Professional Association of Diving Instructors")
- **abbr**: The common abbreviation (e.g., "PADI")
- **website**: The agency's official website
- **status**: Whether the agency is "active", "merged", or "defunct"
- **logo**: Each agency has a logo file in `assets/agency-logos/`
- **standards_bodies** (optional): ids from the standards bodies dataset that the agency is a member of or certified by (e.g. `["standards-rstc-europe", "standards-euf"]`)

### Standards Bodies Dataset

The standards bodies dataset (`datasets/standards-bodies.json`) lists organisations divers see on their cards that do **not** issue certifications themselves: standards councils such as RSTC Europe, and certification schemes such as the EUF, which audits training organisations against the ISO/EN standards. A card marked RSTC or EUF is still issued by an agency, so these never go in the agencies dataset. Agencies link to them with `standards_bodies`.

Each entry includes:

- **id**: A unique identifier starting with `standards-` (e.g., "standards-euf")
- **name** and **abbr**: as the body writes them
- **kind**: `standards-council`, `federation` or `certification-scheme`
- **website**, **status**, **regions**, **links**, **notes**
- **parent_id** (optional): a larger body it belongs to (e.g. RSTC Europe belongs to the WRSTC)
- **logo**: a file in `assets/standards-body-logos/`, named `{id}.svg` or `{id}.png`

### Certifications Dataset

The certifications dataset (`datasets/certifications.json`) contains all diving certifications.

Each certification entry includes:

- **id**: A unique identifier (e.g., "cert-padi-ow")
- **agency**: Which agency issues this cert (e.g., "agency-padi" or "PADI")
- **name**: The official certification name (e.g., "Open Water Diver")
- **abbr**: Common abbreviation (e.g., "OW")
- **category**: Type of certification:
  - `recreational` - Basic diving certifications
  - `technical` - Advanced/deep diving
  - `cave` - Cave diving specialties
  - `rescue` - Emergency/rescue training
  - `professional` - Instructor/divemaster levels
  - `freediving` - Breath-hold diving
  - `specialty` - Specific skills (photography, wreck, etc.)
- **prerequisites**: What you need before taking this course
- **limits**: What you can do with this certification
- **equivalent_to**: Similar certifications from other agencies

### Cylinders Dataset

The cylinders dataset (`datasets/cylinders.json`) contains specifications for common scuba cylinders.

Each cylinder entry includes:

- **id**: A unique identifier (e.g., "al80")
- **commonName**: The name divers use (e.g., "AL80")
- **waterVolumeL**: The cylinder's **true internal water volume** in liters, the physical space inside. This is the real figure, not a number tuned so that the ideal-gas math reproduces the cylinder's marketed name.
- **workingPressureBar**: Rated working pressure in bar. A cylinder rated in psi (every cu-ft-named tank) stores its psi rating converted to bar at two decimals, not rounded to a whole bar, so it converts back to the exact psi figure: an AL80 is 3000 psi = 206.84 bar (207 bar would read 3002 psi), an HP steel 3442 psi = 237.32 bar, an LP steel 2640 psi = 182.02 bar.
- **ratedCapacityCuft** (optional): The **marketed cubic-foot name** carried by imperial cylinders (an "AL80" carries `80`). It is the manufacturer's nominal capacity, a label rather than a figure that follows from `waterVolumeL × workingPressureBar` under one gas law. It lands near the ideal-gas figure for an AL80 (about 80 cu ft), but not for the steels: an HP100 (12.9 L, 237.32 bar) is about 107 cu ft ideal and 102 real-gas, an HP120 (15.3 L) about 127 and 121, and an LP85 (13.0 L, 182.02 bar) about 83 and 82. Faber's sheet lists 101.3, 120.1 and 85.0 cu ft.
- **material**: "steel", "aluminum", "composite", or "carbon_fiber"
- **emptyWeightKg**: The cylinder's weight in kg without the valve, as the manufacturer lists it. Where a Faber sheet's lb and kg weights disagree (FX117: 37.6 lb is 17.05 kg against 17.7 kg), the dataset takes the kg figure, the one that reproduces the sheet's own buoyancy rows.
- **buoyancyKg**: Buoyancy in kg (negative sinks) when full, at 50 bar, and empty, **in sea water (1.025 kg/L) with a standard valve fitted**. A consumer that models fresh or EN 13319 water (1.019716 kg/L) converts: `B_target = B_sea + (ρ_target − 1.025) × displacement`, where displacement is the outside volume, not `waterVolumeL`.

**What each number assumes.** Read this before using the weight or buoyancy fields: the two have different bases.

| Field | Means | Valve | Water | Gas inside | Where the figure comes from |
|---|---|---|---|---|---|
| `emptyWeightKg` | Weight in air of the empty cylinder | **Not included** | Not applicable | None | The maker's sheet or database, except where the row's notes say otherwise |
| `buoyancyKg.empty` | Net buoyancy in water, no gas (a vacuum inside, not 1 atm) | Included | Sea water, 1.025 kg/L | None | Computed, except that the other Luxfer rows are derived from the sheet (see below) |
| `buoyancyKg.at50bar` | Net buoyancy at 50 bar gauge | Included | Sea water, 1.025 kg/L | Air, real gas, 15 °C | Computed, except as for `empty` |
| `buoyancyKg.full` | Net buoyancy at `workingPressureBar` gauge | Included | Sea water, 1.025 kg/L | Air, real gas, 15 °C | Computed, except that Luxfer rows keep the sheet's full figure |
| `waterVolumeL` | Internal volume, the space the gas fills | Not applicable | Not applicable | Not applicable | The maker's sheet, except where the row's notes say otherwise |

- **Sign.** Positive floats, negative sinks. Values are in kg and rounded to 0.1 kg.
- **The valve.** The standard valve is a model: 0.7 kg of brass at 8.5 kg/L, a net −0.62 kg in sea water. It is not any one product, and a real valve differs by its type. To get a figure without the valve, add 0.62 kg in sea water.
- **Not included.** Regulator, bands, boot, net, manifold and isolator bar, and tank lead.
- **Real gas.** Computed rows use the compressibility Z described below. Against ideal gas this takes about 0.12 kg off an AL80's full weight of air, 0.2 kg off a 12 L 232 bar and 0.5 kg off a 12 L 300 bar. Luxfer's full figures are the sheet's and differ from this model by at most 0.19 kg.
- **Other gases and pressures.** The stored rows are air only. For another mix or pressure, take `empty` and subtract that gas's mass; do not scale `full`.
- **Other water.** Convert with the volume the cylinder displaces, not `waterVolumeL`: `V_disp = (empty + emptyWeightKg + 0.7) ÷ 1.025`, then `B_target = B_sea + (ρ_target − 1.025) × V_disp`. The shift is the same at every fill. An AL80 (+2.0 kg empty, 14.3 kg) displaces about 16.6 L against its 11.1 L inside, so it reads about +1.6 kg in fresh water.

**How the buoyancy figures are made.** Where a figure can be computed, it is computed from the cylinder's weight and water volume by Archimedes, and the script that does it prints every value: `python3 scripts/cylinder-buoyancy.py` (`--write` updates the dataset). The method and constants:

- `empty = 1.025 × (waterVolumeL + emptyWeightKg ÷ ρ_metal + V_valve) − (emptyWeightKg + m_valve)`, with ρ_metal 7.85 kg/L for chrome-moly steel and 2.70 kg/L for 6061 aluminium.
- The standard valve is 0.7 kg of brass at 8.5 kg/L, a net −0.62 kg in sea water.
- `at50bar` and `full` take away the mass of the air the cylinder holds at that gauge pressure: air at 15 °C with the real-gas compressibility Z of Dive Kit core (`calculateGasMass`: NIST per-component Z tables, Amagat mixing, absolute pressure = gauge + 1.01325 bar, argon-free air at 1.2214 g/L at 1 atm and 15 °C).

The method is checked against Luxfer's rev. 19A sheet, which quotes buoyancy in sea water with a valve. Physics lands within 0.12 kg of all eight Luxfer full rows (AL13 to AL100) and within 0.13 kg of six of the eight 500 psi rows. The AL40 and AL50 500 psi rows contradict their own full rows: AL40's sheet puts 1.45 kg between full and 500 psi, which would take 7.24 L of air against the rated 5.7 L. Luxfer rows keep the sheet's full figure. AL40 and AL50's empty and at-50-bar are computed; the other Luxfer rows' empty figures, derived from their 500 psi rows, sit within 0.16 kg of physics.

**Faber.** The Faber FXG HP and Faber LP sheets carry no valve or water statement, and their buoyancy fits a different basis: without a valve, with the row labelled "500 psi" being the empty figure. Physics on that basis reproduces both rows within 0.17 kg on the FX80, FX100, FX117, FX133, LP85 and LP108. Faber's sheet quotes buoyancy without a valve; the dataset's figures are with a valve, so they sit about 0.6 kg lower. Every Faber row is computed (full, at 50 bar and empty).

**On "free gas" capacity.** This dataset stores the physical facts (water volume and working pressure) plus the marketed name, and leaves the deliverable free gas for the consumer to derive. There is no single capacity number, because the answer depends on two choices:

1. **Gas law.** The ideal gas law (`free gas = waterVolumeL × workingPressureBar`) overstates a high-pressure cylinder. A real-gas model divides by a compressibility factor Z (about 1.03 for air at 207 bar), which is closer to the truth. An AL80 (11.1 L, 206.84 bar) is about 80 cu ft by the ideal law and about 77 to 79 cu ft real.
2. **Surface reference.** Free gas is measured at the surface, but is that 1 bar or 1 atmosphere (1.01325 bar)? The 1-atm convention behind US manufacturer charts (Luxfer lists ~77.4 cu ft for an AL80) reads about 1.3% lower than a 1-bar convention.

So one AL80 can legitimately read 80 (marketed, ideal), ~77.4 (Luxfer, real gas at 1 atm), or ~79 (real gas at 1 bar), all from the same `waterVolumeL` and `workingPressureBar`. Store the physics; pick your convention when you display it.

**Rows without a Luxfer or Faber US sheet.** The metric steels, the CCR bottles, the Worthington HP steels, the LP50, the steel 72 and the 12 L aluminium take their weight and water volume from the sources below. Their buoyancy is computed from those two figures by `python3 scripts/cylinder-buoyancy-other.py` (sea water, standard valve, real-gas air; the same physics as `scripts/cylinder-buoyancy.py`), and the script prints every value.

- Faber metric steels and CCR bottles: Faber's cylinder database (drawings.faber-italy.com, `eng-product-scuba1.asp`), weights without valve. The dataset uses the EN 1964-1 build, the design most cylinders in service follow; Faber's 2023 design (EN ISO 9809-1:2019, press release of 14 April 2023) is 0.3 to 1.5 kg lighter, and the notes give its weight.
- Worthington X7-120, X8-119 and X8-130: XS Scuba's copy of the Worthington steel cylinder sheet. For the X8 cylinders the sheet's own buoyancy and rated capacity disagree with its printed water volume by about 1 kg, so those rows are low confidence.
- Faber LP50: the Faber LP sheet. 12 L aluminium: the Luxfer P3080V (Luxfer scuba spec sheet 2022).
- Steel 72: no sheet prints its water volume, so it is derived from the rated 71.55 cu ft at 2475 psi, and the weight is the one that gives the published empty buoyancy (0 lb with valve).
- 8.5 L steel: a retailer listing of the ECS cylinder (Faber makes no 8.5 L). 2.7 L CCR bottle: no source found; its weight is unsourced and its buoyancy is computed from it.

Faber's US sheets and the Paragon listings for the FX-15 and FX-23 quote buoyancy without a valve, with the row labelled 500 psi being the empty figure. Physics reproduces them within 0.1 kg on that basis.

### Dive Signals Dataset

The dive signals dataset (`datasets/dive-signals.json`) is a machine-readable index of diver
communication signals, each paired with a vector illustration in `assets/dive-signals/`.

Each signal entry includes:

- **id**: A unique identifier (e.g., "hand-core-ok")
- **category**: One of:
  - `hand-core` - Essential hand signals every diver learns (OK, problem, up, share air)
  - `hand-technical` - Technical-diving hand signals (deco, gas switch, numbers 0-9)
  - `hand-fish-id` - Fun hand signals for pointing out marine life (turtle, shark, octopus)
  - `light` - Torch signals for night diving (OK circle, attention, emergency)
  - `touch-contact` - Buddy-contact (touch) signals for low or no visibility
- **name**: The signal's English name
- **description**: How the signal is performed and what it means
- **image**: Path to the signal's SVG illustration

The illustrations are licensed **CC BY 4.0**: you may use them anywhere, including commercially,
with the credit "Dive signals by Dive Kit, https://divekit.app". See
`assets/dive-signals/LICENSE.md`.

> **Safety note:** signal meanings vary slightly between training agencies and regions. Always
> agree on signals with your buddy or team before the dive. This dataset documents common usage;
> it is not a substitute for training.

This file is the source of the signal text the Dive Kit app shows (the app's own locale files keep
only the category titles); edit translations directly in `datasets/i18n/<locale>/dive-signals.json`. Signal `id`s must stay stable and match the app. The
app's `signal-text.test.ts` pins them, so a change that breaks it fails the app's `bun test` at its
next submodule bump.

### Checklists Dataset

The checklists dataset (`datasets/checklists.json`) holds the checklist presets of the Dive Kit app:
the BWRAF buddy check, an open-circuit tech predive, a tech dive-plan review, JJ-CCR and FX CCR
phase checklists, GUE CHAOS and EDGE, TDI START, and a CCR post-dive check. In the app each one
is an editable starting template. It is MIT licensed.

Each checklist includes:

- **id**: Stable id in kebab-case (e.g., `rec-pre-dive`)
- **app_preset_id**: The id the app records on a checklist made from this preset (e.g., `recPreDive`)
- **name** and **description**: English text
- **use**: When it is run: `predive`, `ccr-build`, `in-water` (surface checks after entry), `dive-plan` or `post-dive`
- **unit**: The rebreather it is written for (`JJ-CCR`, `FX CCR`), or `null`. A unit-specific checklist is valid for that unit only
- **provenance**: What it follows and how closely
  - `basis`: `own-words`, `paraphrased` (a published check's structure in Dive Kit's words) or `reproduced` (a published document's items and wording, followed closely)
  - `source`: The procedure or document, with version or section
  - `agency`: An id from the agencies dataset, or `null`
  - `url`: A link to the source, or `null`
- **sections**: Ordered sections, each with an `id`, a `title` and ordered `steps`. A step has an
  `id`, a `label`, an optional `description`, an optional `timer` (`{"mode": "countdown",
  "duration_sec": 120}` or `{"mode": "stopwatch"}`) and `"notes": true` when it has a free-text
  notes field (cell readings, gas analysis, pressures)

Section ids are `<checklist id>-s<n>` and step ids `<section id>-<n>`. They are assigned once and
never reused or renumbered: a new step gets a new id, and the order comes from the arrays.

This file is the source of truth for the app's presets: the Dive Kit app reads the checklists and
their translations from this repository. When you change it:

- Never change an `app_preset_id`. Checklists divers have saved in the app carry it.
- The app's tests pin the FX CCR step counts: `fx-functionality` 13, `fx-pre-dive` 7 and
  `fx-after-dive` 13. Changing one breaks the app's `bun test` at its next submodule bump.
- Edit translations directly in `datasets/i18n/<locale>/checklists.json`.

> **Safety note:** a checklist supports your procedures; it does not replace your unit's manual,
> your agency's procedures or your training. Adapt each one to your own gear and team.

### Translations

The dive signals and checklists are also available in German (`de`), Spanish for Spain (`es`)
and Latin America (`es-419`), Polish (`pl`), Russian (`ru`), Swedish (`sv`), Turkish (`tr`),
Chinese (`zh`) and Korean (`ko`). The checklist and signal translations are maintained here and read by the Dive Kit app: edit them directly in
`datasets/i18n/<locale>/`.

Each locale has one file per base dataset: `datasets/i18n/<locale>/dive-signals.json` and
`datasets/i18n/<locale>/checklists.json`. `strings` maps a base id to the translated values of
that record's text fields, under the same field names:

```json
{
  "$schema": "https://open.divekit.app/schemas/translations/translations.schema.v1.0.0.json",
  "meta": { "version": "2026.11.01.1", "generated_at": "2026-11-01T15:50:30Z", "locale": "de", "base": "checklists.json", "license": "MIT" },
  "strings": {
    "rec-pre-dive": { "name": "…", "description": "…" },
    "rec-pre-dive-s1": { "title": "…" },
    "rec-pre-dive-s1-1": { "label": "…", "description": "…" }
  }
}
```

To show a record in a locale, read the field from `strings[id]` and fall back to the base file's
English when the id or field is missing:

```js
const text = (record, field, t) => t.strings[record.id]?.[field] ?? record[field];
```

A checklist id carries `name` and `description`, a section id `title`, a step id `label` and
`description`, and a signal id `name` and `description`. `scripts/validate.sh` fails when a
translation names an id or field that the base does not have. The signal translations are CC BY
4.0, like `dive-signals.json`; the checklist translations are MIT.

### References Dataset

The references dataset (`datasets/references.json`) is a curated bibliography of the papers, books,
standards, manuals and articles Dive Kit's calculators and guide are built from, the planners they
are cross-checked against, and the community threads that shaped the app. It exists so an AI
assistant (or a curious diver) can cite a vetted source instead of searching the web.

Each reference entry includes:

- **id**: A unique identifier, kebab-case, prefixed `ref-` (e.g., `ref-baker-understanding-m-values`)
- **title**: The title of the work as published
- **authors**: Authors or issuing body, in published order (empty for anonymous web pages)
- **year**: Year of publication, or `null` for undated, living web pages
- **type**: What kind of source it is: `paper`, `book`, `standard`, `manual`, `article`, `blog`, `thread`, `dataset`, `website`, `talk`, `software`, `video`, `podcast`, `course_material`, or `report`
- **publisher** (optional): Publisher, journal, agency or site
- **url** (optional): Canonical URL, preferring the publisher or an open archive over a mirror
- **doi** (optional): DOI without the resolver prefix (e.g., `10.1002/cphy.c091004`)
- **access**: How you can actually get it: `open` (free online), `paywalled` (subscription), `borrow` (lendable scan, e.g. archive.org), or `print` (no reliable online copy)
- **topics**: One or more guide topics the reference supports (see below)
- **authoritative_for**: One plain sentence, under 200 characters, saying what Dive Kit relies on this source for
- **format** (optional, since v1.1.0): What opening the url gives you: `html`, `pdf`, `video`, `audio`, or `print`
- **recommended_by** (optional, since v1.1.0): Communities or publications that point divers to it, e.g. `r/scuba wiki`, `ScubaBoard sticky`, `DAN Alert Diver`
- **notes** (optional): Caveats, such as a superseded edition, a bot-blocking host, or which section to read
- **checked_at**: The date the URL was last verified to resolve

**Topics.** Each reference is tagged with one or more of these, aligned with the Dive Kit guide's own topic names:

- `deco_theory` - decompression models and the Bühlmann ZH-L family
- `gradient_factors` - gradient factors and deep-stops practice
- `oxygen_toxicity` - CNS and OTU oxygen limits
- `gas_density` - gas density and CO2 retention at depth
- `icd` - isobaric counter-diffusion
- `hpns` - high-pressure nervous syndrome
- `ccr` - closed-circuit rebreather diluent and setpoint planning
- `gas_selection` - choosing standard gases for a dive
- `gas_planning` - reserve and minimum-gas calculations
- `gas_blending` - partial-pressure and continuous blending methods
- `oxygen_handling` - oxygen cleaning and service standards
- `real_gas` - real-gas compressibility and equations of state
- `cylinders` - cylinder capacity and sizing conventions
- `buoyancy` - body composition and suit-lift buoyancy estimation
- `breathing_rate` - RMV/SAC measurement
- `conventions` - unit and reference-value conventions (seawater density, depth gauges)
- `training` - certification agencies and technical training paths
- `emergencies` - dive-injury emergency response
- `cross_checks` - independent planners and engines used to validate results
- `community` - forum and social threads that shaped a feature, not a source of numbers

**Adding a reference.** To add a record:

1. Pick an `id` matching `^ref-[a-z0-9-]+$`, unique within the file
2. Fill in every required field; add `publisher`, `doi` and `notes` where known
3. Check the `url` resolves with `curl -sIL -A 'Mozilla/5.0' <url>` and confirm it returns a 2xx or 3xx status. If a host blocks automated checks (some do), keep the record and add a note saying so instead of dropping it
4. Set `checked_at` to the date you verified the URL
5. Make sure the URL or DOI is not already used by another record; one record per work
6. Run `./scripts/validate.sh` before submitting

**Consumers.** This dataset is read by the Dive Kit MCP server's `lookup_references` tool, which
searches by `topics`, `type`, and free text over `title`, `authors`, `authoritative_for` and `notes`
(and returns the search sources when nothing matches),
and by the Dive Kit app's public guide, which links out to these sources from its "Further reading" pages.

### Search Sources Dataset

The search sources dataset (`datasets/search-sources.json`) lists where to search next when no
reference answers a question, in the order to try them. A search source is a place to look, not a
source Dive Kit relies on. Each entry includes:

- **id**: A unique identifier, kebab-case, prefixed `src-` (e.g., `src-dan`); unique across this file and the references
- **name**: The site or organisation
- **url**: Its home or search page
- **kind**: `organisation`, `journal_index`, `agency`, `forum`, or `encyclopedia`
- **use_for**: One sentence on what to search it for
- **topics**: The guide topics it is good for, from the same list as the references
- **vetted**: `true` for a research, medical or agency source whose content can be cited; `false` for community content to verify against a vetted source
- **how_to_search**: One sentence on how to search it (e.g., `site:dan.org <question>`)
- **notes** (optional): Caveats, such as how far to trust it or a host that blocks automated checks
- **checked_at**: The date the URL was last verified to resolve

## How to Read the Data

The data is stored in JSON format, which looks like this:

```json
{
  "id": "cert-padi-ow",
  "agency": "agency-padi",
  "name": "Open Water Diver",
  "abbr": "OW",
  "category": "recreational",
  "status": "active"
}
```

Think of it like a form where:

- Each line is a field name followed by its value
- Text values are in quotes
- The whole entry is wrapped in curly braces `{}`

### Understanding References

When you see a value starting with:

- `agency-` → This refers to an agency in the agencies dataset
- `cert-` → This refers to another certification

If a value doesn't start with these prefixes, it's just plain text.

For example:

- `"agency": "agency-padi"` → Links to PADI in the agencies dataset
- `"agency": "PADI"` → Just the text "PADI"

## How to Contribute

We welcome contributions! Here's how to help:

### 1. Reporting Issues

If you find incorrect information:

1. Go to the [GitHub repository](https://github.com/majani-plus/divekit-open-data)
2. Click "Issues" → "New Issue"
3. Describe what's wrong (e.g., "PADI Advanced Open Water max depth is 30m, not 40m")

### 2. Adding New Agencies

To add a new agency:

1. **Check if it already exists** - Search the `agencies.json` file
2. **Prepare the information**:

   - Official agency name
   - Common abbreviation
   - Official website
   - Logo image (PNG or SVG preferred)

3. **Add the agency entry** to `datasets/agencies.json`:

```json
{
  "id": "agency-example",
  "name": "Example Diving Agency",
  "abbr": "EDA",
  "website": "https://example-diving.org",
  "status": "active"
}
```

4. **Add the logo** to `assets/agency-logos/` named `agency-example.png`

### 3. Adding New Certifications

To add a new certification:

1. **Check if it already exists** - Search the `certifications.json` file
2. **Gather information**:

   - Official certification name
   - Which agency issues it
   - Prerequisites (if any)
   - Maximum depth/limits
   - Equivalent certifications from other agencies

3. **Add the certification** to `datasets/certifications.json`:

```json
{
  "id": "cert-example-advanced",
  "agency": "agency-example",
  "name": "Advanced Diver",
  "abbr": "AD",
  "category": "recreational",
  "status": "active",
  "prerequisites": {
    "certifications": ["cert-example-open-water"],
    "general": ["Minimum age 15 years", "10 logged dives"]
  },
  "limits": ["Maximum depth 30m", "No decompression diving"]
}
```

### 4. Updating Existing Data

To fix or update existing information:

1. Find the entry in the appropriate file
2. Make your changes
3. Ensure the format stays the same (quotes, commas, etc.)
4. Submit your changes

### 5. Validation

After making changes, validate your data:

1. Make sure all quotes and commas are in the right places
2. Check that IDs follow the format: `agency-` or `cert-` plus lowercase letters and hyphens
3. Verify that referenced agencies/certifications exist
4. Ensure unique agency names and abbreviations (no two agencies can have the same name or abbreviation)
5. Ensure unique certification names per agency (each agency can only have one certification with a given name)

#### Uniqueness Constraints

**For Agencies:**

- Each agency must have a unique `name` - no two agencies can share the same official name
- Each agency must have a unique `abbr` (abbreviation) - no two agencies can use the same abbreviation

**For Certifications:**

- Within each agency, certification names must be unique
- Within each agency, certification abbreviations must be unique
- Different agencies CAN have certifications with the same name (e.g., both PADI and SSI have "Open Water Diver")
- Different agencies CAN have certifications with the same abbreviation (e.g., both PADI and SSI can have "AOW")
- The combination of agency + certification name must be unique
- The combination of agency + certification abbreviation must be unique

**Running Validation:**

The project includes a validation script that checks all these constraints:

```bash
./scripts/validate.sh
```

This script will:

- Validate JSON syntax and schema compliance
- Check for duplicate IDs
- Verify agency names and abbreviations are unique
- Ensure certification names and abbreviations are unique within each agency
- Confirm all agency logos exist

## Examples

### Example: Finding Equivalent Certifications

Let's say you have a PADI Open Water certification and want to know the SSI equivalent:

1. Find the PADI Open Water entry in `certifications.json`
2. Look at the `equivalent_to` field
3. You'll see it lists "SSI Open Water Diver"

### Example: Understanding Prerequisites

To see what you need for PADI Advanced Open Water:

```json
{
  "id": "cert-padi-aow",
  "prerequisites": {
    "certifications": ["cert-padi-ow"],
    "general": ["Minimum age 12 years"]
  }
}
```

This means you need:

- PADI Open Water certification (or equivalent)
- To be at least 12 years old

### Example: Agency Status

Some agencies have merged or closed:

```json
{
  "id": "agency-example",
  "status": "merged",
  "replaced_by": "agency-other"
}
```

This tells you that this agency merged with another one.

## Common Questions

### Q: Why do some fields have null or empty values?

A: Not all information is available for every certification or agency. We add data as we verify it.

### Q: Can I add certifications from my local dive shop?

A: No, we only include certifications from recognized training agencies that issue official certification cards.

### Q: What's the difference between "deprecated" and "renamed" status?

A:

- **Deprecated**: The certification is no longer offered but existing certs are still valid
- **Renamed**: The certification still exists but under a new name

### Q: How often is the data updated?

A: We review and update the data regularly. Check the `meta.version` field in each file to see when it was last updated.

### Q: Can I use this data in my own project?

A: Yes! The datasets are MIT licensed, free for any use. The dive signal illustrations, `datasets/dive-signals.json` and its translations (`datasets/i18n/*/dive-signals.json`) are CC BY 4.0. See LICENSE.md.

### Q: What if I find conflicting information?

A: Please report it as an issue. Include links to official sources so we can verify the correct information.

### Q: What are common validation errors?

A: Here are the most common validation errors and how to fix them:

1. **Duplicate agency name/abbreviation**: Two agencies have the same name or abbreviation
   - Fix: Check if one is a typo or if they're actually the same agency
2. **Duplicate certification name within agency**: An agency has two certifications with the same name
   - Fix: Often these are different levels (e.g., "Rescue Diver" vs "Master Rescue Diver") - make the names distinct
3. **Duplicate certification abbreviation within agency**: An agency has two certifications with the same abbreviation

   - Fix: Each certification needs a unique abbreviation within its agency (e.g., "RD" vs "MRD")

4. **Missing agency logo**: An agency exists in the dataset but has no logo file

   - Fix: Add a PNG or SVG logo to `assets/agency-logos/` with the agency ID as filename

5. **Invalid ID format**: IDs must follow the pattern `agency-xxx` or `cert-xxx`
   - Fix: Use only lowercase letters, numbers, and hyphens after the prefix

## Need More Help?

- **Questions?** Open a discussion on [GitHub](https://github.com/majani-plus/divekit-open-data/discussions)
- **Found a bug?** Report it in [Issues](https://github.com/majani-plus/divekit-open-data/issues)
- **Want to contribute code?** See [CONTRIBUTING.md](../CONTRIBUTING.md)

Remember: Every contribution helps make diving certification information more accessible to everyone! 🤿
