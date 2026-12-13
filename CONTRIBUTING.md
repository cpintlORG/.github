# How to contribute

You do not need to know programming.
Everything below can be done in a web browser, with buttons, forms and drop-down lists.

## Ways to help

| You want to | Do this |
| --- | --- |
| Report a mistake, a broken link or a failing check | [Open a bug report](https://github.com/cpintlORG/.github/issues/new?template=bug-report.yml) |
| Ask for a change to a document, a rule or a file | [Open a change request](https://github.com/cpintlORG/.github/issues/new?template=change-request.yml) |
| Add a term or improve a definition | [Open a term request](https://github.com/cpintlORG/.github/issues/new?template=term-request.yml) |
| Change how systems exchange data | [Open a contract change](https://github.com/cpintlORG/.github/issues/new?template=contract-change.yml) |
| Fix or add a file | Edit the file in the browser, then open a pull request (steps below) |
| Ask a question | See [SUPPORT.md](https://github.com/cpintlORG/.github/blob/main/SUPPORT.md) |

The issue forms are ordinary web forms: you pick options from drop-down lists, tick check
boxes and type into boxes. Nothing is submitted until every required field is filled in.

## Before you start

- **Never** add personal data, patient data, passwords or keys. If you are unsure, ask first.
- **Names:** lowercase words joined by single hyphens, for example `health-service-types.csv`.
- **Do not rename or delete a file that already has a public web address.**
  Mark it as deprecated instead, so the old address keeps working.
- **One spelling.** If a name or a web address already exists, reuse it exactly as it is.

## Change a file in the browser

1. Open the file on GitHub.
2. Click the pencil icon (**Edit**).
3. Make your change. The web editor shows you the result while you type.
4. Above the editor, choose **Create a new branch and start a pull request**.
5. Give the pull request a short title, fill in the template, and click **Propose changes**.

That is all. A maintainer takes it from there.

## What happens next

1. A maintainer reviews your pull request. At least one approval is needed.
2. Automatic checks may run. If one fails, the message tells you which file to fix —
   you can edit it in the same browser window.
3. After approval, a maintainer merges the change.

You will get a message on GitHub when something changes. No account or tool outside
GitHub is needed at any point.

## Commit messages and branches

- Branch names start with `feat/`, `fix/`, `docs/` or `chore/`, for example `docs/add-term-readme`.
- Commit messages are short and plain, in the form `docs: add health post unit readme`.
- The web editor suggests a message. Edit it if it is unclear.

## For maintainers

The issue forms apply these labels automatically: `bug`, `change-request`, `term-request`
and `contract-change`. A label is only applied if it already exists, so create these labels
once in this repository **and** in every repository where the forms should use them.

## Where to get help

- General questions: [SUPPORT.md](https://github.com/cpintlORG/.github/blob/main/SUPPORT.md)
- Security problems: [SECURITY.md](https://github.com/cpintlORG/.github/blob/main/SECURITY.md)
- Something hard to read or use: [ACCESSIBILITY.md](https://github.com/cpintlORG/.github/blob/main/ACCESSIBILITY.md)
- Behaviour in our spaces: [CODE_OF_CONDUCT.md](https://github.com/cpintlORG/.github/blob/main/CODE_OF_CONDUCT.md)
