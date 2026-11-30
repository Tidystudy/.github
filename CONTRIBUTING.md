# Contributing to Tidystudy

Thank you for your interest. Tidystudy is in an early stage, so the most useful contributions right now are questions, experiences from your own studies, and comments on the design.

## Ask a question or report a problem

Open an issue in the repository it concerns: [handbook](https://github.com/Tidystudy/handbook) for the design and the documentation, [spec](https://github.com/Tidystudy/spec) for the record format, [tidystudy-r](https://github.com/Tidystudy/tidystudy-r) for the R package. If you are not sure, use the handbook. Issues in German are welcome.

Do not put real study data or personal data into an issue.

## Propose a change to the design

Design decisions are architecture decision records in [handbook/adr](https://github.com/Tidystudy/handbook/tree/main/adr). To propose a change, open an issue that describes the problem, or open a pull request that adds a record with the status `proposed`. The [decisions index](https://github.com/Tidystudy/handbook/blob/main/adr/README.md) explains the format.

## Change code or the specification

- Start with a test that fails. The [test plan](https://github.com/Tidystudy/handbook/blob/main/development/test-plan.md) and the [coding practices](https://github.com/Tidystudy/handbook/blob/main/development/coding-practices.md) describe how the project works.
- A change to the record format starts in `spec`: the text and the test vectors first, then the implementations.
- Keep pull requests small, and say in the description which issue or decision they belong to.

## Licence

By contributing, you agree that your contribution is published under the licence of the repository: Apache License 2.0 for code and the specification, CC BY 4.0 for the handbook and other texts and images.
