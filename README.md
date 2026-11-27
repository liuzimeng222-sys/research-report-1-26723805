# Research Report 1

**Liu Zimeng / 刘子萌 · 26723805**

Over-Refusal in Language Model Safety Alignment.

## Build and download

Push changes to `main` or `master`. GitHub Actions compiles the English and Chinese sources with XeLaTeX.

Open **Actions → Build bilingual LaTeX reports → latest successful run → Artifacts → Research-Report-26723805**. Download and extract the archive.

- `26723805-刘子萌.pdf` is the English report.
- `26723805-刘子萌-中文版.pdf` is the Chinese report.

Submit the required PDF to the course WeChat group.

## Source files

- `report_en.tex` — English source
- `report_zh.tex` — Chinese source
- `references.tex` — shared references
- `.github/workflows/build-report.yml` — automatic build and artifact upload

Linux builds use TeX Live fonts when the Windows fonts are unavailable. Updating report content requires editing the relevant `.tex` files and pushing the changes.
