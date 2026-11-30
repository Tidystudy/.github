<img src="https://raw.githubusercontent.com/Tidystudy/.github/main/profile/banner.svg" alt="Tidystudy: your study data, easy to follow from survey to review.">

# Tidystudy

**Your study data, easy to follow from survey to review.**

Tidystudy is an R package in early development. It will help researchers follow what happens to their survey data between collection and analysis, with as little extra work as possible:

- Fetch responses from LimeSurvey, or read a file exported from another tool, without changing them. Each fetch will show which values are new and which have changed.
- Compare the analysis file with the raw data. The researcher's notes on each difference become a sheet for the methods section. The analysis can stay in R, SPSS or Excel.
- Share only the data behind one paper. Reviewers can check that part without seeing any other answers.

There are no functions for users yet. The [handbook](https://github.com/Tidystudy/handbook) describes the design, the decisions and the roadmap.

## Repositories

| Repository | Content |
|---|---|
| [handbook](https://github.com/Tidystudy/handbook) | Design, decisions (ADRs), roadmap and glossary |
| [tidystudy-r](https://github.com/Tidystudy/tidystudy-r) | The R package |
| [spec](https://github.com/Tidystudy/spec) | The record format and its test vectors |
| [experiments](https://github.com/Tidystudy/experiments) | Feasibility experiments on synthetic data |

## Contributing

Questions, comments on the design and experiences from your own studies are welcome. See [how to contribute](https://github.com/Tidystudy/.github/blob/main/CONTRIBUTING.md).

Tidystudy is maintained by Tim Bencker and Celine Bencker. Code and the specification are under the Apache License 2.0, the handbook and the other texts and images under CC BY 4.0.
