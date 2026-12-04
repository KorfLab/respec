ReSPEC
======

Research Structured Prompt Engineering Contract

## Authors

- Ian Korf (github:iankorf, orchid:0000-0001-5259-6182)

## Abstract

- **Vision**: To make science more like software engineering and to make
  software engineering more like science.
- **Format**: A ReSPEC is a plain-text Markdown file structured like a
  scientific research paper combined with a software specification.
- **Software-inspired science**: Modular document structure that demands that
  derivative works adhere to the original work in theory and practice.
- **Science-inspired programming**: Treat prompt engineering as an experiment
  that requires replicates for robustness.

## Introduction

AI makes it trivial to produce working code without understanding the
underlying science. An uninformed person may create a program that appears to
work, but doesn't actually solve the problem very well. However, the real crime
isn't a program that behaves suboptimally; when a person hands imagination and
creativity to generative AI, they have given up on being a critical thinking
scientist in favor of becoming a copy-paste robot.

A ReSPEC solves this problem by inverting the traditional coding workflow.
Inspired by Donald Knuth’s concept of literate programming and the structure of
NIH/NSF grant proposals, a ReSPEC treats the human-readable scientific
rationale as the primary source code. Before any implementation occurs, the
author must articulate _why_ the tool is needed, _how_ it fits into existing
literature, and _what_ constitutes a scientifically valid output.

The ReSPEC philosophy can be stated simply:

> Treat research like programming and programming like research

Software engineering is highly modular. Most programs are built from components
sourced from function libraries. While typical scientific papers build off of
each other in theory, they do not put the re-use into direct practice. ReSPEC
documents should be considered as modular publications where theory is directly
connected to practice.

Where ReSPEC differs from typical software engineering is treating whitebox
development as if it is blackbox. Scientists are used to not knowing exactly
what happens inside a test tube. To gain confidence in their results, they
perform multiple experiments. LLMs are dynamic entities that do not always
provide the same result. One should treat a ReSPEC implementation as a single
experiment. In other words, it should be repeated to determine if the behavior
is consistent. Ideally, multiple AIs working in multiple programming languages
have identical behaviors (there are situations where this is impossible).

A ReSPEC isn't just a recipe for how to build a piece of software. It is
knowledge transfer. Academic software development is often conducted by
transient members (e.g. graduate students) who are forced to continually
reinvent the wheel because the previous person (e.g. postdoc) is no longer
around. A ReSPEC offers a formal way for the next scientist to pick up where
the previous scientist left off. A ReSPEC is not just the theoretical
foundation, but an executable document that leads to a verifiable
implementation.

## Imports

Complex software should not live inside a single monolithic ReSPEC. Instead,
large projects are composed of smaller modules, each governed by its own
ReSPEC. ReSPECs that are within the same repository must refer to each other in
both directions with relative file paths. ReSPECs may also refer to each other
by URL (here, only the upstream dependencies need to be stated).

- `https://github.com/KorfLab/respec.md`: all files reference the root
- `complexity_filter/complexity_filter.md`: A sample ReSPEC demonstrating
  sequence entropy filtering. It references this ReSpec as `../respec.md`.
- `another_thing`: A place-holder for a more complex project with multiple
  levels of composition or nesting.
- `template/template.md`: A ReSPEC template for inspiration.
- `https://github.com/iankorf/_____`: A place-holder for a future work that
  references this ReSpec.

- `examples/something`

## Specific Aims

  - **Name**: The name of a directory and file (e.g. `respec/respec.md`).
  - **Title**: A concise, one-line summary describing the tool.
  - **Authors**: A listing of the authors and their public identifiers.
  - **Abstract**: Bullet points summarizing the intent and defining features.
    The first bullet point is always a **Vision** statement.
  - **Introduction**: A narrative section establishing the scientific setting.
  - **Imports**: A list of ReSPEC dependencies.
  - **Specific Aims**: The executable core of the contract. Explains how inputs
    are transformed into outputs using concrete examples (operational truths).
  - **Implementations**: A log of builds.
  - **Discussion**: A narrative section that is mostly forward thinking.
  - **References**: Citations to foundational literature.
- **Workflow**: A ReSPEC is drafted and refined in the following sequence:
  1. Humans start by identifying a problem and write a **Vision** statement.
  2. Humans draft an initial ReSPEC *without* AI and `git commit` it.
  3. Humans refine the ReSPEC for edge cases and clarity with AI assistance.
  4. Humans direct AI to implement the software from the ReSPEC.
  5. Humans test the implementation against the operational truths.
  6. Return to step 3 as many times as necessary.



To construct a valid ReSPEC, every document must specify its operational truths
through concrete input-output pairs and explicit constraints.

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

### Aim 3: Specify the Interface

- Generally *nix CLI with an example usage statement.

## Implementations

There are many LLMs to choose from and each one may change from time to time.
How an LLM interacts with a specific programming language is also variable. For
these reasons, each time you build an implementation from a ReSPEC, the
underlying code may be a little or very different. While the resulting programs
_should_ work equivalently regardless of implementation details, the ReSPEC
must be tested in more than one implementation to ensure that the ReSPEC is
robust. This is sort of like a cross-compilation check.

There should be some kind of log for each implementation

- Authors
- Date
- LLM
- Language


## Discussion

- This is a specific implementation of a more general plan to reinvent Science
  - Science brings a fun playground for human problem-solving
  - Engineering brings a robust formalism
  - They ought to be married in theory and practice
- Some kind of versioning is necessary I think
- No authors or affiliations as yet
- No license stance as yet for childeren (root is unlicensed)
- Science is validated by a couple anonymous reviewers: it's a low standard
  - Software is validated by thousands of users and automated tests
  - Science validation should look like software validation
  - ReSPEC science should be validated by the community not a journal
    - Is there official review?
    - Is there some kind of validation?
    - Is there a standards body?
    - A free-for-all can be good and bad
- Software engineering has some annoyances too: package management
  - Ideally, there shouldn't be package management or conflicts
  - Broken software should be fixed, not worked around
  - Does a ReSPEC software tree mean there is only 1 live version?

A ReSPEC should be language-agnostic and AI-agnostic. However the choice of
each has an impact on the product. For example, choosing Python might be bad
for compute-intensive tasks. Also, one might get very different behaviors from
different AIs. This is then an opportunity to modify the spec so that it works
similarly with each implementation.

Some kind of implementation spec is needed. This is a particular build at a
particular time (AI is always changing). It represents a snapshot in time when
a project was attempted and the result is some code in a directory. The
implementation spec _must_ read the respec, but it must not read the other
implementations. That would be cheating. Each implementation should arrive at
equivalent answers. If they don't. then the respec must change. Not sure how to
craft this yet.

Just because a ReSPEC is written in natural language, it doesn't mean that one
can be a novice programmer. Concepts such as libraries and objects are critical
for reuse. How to specify that a project is designed to have multiple
components from the start? Or to build something small and then later realize
that you want to use its components elsewhere. Both top-down and bottom-up
should be possible.


---


There should be a lightweight version of a ReSPEC. There has always been a
place for throwaway software whose purpose is to explore a problem a little
bit. It should still have several features of a ReSPEC as a stepping stone.
Maybe it's an elog (explorer's log) or scientific journal?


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

