# Getting Started with SEKHMET

Authorized fuzzing and vulnerability discovery. SEKHMET is a **one-shot CLI** — run one command in your terminal and it prints results and exits.

## 5-Step Quick Start

1. **Install `sekhmet`** using the repository installer (`./install.sh` on Linux/macOS or `./install.ps1` on Windows), or build with Go (`go build ./cmd/sekhmet` / `go build .`).
2. **Verify the binary** by running `sekhmet version`.
3. **Check available commands** with `sekhmet --help`.
4. **Run your first command (safe example):**
   ```sh
   sekhmet recon wordlists search passwords admin --json
   ```
5. **Save machine-readable output** for reports or QYVORA AI using `-o json` (or `--format json`) and `--events stderr`.

## Real `--help` Output (excerpt)

```text
__   __                   __
   ________  / /__/ /_  ____ ___  ___  / /_
  / ___/ _ \/ //_/ __ \/ __ `__ \/ _ \/ __/
 (__  )  __/ ,< / / / / / / / / /  __/ /_
/____/\___/_/|_/_/ /_/_/ /_/ /_/\___/\__/



  High-performance fuzzing & vulnerability discovery — QYVORA OffSec
  https://qyvora.org
  Built in Tamale, Ghana

sekhmet is a terminal-first CLI for high-performance, baseline-aware,
feedback-driven fuzzing and vulnerability discovery. It first understands a
target's normal behaviour, then mutates and executes inputs against it,
classifying crashes, hangs and anomalies against that baseline rather than
fuzzing blindly.

Commands follow the shared tier grammar
<tool> <tier> <module> [<action>] [target] [flags], where the tier is one of
recon, exploit, or report. Run it with no arguments to print this help;
fuzzing is one-shot, e.g. sekhmet recon baseline --target ./target,
sekhmet exploit fuzz --target ./target,
sekhmet report crashes --session <id>.

```

## Example Output (excerpt)

```text
Error: SecLists not found; set QYVORA_SEKHMET_SECLISTS_DIR or seclists.dir
```
