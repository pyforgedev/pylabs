# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- `labs/projects/daily-quote`: the app moved to `app.html`; `index.html` is now a preview shell with device widths and a **Download This Template** button.

### Added
- `labs/projects/apple-quality-detector`: Flask + YOLOv8 apple quality detector preview (AQUADATING team project, credits included); download routes through the lab README on GitHub to a request-access Drive ZIP.
- `labs/projects/tomato-leaf-disease`: Flask + YOLOv11 tomato leaf disease detector preview (10 classes, team project, credits included); download routes through the lab README on GitHub to a request-access Drive ZIP.
- `labs/projects/invers-matriks-kofaktor`: 3x3 matrix inverse calculator preview (Sarrus determinant, cofactor matrix, adjoint, A×A⁻¹=I verification, fraction/decimal toggle); download button routes through the lab README on GitHub to the Drive ZIP.
- `labs/projects/naive-bayes-classifier`: interactive preview of a PHP + MySQL + Bootstrap naive Bayes applicant classifier (training dataset, test evaluation, probabilities, confusion matrix, prediction simulator); download button routes through the lab README on GitHub to the Drive ZIP.
- `labs/projects/lsp-onlineshop`: interactive preview of a Vue 3 + Express + MySQL online shop (customer, admin, sub-admin roles; catalog, cart, checkout, transactions, dashboard, product/category management); download button routes through the lab README on GitHub to the Drive ZIP.
- `labs/projects/konverter-suhu`: interactive preview of a Kotlin/Jetpack Compose/Material 3 temperature converter (stateful, stateless, two-way) with viewport and M3 theme toggles; download button routes through the lab README on GitHub to the Drive ZIP.
- `labs/projects/faceforge-ai`: single-file batch face classification demo (multi-image upload, classification queue, detection history, detail modal) with preview shell; downloads route through the lab README on GitHub (single-file app + full source ZIP on Drive).
- `labs/projects/daily-quote`: single-file Daily Quote app (DummyJSON quotes with local fallback, history in `localStorage`, clipboard copy, `.txt`/`.pdf` export, dark/light theme).
- `labs/templates/error-pages`: two single-file error page templates (`error-01-glass-terminal`, `error-02-orbital-mascot`) with a preview gallery and direct page-hosted downloads.
- `labs/templates/portfolio`: four single-file portfolio templates (`portfolio-01-midnight-dev`, `portfolio-02-dark-studio`, `portfolio-03-carbon-lime`, `portfolio-04-obsidian-wire`) with a preview gallery and direct page-hosted downloads.
- `labs/projects/medshop`: MedShop health-supplies storefront — interactive static preview (`labs/projects/medshop/index.html`), full source ZIP linked from the lab README.
- GitHub Pages workflow publishes every `labs/.../<name>/index.html` at https://pyforgedev.github.io/pylabs/<path>/ with a hub index at https://pyforgedev.github.io/pylabs/.
- Monorepo layout: labs grouped into `labs/projects/<name>/` and `labs/templates/<kind>/`, Python labs as uv workspace members.
- MIT License.
- Contributing guide and PR rules.

## [0.1.0] - 2026-12-21

### Added
- Initial repository setup.
