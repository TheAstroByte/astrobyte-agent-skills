# Third-party notices

Selected skills are redistributed and occasionally adapted under their respective licenses.

| Source | Pinned commit | Attribution | License | License copy |
|---|---|---|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | `6634aff3416b6cd9cc6ac825ab68349096ff35eb` | Matt Pocock, 2026 | MIT | `licenses/mattpocock-skills-MIT.txt` |
| [cursor/plugins, pstack](https://github.com/cursor/plugins/tree/main/pstack) | `6e5454d3122958dd6a90e7299668a37cf2440ec3` | Lauren Tan, 2026 | MIT | `licenses/pstack-MIT.txt` |
| [anthropics/skills, frontend-design](https://github.com/anthropics/skills/tree/dbd4588f9e1033efb41dad4bef2f7947c8993d44/skills/frontend-design) | `dbd4588f9e1033efb41dad4bef2f7947c8993d44` | Anthropic | Apache-2.0 | `skills/frontend-design/LICENSE.txt` |
| [t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414) | `b4260d887cf22bd26617cdf86847138577d46414` | Theo Browne, 2026 | MIT | `skills/astrobyte-workflows/LICENSE.tstack.txt` |

Every skill carries generated `LICENSES.txt` notices selected from its catalog source and declared adaptations. These include source revisions and complete applicable license texts, so standalone installation and cloud sync retain attribution. Canonical source license paths are recorded in `catalog.json`; regeneration and validation are described in `docs/upstreams.md`.

The Anthropic frontend-design instructions and license are unchanged upstream files. Its license travels with standalone installations, alongside the generated notice. The upstream repository's third-party notices describe software and fonts outside its original two-file package; those components are not redistributed here.

The Astrobyte PR workflows adapt tstack's finish, review, council, continuation, and PR-feedback procedures. They share existing Astrobyte gates and use a separate local setup helper. Both finish operations leave work unmerged. No tstack watcher script is redistributed. The source license travels with the package.

Astrobyte-owned skills combine general engineering ideas from these sources with new routing, portability, configuration, and safety behavior. Their provenance is recorded in `catalog.json` and `docs/upstreams.md`.
