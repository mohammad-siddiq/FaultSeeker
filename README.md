# FaultSeeker++

Blockchain transaction forensics. Give it an exploit transaction hash and it replays the transaction, rebuilds the execution trace, scores the suspicious functions, and writes a structured report you can actually read.

This is my copy of FaultSeeker++, a team project I worked on with three others. The original repository is [Tayab-Ahamed/FaultSeeker-](https://github.com/Tayab-Ahamed/FaultSeeker-), and the full contributor list is at the bottom of this page.

## What the pipeline does

1. **Collect.** Pulls the transaction, its receipt, the execution trace and the contract source. It tries the block explorer first and falls back to direct JSON-RPC calls (`eth_getTransactionByHash`, `eth_getTransactionReceipt`, `eth_getCode`) when an explorer blocks automated requests or leaves fields out.
2. **Replay.** Re-executes the transaction locally with Foundry `cast` when it is installed, which gives a trace that does not depend on the node's archive depth.
3. **Extract signals.** Walks the trace for reentrancy, flash loans, price manipulation, liquidity drain and fund flow. Proxy and delegatecall chains are normalised before analysis, and the reentrancy check looks at storage writes around external calls rather than just repeated addresses.
4. **Rank functions.** Scores the contracts and functions involved and orders them, so the top of the report is the part worth reading first.
5. **Explain.** An LLM investigates the top ranked functions and writes the finding in plain language. Light classification can run on a local model through Ollama, heavier reasoning can escalate to a cloud provider.
6. **Report.** Writes JSON to `data/output/` with per signal scores, tiers and evidence cards. `--explain` prints the evidence cards to the terminal.

An analyst can stay in the loop at the decision points with `--human-in-loop`.

## Requirements

- Python 3.10 or newer
- One LLM provider key. Any of OpenAI, Gemini, Anthropic, Qwen (DashScope) or xAI.
- An RPC endpoint that supports `debug_traceTransaction` for the chain you are analysing. Most free public endpoints do not, so a Tenderly key or another trace capable archive node is usually the practical choice.
- Optional but recommended: [Foundry](https://getfoundry.sh/) on your `PATH`, for the `cast` replay path.

## Setup

```bash
git clone https://github.com/mohammad-siddiq/FaultSeeker.git
cd FaultSeeker

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

The package also installs as a command, if you want `faultseeker` instead of `python -m faultseeker`:

```bash
pip install -e .
```

## Configure

```bash
cp .env.example .env
```

`.env.example` lists every key the code reads. The ones that matter for a first run:

```bash
# one LLM provider is enough
OPENAI_API_KEY=
GOOGLE_API_KEY=
ANTHROPIC_API_KEY=
DASHSCOPE_API_KEY=
XAI_API_KEY=

# a trace capable RPC for the chain you use
ETH_RPC_URL=
TENDERLY_ACCESS_KEY=

# optional, only for downloading verified contract source
ETHERSCAN_API_KEY=
```

Explorer keys and RPC URLs exist for each supported chain in the same file. `.env` is gitignored.

## Run an analysis

```bash
# transaction hash plus chain
python -m faultseeker -txn_hash 0xYOUR_TX_HASH -chain eth

# straight from an explorer link
python -m faultseeker -txn_link https://etherscan.io/tx/0xYOUR_TX_HASH

# with the evidence cards printed
python -m faultseeker -txn_hash 0xYOUR_TX_HASH -chain eth --explain

# local model for the light work, cloud for the rest
python -m faultseeker -txn_hash 0xYOUR_TX_HASH -chain eth --auto-route --local-model llama3:8b

# keep an eye on API spend
python -m faultseeker -txn_hash 0xYOUR_TX_HASH -chain eth --track-cost

# ask me at each checkpoint
python -m faultseeker -txn_hash 0xYOUR_TX_HASH -chain eth --human-in-loop
```

Useful flags: `-output` (directory or a `.json` path), `-cache` (intermediate results, default `./data/cache`), `-forensics_model` and `-function_analysis_model` to pin a model for each stage.

The CLI accepts these chain identifiers: `eth`, `bsc`, `polygon`, `optimism`, `arbitrum`, `avalanche`, `fantom`, `base`.

## Tests

```bash
python -m pytest tests -q
```

The suite covers the pipeline stages, the reentrancy signals, the router, the research modules and the public dataset importers. CI runs the same command on every push and pull request (`.github/workflows/ci.yml`), plus a leakage check on the evaluation harness. There is also `run_tests_nopytest.py`, a stdlib only runner for machines without pytest.

## Benchmark and datasets

`benchmark/` holds the evaluation harness, the validation scripts and the imported public datasets. Two entry points:

```bash
python benchmark/validate_dataset.py
python benchmark/run_eval.py --chain eth --limit 5 --save
```

Dataset sizes move as rows get validated, so the authoritative record is [docs/DATASET_REGISTRY.md](docs/DATASET_REGISTRY.md). Use the counts there rather than numbers quoted in older write-ups.

## Repository layout

```text
faultseeker/
  core/               pipeline orchestration, model routing, confidence scoring
  data_collection/    replay, trace parsing, transaction metadata, contract download
  forensics/          signal extraction, adaptive controller, interaction graph
  function_analysis/  function ranking and investigation
  research/           calibration, statistics, adversarial, temporal, mempool helpers
  prompts/            model prompts and task templates
  utils/              RPC, explorer, parser and agent utilities
benchmark/            evaluation harness, validation, imported datasets
docs/                 dataset registry and research protocols
paper/                IEEE survey draft (LaTeX)
reports/              generated result tables
tests/                regression and integration tests
```

## Docs

- [Dataset registry](docs/DATASET_REGISTRY.md)
- [Benchmark notes](benchmark/README.md)
- [Research protocols](docs/research/)
- [FAEGL algorithm notes](docs/research/NOVEL_ALGORITHM.md)
- [Reproducibility checklist](docs/research/REPRODUCIBILITY_CHECKLIST.md)

## Contributors

Built as a team project by:

- Mohammad Siddiq Saiyed ([mohammad-siddiq](https://github.com/mohammad-siddiq))
- Abdul Baseer Hammad ([NamelessMonsterr](https://github.com/NamelessMonsterr))
- Tayab Ahamed ([Tayab-Ahamed](https://github.com/Tayab-Ahamed))
- Syed Nasir

Original repository: [github.com/Tayab-Ahamed/FaultSeeker-](https://github.com/Tayab-Ahamed/FaultSeeker-)

## License

Apache License 2.0, see [LICENSE](LICENSE).
