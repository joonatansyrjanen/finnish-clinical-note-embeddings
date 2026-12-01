# Mock vascular surgery data (verisuonikirurgia)

Synthetic copies of the 28 HUS Acamedic tables for the vascular surgery cohort, 600 patients. Nothing here is real. File names, columns and formats match the real export (26.10.2026), so code written against these files should run on the real folder unchanged.

## Format

- `;` separator, `.` as the decimal separator
- Timestamps like `2024-10-10T21:00:00.000Z`, dates like `2024-10-10`
- Booleans as `true` / `false`
- `, ` inside `*_lista` columns
- `merkinta_teksti` has no line breaks

## IDs

- Only `MOCK_avainlista` has the henkilötunnus (test numbers 900-999). Every other table has the pseudonym (`MOCK_1234567`) in `henkilotunnus`, so join on that column.
- Other IDs are 64-character hex hashes and still join across tables (`shjakso_id` to `luotu_shjakso_id` and `tehty_shjakso_id`, and so on).
- `BCB_*` tables store ICD-10 and NCSP codes directly.
- The diagnosis of a note is the main diagnosis (`paadiagnoosi = true`) of its care episode in `Apotti_diagnoosi`, joined on `shjakso_id`.

## Answer key

`_mock_truth.csv` has one row per patient: hospital, true diagnosis, recorded diagnosis, operation and language. It does not exist in Acamedic, so the pipeline must not depend on it.

## What is planted

- **Hospital:** Tornisairaala, Jorvi and Peijas each have their own writing style and staff names
- **Note type:** each `merkinta_valilehti_selite` has its own structure
- **Diagnosis:** 12 codes in 5 groups (I70, I71, I65, I83, I74), from hard to tell apart to easy
- **Confounding:** AAA and carotid patients go mostly to Tornisairaala, varicose veins mostly to Jorvi and Peijas
- **Realism:** copy-forward notes, very short and very long notes, label noise in 12 % of patients, phone controls during COVID-19, some notes in Swedish

## Check against the real export

- The tab names `Kuntoutus` and `Sosiaalityö` are guesses.
- Procedure, imaging, specialty and SNOMED codes are placeholders.