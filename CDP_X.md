<h1 style="color:#111827; font-weight:900; letter-spacing:-0.03em; margin-top:1.25rem;">Central Dogma Pipeline (CDP)</h1>

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-0d9488?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
</p>

**A Deterministic DNA-to-Protein Pipeline with CRISPR Guide Search, Mutation Placement, Drug Checks, and Repair Planning**

**Technology:** Python · pytest · React · Vite

---

## 1. Executive Summary

The Central Dogma Pipeline (CDP) is a deterministic research system for analysing DNA sequences, translating proteins, identifying CRISPR guide sites, placing mutations, checking drug-related activity, and evaluating repair templates.

The pipeline uses explicit validation at every stage. Invalid inputs and failed checks produce named errors instead of silent or incorrect results.

### Core Objectives

- Prevent sequence-stage failures from propagating downstream.
- Validate guide coordinates, strands, reference residues, and repair codons.
- Record all checks as visible pipeline outputs.
- Use synthetic and reference-derived examples for testing.
- Make the prototype suitable for research and further technical review.

---

## 2. The Problem

Biological sequence pipelines can fail silently or produce subtly incorrect results.

### Identified Failure Risks

- A guide may appear to match the correct site but occur on the wrong strand.
- A protein mutation position may be incorrect due to translated or mature numbering differences.
- A repair codon may encode the wrong amino acid.
- A pipeline stage may continue after an upstream validation failure.
- A warning may be interpreted as a definitive clinical decision.

---

## 3. The Solution

Every pipeline stage validates its own inputs and outputs. The stages run in a fixed sequence, and a failed stage passes no potentially invalid data to the next stage.

### Pipeline Stages

1. **Translation**
   - Reads codons in groups of three bases.
   - Uses the standard genetic code.
   - Refuses unknown codons.
   - Flags an internal stop codon.

2. **CRISPR Search**
   - Searches both DNA strands.
   - Requires guides to contain exactly 20 bases.
   - Refuses guides containing unknown bases such as `N`.
   - Filters or flags high-GC sites.

3. **Numbering and Mutation Placement**
   - Supports translated and mature protein numbering.
   - Verifies the reference residue at the specified position.
   - Refuses mismatches between the supplied residue and the reference sequence.

4. **Drug Stage**
   - Records the drug option and its available activity flags.
   - Reports descriptive activity information rather than clinical recommendations.

5. **Repair Stage**
   - Builds a restore codon and a variant codon.
   - Ensures the codons differ by exactly one base.
   - Verifies that each codon encodes the intended amino acid.
   - Records whether the repair breaks or preserves the guide PAM.

A failed stage returns a **named error** and prevents invalid downstream processing.

---

## 4. Clinical Deep Dive: Biology and Mathematics

| Concept | Rule Used by the Code |
|---|---|
| **Transcription and translation** | Codons contain three nucleotide bases. The standard genetic code is used. A stop codon ends translation. |
| **CRISPR guide** | Guides contain 20 bases. The cut site is identified on the strand carrying the `NGG` PAM. |
| **Unknown guide bases** | A guide containing `N` or another unknown base is rejected. |
| **GC content** | High-GC sites are flagged as an off-target risk. The flag is a warning, not a verdict. |
| **Translated numbering** | Includes the initiator methionine. |
| **Mature numbering** | Removes the initiator methionine. |
| **HBB length** | HBB is 147 amino acids in translated numbering and 146 amino acids in mature numbering. |
| **Repair codon** | Encodes the normal residue and differs from the variant codon by exactly one base. |
| **Variant codon** | Encodes the disease-associated residue and differs from the restore codon by exactly one base. |

### Reference Genes Used in Testing

| Gene | Example | Numbering Convention |
|---|---|---|
| **HBB** | E6V | Translated or mature numbering |
| **TP53** | R175H | Standard residue numbering |
| **BRCA1** | M1775R | Standard residue numbering |
| **INS** | V3L | PDB numbering |
| **CFTR** | G551D | Standard residue numbering |

These genes are examples of tested rules and are **not clinical recommendations**.

---

## 5. Safety Catches and Overrides

### Built-In Safety Checks

- Guides of the wrong length are rejected before search begins.
- Guides containing unknown bases are rejected before search begins.
- Reference residue mismatches are rejected during numbering.
- Drug-stage output is descriptive and not patient-specific medical advice.
- Every stage reports its validation result.
- Invalid stage output is not passed forward.
- Each HBB E6V repair donor breaks the guide PAM, preventing the repaired allele from being cut again.

### UI Confirmation State

For HBB E6V repair:

**Result:** `Guide site broken`
<img width="1268" height="601" alt="image" src="https://github.com/user-attachments/assets/09ba5c9e-cbf3-4e96-982d-08e6535ce446" />

<img width="1237" height="503" alt="image" src="https://github.com/user-attachments/assets/310d7712-4905-486e-aa76-560288469c18" />

---

## 6. Enterprise Architecture

| Layer | Purpose |
|---|---|
| **Pipeline** | Python modules implement one stage per module using pure functions. No network calls occur during a pipeline run. |
| **Frozen data** | mRNA, the genomic region `NG_059281.1`, PDB entry `2HHB`, and ChEMBL drug activities are stored with SHA-256 digests. |
| **Freeze scripts** | Fetch reference data once and store it locally for deterministic reuse. |
| **Synthetic data** | Test sequences are generated from fixed seed `20261201`. |
| **Stress test** | Builds 1,000 synthetic cases from the fixed seed. |
| **Interface** | React and Vite dashboard named `central_dogma_web`. |
| **Hosting** | Runs locally on the author's laptop. |
| **Network dependency** | No network calls occur during a pipeline run. |

---

## 7. User Interface and Visual Validation

### Dashboard Features

- DNA sequence display
- GC sliding-window plot
- CRISPR site track
- Human confirmation gate
- Protein impact summary
- Drug information panel
- Repair-template comparison
- Restore codon
- Variant codon
- Final test summary
- Terminal output for test execution

<img width="1247" height="784" alt="image" src="https://github.com/user-attachments/assets/332150dc-b60d-433f-8825-ab4e92674071" />

<img width="1230" height="610" alt="image" src="https://github.com/user-attachments/assets/de3fcc06-1557-4a77-b723-4d33d79e1895" />

<img width="1247" height="623" alt="image" src="https://github.com/user-attachments/assets/4c92c9bd-194b-4323-93df-b816ba2cf2c1" />

<img width="1230" height="739" alt="image" src="https://github.com/user-attachments/assets/9a1f8acc-0ad5-4d7c-a2bf-84c86536af6e" />

<img width="1248" height="776" alt="image" src="https://github.com/user-attachments/assets/66cdd999-9cba-4d95-9da1-8e45f23ac2d9" />

<img width="1711" height="247" alt="image" src="https://github.com/user-attachments/assets/fadba52a-55b9-4016-8941-a9fae3bb215e" />

<img width="1255" height="785" alt="image" src="https://github.com/user-attachments/assets/ac31b484-acbc-4d7b-91f7-53f20c976063" />

<img width="1242" height="749" alt="image" src="https://github.com/user-attachments/assets/fbc8b256-fb23-48ff-bb7c-aad8de07335a" />

<img width="1246" height="581" alt="image" src="https://github.com/user-attachments/assets/ee1c9ade-3b01-4c4a-abbe-523b11643cc3" />

<img width="1245" height="580" alt="image" src="https://github.com/user-attachments/assets/35d55e20-9799-4b1e-be0a-c19f695bab2a" />
<img width="852" height="278" alt="Screenshot 2026-12-06 204602" src="https://github.com/user-attachments/assets/07726a18-c61f-4056-9a6d-a5335938af94" />

<img width="1240" height="459" alt="image" src="https://github.com/user-attachments/assets/20dea87c-1fb0-4635-b6f9-5cd0757463f6" />
<img width="865" height="205" alt="Screenshot 2026-12-06 204541" src="https://github.com/user-attachments/assets/8602397e-c31a-497f-984f-3fd85d5cf676" />


### Required Visual Evidence

- Confirm card showing the human review gate
  <img width="1284" height="707" alt="image" src="https://github.com/user-attachments/assets/dfebbb15-3065-4f5e-bda3-78401be77b34" />

- Repair-template view showing restore and variant options
  <img width="852" height="278" alt="Screenshot 2026-12-06 204602" src="https://github.com/user-attachments/assets/70dce877-d07b-48eb-9145-61fb79f1b88d" />
  
  <img width="865" height="205" alt="Screenshot 2026-12-06 204541" src="https://github.com/user-attachments/assets/94daf363-87e1-4d29-861e-c302c83e80d0" />

- Final-test summary table
   <img width="1890" height="391" alt="image" src="https://github.com/user-attachments/assets/e90372a8-6c1a-4752-a55c-480b8b0e4896" />

- Terminal run output for `final_test.py`
  <img width="1909" height="761" alt="image" src="https://github.com/user-attachments/assets/140b0430-6c2e-4aae-a54f-ca299e44d991" />
  
  <img width="1920" height="837" alt="image" src="https://github.com/user-attachments/assets/80994536-d14a-4f8a-8b7d-96ce9ff0ae69" />

---

## 8. Pipeline Execution Flow

```text
Sequence
   ↓
Translation
   ↓
CRISPR Search
   ↓
Numbering and Mutation Placement
   ↓
Protein Check
   ↓
Drug Check
   ↓
Repair Check
   ↓
Pipeline Summary
```

### Result Characteristics

- Successful stages produce validated data and a check record.
- Failed stages produce a named error.
- Failed stages do not return repair templates or downstream recommendations.
- The final summary reflects the result of each stage.

---

## 9. Testing and Validation

| File | Tests | What It Checks |
|---|---:|---|
| `edge_case.py` | 35 | Guide length, GC flags, numbering, and empty-input handling |
<img width="1908" height="865" alt="Screenshot 2026-12-01 130712" src="https://github.com/user-attachments/assets/c68cf176-403f-49e0-9195-221f1a94afeb" />

<img width="1916" height="850" alt="image" src="https://github.com/user-attachments/assets/b8653415-801c-4893-9048-6c03f822cf1a" />

| `fuzz_test.py` | 14 | Random and malformed sequences, clean errors, and no crashes |
<img width="1920" height="730" alt="image" src="https://github.com/user-attachments/assets/d3ded6bf-82e7-468e-95a3-2bb25047d103" />

| `donor_test.py` | 21 | Repair and variant codons, one-base differences, and residue correctness |
<img width="1920" height="769" alt="image" src="https://github.com/user-attachments/assets/c6649800-672e-48ad-aa98-beeb0c9dab6c" />

| `final_test.py` | 46 | Full pipeline behavior across five genes |
<img width="1909" height="761" alt="image" src="https://github.com/user-attachments/assets/140b0430-6c2e-4aae-a54f-ca299e44d991" />

<img width="1920" height="837" alt="image" src="https://github.com/user-attachments/assets/80994536-d14a-4f8a-8b7d-96ce9ff0ae69" />

| `stress_test_1k.py` | 2 | 1,000 synthetic cases with deterministic seed behavior |
<img width="1907" height="690" alt="image" src="https://github.com/user-attachments/assets/a9d08d04-eccf-467e-ad3e-d6b060623bfc" />

| **Total** | **118** | **Combined test count** |

### Coverage Scope

- Coverage: **100% line and branch coverage**
- Covered modules:
  - `CDP_X.py`
  - `CDP_fixied.py`
- These modules are the only files included in the stated coverage result.

- <img width="1890" height="391" alt="image" src="https://github.com/user-attachments/assets/d9eadb29-96dc-45e4-9d27-3b246f94a829" />


### Validation Limits

The tests confirm that each stage follows the written implementation rules.

They do **not** independently prove that those rules match all clinical, biological, or regulatory requirements.

---

## 10. Known Gaps and Limitations

- The rules were checked against reference sequences by the author, not independently reviewed.
- Drug-stage output is descriptive only and has not been reviewed by a qualified clinical pharmacist.
- Determinism has been demonstrated on one machine with one fixed seed.
- Off-target search is limited to the supplied genomic region.
- No genome-wide off-target search is performed.
- NHEJ outcomes are not modelled.
- Indel effects from non-homologous end joining are not predicted.
- The prototype does not perform clinical dosing or patient-level recommendation.
- The tests do not replace laboratory, clinical, or regulatory validation.

---

## 11. Regulatory and Clinical Strategy

CDP is a research prototype.

It is:

- Not a medical device
- Not cleared or approved for clinical use
- Not designed to prescribe treatment
- Not a substitute for a clinician's judgment
- Not a clinical recommendation system

Any future clinical use would require appropriate regulatory review, including possible review by:

- **CDSCO** — India
- **FDA** — United States
- Relevant regional or national regulatory authorities

Future deployment would require independent biological, clinical, cybersecurity, and quality-system review.

---

## 12. Future Vision

The planned architecture expands CDP into a broader, clinician-reviewed decision-support workflow.

### Planned Workflow

| Step | What Happens |
|---|---|
| **1. Intake** | A Next.js frontend collects patient records. Pydantic validates the API input at the gate. |
| **2. Molecular Analysis** | CDP runs on the submitted sequence and mutation. |
| **3. Patient-Level Engines** | NEXUS checks trials, drugs, and blood data. PGx checks genotype and dosing. Each engine returns a verdict with reasons. |
| **4. Merge** | The combined verdict selects the most restrictive result. Every reason retains its source engine. |
| **5. Review** | A clinician reviews all reasons and makes the final decision. |
| **6. Action** | Nothing is prescribed automatically. |

### Intended Design Principle

**All engine outputs remain visible, traceable, and source-labelled until a qualified clinician makes the final decision.**

---

## 13. About the Architect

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

## 14. Legal Disclaimer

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

## 15. License and Attribution

Use of this project should follow the repository license and source-data licenses.

Frozen reference data and third-party resources may have separate terms of use.

Third-party data must not be presented as independently validated clinical evidence.
