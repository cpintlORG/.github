# cpintlORG/.github

This is the special repository of the **cpintlORG** GitHub organization:
<https://github.com/cpintlORG/.github>

It holds two things:

1. **The organization profile page** — the content shown on <https://github.com/cpintlORG>.
2. **Default community health files** — GitHub shows these to every repository in the
   organization that does not have its own file of the same type.

Everything here is plain Markdown and YAML. No build step, no scripts, no paid services,
no external widgets.

## Files in this repository

| Path | What it is |
| --- | --- |
| [`profile/README.md`](profile/README.md) | The organization profile page shown on the organization's Overview tab. |
| [`profile/assets/`](profile/assets) | Logo, banner, social preview and identity card. Small SVG and PNG files that scale to any screen and work in light and dark mode. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Four issue forms with drop-down lists, check boxes and file upload, plus the template chooser configuration. |
| [`.github/VULNERABILITY_REPORT.yml`](.github/VULNERABILITY_REPORT.yml) | A private web form for reporting security problems. |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | The text pre-filled into every new pull request. |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute without writing code. |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | How people are expected to behave. |
| [`SECURITY.md`](SECURITY.md) | How to report a security problem, and which versions are supported. |
| [`SUPPORT.md`](SUPPORT.md) | Where to ask for help. |
| [`ACCESSIBILITY.md`](ACCESSIBILITY.md) | Accessibility goals, known barriers and how to report a barrier. |

## How the defaults are used

- The files apply to any repository owned by **cpintlORG** that does not define its own
  file of that type.
- GitHub looks for community health files in this order: the `.github` folder, the root of
  the repository, then the `docs` folder.
- A repository can always override a default by adding its own file.
- Issue templates only apply to a repository if that repository does not already have its
  own `.github/ISSUE_TEMPLATE` folder.

### Labels used by the issue forms

The issue forms add these labels automatically:

| Label | Used by |
| --- | --- |
| `bug` | Bug report |
| `change-request` | Change request |
| `term-request` | Term request |
| `contract-change` | Contract change |

A label is only applied if it already exists. Maintainers must create these labels once in
this repository **and** in every repository where the forms should apply the label.

## Contact

| Purpose | Address |
| --- | --- |
| Maintainer — Mohammad Ariful ISLAM | [islamarifulbgd](https://github.com/islamarifulbgd) on GitHub |
| Organization mailbox | [bgd.cpms@cpintl.org](mailto:bgd.cpms@cpintl.org) |
| Profile page and maintainer contact | [profile/README.md](profile/README.md) |

> [!NOTE]
> **cpintlORG is not the official GitHub organization of Community Partners International (CPI)**
> and is not affiliated with, endorsed by or sponsored by CPI.
> See [`profile/README.md`](profile/README.md) for the full notice.
