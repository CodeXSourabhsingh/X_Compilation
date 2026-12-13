# NEXUS X1
<h1 style="color:#111827; font-weight:900; letter-spacing:-0.03em; margin-top:1.25rem;"> NEXUS X1</h1>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-0d9488?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
</p>

**A reported mutation in. A trial match and a blood-safety verdict out. Deterministic, hash-verified, tested.**

NEXUS X1 (engine version X1.2) is a clinical decision-support prototype. A researcher gives it one patient: age, sex, disease, blood counts with units, comorbidities, and the mutation already found by a genomic test. It returns one verdict with the reason, the matched trial, the drug in the knowledge base, and the source of every item it used.

**Vision.** CDPX reads the mutation at the molecular level. NEXUS X1 takes the same mutation to trials, drugs and blood safety. Codon X, coming next, joins the two answers in one view.

> Research prototype. Not a medical device. Not clinically validated. It flags, it does not prescribe. The clinician decides.
> The code is private. A demo is available on request, and I am happy to show the code under NDA.

---

## 1. The problem

A genomic test finds a mutation. After that, three questions follow, and they live in three different places.

1. Is there a trial built for this mutation?
2. Is there a targeted drug, and is it unsafe for this patient's other conditions?
3. Is this patient's blood safe enough to enter?

A clinician cannot read thousands of reports and answer all three for each patient by hand. Many existing tools look at lab values and flag the unusual ones. Few start from the mutation and carry the case through trial matching and a safety check in one step.

NEXUS X1 reads the report first and gives the clinician a short, checkable summary.

## 2. The solution

```
patient case -> input check -> data integrity check -> drug stage -> trial stage -> blood gate -> verdict
```

One patient in, one JSON result out:

| Field | Meaning |
|---|---|
| `verdict` | one of the final verdicts below |
| `recommended_drug` | the drug in the knowledge base for this disease, gene and mutation, or standard therapy |
| `matching_trial` | the included trial or trials for this gene and disease |
| `safety_warnings` | every block and flag, in plain words |
| `decision_rationale` | why, stage by stage |
| `sources` | where the drug, trial and blood rules came from |

Verdicts:

| Verdict | Meaning |
|---|---|
| `CLEARED` | a trial matches and every blood check passes |
| `CONDITIONAL` | a trial matches, but a value is outside its reference range. Flagged for the researcher |
| `BLOCKED` | a severe value, a platelet count below the trial floor, or a drug contraindication |
| `NO_MATCHING_TRIAL_FOUND` | no included trial for this gene and disease |
| `INVALID_INPUT` | the case is incomplete or impossible (missing age, sex or units, a blood value that is not a number). Nothing is guessed |
| `DATA_NOT_VERIFIED` | the data files do not match their fingerprints. The engine refuses to run |

Design rules:

1. **Deterministic.** Rules and data only. No machine learning, no language model, no randomness. Same input, same output.
2. **Exact match.** Disease, gene and mutation must match exactly (case and spacing are normalised). A partial mutation does not match a longer one.
3. **Verified data.** Trials, drug entries and blood rules are fingerprinted with SHA-256. One changed byte stops the engine.
4. **Human review gate.** A person chooses the trials. Nothing enters the published data until it is reviewed.
5. **Every answer shows its sources.**
6. **No patient data stored, no patient value logged.**
7. **Units are required and never converted.** A blood value without its unit is refused, not guessed.

## 3. The math

The engine is a rule system, so the math is logic and intervals, not statistics.

To make the rules easy to picture, this README uses one story throughout: **the School of Hidden Mutation**. The math section is the school's rulebook. The biology section is the school's people.

### 3.1 The principal's rulebook (verdict logic)

In the school, the principal wrote the rules once. Every student is judged by the same rulebook, on the same day, in the same way. There is no mood and no favourite. That is what "deterministic" means here: no AI model inside the engine, only written rules.

Let `hb`, `wbc`, `plt` be the blood values, `sev` the severe cut-offs, `F` the platelet floor of the matching trial, and `[lo, hi]` the reference interval for each value (Hb depends on sex, and a disease can override an interval).

```
BLOCKED      if  hb < sev_hb  or  wbc < sev_wbc  or  plt < F
             or  a listed comorbidity is a contraindication of the drug
CONDITIONAL  else if any value lies outside its [lo, hi]
CLEARED      otherwise
```

| In the school | In the engine |
|---|---|
| The rule says "no student leaves for the competition with a fever" | Severe value or platelets under the floor: `BLOCKED` |
| The rule says "a mild cough is noted, the headteacher decides" | Value outside its reference range: `CONDITIONAL` |
| The student passes every check | `CLEARED` |
| A student on the list for a different house is never called by mistake | Exact match on disease, gene and mutation |

Rules of the rulebook:

- Reference intervals are **inclusive**: a value exactly on a limit is inside it.
- A platelet count **exactly at the floor** is not blocked.
- When several trials match, the **strictest floor** (the largest) is used. This is the safe choice, and the researcher selects the trial.
- If a trial has no floor, a low platelet count is **flagged, not blocked**.
- The order matters: a contraindication stops the run **before** the blood stage.
- **Severity order.** `BLOCKED` outranks `CONDITIONAL`, which outranks `CLEARED`. Any block wins over any flag.

### 3.2 The gate at the school door (input check)

Before anything else, the school office checks the admission form. A student with no age, no sex, or a blood report without units does not enter the school at all.

```
age        a whole number, 18 to 120 (inclusive)
sex        M or F
hb, wbc, platelets   finite numbers, each above 0
units      hb in g/dL, wbc in x10^9/L, platelets in x10^9/L
```

- Case and spacing in units are tolerated. A different unit is **refused, never converted**, because a silent conversion is how wrong numbers get through.
- NaN and infinity are refused.
- Any failure gives `INVALID_INPUT` with every problem named.

### 3.3 The principal's seal (data integrity)

The rulebook is sealed. For each data file, `SHA-256(file)` must equal the digest in the manifest. A missing, unreadable, edited or malformed file gives `DATA_NOT_VERIFIED` and no drug or trial information is shown.

| In the school | In the engine |
|---|---|
| The principal's seal on the rulebook | SHA-256 fingerprint of each data file |
| A torn or changed page breaks the seal | One changed byte gives `DATA_NOT_VERIFIED` |
| The rules change only when a doctor or investor sends a new report and the principal re-seals the book | Rules change only through a reviewed re-freeze by the maintainer |

### 3.4 The foundation (determinism check)

A cohort of synthetic patients is generated with a fixed seed, run through the engine, and compared with an independent oracle, patient by patient. The result must match every time. This and the test suite are the school's foundation: if the foundation shakes, the tests fail first.

### 3.5 "Show your working"

Every answer carries its sources, like a student who must show the working in the exam. A verdict with no source is not accepted.

## 4. The biology

### 4.1 What the engine is reasoning about

- **A mutation can decide treatment.** In some cancers and inherited diseases, one specific change in one gene points to a targeted drug or a trial built for that change. The same gene with a different change is a different case, which is why the match is exact.
- **Published pairs in this release:** HBB E6V (sickle cell disease), BRCA1 M1775R (breast and ovarian cancer), CFTR G551D (cystic fibrosis), EGFR L858R (non-small cell lung cancer), and TP53 in solid tumours, which has no matching trial in the published data by design and returns `NO_MATCHING_TRIAL_FOUND`.
- **The blood gate (CBC).** Three counts decide safety: haemoglobin (oxygen carrying, low means anaemia), white cells (infection defence, very low means leukopenia) and platelets (clotting, a trial often sets a minimum). Many treatments suppress the bone marrow, so a trial usually requires safe counts before entry.
- **Contraindications.** A drug can be unsafe with certain other conditions. They are taken from the drug label (openFDA), checked by a person, and block the case before the blood stage.
- **Reference ranges** depend on sex for haemoglobin, and a disease can override a range.

### 4.2 The School of Hidden Mutation

Picture a school. Every student has a report card with marks. A few students stand out at the top, the toppers. Most tools only look at the marks and point at the toppers.

But some students carry a **hidden line on the report card** that the marks do not show. In the real world, that hidden line is the **mutation**, and it is revealed only by a **genomic test**. The lab finds it from the patient's sample. NEXUS does not find it. NEXUS starts after the lab has written it on the report.

Once the hidden line is known, the school has a team that takes the student through, in order:

| Person at the school | Job at the school | What it is in NEXUS X1 |
|---|---|---|
| **The toppers** | Stand out by their marks | Lab-value outliers. What most tools stop at |
| **The hidden line on the report card** | A fact the marks never showed | The mutation, revealed by the genomic test |
| **The PT teacher** | Picks the right team and competition for this student | Trial matching: the trial built for this gene and this change |
| **The class teacher** | Knows the student's other conditions and what the medicine does with them | Drug stage: is the targeted drug unsafe with this patient's other conditions? A contraindication blocks |
| **The security guard** | Checks the student is fit before they "go out to compete" | The blood gate: haemoglobin, white cells, platelets against the trial's rules |
| **The headteacher** | Takes the final decision | The clinician. NEXUS flags, the clinician decides |
| **The vice principal** | Handles a whole class at once and returns one result sheet | Batch processing: up to 5,000 patients per file, one report. A bad row is named, never guessed |
| **The principal's rulebook** | Same written rules for everyone | Deterministic rules, no AI model in the engine |
| **The principal's seal** | A changed rulebook is spotted at once | SHA-256 fingerprints. Rules change only through a reviewed re-seal |
| **The foundation** | The building must not shake | The test suite |
| **"Show your working"** | Every mark needs the steps | Every answer cites its source |

How one student moves through the school:

1. **Office check.** The form must be complete: age, sex, blood values with units. If not, the student is turned back and told exactly what is missing.
2. **Seal check.** The rulebook seal must be intact. If not, the school closes.
3. **Class teacher.** Is the drug unsafe with this student's other conditions? If yes, the student stops here: `BLOCKED`.
4. **PT teacher.** Is there a trial built for this exact gene and change? If not: `NO_MATCHING_TRIAL_FOUND`.
5. **Security guard.** Are the blood counts safe for that trial? Severe or under the floor: `BLOCKED`. Slightly outside the normal range: `CONDITIONAL`, handed to the headteacher. Otherwise: `CLEARED`.
6. **Headteacher.** The clinician reads the short, sourced summary and decides.

One more point from the school: a student with **no hidden line** is not "cleared for everything". A trial is built for a specific mutation, so a student without it simply does not belong to that trial. And no student can be given a hidden line by the school. Only the lab can find it.

Honest limits: blood ranges and trial entries are pending clinician review, and the output is decision support for a researcher.

## 5. The interface

The dashboard is a React front end on top of the FastAPI backend. It has three working areas.

**Single patient.** Enter one case and get the verdict, the reason, the trial, the drug and the sources on one screen.

<img width="1920" height="741" alt="Screenshot 2026-12-13 165655" src="https://github.com/user-attachments/assets/f9b288c3-9857-440e-a6ea-b7059f1806e1" />

<img width="1911" height="812" alt="Screenshot 2026-12-13 165707" src="https://github.com/user-attachments/assets/79a1ee78-41c1-4737-b9c8-df667f48741d" />

<img width="1819" height="844" alt="Screenshot 2026-12-13 165722" src="https://github.com/user-attachments/assets/2af1ee61-26fb-4236-b495-99fd5ffa3190" />

**Batch processor.** Upload a CSV or PDF list (up to 5,000 patients, 2 MB) and get one report. Rows that fail the input check are named with the reason.

<img width="1629" height="780" alt="Screenshot 2026-12-13 170712" src="https://github.com/user-attachments/assets/d921f193-d404-415a-b806-014e5e80faf5" />

<img width="1756" height="788" alt="Screenshot 2026-12-13 170718" src="https://github.com/user-attachments/assets/085b28ce-847b-44d2-948f-0afeacec656d" />

<img width="1779" height="827" alt="Screenshot 2026-12-13 171547" src="https://github.com/user-attachments/assets/3cc2cec2-433b-4fd0-be1c-fa831d561a66" />

<img width="1671" height="878" alt="Screenshot 2026-12-13 171740" src="https://github.com/user-attachments/assets/b5d8fd91-74ae-4fd1-b6f2-e79d4c7d1e64" />


**Why 5,000 patients per file.** The live demo runs on a free hosting tier, and the 5,000 cap keeps each request inside the free-tier limits. A larger file would use up that allowance and the request would fail. This is a limit of the free demo, not of the engine: the engine itself ran 1,000,000 synthetic patients in the scale test (section 8), and the cap can be raised on a paid deployment.

**Targets.** The published gene and mutation pairs the engine knows about.

<img width="1779" height="704" alt="Screenshot 2026-12-13 165554" src="https://github.com/user-attachments/assets/225f83f2-f1c1-4110-8934-9d1ef92136dc" />


The interface does the formatting. All decisions are made by the engine.

## 6. Architecture

```
  CSV / PDF / single case
            |
   +--------v---------+      FastAPI: access password, strict input
   |   API layer      |      validation, body-size cap, rate limit,
   |   main.py        |      CORS allow-list, docs off by default,
   +--------+---------+      short errors, no values in logs
            |
   +--------v---------+      the engine module is not edited by the API
   |  nexus_data.py   |      (a thin loader)
   +--------+---------+
            |
   +--------v---------+      input check -> hash check -> drug ->
   |  NEXUS_X.py      |      trial -> blood gate -> verdict
   |  (engine X1.2)   |      (input rules in nexus_input.py)
   +--------+---------+
            |
   trials.json   mutations.json   blood_parameters.json   nexus_manifest.json
   (frozen, reviewed, SHA-256 fingerprinted)
```

| File | Job |
|---|---|
| `NEXUS_X.py` | The engine and the verdict logic |
| `nexus_input.py` | Input rules: age, sex, blood values and units |
| `nexus_data.py` | Loads published data for the API |
| `main.py` | FastAPI backend: `/api/health`, `/api/targets`, `/api/run`, and batch routes |
| `nexus_batch.py` | Reads CSV or PDF lists (up to 5,000 patients, 2 MB) and builds the report |
| `freeze_nexus.py` | Builds the data with a human review gate (below) |
| `synthetic_cohort.py` | Generates synthetic patients for tests and scale runs |
| `blood_parameters.json` | Blood rules, kept outside the code |

**How the data is built (the review gate).** A person lists the trial IDs they have read. `freeze_nexus.py` fetches only those records from ClinicalTrials.gov and the drug labels from openFDA, and saves each raw response with its SHA-256 digest. Every entry starts as unreviewed. The reviewer sets the platelet floor (or marks it not applicable) and decides whether to include it. Publishing **refuses** if any included entry is unreviewed or has no floor decision, and then writes the manifest.

**Security.** Access password on every data route (refuses all requests if none is set), unknown fields refused, input checked against strict patterns, nothing from a request used as a file path, request size capped, per-client rate limit, API docs off unless enabled, security headers, short error messages with stack traces kept in the server log only.

**Configuration.** Environment variables only: `ACCESS_PASSWORD`, `ALLOWED_ORIGINS`, `RATE_LIMIT_PER_MIN`, `ENABLE_DOCS`. No secrets in code.

## 7. PyTest

```
378 tests passed, 0 failed
2 skipped, 3 warnings, 380 collected
25 s without coverage, 41 s with coverage (Windows, Python 3.13)
```

The 2 skipped tests are platform-dependent checks. One reads open file handles and only runs on Linux. The 3 warnings come from third-party libraries (Starlette, anyio, ReportLab), not from NEXUS code.

**Coverage: 96% overall. The engine, `NEXUS_X.py`, is at 100%.**

| File | Statements | Missed | Coverage |
|---|---|---|---|
| `NEXUS_X.py` (engine) | 229 | 0 | 100% |
| `nexus_batch.py` | 135 | 3 | 98% |
| `nexus_data.py` | 54 | 2 | 96% |
| `main.py` (API) | 238 | 18 | 92% |
| `nexus_input.py` | 61 | 6 | 90% |
| **Total** | **717** | **29** | **96%** |

<img width="1884" height="298" alt="Screenshot 2026-12-13 152147" src="https://github.com/user-attachments/assets/02cb5a4f-0897-4f70-844a-fcfdaf1c1a8f" />


| Suite | What it proves |
|---|---|
| Input check | Age must be a whole number from 18 to 120, both limits inclusive. Sex must be M or F. Blood values must be finite and above zero. Units are required and must be g/dL and x10^9/L. A missing field, a wrong unit, NaN, infinity, text and booleans are all refused with a named reason. The engine returns `INVALID_INPUT` for each |
| API | Health needs no password. Data routes refuse a missing or wrong password. Bad shapes give 422, oversize bodies 413, too many requests 429. Security headers set. CORS allows only listed origins. Docs off by default. An engine crash gives a short 500 and logs no patient values. The password never appears in a response |
| Engine core | All clear, severe anaemia and severe leukopenia block, platelets below the trial floor block, outside reference range flags but does not block, contraindication blocks and stops before blood, no drug gives standard therapy and still checks the trial, partial mutation does not match a longer one, every result shows its sources |
| Edge cases | Empty, blank, missing, text, negative, zero, NaN and infinite inputs are refused. Names match without case or extra spaces. Boundary tests on every cut-off, both sides. Limits are inclusive. The engine does not change the input profile. Results have the same keys and are JSON-safe |
| Fuzz | Random and hostile inputs never crash the engine and always return a known verdict. Same input gives the same output. Normalising a name twice gives the same result |
| Data integrity | A missing manifest, a missing, unreadable or edited data file, a malformed or backwards blood range, and a single changed byte all give `DATA_NOT_VERIFIED` and no drug or trial information |
| Cohort and oracle | The saved synthetic cohort matches its generator. Every runnable verdict is reached. The engine matches an independent oracle for every synthetic patient. Every blocked patient has a reason, every conditional patient has a flag and no critical, every cleared patient has neither |
| Gene coverage | Every published pair gives its drug and its trials. A gene is never matched to another disease. An unknown gene gives no trial. Every published pair runs without a data error |
| Data freeze | Publishing refuses unreviewed entries, a missing floor decision, and contraindications that are not a list. Unreviewed trials do not block and are not published. Only included trials set the platelet floor |
| Stress | 3,000 sequential runs in 3.61 s (1.20 ms each). 800 concurrent runs on 8 threads in 1.54 s, matching the sequential answers. Very long inputs handled quickly. One bad run does not affect the next |

Run it:

```
python -m pytest -q --ignore=mutants
python -m pytest --ignore=mutants --cov=NEXUS_X --cov=nexus_data --cov=nexus_batch --cov=main --cov=nexus_input --cov-report=term -q
```

## 8. Scale

Synthetic patients only, engine path, on a laptop (Core i5-13420H, 8 cores, 16 GB, no GPU).

| Test | Result |
|---|---|
| 3,000 sequential runs | 3.61 s, 1.20 ms per patient |
| 800 concurrent runs on 8 threads | 1.54 s, same answers as sequential |
| 1,000,000 synthetic patients | 364 s, about 2,745 patients per second |

<img width="1918" height="775" alt="Screenshot 2026-12-12 133613" src="https://github.com/user-attachments/assets/abaf8fe7-037d-45ca-8a13-c28399518946" />

This shows speed and repeatability on synthetic data. It does not show clinical accuracy.

## 9. Vision

NEXUS X1 is one engine in a plan of three, and each engine answers one question.

| Engine | Question it answers | Status |
|---|---|---|
| **CDPX** (Central Dogma Pipeline) | What does this gene and mutation do at the molecular level? Takes a gene and a mutation, takes no patient data | Published |
| **NEXUS X1** | Is there a trial and a drug for this mutation, and is this patient's blood safe enough? | This release |
| **Codon X** (the orchestrator) | What do both engines say about the same case, side by side? | Next |

**Why an orchestrator.** A clinician asks one question about one case, and today the answer lives in two places: the molecular view of the mutation, and the clinical view of trials, drug and blood safety. Codon X joins the two answers on the **gene and the mutation** and shows them in one overview.

How it is built:

- Each engine stays separate and keeps its own interface. Each one returns JSON.
- The orchestrator does not merge the engines or change their rules. It reads both answers and puts them together.
- No patient data goes to the molecular engine. It only ever sees a gene and a mutation.
- Every answer keeps its own sources, so the combined view can be checked back to each engine.

Codon X is not released yet. It will be published after NEXUS X1.

## 10. Limits and roadmap

- Blood ranges and trial entries are pending clinician review.
- NEXUS needs a reported mutation. It does not find mutations: a patient sample and a lab test do that first.
- A small published set of gene and mutation pairs. Each addition needs a reviewed entry.
- The free demo limits a batch file to 5,000 patients (free hosting tier).
- Synthetic data only. Research prototype, not a medical device.

Next:

- [ ] Clinician review of blood ranges, trials and wording
- [ ] Verify every trial entry on ClinicalTrials.gov
- [ ] Independent code review under NDA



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

Outputs are for **technical information and research only**.

---

## 13. License and Attribution

Use of this project should follow the repository license and source-data licenses.

Frozen reference data and third-party resources may have separate terms of use.

Third-party data must not be presented as independently validated clinical evidence.
