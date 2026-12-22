# What is proven

Each claim of the README, with its proof. The tests are in [`tests/`](../tests/) and run with `python scripts/check.py`; [GitHub Actions](https://github.com/Solarity-AI/solarity-brand-and-press-kit/actions/workflows/docs-check.yml) runs them for each pull request and once a week. Measured values are from 2026-12-22.

| Claim | Proof | State |
| --- | --- | --- |
| 1 command builds the brand and press kit from a fresh clone | The step "1-command start" of the Docs check: exit code 0 and "51 files + README.txt, 3.4 MB" | proven |
| The same files always give the same ZIP and checksum | `test_build_press_kit.py`: `test_same_files_give_the_same_zip`, `test_zip_and_checksum`. The command gave the same SHA-256 on Windows and on a Mac | proven |
| The kit holds the press images, logo exports, banners, colors and type, and nothing else | `test_build_press_kit.py`: `test_zip_holds_every_asset_type_and_nothing_else` | proven |
| The press kit ZIP has 13 press images and 3.1 MB | The downloaded file: 13 images and 1 `README.txt`, 3,059,051 bytes. The release holds a file of the same size | proven |
| The formats and sizes in "Quick downloads" | Read from the files with Pillow: sun mark 1024 × 1026 with transparency, on navy 1200 × 1200, banner 1280 × 640, founder photo 800 × 800, app icons 1024 × 1024 | proven |
| The 4 apps are on the App Store and on Google Play | Apple's public lookup returns the 4 apps with Solarity AI LLC as the seller; the 4 Google Play pages answer HTTP 200 | proven |
| 4 apps in 12 weeks, from June 23, 2026 | Apple's public lookup: released on 2026-06-23, 2026-08-15, 2026-09-11 and 2026-09-16, which is 85 days from the 1st to the last | proven |
| The team has 6 people, the founder included | The [team page](https://solarityai.com/company/?utm_source=github&utm_medium=public-resources&utm_campaign=proof) names the founder and 5 engineers | proven |
| The 3 SaaS products are in early access | The [press page](https://solarityai.com/press/?utm_source=github&utm_medium=public-resources&utm_campaign=proof) says so for each of them | proven |
| No link in the repository is broken and each folder has a README | `scripts/check_docs.py` and its 35 tests in `test_check_docs.py` | proven |
| The founder's title, both product names and the brand colors stay as the brand rules say | `test_content.py`: `test_title_is_founder_never_ceo`, `test_company_name_is_two_words`, `test_only_fitness_is_always_named_with_fitness_max` | proven |
| Every change passes the checks, and only the founder can merge it | The protection of `main` asks for a pull request and the `check` status; 1 account has write access | proven |

## Not proven yet

| Claim | What is missing | State |
| --- | --- | --- |
| Every text here equals the website at any time | An automatic comparison with the website. The README says that the website wins when they differ | not proven |
| The tools let a small team ship faster than it would without them | A comparison with a team that works without the tools. The dates above show the speed, not its cause | not proven |

---

[← All public resources](../) · Questions? [hello@solarityai.com](mailto:hello@solarityai.com)
