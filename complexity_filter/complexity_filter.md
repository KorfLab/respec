complexity_filter
=================

Filter low-complexity nucleotide sequences from FASTA files using Shannon entropy.

## Abstract

- **Vision**: Remove repetitive, low-complexity DNA sequences from sequencing 
  datasets prior to homology search so downstream alignment tools do not 
  produce false-positive matches.
- **Inputs**: A plain-text FASTA file containing one or more DNA sequences and 
  a minimum Shannon entropy threshold (default: `1.5` bits).
- **Outputs**: A filtered FASTA file containing only records whose valid 
  nucleotide Shannon entropy meets or exceeds the threshold, preserving 
  original headers and sequence casing.
- **Interface**: Command-line executable reading from a file path or `stdin` 
  and writing passing FASTA records to `stdout`.

## Introduction

Low-complexity regions—such as homopolymer runs (e.g., `AAAAAAAA`), short 
tandem repeats, and microsatellites—are ubiquitous across eukaryotic and 
prokaryotic genomes (Wootton & Federhen, 1993). When unmasked or unfiltered, 
these repetitive tracts violate the statistical assumptions of local sequence 
alignment algorithms like BLAST, generating spurious high-scoring alignments 
between evolutionarily unrelated sequences (Altschul et al., 1994).

While classic masking tools such as DUST (Morgulis et al., 2006) replace 
low-complexity bases with lowercase letters or `N` characters in place, 
read-level quality control pipelines often require discarding entire 
low-complexity reads before assembly or taxonomic classification. Computing 
base-level Shannon entropy (Shannon, 1948) provides a transparent, 
parameter-light metric ranging from `0.0` bits (a pure homopolymer) to `2.0` 
bits (equal proportions of `A`, `C`, `G`, and `T`) that directly quantifies 
compositional diversity.

## Aims

This tool reads FASTA records, calculates the base-level Shannon entropy `H` 
over canonical DNA nucleotides (`A`, `C`, `G`, `T`), and emits records where 
`H >= threshold`.

### Aim 1: Input Specifications & Biological Assumptions
- **Format & Provenance**: Standard multi-line or single-line FASTA records 
  beginning with `>` header lines, representing raw or adapter-trimmed DNA 
  reads.
- **Boundary Conditions**:
  - **Case Insensitivity**: Lowercase bases (`a`, `c`, `g`, `t`) are treated 
    identically to uppercase during entropy calculation, though original casing 
    is preserved in the output.
  - **Ambiguous Bases (`N` and IUPAC codes)**: Non-canonical characters such 
    as `N` represent sequencing uncertainty rather than compositional 
    diversity. They are excluded from both the base counts and the sequence 
    length denominator `L` when computing `H`.
  - **Zero Canonical Bases**: If a sequence is empty or consists exclusively 
    of `N` characters (`L = 0`), its entropy is defined as `0.0` bits and it 
    is filtered out for any positive threshold.

### Aim 2: Operational Truths (Input-Output Examples)
- **Example 1 — Standard Biological Case**: Distinguishes a balanced coding-like 
  sequence from a pure homopolymer run at the default threshold (`1.5` bits).
  - **Input**:
    ```fasta
    >read_1 balanced_sequence
    ATCGATCG
    >read_2 poly_A_artifact
    AAAAAAAA
    ```
  - **Expected Output**:
    ```fasta
    >read_1 balanced_sequence
    ATCGATCG
    ```
  - **Rationale**: In `read_1`, each of the four bases occurs twice (`p = 0.25`), 
    yielding `H = -4 * (0.25 * log2(0.25)) = 2.0` bits (`>= 1.5`, retained). In 
    `read_2`, only `A` occurs (`p = 1.0`), yielding `H = -(1.0 * log2(1.0)) = 0.0` 
    bits (`< 1.5`, discarded).
- **Example 2 — Biological Edge Case**: Verifies that ambiguous bases (`N`) 
  and lowercase characters do not artificially inflate or deflate entropy.
  - **Input**:
    ```fasta
    >read_3 ambiguous_flanks
    NNacgtNN
    ```
  - **Expected Output**:
    ```fasta
    >read_3 ambiguous_flanks
    NNacgtNN
    ```
  - **Rationale**: Ignoring the four `N` characters leaves four canonical bases 
    (`a`, `c`, `g`, `t`), each at frequency `p = 0.25`. Thus `H = 2.0` bits 
    (`>= 1.5`), and `read_3` is retained with its original `NNacgtNN` casing 
    intact.

### Aim 3: Execution & Environment Constraints
- **Invocation**: `complexity_filter --min-entropy 1.5 input.fasta > filtered.fasta` 
  (also supports reading from `stdin` when no file argument is provided).
- **Dependencies**: Language-agnostic; must rely only on standard library 
  math and file I/O without requiring heavy third-party bioinformatics suites.

## Hierarchy

- **Parents**: `respec/respec.md`
- **Children**: None

## References

- Altschul, S. F., Boguski, M. S., Gish, W., & Wootton, J. C. (1994). *Issues 
  in searching molecular sequence databases*. Nature Genetics, 6(2), 119–129. 
  https://doi.org
- Morgulis, A., Gertz, E. M., Schäffer, A. A., & Agarwala, R. (2006). *A fast 
  and symmetric DUST implementation to mask low-complexity DNA sequences*. 
  Journal of Computational Biology, 13(5), 1028–1040. 
  https://doi.org
- Shannon, C. E. (1948). *A Mathematical Theory of Communication*. Bell System 
  Technical Journal, 27(3), 379–423. 
  https://doi.org
- Wootton, J. C., & Federhen, S. (1993). *Statistics of local complexity in 
  amino acid sequences and sequence databases*. Computers & Chemistry, 17(2), 
  149–163. https://doi.org
