ReSPEC
======

Research Structured Prompt Engineering Contract

## Abstract

- **Vision**: A _ReSPEC_ document captures the scientific intent, context, 
  inputs, and outputs of a research software project that begins with human 
  understanding and proceeds iteratively with AI assistance.
- **Format**: A ReSPEC is a plain-text Markdown file structured like a 
  scientific paper combined with a software specification:
  - **Name**: A single-token identifier used for both the file name (e.g., 
    `respec.md`) and its parent directory (`respec/respec.md`), which lives 
    as a GitHub repository or a subdirectory within one.
  - **Title**: A concise, one-line summary describing the tool and its 
    biological purpose.
  - **Abstract**: Bullet points summarizing the intent and defining features. 
    The first bullet point is always a **Vision** statement.
  - **Introduction**: A narrative section establishing the biological setting, 
    *background*, and *significance* of the project, supported by citations in 
    the **References** section.
  - **Specific Aims**: The executable core of the contract. Explains how inputs
    are transformed into outputs using concrete biological examples that serve
    as operational truths (test cases). Kept conceptually simple (1–3 pages).
  - **Hierarchy**: Complex projects are decomposed into modular sub-projects,
    each housed in its own directory with its own ReSPEC.
  - **References**: Citations to foundational biological literature, 
    standard methods, and external software libraries.
- **Workflow**: A ReSPEC is drafted and refined in the following sequence:
  1. Humans start with a biological problem and write a **Vision** statement.
  2. Humans draft an initial ReSPEC *without* AI and `git commit` it.
  3. Humans refine the ReSPEC for edge cases and clarity with AI assistance.
  4. Humans direct AI to implement the software from the ReSPEC.
  5. Humans test the implementation against the operational truths in **Aims**.
  6. Return to step 3 as many times as necessary.

## Introduction

In computational biology, generative AI makes it trivial to produce working 
code without understanding the underlying science. When researchers treat AI 
as a vending machine for scripts, they risk generating tools that ignore 
biological edge cases, misapply statistical assumptions, or become unreadable 
black boxes months later.

A ReSPEC solves this problem by inverting the traditional coding workflow. 
Inspired by Donald Knuth’s concept of literate programming and the structure 
of NIH/NSF grant proposals, a ReSPEC treats the human-readable scientific 
rationale as the primary source code. Before any implementation occurs, the 
author must articulate *why* the tool is needed, *how* it fits into existing 
biological literature, and *what* constitutes a scientifically valid output.

By committing the initial human-authored draft to version control before AI 
involvement, the ReSPEC preserves an auditable trail of human intent. When a 
researcher returns to a project months later—or hands it off to a lab mate—the 
document provides complete context without requiring anyone to reverse-engineer 
hundreds of lines of AI-generated syntax.

## Specific Aims

To construct a valid ReSPEC, every document must specify its operational 
truths through concrete input-output pairs and explicit biological constraints:

### Aim 1: Define Biological Inputs and Assumptions

- State the exact file formats, data types, and biological provenance of
  expected inputs (e.g., FASTA nucleotide sequences, VCF variant calls, or count
  matrices).
- Explicitly state biological assumptions and boundary conditions (e.g., how
  ambiguous bases like `N`, missing values, or empty files must be handled).

### Aim 2: Specify Concrete Input-Output Examples (Operational Truths)

- Provide at least two small, human-verifiable examples showing exact input 
  data and expected output results.
- Include both a standard "happy path" biological case and an edge case 
  (e.g., a low-complexity repeat sequence or a malformed header) that tests 
  the scientific logic of the tool.

### Aim 3: Constrain Implementation & Environment

- Define non-functional requirements such as command-line interface (CLI) 
  flags, target programming language (e.g., Python 3.11+ using only the 
  standard library or Biopython), and performance expectations.

## Hierarchy

Complex biological software should never live inside a single monolithic 
ReSPEC. Instead, large projects are decomposed into smaller, single-purpose 
tools, each governed by its own ReSPEC in a nested directory structure:

- **Parents**: None (this document defines the root specification).
- **Children**:
  - `examples/complexity_filter/complexity_filter.md` — A sample ReSPEC 
    demonstrating sequence entropy filtering.
  - `examples/rubric.md` — Evaluation criteria for grading student-authored 
    ReSPEC documents.

## References

- Buffalo, V. (2015). *Bioinformatics Data Skills: Reproducible and Robust 
  Research with Open Source Tools*. O'Reilly Media.
- Knuth, D. E. (1984). *Literate Programming*. The Computer Journal, 27(2), 
  97–111. https://doi.org
- Meyer, B. (1992). *Applying "Design by Contract"*. Computer, 25(10), 40–51. 
  https://doi.org
- Sandve, G. K., Nekrutenko, A., Taylor, J., & Hovig, E. (2013). *Ten Simple 
  Rules for Reproducible Computational Research*. PLOS Computational Biology, 
  9(10), e1003285. https://doi.org
- Wilson, G., Bryan, J., Cranston, K., Kitzes, J., Nederbragt, L., & Teal, 
  T. K. (2017). *Good enough practices in scientific computing*. PLOS 
  Computational Biology, 13(6), e1005510. 
  https://doi.org
