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
  - **Related Works**: Complex projects are decomposed into modular
    sub-projects, each housed in its own directory with its own ReSPEC.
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

In bioinformatics, AI makes it trivial to produce working code without
understanding the underlying biology or computer science. An uninformed user
may create a program that appears to work, but doesn't actually solve the
problem very well. However, the real crime isn't a program that behaves
suboptimally; when a person hands imagination and creativity to generative AI,
they have given up on being a critical thinking scientist in favor of becoming
a copy-paste robot.

A ReSPEC solves this problem by inverting the traditional coding workflow.
Inspired by Donald Knuth’s concept of literate programming and the structure
of NIH/NSF grant proposals, a ReSPEC treats the human-readable scientific
rationale as the primary source code. Before any implementation occurs, the
author must articulate *why* the tool is needed, *how* it fits into existing
biological literature, and *what* constitutes a scientifically valid output.

A ReSPEC isn't just a specification for how to build a piece of software. It is
knowledge-transfer. The bioinformatics lab is often filled with transient
members who continually reinvent the wheel. A ReSPEC enables the next scientist
to pick up where the previous scientist left off.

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

## Related Works

Complex biological software should not live inside a single monolithic ReSPEC.
Instead, large projects are decomposed into smaller, simpler tools, each
governed by its own ReSPEC. ReSPECs that are within the same repository must
refer to each other in both directions with relative file paths. ReSPECs may
also refer to each other by URL.

- `complexity_filter/complexity_filter.md`: A sample ReSPEC demonstrating
  sequence entropy filtering. It references this ReSpec as `../respec.md`.
- `another_thing`: A place-holder for a more complex project with multiple
  levels of composition or nesting.
- `template/template.md`: A ReSPEC template for inspiration.
- `https://github.com/iankorf/_____`: A place-holder for a future work that
  references this ReSpec.

## References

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
