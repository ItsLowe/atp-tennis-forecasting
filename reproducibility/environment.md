# Environment and dependencies

## Dissertation environment

The submitted dissertation, section 3.5 (printed page 38; PDF page 51), reports the following environment.

| Component | Reported version | Role / scripts |
|---|---|---|
| R | 4.5.2 | Entire analysis |
| Operating system | 64-bit Windows 11 | Original dissertation run |
| `readxl` | 1.4.5 | Excel import in 01 and 03 |
| `TrueSkillThroughTime` | 1.0.0 | TTT History, convergence and learning curves in 05 |
| `nnet` | 7.3-20 | NN fitting in 11, 12 and 13 |
| `hash` | Not stated in the PDF | Direct dependency in 05 for daily player priors |

The scripts use four external/recommended packages: `readxl`, `TrueSkillThroughTime`, `hash` and `nnet`. Base/distributed R facilities also include `stats` (GLM, normal CDF, design matrices and quantiles), `utils` (CSV I/O and session information), `tools` (input MD5 hashes), `graphics` and `grDevices` (the retained original plotting code). `nnet` ships as a recommended R package in many installations but is still an explicit script dependency. Transitive dependency versions are not recorded.

The scripts check or load their dependencies but do not install them. Messages containing `install.packages(...)` are printed instructions only.

## Setting up a run

Record the actual R version, operating system, external package versions and `sessionInfo()` before interpreting new results. Prefer the reported versions for comparison; treat any differences as caveats rather than silently updating the dissertation methods or numbers.

For a syntax-only check from the repository root, the following command parses the script files without running them:

```sh
Rscript --vanilla -e 'files <- sort(list.files("R", pattern = "[.]R$", full.names = TRUE)); for (f in files) { parse(file = f); cat("Parsed:", f, "\n") }'
```

Use fresh R sessions when running research stages. Most scripts call `rm(list = ls())`; loading them into an interactive session can discard objects. Relative paths resolve against the process working directory, so run from the repository root, not `R/`.

## Checkpoint caution

Stages 05, 10-13 can resume existing checkpoints automatically. None is included. Stage 05's CSV checkpoint lacks an input-hash and complete settings signature; use only checkpoints whose original input/settings provenance is known. Stages 10-13 include input/settings signatures, with maxit explicitly included in the stage-12/13 signatures; they still do not pin R or package versions. Keep checkpoint families separate and do not bypass mismatch guards. Reproduction may require substantial computation; do not start it as an installation check.

## Figure environment

The published PNGs were generated with Matplotlib 3.10.8 (Agg backend). See [portfolio_figures.md](portfolio_figures.md) for commands, input hashes, page references and precision limits.
