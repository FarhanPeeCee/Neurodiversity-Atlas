# Neurodiversity Policy Atlas

An interactive map of which neurodevelopmental conditions each country's policies name — and which they leave out.

**→ [View the atlas](https://farhanpeecee.github.io/Neurodiversity-Atlas/)**

95 countries, 288 policy instruments, source-verified against original legislation where possible.

---

## What this is

Most comparative work on disability policy asks *whether* a country has a framework. This atlas asks a narrower and more revealing question: **once a country has a framework, which conditions does it actually name?**

The distinction matters because naming is not incidental. In India, the Rights of Persons with Disabilities Act 2016 defines a closed Schedule of 21 specified disabilities. Specific Learning Disabilities are on it; ADHD is not. The consequence is not rhetorical — without a listing there is no disability certificate on ADHD grounds, no "benchmark disability" status, and no access to the provisions that follow from it.

The atlas records that pattern across every instrument it holds.

## Using it

Six views, switchable at the top of the map:

| View | Shows |
|---|---|
| Policy structure | How many instruments name a condition, and at what level of government |
| ADHD / Autism / Dyslexia–SLD | Whether each condition is included, excluded, not named, or not assessed |
| Primary education / Higher education / Workplace | Whether a country's instruments reach that sector |
| Conditions named | How many distinct neurodevelopmental conditions appear across a country's instruments |
| Country Ranking | A four-dimension composite score (see below) |

Click any legend colour to filter the map and table. Click a country for its full instrument list — each with year, type, conditions included and excluded, sectors, and source.

## Data

| File | Contents |
|---|---|
| `data/countries.csv` | 95 rows, one per country — rolled-up status, sector coverage, ranking, evidence status |
| `data/policies.csv` | 288 rows, one per policy instrument — the underlying record |
| `data.json` | The same data prepared for the web map, with country geometry |
| `atlas-standalone.html` | The whole atlas as one file. Download and open offline |

The two-table structure is deliberate. A country-level summary can describe conditions reliably but cannot describe *instruments* reliably — a country with eight laws does not have one position, it has eight. `policies.csv` is the primary record; `countries.csv` is derived from it.

## Method

**Condition taxonomy** follows the DSM-5-TR neurodevelopmental disorders chapter and ICD-11 block 6A00–6A0Z. Policy definitions of "neurodevelopmental" match neither classification cleanly, which is itself a finding; where an instrument uses a statutory term that differs from clinical usage, the statutory term is recorded and mapped.

**Exclusion** is recorded with its mechanism, not merely asserted. `exclusion_basis` distinguishes a condition absent from a closed statutory list (`closed_list_absent`) from one excluded by a narrow definition (`statutory_definition_narrow`) from one simply never enumerated (`not_enumerated_generic`). Only the first three licence a claim that a condition is excluded as a matter of law.

**Country Ranking** sums four binary dimensions, after the AAN-DI framework:

1. **Legal recognition** — a national law, regulation or standard in force that explicitly names a neurodevelopmental condition
2. **National strategy** — a national strategy, plan or programme in force
3. **Employment** — provision covering employment or vocational training
4. **Healthcare** — provision covering healthcare

Scores map to tiers: 4 = Comprehensive policy framework, 3 = Partial policy integration, 1–2 = Emerging, 0 = No policy found.

**Sector coverage** is recorded per instrument and rolled up per country as three tri-state fields — `Covered`, `Not covered`, `Not assessed`. The third value matters: 60 of 95 countries have no sector detail recorded for any instrument, and they are absent from the counts rather than scoring zero.

Among the 35 countries that do carry sector detail, primary education is covered in 29 and the workplace in 20, but **higher education in only 7** — Greece, India, Italy, Panama, the Philippines, Qatar and Thailand. Provision that exists for children largely stops at the end of schooling.

**Boundaries** are Natural Earth 1:50m Admin 0 (public domain), projected to Equal Earth (Šavrič, Patterson & Jenny, 2018).

## Limitations — please read before citing

**Most records are not yet individually verified.** 205 of 288 policy instruments have not had their conditions checked against the original text, concentrated in Europe, Africa and the Americas. For those, a blank `conditions_excluded` means **not checked** — not *nothing excluded*. The two are not the same claim and the atlas does not pretend otherwise. Each country carries its own `evidence_status`.

**The ranking covers 35 of 95 countries, and 25 of those 35 are Asian.** This is not a finding about Asian policy. It reflects where the verification work has been done: the Asian set was researched in depth, so its instruments carry the sector tagging the ranking requires. Germany, Denmark and Norway each have several instruments recorded and still cannot be ranked. Countries shown as *Not assessed* are unranked for lack of data, **not ranked last**.

**Dimensions 2–4 use looser tests than their definitions.** The AAN-DI specification requires a national strategy to carry budget, timeline and annual reporting, and healthcare provision to be publicly funded. Neither is verifiable from the current corpus, so the atlas tests whether such provision exists at all. Scores are therefore an upper bound.

**Four DSM-5/ICD-11 neurodevelopmental categories never appear** in any of the 288 instruments: speech sound disorder, stuttering, social pragmatic communication disorder, and stereotypic movement disorder. Tourette syndrome appears twice, both in Norway. This may be a real absence in policy or an artifact of search terms; it has not yet been tested.

**Coverage is partial.** 95 of roughly 195 sovereign states. The uncoloured areas of the map are a statement about the research, not about those countries.

## Citation

> Peecee, F. (2026). *Neurodiversity Policy Atlas* [Data set and interactive map].
> https://github.com/FarhanPeeCee/Neurodiversity-Atlas

## Licence

Data and documentation: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Natural Earth boundary data is public domain.

## Author

Farhan Peecee — PhD scholar in Psychology, University of Kashmir.
