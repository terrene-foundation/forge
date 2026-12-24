# FORGE — Foundation for Orchestration, Reasoning, and Generative Engineering

FORGE is a Terrene Foundation library. It teaches four standards (**CARE**, **EATP**, **CO**, **PACT**) as small practitioner skills. This file is for AI assistants and people who edit the library. If you want to learn or teach with FORGE, start with `README.md`.

## Rules for Changes

1. **Four equal standards.** CARE (philosophy), EATP (protocol), CO (methodology), and PACT (governance) have equal rank. Every skill atom names the parts of the standards that it comes from.
2. **Evidence first.** The standards say which skills exist. Real practitioner journals show how the skills work. Read a source before you cite it. Say openly where evidence is missing. The journals are not public, so an atom, drill, or case must make sense without them.
3. **A library, not a course.** Organize by skill, standard, application, and practice type. Do not add session plans, schedules, or content for one audience. Those belong in the course repositories.
4. **Kailash for technical content.** Library examples of workflows, data, and models use the Kailash frameworks, not raw sklearn, pandas, or PyTorch.
5. **Independent of vendors.** The Foundation is independent. Do not advertise commercial products.
6. **Public sources only.** Describe other products from their public documentation and from our own measurements.
7. **One source for each fact.** If you change an atom, also check its drill spec, its full drill, its outcome, its rubric, and the indexes.

## Structure

| Path        | Contents                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------- |
| `catalog/`  | 82 skill atoms: 18 brokerage, 15 artifact, 49 practitioner. `catalog/README.md` is the index |
| `drills/`   | 82 short specs and 82 full drills. `drills/README.md` is the index                           |
| `cases/`    | 25 teaching cases. `cases/README.md` is the index                                            |
| `teaching/` | Outcomes, prerequisite graph, rubrics, clusters, case notes, and practice guides             |

## CO Applications

CO has seven applications. FORGE builds them in this order: codegen (COC), research (COR), education (COE), compliance, finance, governance, learners. The first three have atoms. The 15 COE atoms are still drafts. `catalog/future-passes.md` lists the next steps.

## Checks Before a Commit

- Every relative link opens a file.
- The YAML front matter of every file can be read.
- Counts in the README files match the number of files.
- Points in every scoring table add up to 10 (penalties do not count).
