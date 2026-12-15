<!-- README.md is generated from README.Rmd. Please edit that file -->

# Comp24TBVaccSexDiff

<!-- badges: start -->
<!-- badges: end -->

The purpose of this repo is to set up the data processing and
analysis Git repos, and to configure the software environment
via GitHub Codespaces, for the project
compare vaccine-induced immune responses between males and females.

## Clone the project

Install [repos](https://github.com/MiguelRodo/repos) and authenticate Git
with a GitHub account that can read the required repositories. Start in
the directory where you want the compendium.

```bash
git clone --branch docs/branch-guide https://github.com/SATVILab/Comp24TBVaccSexDiff.git
cd Comp24TBVaccSexDiff
repos clone
```

If you already have this branch checked out, run only `repos clone` from
the compendium root. Each line of [repos.list](repos.list) specifies a
source and a folder directly inside this directory. The utility can add
these folders to the local `.gitignore`. Open [EntireProject.code-workspace](EntireProject.code-workspace)
in VS Code after cloning.

The legacy checkout list mirrors `repos.list`. Use `repos clone` at the
compendium root to populate this workspace. Existing sibling folders stay in place.

## Contact

For more information, please contact:
- Thomas J. Scriba, thomas.scriba@uct.ac.za
- Miguel J. Rodo:
  - miguel.rodo@outlook.com
  - miguel.rodo@outlook.com

## Links

- [OneDrive project homepage](https://uctcloud-my.sharepoint.com/:f:/r/personal/01463748_wf_uct_ac_za/Documents/Projects/Project24TBVaccSexDiff?csf=1&web=1&e=eIMJIM)

## Details

### Reproduction instructions

#### GitHub Codespaces

- Ensure that the GitHub Codespace created using this repo has access to the following environment variables:
  - `GITHUB_USER`: your GitHub user name (set by default in Codespaces)
  - `GITHUB_PAT`: PAT for GitHub
- Open a GitHub Codespace, using the `bioc` devcontainer file
- Start `R`, restore `R` packages and run `projr::projr_build_dev`

## Branch guide, December 2026

To clone individual checkouts manually, run the commands you need from
the compendium root instead of running `repos clone`. Use an empty target
folder for each checkout.

```bash
git clone --branch data-tidy https://github.com/SATVILab/Comp24TBVaccSexDiff.git DataTidy24TBVaccSexDiff
git clone --branch analysis-peak https://github.com/SATVILab/Comp24TBVaccSexDiff.git Analysis24TBVaccSexDiffPeak
git clone --branch analysis-memory https://github.com/SATVILab/Comp24TBVaccSexDiff.git Analysis24TBVaccSexDiffMemory
```

### R package installation

```r
# DataTidy24TBVaccSexDiff 1.14.1
remotes::install_github("SATVILab/Comp24TBVaccSexDiff", ref = "data-tidy")
# Analysis24TBVaccSexDiffPeak 0.1.1
remotes::install_github("SATVILab/Comp24TBVaccSexDiff", ref = "analysis-peak")
# Analysis24TBVaccSexDiffMemory 0.1.1
remotes::install_github("SATVILab/Comp24TBVaccSexDiff", ref = "analysis-memory")
```

Historical tags and archived snapshots still contain original
references. The examples above take precedence over legacy installation
text. Git trees and DESCRIPTION files were checked without running code.

### Pinned inputs

Peak and Memory use different revisions of DataTidy24TBVaccSexDiff.
Choose the appropriate line for the analysis. The older comparison scripts
also use VaccCompData 0.1.0, which has its own data and preparation files.

```r
# Peak, version 1.14.0
remotes::install_github("SATVILab/Comp24TBVaccSexDiff", ref = "1be3d7fe86b3a907a0cb385a17348b9c1f9090de")
# Memory, version 1.14.1
remotes::install_github("SATVILab/Comp24TBVaccSexDiff", ref = "786a4751f17726eb80657c2bca832c7709ba9b72")
# Historical comparator
remotes::install_github("MiguelRodo/VaccCompData", ref = "021d25021849322bf092a2fa78c83d27770dcfb2")
```

Keep the historical comparator pin. The similarly named 2019 package
has a different data tree. The registry still uses the original data package.

### History and downloads

Additional branches are under `preserved/<package-branch>/<old-branch>`.
Original tags use `<package-branch>/<old-tag>`. See the
[compendium releases](https://github.com/SATVILab/Comp24TBVaccSexDiff/releases)
for downloads. Use the namespaced releases here for historical downloads.
A private preservation copy is indexed in the maintainer's 2026
github-archive project on Google Drive.
