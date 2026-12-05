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
  derivative works adhere to the original work both in theory and practice.
- **Science-inspired programming**: Treat prompt engineering as an experiment
  that requires replication for robustness.

## Introduction

AI makes it trivial to produce working code without understanding the
underlying science. An uninformed researcher/developer may create a program
that appears to work, but doesn't actually solve the problem very well.
However, the crime isn't a program that behaves suboptimally; when a person
hands imagination and creativity to generative AI, they have given up on being
a critical thinking scientist/engineer in favor of becoming a copy-paste robot.

A ReSPEC solves this problem by inverting the traditional coding workflow.
Inspired by Donald Knuth’s concept of literate programming and the structure of
scientific papers, a ReSPEC treats the human-readable scientific rationale as
the primary source code. Before any implementation occurs, the author must
articulate _why_ the tool is needed, _how_ it fits into the ecosystem, and
_what_ constitutes a scientifically valid output.

The ReSPEC philosophy can be stated simply:

> Conduct research like programming and programming like research.

Software engineering is highly modular; most programs are built from components
that come from libraries written by other people. While typical scientific
papers build off of each other in theory, through their references sections,
the connections have an "air gap" rather than the direct re-use seen in
software engineering. ReSPEC documents are modular scientific publications
where both the science and the programming are modular and hard-wired.

Where ReSPEC differs from typical software engineering practices is that
developers pretend that the source code is a black box. Of course, they can
examine the code, but the philosophy is to drive development from input-output
specifications in a language-agnostic manner. Scientists don't know exactly
what happens inside a test tube. To gain confidence in their interpretations,
they perform multiple experiments. Similarly, software engineers should treat a
build (i.e. an instance of using and LLM to build the software in some
language) as an _experiment_ that must be validated by _replication_. If
multiple builds have identical-enough results, then the ReSPEC is robust. If
not, it must be refined until it is.

A ReSPEC isn't just an executable document for rational software development,
it is also knowledge transfer. Academic software development is often conducted
by transient members who are forced to continually "reinvent the wheel" because
the previous researcher is no longer around. A ReSPEC offers a formal way for
the next scientist/engineer to simultaneously educate themselves on the
background of the project and to build derivative works that directly fit into
the ecosystem.

## Imports

Complex software should not live inside a single monolithic ReSPEC. Instead,
large projects are composed of smaller modules, each governed by its own
ReSPEC. ReSPECs that are within the same repository must refer to each other in
both directions with relative file paths. ReSPECs may also refer to each other
by URL (here, the upstream dependencies are mandatory but not downstream).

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

### Aim 1: Educate yourself in basic science and software engineering

Neither science nor software engineering were founded on laziness.

Scientific concepts are critical: N > 1, experimental design,

Software engineering: file systems, libraries

### Aim 2: Create a ReSPEC following the standardized structure

- **Name**: Labels both the directory and file (e.g. `respec/respec.md`)
- **Title**: Provides a concise, one-line description
- **Authors**: Lists the authors and their public identifiers
- **Abstract**: Lists the intent and defining features. Start with **Vision**
- **Introduction**: A narrative section establishing the scientific setting
- **Imports**: A list of ReSPEC dependencies
- **Specific Aims**: The input->output contract with concrete examples
- **Implementations**: A log of builds
- **Discussion**: A narrative section that is mostly forward thinking
- **References**: Citations to foundational literature

### Aim 3: Follow the ReSPEC workflow

1. Humans start by creating an initial ReSPEC _without_ AI help
2. Humans refine the ReSPEC for edge cases and clarity with AI assistance
3. Humans direct AI to implement the software from the ReSPEC
4. Humans test the implementation against the operational truths (examples)
5. Return to step 2 as many times as necessary

### Aim 4: Iteratively improve the ReSPEC with focus on input-output examples

The input-output examples are critical because they are the operational truths
and the guardrails. They are effectively the source code of the project.

- Include simple cases that can be calculated by hand
- Include "best case" scenarios
- Include unexepected inputs and what to do with outputs
- Include edge cases
- Include specifics for how to handle ambiguities

## Implementations

There are many LLMs to choose from and each one may change from time to time.
How an LLM interacts with a specific programming language is also variable. For
these reasons, each time you ask an LLM to write software (i.e. create an
implementation), the underlying code may be different. This variability is a
_good_ thing because it provides a test of our own logic. If the logic is
robust, there will be very little variability.

The Implementations section is an experimental/engineering log that pins down
who did what when. The Specific Aims should not specify the LLM or the
programming language. Those details are here.

- Authors
- Date
- LLM
- Language
- Environment (perhaps things like conda?)
- Status (could be completed or in development I guess)
- ReSPEC (the implementation file must link to its parent ReSPEC)

## Discussion

- This is a specific implementation of a more general plan to reinvent Science
- Some kind of versioning is necessary I think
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

The point of this isn't to make good stuff, but to make perfect stuff

Humans-first philosophy, maybe need to state groups

Lets be more serious about this. AI gives us the ability to be more rigorous

A ReSPEC should be language-agnostic and AI-agnostic.

Just because a ReSPEC is written in natural language, it doesn't mean that one
can be a novice programmer. Concepts such as libraries and objects are critical
for reuse. How to specify that a project is designed to have multiple
components from the start? Or to build something small and then later realize
that you want to use its components elsewhere. Both top-down and bottom-up
should be possible.

There should be a lightweight version of a ReSPEC. There has always been a
place for throwaway software whose purpose is to explore a problem a little
bit. It should still have several features of a ReSPEC as a stepping stone.
Maybe it's an elog (explorer's log) or scientific journal?

### qspec

The related, light-weight version of a ReSPEC is the qspec (all lowercase).

- Quest (the inital ask by the PI)
- Statement (of intent, to be framed by student)
- Plan (of action, to be refined with help)
- Execution (iterative prompting steps)
- Conclusion (what happened)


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

