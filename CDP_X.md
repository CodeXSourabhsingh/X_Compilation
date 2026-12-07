
 "Central Dogma Pipeline (CDP)": "Deterministic DNA-to-protein pipeline with CRISPR guide search, mutation placement, drug and repair checks. Python, pytest."

2. The Problem: Sequence steps fail silently. A guide can match the wrong strand. A protein position can be off by one because of numbering. A repair codon can encode the wrong residue. None of these throws an error by default.

3. The Solution: Every stage checks itself. Seven steps, in order:
   - Translation: reads codons, refuses unknown codons, flags an internal stop.
   - CRISPR search: finds the guide site on both strands, refuses guides that are not 20 bases or contain N, filters high-GC sites.
   - Numbering: places the mutation in translated or mature numbering, refuses a reference residue that does not match.
   - Drug stage: records the drug option with its activity flags.
   - Repair stage: builds a restore codon and a variant codon that differ by one base and encode the right residues.
   A failed stage returns a named error and passes no bad data on.

4. Clinical Deep Dive: The Biology and the Math. A table with two columns, Concept and Rule used in the code:
   - Transcription and translation: codons of three bases, standard genetic code, stop codon ends the read.
   - CRISPR guide: 20 bases. The cut site is on the strand that carries the NGG PAM. Guides with N or another length are refused.
   - GC content: high GC is flagged as an off-target risk. The flag is a warning, not a verdict.
   - Numbering: translated numbering includes the initiator Met. Mature numbering removes it. HBB is 147 aa translated and 146 aa mature.
   - Repair and variant codons: the restore codon encodes the normal residue, the variant codon encodes the disease residue, and the two differ by exactly one base.
   Genes used in the tests: HBB E6V, TP53 R175H, BRCA1 M1775R, INS V3L (PDB numbering), CFTR G551D. Each is an example of a rule, not a clinical recommendation.

5. Safety Catches and Overrides. Bullets:
   - A guide of the wrong length or with an unknown base is refused before any search runs.
   - A reference residue that does not match the position is refused in the numbering step.
   - The drug stage reports what the drug option is, not what a patient should take.
   - Each stage's output includes its check result, so a failed check is visible.
   - For HBB E6V, both repair donors break the guide's PAM on purpose, so the repaired allele cannot be cut again. The dashboard shows this as "Guide site broken."

6. Enterprise Architecture. A table with Layer and What it is:
   - Pipeline: Python modules, one per stage, pure functions. No network calls during a run. [confirm module names]
   - Frozen data: mRNA, genomic region (NG_059281.1), PDB 2HHB, and ChEMBL drug activities, each with a SHA-256 digest. Fetched once by the freeze scripts.
   - Synthetic data: gene-like sequences from a fixed seed (20261201). The stress test builds 1,000 cases from it.
   - Interface: React + Vite dashboard (central_dogma_web), run locally.
   - Hosting: none. Runs on the author's laptop.

7. UI and Visual Validation. The dashboard shows the sequence, the GC sliding window, the CRISPR site track, a human check gate, protein impact, the drug panel, and the repair template with restore and variant options and a FASTA download. The human check gate sits before protein and drug results. Screenshot placeholders, to be added by the author:
   - [Add: dashboard run with confirm card]
   - [Add: repair template with restore and variant options]
   - [Add: final_test summary table]
   - [Add: terminal run of final_test.py with 46 passed]

8. The Pipeline. Sequence, translation, CRISPR search, numbering and mutation placement, protein check, drug check, repair check, summary.

9. Testing, Validation and Edge Cases. A table: File, Tests, What it checks:
   - edge_case.py, 35, biological edge cases: guide length, GC flag, numbering, empty input
   - fuzz_test.py, 14, random and broken sequences: clean errors, no crash
   - donor_test.py, 21, repair and variant codons: one-base difference, right residue
   - final_test.py, 46, full pipeline across five genes: every stage passes
   - stress_test_1k.py, 2, 1,000 synthetic cases: same seed, same result
   Total: 118 tests. Coverage: 100% line and branch on CDP_X.py and CDP_fixied.py only. State that scope. The tests check that each stage follows its written rules. They do not check the rules against lab data.

10. Known Gaps. Bullets:
   - The rules were checked against reference sequences by the author, not by an independent reviewer.
   - Drug-stage output is descriptive only and has not been reviewed by a clinical pharmacist.
   - Determinism is shown on one machine and one seed. Re-run the same seed to confirm.
   - The off-target search covers the given region only. No genome-wide off-target search has been run.
   - NHEJ outcomes are not modelled. Indels from non-homologous end joining are not predicted.

11. Regulatory Strategy. CDP is a research prototype. It is not a medical device and makes no clinical recommendation. Any clinical use would need regulatory review (CDSCO in India, FDA in the US) and laboratory validation of the rules.

12. Vision

Planned flow

Step What happens
1. Intake Next.js frontend collects the patient record. Pydantic validation at the API gate.
2. Molecular CDP runs on the sequence and mutation.
3. Patient-level NEXUS checks trials, drugs and blood. PGx checks genotype and dosing. Each returns its
verdict with reasons.
4. Merge The combined verdict takes the most restrictive result from the engines. Each reason is kept
with its source engine.
5. Review A clinician sees all reasons and decides. Nothing is prescribed automatically.

14. About the Architect. Sourabh Singh, Founder and Lead Systems Architect. Self-taught. Builds the pipeline, the tests and the safety checks. Biology and clinical review come from qualified people.

15. Legal Disclaimer. Research prototype. Not a medical device. Not for clinical use. Outputs are for information only and are no substitute for clinical judgment. Not cleared or approved by FDA, CDSCO, EMA or MHRA. Do not enter real patient data into any public demo. The architect assumes no liability for clinical outcomes.
