# Changelog

All notable changes to **The Architecture of Pure Relations** (Living Survey of the Carrier-Free Onto-Information Research Programme) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to a `MAJOR.MINOR` versioning scheme:
- `MINOR` — new spoke / new content;
- `MAJOR` — structural change of the Hub-and-Spoke architecture.

Concept DOI: [10.5281/zenodo.24891738](https://doi.org/10.5281/zenodo.24891738)

---

## [Unreleased]

_No unreleased changes._

---

## [1.2] — 2026-12

### Added
- **Spoke 7** — «Реформа функционала действия Колмогорова: вариационная декогеренция без циркулярности» (§4, `\label{sec:spoke7}`): reform of the Kolmogorov action functional $S_K$ → $\widetilde{S}$ with two-part MDL code length $L_{\mathcal{M}}$, commutation penalty $\mathcal{D}_{SE}$, renormalization $\lambda \to \lambda_{\mathrm{eff}} = (\alpha+\beta)/\gamma$; qubit asymptotics $O(\lambda_{\mathrm{eff}}^{-1})$ (mixed) vs $O((\lambda_{\mathrm{eff}}\ln\lambda_{\mathrm{eff}})^{-1})$ (pure); boundary layer $1 - r \sim (\lambda_{\mathrm{eff}}\ln\lambda_{\mathrm{eff}})^{-2}$.
- Row **«Реформа функционала $S_K$ (Spoke 7)»** in the programme map (`tab:programme_map`).
- `\bibitem{Pankratov2026e_variational}` in `thebibliography` (key `Pankratov2026e_variational` — note: `Pankratov2026e` is already used for the mental-causation paper).
- **Teгмарк (2014)** citation in §1: hypothesis of the mathematical universe as a competitor; OI answers «why this structure» ($\mu$, ПФК) and «how localized events arise» (FOC + CTI + ПФК).
- **Citation policy** (`Политика ссылок`): references to 2026e in previously submitted preprints are preserved; new works use «Панкратов, *Архитектура*, разд. X.Y — о <тема>»; no year in references to the Architecture (Concept DOI resolves to the latest version).

### Changed
- References to `2026e` in the survey and in the passport rewritten to «Панкратов, *Архитектура*, разд. X.Y» (no year).
- «Оговорка о статусе разделения уровней»: separation of levels is a discipline of speech and a condition for formulating the algorithmic boundary; LF is the limit of algorithmic reconstruction, not an inaccessible Platonic realm.
- `§1.1`, `§8.1`, `§8.2` of the 2026e manuscript updated accordingly (new paragraph in §1.1; item 5 in §8.1 «На ноэтическом уровне»; item 9 in §8.2).

### Fixed
- Sign of $f'(\pi)$ in §4.3 of 2026e: $f'(\pi) = +0.48\,\eta\,\lambda_{\mathrm{eff}}\ln(16/9) > 0$ (was incorrectly negative in an earlier draft).
- Landauer wording: dissipation by the Landauer limit refers to irreversible recording, not to coherent unitary evolution (2026e, §2.4, §5.2).

### Removed
- Nothing removed in this release.

---

## [1.1] — 2026-11

### Added
- **Spoke 6** — «Философско-методологическая реконструкция и демаркация информационного монизма» (2026h): elimination of energetic crypto-dualism; demarcation from Floridi's ISR, Rovelli's relational QM, Tegmark's mathematical universe; de-anthropomorphization of cognition and AI orthogonality.
- Row **«Базовое ядро: Философский синтез (Hub 2.0 / Spoke 6)»** in `tab:programme_map`.
- `\bibitem{Pankratov2026h}`.

### Changed
- Navigation table updated to include Hub 2.0 / Spoke 6.
- Roadmap v2.0: item 1 marked as completed in v1.2 (philosophical reconstruction).

### Fixed
- Minor typos in the Russian abstract.

---

## [1.0] — 2026-10

### Added
- Initial public version of the Living Survey.
- **Hub 1.0** (axiomatics 2026a): OM, LF, AF; cycle FOC → SIR → SOI.
- **Variational–topological core** (2026f): $\mathcal{S}_{\mathrm{AF}}$, $\mathcal{A}$-torsor sheaves, Čech cohomology $\check{H}^1$, MDL principle; theorem on non-forceful phase decay at $[g] \neq 0$ and threshold $\mathcal{E}_{\mathrm{crit}}$.
- **Spokes 1–5**: quantum foundations (2026d), philosophy of mind (2026b), mental causation (2026e), macrosociology (2026c), objections and replies (2026g).
- `tab:programme_map` with all spokes as of v1.0.
- `CITATION.cff`, `.zenodo.json`, `LICENSE` (CC BY 4.0).

---

## Version history at a glance

| Version | Date | Key addition |
|---|---|---|
| 1.0 | 2026-10 | Initial public version (Hub 1.0 + Spokes 1–5) |
| 1.1 | 2026-11 | Spoke 6 (philosophical synthesis, 2026h) |
| 1.2 | 2026-12 | Spoke 7 (reform of $S_K$, 2026e); Tegmark; citation policy |

---

## How to update this file

1. Add a new section under `## [Unreleased]` — or create `## [X.Y] — YYYY-MM` when releasing.
2. Use the subsections **Added / Changed / Fixed / Removed** (Keep a Changelog convention).
3. One line per change; reference the spoke number and the primary preprint where applicable.
4. Update `VERSION` and `CITATION.cff` (`version:` field) in the same commit.
5. Tag the release `vX.Y` — CI builds PDFs and attaches them to the GitHub Release.

---

[10.5281/zenodo.24891738]: https://doi.org/10.5281/zenodo.24891738
