# 🧬 Mutation Trail X

Built by Sourabh Singh

Python | Streamlit | Biopython | Matplotlib | ChEMBL API | NCBI E-utilities | RCSB PDB

A research workflow for tracing the path from a genetic mutation to protein disruption and therapeutic opportunity.

---

## Overview

Mutation Trail X is a precision-medicine research pipeline that connects multiple layers of biological evidence into a single, auditable workflow.

It helps researchers answer four critical questions in sequence:

1. Where does the CRISPR edit occur in the DNA?
2. How does that mutation sit in the protein structure?
3. Does the mutation need expert review, based on simple protein rules?
4. Which drug activity records exist for the affected target?

Instead of manually jumping across NCBI, PDB, and ChEMBL, the pipeline consolidates the workflow into one dashboard for structured investigation and review.

---

## Why this project exists

In precision medicine, a mutation is not the end of the story. It is the beginning of a biological chain. A variant may appear benign in a raw sequence, yet still sit in a region that matters for the protein's shape, surface, or function.

The challenge is that the relevant evidence is spread across disconnected sources:

- DNA sequence data from NCBI
- Structural information from RCSB PDB
- Activity and drug-binding records from ChEMBL

Researchers lose time, context, and confidence when these steps are disconnected. Mutation Trail X exists to provide a structured trail from mutation to mechanism to treatment, with every step visible for review.

---

## What the pipeline does

The system follows a 4-step evidence chain:

### 1. CRISPR Target Analysis
- Fetches the gene's RefSeq mRNA record from NCBI (records over 100 kb are rejected, since a gene is far shorter)
- Scans both strands for PAM motifs (NGG, NAG, NGA, NGC)
- Reads the 20 nt protospacer directly upstream of each PAM
- Filters by GC content (30 to 70 percent in the app)
- Counts mismatches against the entered guide and labels each site as On-target or Near-match in this sequence
- For SpCas9 (NGG), reports the expected cut site, 3 nt upstream of the PAM

### 2. Human-in-the-Loop Verification
- Requires researcher confirmation before protein analysis starts
- Prevents fully automated biological decisions
- Ensures the sequence and target interpretation are checked before structural analysis

### 3. Protein Impact Analysis
- Maps the mutation onto a PDB structure, using the PDB's own residue numbering
- Checks that the residue in the structure matches the reference amino acid in the mutation
- Reports secondary structure (helix, sheet, or loop) from the PDB header
- Estimates burial by counting C-alpha neighbours within 5 Å (a proxy, not a solvent-accessibility calculation)
- Scores BLOSUM62, Kyte-Doolittle hydrophobicity change, charge change, and size change
- Shows a 3D C-alpha backbone view with the mutated residue highlighted, and a hydrophobicity profile over ±20 residues
- Assigns a heuristic label: "Flagged for review" or "Neutral"

### 4. Drug Activity Lookup
- Searches ChEMBL for an exact drug name match
- Returns the drug's activity records in an overview, unfiltered by default
- Converts IC50, Ki, Kd, EC50 and AC50 values to nanomolar units
- Bins inhibition values (IC50, Ki, Kd) into strength labels: Very Strong, Strong, Moderate, Weak, Inactive
- Shows the strongest (lowest) IC50 per target in a chart

---

## Key capabilities

- Gene-based DNA retrieval with a size guard
- CRISPR site scan on both strands with mismatch counts
- Sequence verification gate for biological oversight
- Mutation-to-structure mapping on the PDB's own numbering
- Protein review flags with the rules printed in the code
- Drug activity overview with unit normalization and strength bins
- Static matplotlib charts with downloadable PNG files

---

## Tech stack

- Language: Python
- UI: Streamlit
- Data analysis: Pandas, NumPy
- Bioinformatics: Biopython
- Structural visualization: Matplotlib (3D C-alpha trace)
- Biological databases:
  - NCBI E-utilities
  - RCSB PDB
  - ChEMBL
- Visualization: Matplotlib (static charts only)

---

## Validation and testing

This project is built with a test-driven mindset. The validation suite targets biologically risky edge cases and conversion accuracy to prevent silent logic errors.

### Planned test areas
- Sequence math: reverse complement, invalid bases, PAM scan on both strands, 20 nt guide boundary
- Guard rules: records over 100 kb rejected, unknown PAM names raise an error
- Protein rules: mutation format, numbering mismatch, flag thresholds
- Unit conversions: uM, mM, pM, and M to nM
- Strength bins: inhibition thresholds, non-inhibition types not binned
- ChEMBL handling: exact name match, retry and HTTP status reporting (with stubbed responses)
- Live checks: NCBI, RCSB, and ChEMBL, kept in a separate file and marked as live

### Validation status
- Test suite for the current engine: to be added and run before this README is published
- Result counts: to be filled in after the run

---

## Example use case

A researcher might begin with the HBB gene and the E6V mutation (sickle cell variant) and ask:

- Where do the candidate guide sites fall within the gene, and how many mismatch the guide?
- Where does residue 6 sit in the structure, and how many neighbours does it have?
- Does the rule set flag the mutation for review, and which rule fired?
- What activity records exist for the drug the researcher is interested in?

Mutation Trail X is designed to help answer these questions in a single structured workflow.

---

## Local setup

### 1. Clone the repository

```bash
git clone https://github.com/CodeXSourabhsingh/Mutation-Trail-Explorer.git
cd Mutation-Trail-Explorer
```

### 2. Install dependencies

```bash
pip install streamlit pandas numpy matplotlib biopython requests
```

### 3. Set the NCBI contact email

NCBI asks for a contact email. Set it as an environment variable. It is not stored in the code.

PowerShell (this session only):

```powershell
$env:MTE_ENTREZ_EMAIL="you@example.com"
```

### 4. Run the app

```bash
streamlit run mutation_trail_x_app.py
```

---

## Project assumptions and constraints

This project is intended for research support, not direct clinical decision-making.

### Important limitations
- Research use only: This tool does not provide clinical diagnoses or treatment recommendations.
- Heuristic flags: "Flagged for review" uses hand-chosen thresholds that have not been validated against experimental data. It is not a stability or pathogenicity prediction.
- Numbering: The mutation position is taken as the PDB's own residue number. No UniProt-to-PDB mapping is performed.
- Structure view: The 3D view is a C-alpha backbone trace, not an atom-level render.
- No repair prediction: The engine reports the cut site only. It does not predict the repair outcome.
- API latency: The pipeline depends on live external services, which may be slow. ChEMBL can take minutes on the free API.
- Human verification required: The workflow intentionally includes a review gate before deeper downstream analysis.

---

## Why the human-in-the-loop step matters

The system is intentionally designed to avoid premature automation in biology and medicine.

> "The mode is a data decision, not a capability decision. We build the bridge; the physician decides."

This reflects the project's philosophy: computational tools can support exploration and prioritization, but expert review remains essential in scientific and clinical decision-making.

---

## Future roadmap

Planned improvements include:

- Merge with the central dogma pipeline and the molecular sequence engine
- A frozen JSON output format for each stage, so runs can be compared and reproduced
- A single-protein, human-only drug filter, applied in the JSON-freeze step
- Atom-level structure rendering
- Stronger off-target scoring models
- Integration with more protein structure sources
- Support for additional organisms and gene families

---

## Final note

Mutation Trail X is not meant to replace biological expertise or laboratory testing. It is a decision-support platform that reduces the manual burden of connecting genomic, structural, and therapeutic evidence into one traceable workflow.

---

"The mode is a data decision, not a capability decision. We build the bridge; the physician decides."
