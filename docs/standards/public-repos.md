# Public repositories: license and branding

This standard applies to **every public repository in the [Solarity-AI](https://github.com/Solarity-AI) organization**. Each one carries the same license, the same trademark notice and the same Solarity AI attribution, so a visitor sees one company and one set of terms everywhere. When a repository and this page differ, this page wins and the repository is fixed.

Two exceptions keep their own terms: this brand and press kit ([LICENSE.md](../../LICENSE.md), for press and brand materials) and the organization profile repository `.github`, which also supplies the shared `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md` and `SECURITY.md` to every repository that has none of its own.

## Checklist

| Item | Where | Rule |
| --- | --- | --- |
| License | `LICENSE` | The Solarity AI Use License below, byte for byte. Never MIT, Apache or another open-source license without the owner's written decision. |
| Trademarks | `TRADEMARKS.md` | The 3 standard lines below, byte for byte, plus at most 1 "Other names … belong to their owners." line. |
| Top logo | `README.md`, line 1 | The logo line below. The file is `docs/assets/solarity-ai-logo.png`, a byte-for-byte copy of [brand/logos/solarity-sun-mark-256.png](../../brand/logos/solarity-sun-mark-256.png). |
| License section | `README.md`, last section | `## License` with the standard sentence, then at most 1 line on third-party data or names. |
| Footer | `README.md`, last 3 lines | The footer below. |
| Package metadata | `package.json`, `pyproject.toml` or the like | `"license": "SEE LICENSE IN LICENSE"` and author `Solarity AI LLC`, `https://solarityai.com`. |
| Citation | `CITATION.cff` | Author `Solarity AI LLC` with `website: "https://solarityai.com"`, and `license-url` pointing to the repository's `LICENSE`. |
| Source headers | Every source file the project writes | `SPDX-FileCopyrightText: 2026 Solarity AI LLC <https://solarityai.com>` and `SPDX-License-Identifier: LicenseRef-Solarity-AI-Use`, in the file's comment style. |
| Look | Pages, apps, images | The [brand guidelines](../../brand/brand-guidelines/): navy leads, 1 warm gold (Sunlight `#FFD166`) for highlights, Newsreader and Manrope, the sun mark as supplied. Never pink or magenta. |
| Name | Everywhere | **Solarity AI**, two words; the company is **Solarity AI LLC**. |

## The files to copy

Copy these byte for byte; never retype them:

- [public-repo-license.txt](public-repo-license.txt) → the repository's `LICENSE`.
- [public-repo-trademarks.txt](public-repo-trademarks.txt) → its `TRADEMARKS.md`. An optional 4th line, only when the repository names other companies' products: `Other names, such as <names>, belong to their owners.`
- [public-repo-readme.txt](public-repo-readme.txt) → its README: the 1st line is the README's line 1 (the logo), and the rest is its last section and footer. At most 1 line on third-party data or names may follow the license sentence.
- [brand/logos/solarity-sun-mark-256.png](../../brand/logos/solarity-sun-mark-256.png) → its `docs/assets/solarity-ai-logo.png`.

## Checking a repository

A repository meets this standard when its `LICENSE` and the first 3 lines of `TRADEMARKS.md` match the files above byte for byte, its logo file matches `brand/logos/solarity-sun-mark-256.png`, and its README starts with the logo line and ends with the license section and footer above. A new public repository gets all of it before it is made public.

---

[← All public resources](../../) · Questions? [hello@solarityai.com](mailto:hello@solarityai.com)
