# PRISM-X

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-0d9488?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
</p>

**A big biomarker file in. The patients whose values sit unusually far from the rest out. Bad values counted, never turned into numbers.**

PRISM-X is a statistical screening engine for large patient files. It reads a table of patients with one biomarker value each, scores every value against the rest of the file (or against its own mutation cohort), and returns the flagged patients, exact counts, and an Excel or CSV report. It is built for the first screening step that data teams usually do by hand or in scripts.

**Vision.** A reviewer should get the same answer from a 10,000-row file and a 100-million-row file, should see exactly how much bad data was left out, and should never have a blank or a `-999` quietly become a real number.

> Research prototype. Not a medical device. Not clinically validated. It flags values that are statistically unusual compared with the file it was given. It does not say a value is abnormal, wrong or unsafe, and it does not recommend any action. A qualified person decides what a flag means.
> The code is private. A demo is available on request, and I am happy to show the code under NDA.

---

## 1. The problem

Screening a large biomarker column for outliers sounds simple. It goes wrong in predictable ways.

- **Placeholder codes contaminate the statistics.** A value such as `-999` meaning "not measured" is a real number to a computer. A few thousand of them drag the mean and inflate the standard deviation, so genuine outliers stop being flagged.
- **Extreme values hide themselves.** The same extreme values that should be flagged also enlarge the standard deviation, so the cutoff moves outward. This is called masking.
- **Cohorts have different normal ranges.** One pooled cutoff can flag a whole mutation group as unusual and miss real outliers inside another.
- **Large files break tools.** Spreadsheets stop at about one million rows, and loading a very large file whole can exhaust memory.
- **Silent failure.** A script that quietly turns blanks into zeros gives a clean-looking but wrong answer, and nobody sees it.

PRISM-X solves the **screening step**: it handles bad values openly, offers three methods for three situations, reads big files in pieces, and shows its cutoffs so a reviewer can check the work.

## 2. The solution

```
CSV upload -> login check -> read in pieces of 1,000,000 rows
           -> clean (blank, text, infinite, placeholder codes = Invalid)
           -> screen (standard, robust or per group)
           -> flagged list + exact counts + cutoffs used
           -> Excel / CSV report -> temporary file deleted
```

**Input:** a CSV with a patient ID, a numeric biomarker value, and an optional mutation (cohort) label.

**Output:** every patient marked with one of these:

| Status | Meaning |
|---|---|
| Normal | Within the cutoff for the chosen method |
| Low / High | Unusually low or high compared with this file (or this cohort). A statistical flag only |
| Invalid | Blank, text, infinite, or a listed placeholder code. Left out of the calculation and counted |
| Not scored | Per group only: the cohort has fewer than 10 valid values or no variation, so no fair cutoff exists |

Design rules that make the answer trustworthy:

1. **Bad values are never converted.** Blank, text, infinite and listed placeholder codes become Invalid. They are counted and shown, never turned into zero.
2. **The reviewer names the junk codes.** A box accepts up to 20 placeholder codes (for example `-999`, `9999`). If the box is empty, `-999` is treated as a real value, so the box must be filled when codes exist.
3. **Three methods, one choice.** Standard, robust and per group. The user picks one, and the result says which.
4. **Exact on big files.** The file is read in pieces. The mean and spread are combined exactly across pieces, so a huge file gives the same answer as a small one.
5. **The cutoffs are shown.** The mean, spread, median and thresholds that were used appear with the result.
6. **Capped list, exact totals.** A very long flagged list is capped for the screen and download. The counts stay exact.
7. **Input is never edited.** The uploaded values are not changed or overwritten.
8. **No storage.** No patient table is kept. The temporary upload is deleted after the request.

## 3. The math

Method level. These are standard statistical methods, not a parameter dump.

### 3.1 The class, the topper and the backbencher

Picture a class. The file is the class, each patient is a student, and the biomarker value is the marks.

- A **topper** (far above the rest) gets a **High** flag. A **backbencher** (far below the rest) gets a **Low** flag.
- A student whose answer sheet is **absent** is **Invalid**. PRISM-X does not give that sheet a zero.
- One extreme topper pulls the class average up and makes the whole class look more spread out, so a second topper can slip through. That is **masking**, and it is why the robust method exists.
- A school has sections. Judging each **section** on its own is the **per group** method. A section with fewer than 10 students is **Not scored**, because the average of a tiny section is not fair.
- Far from average is not good or bad. A topper is not a better patient and a backbencher is not a worse one. The flag only says "look here".

### 3.2 Standard method (mean and standard deviation)

```
mean = sum(x) / n
SD   = sqrt( sum((x - mean)^2) / (n - 1) )      # sample SD, divides by n - 1
z    = (x - mean) / SD
flag High if z > 2,  Low if z < -2
```

In a normal (bell-shaped) distribution about 4.55% of values lie beyond 2 SD, split between the two tails. So roughly 5% flagged in clean, normal-looking data is expected. It is not an error rate.

### 3.3 Robust method (median and MAD)

```
MAD        = median( |x - median| )
modified z = 0.6745 * (x - median) / MAD
flag when |modified z| > 3.5                    # Iglewicz and Hoaglin
```

The median and MAD hardly move when a few values are extreme, so junk codes and extreme values do not hide each other. If more than half the values are identical, MAD is 0. PRISM-X then uses the mean absolute deviation (sigma = 1.253314 x MeanAD). If that is also 0, nothing is flagged and a warning is shown.

### 3.4 Per group method (z-score inside each cohort)

The standard z-score is calculated separately inside each mutation cohort, with the same cutoff (|z| > 2). A cohort with fewer than 10 valid values, or no variation, is **Not scored**.

### 3.5 Exact merging across pieces

A big file is read 1,000,000 rows at a time. For each piece PRISM-X keeps three numbers: the count `n`, the mean, and the sum of squared deviations `ss`. Two pieces are merged exactly (Chan et al., parallel variance):

```
n    = n1 + n2
delta = mean2 - mean1
mean = mean1 + delta * n2 / n
ss   = ss1 + ss2 + delta^2 * n1 * n2 / n
SD   = sqrt( ss / (n - 1) )
```

The standard method makes two passes: the first finds the exact global mean and SD, the second flags each piece against them. Memory stays flat however large the file is.

### 3.6 Determinism

Same file, same method, same placeholder codes, same output. There is no randomness and no learning.

## 4. The biology

PRISM-X does not model biology. It screens numbers. This section says what the numbers mean and where the biology can mislead a statistic.

- **A biomarker is a measured value.** Examples are a blood count, an enzyme level, or an expression level. PRISM-X treats the column as a plain number. It has no units and no reference ranges.
- **A statistical flag is not a clinical finding.** "Unusual compared with this file" is a different statement from "abnormal for a human". A healthy patient can be a statistical outlier, and a sick patient can sit in the middle of the file.
- **Many lab values are skewed.** Biology often makes a long tail on one side. A z-score assumes a bell shape and can over-flag the long tail. The robust method resists extreme values but does not fix a skewed shape. No log transform is applied.
- **Cohorts really can differ.** A mutation can shift a biomarker for a whole group. That is why the per group method exists, and also why it can hide a real difference between cohorts: inside each cohort, that cohort is treated as its own normal.
- **Missing is not zero.** A missing measurement (not drawn, below detection, sample failed) is information about the process, not a value of 0. Placeholder codes such as `-999` are how many systems write "missing". Treating them as numbers is one of the most common silent errors in data screening.
- **What PRISM-X does not do.** It does not find mutations, assign units, apply reference intervals, adjust for age, sex, site, visit or assay batch, or decide what a flag means.

## 5. The interface

<img width="1790" height="850" alt="image" src="https://github.com/user-attachments/assets/077b9aaf-8c96-4f1c-ae21-a6ad4888dda3" />

<img width="1782" height="815" alt="image" src="https://github.com/user-attachments/assets/55aafdae-9974-4f6a-a41b-da6be0f158ec" />

<img width="1741" height="825" alt="image" src="https://github.com/user-attachments/assets/2342cf1f-e71d-46ab-81b6-189980056b75" />

<img width="1719" height="797" alt="image" src="https://github.com/user-attachments/assets/f9851ba7-7618-470f-ace9-cd0c322388d2" />

<img width="1909" height="718" alt="image" src="https://github.com/user-attachments/assets/5bf0383f-6083-42bd-9eb3-769a6c1d43c9" />

<img width="1750" height="587" alt="image" src="https://github.com/user-attachments/assets/38dbc495-77c9-4440-be41-afc17e352cbe" />


The interface has a dark and a light theme (toggle in the header). It does the formatting. All flagging is done by the engine.

<img width="1800" height="838" alt="image" src="https://github.com/user-attachments/assets/03006e70-0c5a-430a-805e-8bba7b09a9c9" />

<img width="1654" height="837" alt="image" src="https://github.com/user-attachments/assets/4ece8778-ccf2-414f-b3ec-57ae4349ae0b" />


## 6. Architecture

```
  Browser (React, on Vercel)
       |  POST /token            login, token valid 8 hours, wrong passwords rate limited
       |  POST /api/process_csv  CSV + method + placeholder codes
       v
  FastAPI (main.py, on Render)
       |  size cap, token check, temporary file
       v
  +-----------------------------+      +-----------------------------+
  | standard                    |      | robust and per group        |
  | read in 1,000,000-row       |      | whole column needed:        |
  | pieces, merge exactly,      |      | row cap applies             |
  | two passes                  |      | (prism_methods.py)          |
  | (PRISM_x_engine.py)         |      |                             |
  +--------------+--------------+      +--------------+--------------+
                 \                                    /
                  +--> flagged list (capped), exact counts, cutoffs, report
                       temporary file deleted
```

| File | Job |
|---|---|
| `main.py` | FastAPI back end: `/health`, `/token`, `/api/process_csv`. Size and row limits, reading in pieces |
| `PRISM_x_engine.py` | Cleaning, the standard method, exact chunk merging |
| `prism_methods.py` | The robust and per group methods and the cutoff constants |
| `prism_auth.py` | Login tokens (8 hour expiry) and the login rate limiter |
| `App.jsx` | The React front end |
| `prism_make_csv.py` | Makes synthetic test files |
| `prism_speed_test.py`, `prism_pandas_speed_test.py`, `prism_file_speed_test.py` | Benchmark scripts |
| `test_prism_x_v2.py`, `test_prism_methods.py`, `test_prism_coverage_gaps.py` | The test suites |
| `make_prism_public_input.py` | Turns the public UCI file into a PRISM-X input and prints independent expected flag counts (section 7.2) |
| `check_in_r.R`, `check_methods_in_r.R` | Independent cross-checks in R |

Key choices:

- **Standard reads in pieces.** Only one piece is in memory at a time, so memory stays flat.
- **Robust and per group need the whole column.** The median and MAD cannot be merged exactly across pieces, so these two methods are capped at 2,000,000 rows on the server by default.
- **Limits.** Upload size is capped at 200 MB by default, and the returned flagged list at 200,000 rows. Totals stay exact. All three limits are settings on the server.
- **Access control.** Login is required, tokens expire after 8 hours, and repeated wrong passwords are rate limited.
- **Privacy.** No patient table is stored. The temporary upload is deleted at the end of the request.
- **Stack.** Python, FastAPI, pandas, NumPy, React, pytest. The web page is on Vercel and the server on Render, both on free tiers for demonstration.

## 7. PyTest

PRISM-X is checked three ways: automated tests, a cross-check against Excel and R, and runs on the live website.

**Run it:**

```
python -m pytest -q
```

**Results:**

```
78 passed
```

**Coverage.** 100% line coverage on the four product files (`PRISM_x_engine.py`, `main.py`, `prism_auth.py`, `prism_methods.py`): 486 statements, 0 missed. This is line coverage only. Branch coverage has not been measured.

```
python -m pytest --cov=PRISM_x_engine --cov=main --cov=prism_auth --cov=prism_methods --cov-report=term-missing -q
```

<img width="1266" height="364" alt="image" src="https://github.com/user-attachments/assets/5fd296ff-7e18-40e0-9c49-4c5f45984e1f" />


**What the tests prove:**

| Group | What it proves |
|---|---|
| hand-calculated answers | small files with known answers give exactly those flags |
| bad data | blank, text, infinite and listed placeholder values become Invalid, are counted, and are left out of the maths |
| edge cases | zero variation, duplicate IDs, tiny cohorts, zero spread, all-invalid column |
| exact merging | a file read in pieces gives the same mean, SD and flags as the whole file |
| the three methods | standard, robust and per group each give valid output on the same data |
| login and upload rules | no token, expired token, wrong password, oversize file and row-cap refusals |

The tests are in `test_prism_x_v2.py` (engine and API), `test_prism_methods.py` (robust and per group) and `test_prism_coverage_gaps.py` (the remaining lines and edge cases).

### 7.1 Independent cross-check

On a 10,000-patient synthetic file (20 mutation cohorts), every method was compared with Excel and R, and then with the live website.

| Method | Flagged (low / high) | Checked against |
|---|---|---|
| Standard | 715 (300 / 415); mean 152.40, SD 36.56 | Excel and R: same numbers |
| Robust | 706 (292 / 414); median 150.63 | R: same numbers |
| Per group | 704 (294 / 410); 20 cohorts scored | R: same numbers |

On a second synthetic file (30 blank or text values and 25 deliberate `-999` values), typing `-999` in the placeholder box raised the invalid count from 30 to 55 and moved the robust result from 35 flagged to 10, and the per group result from 271 to 336. The live website matched R in every case.

This shows the code does what its rules say. It does not show the rules suit your biomarker.

### 7.2 Tested on a public dataset

PRISM-X was run on a real public file, with the flag counts compared with an independent calculation.

**Source.** Breast Cancer Wisconsin (Diagnostic), UCI Machine Learning Repository. Wolberg, W., Mangasarian, O., Street, N., and Street, W. (1993). https://doi.org/10.24432/C5DW2B. Licence: CC BY 4.0. 569 patients, no missing values.

**Mapping.** The file was converted with `make_prism_public_input.py`:

| PRISM-X column | Taken from |
|---|---|
| `patient_id` | the dataset's ID number |
| `biomarker_value` | `area_mean` (mean nuclear area from a fine needle aspirate image) |
| `mutation_type` | the diagnosis letter, B (benign, 357 patients) or M (malignant, 212 patients) |

`mutation_type` is used here only as a cohort label so the per group method has cohorts. **It is not a mutation.**

**Result.** The engine's flag counts were compared with a separate plain NumPy calculation using the same definitions (sample SD for the standard method, MAD for the robust method, each cohort's own mean and SD for per group).

| Method | PRISM-X flagged | Independent calculation | Centre and spread |
|---|---|---|---|
| Standard (\|z\| > 2) | 23 (4.04%) | 23 | mean 654.89, SD 351.91 |
| Robust (\|modified z\| > 3.5) | 24 (4.22%) | 24 | median 551.1, MAD 153.3 (scaled spread 227.28) |
| Per group (\|z\| > 2) | 20 (3.51%) | 20 (B: 12, M: 8) | B mean 462.80, SD 134.29; M mean 978.38, SD 367.94 |

All three counts match exactly.

<img width="1747" height="830" alt="image" src="https://github.com/user-attachments/assets/8c1ef68a-85fa-43cf-8d6b-c00b3d6cc8e7" />

<img width="1739" height="826" alt="image" src="https://github.com/user-attachments/assets/95a11415-056a-4636-9fcf-6b3015a90030" />

<img width="1758" height="835" alt="image" src="https://github.com/user-attachments/assets/1b4b5403-5eb8-4fb6-9f6c-8abe141bada8" />

<img width="1901" height="319" alt="image" src="https://github.com/user-attachments/assets/6721f78a-6713-44f1-b5d1-72049c5fe1fa" />


**What this shows and does not show.**

- It shows the engine's arithmetic and flag counts agree with an independent calculation on a real, skewed, public column.
- The standard and robust methods flag only patients in the M cohort, because malignant areas are larger. The per group method judges each cohort against its own normal and flags patients in both (B: 12, M: 8). The choice of method changes who is flagged.
- Area cannot be negative, but the lower limits of the standard and robust ranges are below zero (-48.94 and -244.38). This is what a symmetric rule does on a skewed column (see section 4).
- A flag means "unusual compared with this file or cohort". It does not mean a diagnosis, and it does not show that the tool detects anything medically.
- This is a test on a public dataset. It is not a clinical validation.

## 8. Scale

Synthetic data. Laptop: Core i5-13420H (8 cores), 16 GB, no GPU, Windows 11.

| Test | Result | Note |
|---|---|---|
| Real CSV file, 100 million rows (2.78 GB), run from the terminal script | 257 seconds (about 389,000 rows per second) | About 82% of this time is reading and parsing the file |
| In-memory, 1 billion rows, pandas engine, 4 workers | 140.5 seconds | Generated data, not a file read |
| In-memory, 2 billion rows, NumPy, 4 workers | 47.2 seconds | Shows the maths limit, not what a user's file costs |
| 4 workers versus 1, 200 million rows | 3.68 times faster, identical answers | |

The web demo is capped by its upload and row limits (section 6). The 100-million-row run used the terminal script, not the website. The in-memory runs show how fast the maths is. They do not show what a user's file costs, because reading the file is most of the time.

## 9. Vision

PRISM-X is the screening engine of the X series, and it answers one question.

| Engine | Question it answers |
|---|---|
| **PRISM-X** | Which values in this big file sit unusually far from the rest, and how much of the file was too bad to use? |

- It reads values. It does not read biology.
- It is the first screening pass, not the final analysis.
- It shows its cutoffs, so a reviewer can repeat any flag by hand.

## 10. Limits and roadmap

- **Real clinical data has not been tried.** The scale tests and most of the unit tests use synthetic data. One public dataset (UCI, 569 patients, section 7.2) has been run, with the flag counts matching an independent calculation. No real-world clinical file has been used.
- **Thresholds are conventions.** 2 (standard and per group) and 3.5 (robust) are common statistical conventions, fixed in this version. They were not chosen for any biomarker and are not clinically derived.
- **Assumes roughly bell-shaped data.** Skewed biomarkers can be over-flagged on the long tail. No log transform.
- **Per group can hide real differences between cohorts.** It also flags more patients overall.
- **Cohort means mutation type only.** Site, visit, sex, age and assay batch are not separate groupings.
- **No units and no reference ranges.**
- **No validation package or audit trail.** There is no electronic signature, user-level change log or formal validation record, so it is not suitable for regulated (GxP) use.
- **Maths checked against Excel and R by the author only.** No independent expert review has been done.
- **Benchmarks are from one machine.** The demo runs on free tiers with size limits.
- **Not a substitute for a validated statistical analysis.** For final regulated analysis an established, validated tool remains the right choice.
- Synthetic and public de-identified data only. Research prototype, not a medical device.

## 11. About the Architect

**Sourabh Singh**
**Founder and Lead Systems Architect**

Sourabh Singh is a self-taught systems architect who builds:

- The pipeline
- Stage-level validation
- Test suites
- Safety checks
- Deterministic synthetic test workflows
- The local dashboard interface

Biology, clinical interpretation, and patient-level decision-making should remain under the review of qualified professionals.

Looking for a reviewer, a biostatistician, a clinical data manager or a CRO data team. If that is you, message me.

---

## 12. Legal Disclaimer

This project is a **research prototype**.

It is:

- Not a medical device
- Not approved or cleared by the FDA, CDSCO, or any other authority
- Not for clinical use
- Not a source of diagnosis or treatment instructions
- Not a substitute for professional clinical judgment
- Not suitable for prescribing or modifying patient care
- Not suitable for regulated (GxP) analysis

Outputs are for **technical information and research only**.
