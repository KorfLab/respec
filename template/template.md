<project_name>
==============

[One-line summary describing the biological tool and its purpose]

## Abstract

- **Vision**: [One clear sentence describing the human intent: what biological 
  problem this tool solves and what it transforms.]
- **Inputs**: [File formats, data types, and biological provenance expected.]
- **Outputs**: [Exact output format, summary metrics, or filtered records produced.]
- **Interface**: [How the tool is invoked, e.g., command-line arguments, stdin/stdout.]

## Introduction

[Paragraph 1: Describe the biological setting, background, and significance of 
this project. Explain WHY this tool is needed and HOW it fits into existing 
biological workflows. Cite foundational papers or existing tools using 
(Author, Year) format and list them in References below. Do not use subheadings.]

[Paragraph 2: Discuss existing methods or tools, their biological assumptions 
or limitations, and how this tool addresses a specific analytical gap.]

## Aims

[Briefly state the core transformation from input to output. Keep this section 
conceptually simple (1–3 pages) using concrete, hand-verifiable biological 
examples as operational truths.]

### Aim 1: Input Specifications & Biological Assumptions
- **Format & Provenance**: [Define valid input schemas, headers, and units.]
- **Boundary Conditions**: [Specify how edge cases are handled—e.g., ambiguous 
  bases (`N`), missing values (`NA`), empty files, or sequence length limits.]

### Aim 2: Operational Truths (Input-Output Examples)
- **Example 1 — Standard Biological Case**: [Briefly state what scenario this tests.]
  - **Input**:
    ```<format>
    [Exact sample input data]
    ```
  - **Expected Output**:
    ```<format>
    [Exact expected output]
    ```
  - **Rationale**: [Show the hand-calculated math or biological logic proving 
    why this output is correct.]
- **Example 2 — Biological Edge Case**: [Briefly state what biological trap or edge case this tests.]
  - **Input**:
    ```<format>
    [Exact edge-case input data]
    ```
  - **Expected Output**:
    ```<format>
    [Exact expected output or error behavior]
    ```
  - **Rationale**: [Explain the biological reasoning behind this expected behavior.]

### Aim 3: Execution & Environment Constraints
- **Invocation**: [Example command showing flags, positional arguments, or pipes.]
- **Dependencies**: [Specify allowed languages, standard libraries, or external 
  packages—or leave open if language-agnostic.]

## Hierarchy

- **Parents**: None [or link to parent ReSPEC path]
- **Children**: None [or list child ReSPEC paths]

## References

- Author, A. B. (Year). *Title of paper or tool*. Journal Name, Volume(Issue), 
  Pages. https://doi.org...
