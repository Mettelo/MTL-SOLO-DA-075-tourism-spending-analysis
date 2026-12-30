# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [ONS Estimates of overseas residents’ visits and spending](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/datasets/estimatesofoverseasresidentsvisitsandspendingintheuk)

Download 2025 annual edition (16 Oct 2026) XLSX; use published visits, spend and nights by country/area of residence where present. Use definitions and quality notes linked from the dataset.

**Required scope:** 2025 UK inbound visits by country of residence, choose 10 explicitly named countries with matched visits and spend, exclude totals/areas. Use purpose only if same denominator/table coverage.

**Fields to locate:** country of residence; period; visits; spending; nights (if matching); publication units; estimate flags. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
ONS Crown copyright / OGL 3.0; cite edition and tables; no claim of ONS endorsement. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Units verified and converted
- joins one-to-one
- positive denominator
- cohort shares sum to 100% within rounding
- check five workbook cells
- omit unreliable estimates.