# past.dev on DolphinBench

past.dev is a long-term memory API for AI agents. On DolphinBench, past.dev passed 520 of 600
tasks (86.7%) with its own agent, and 490 of 600 (81.7%) on Hermes Agent. Both runs used GPT 5.6 Luna. past.dev
submitted the own-agent run on October 6, 2026, and the Hermes run took place from October 2 to
October 19, 2026. past.dev ran both of them, and DolphinBench did not verify them.
This repository holds the harness and the per-task records, so anyone can check or run the result
again.

## Results

| Memory | Agent (GPT 5.6 Luna) | Passed (of 600) | Cost | Median latency | Run by |
|---|---|---:|---:|---:|---|
| **past.dev** | past.dev's own agent | **520 (86.7%)** | $15.77 | 9.8 s | past.dev |
| **past.dev** | Hermes Agent | **490 (81.7%)** | $196.72 | 51.6 s | past.dev |
| Mem0 | Hermes Agent | 424 (70.7%) | $96.21 | 37.7 s | Mem0 |
| Hindsight | Hermes Agent | 417 (69.5%) | $84.65 | 55.3 s | Mem0 |
| Honcho | Hermes Agent | 411 (68.5%) | $142.85 | 44.7 s | Mem0 |
| Hermes built-in | Hermes Agent | 394 (65.7%) | $61.48 | 44.4 s | Mem0 |
| Supermemory | Hermes Agent | 355 (59.2%) | $345.64 | 52.7 s | Mem0 |

The figures are the ones on [past.dev/benchmarks/dolphinbench](https://past.dev/benchmarks/dolphinbench).
past.dev ran the two past.dev rows, and Mem0 ran the five official rows at DolphinBench commit
`81cb6f8`. [REPORT.md](REPORT.md#results) links each official row to its records. Cost is the agent model plus memory processing, without grading, as in
DolphinBench's `cost.json`. Latency is the duration of the median test.

## What DolphinBench measures

[DolphinBench](https://github.com/mem0ai/dolphinbench) has three simulated users. Each user has about
500,000 tokens of dated history and 200 tests. In a test, the agent acts for the user through
simulated apps such as email, calendar, chat, documents and code review. Each test depends on
something that the user said earlier. DolphinBench grades what the agent does: it checks the app
calls and their arguments, and a model judge reads written content.

## Setup

| Item | Own agent | Hermes Agent |
|---|---|---|
| Agent | `past_harness.py`, a tool-calling loop of 60 turns at most | Hermes Agent at commit `935c1e8`, with the DolphinBench evaluation patch and the past.dev plugin in `hermes-plugin/past/` |
| Answer model | GPT 5.6 Luna (`openai/gpt-5.6-luna`), high reasoning, through OpenRouter | GPT 5.6 Luna, high reasoning, 60 turns at most, through OpenRouter pinned to its Azure provider |
| Judge model | GPT 5.6 Sol, medium reasoning, the fixed DolphinBench settings | Same |
| Memory written | The user's messages, with date, local time and author, 100 in each push | Each user message and each Hermes reply, 100 in each push |
| Recall | A recall before each request, and the `past_recall` tool: up to 100 results within 8,000 tokens | The `past_recall` tool: one query in each call, up to 100 results within 8,000 tokens |
| past.dev | The cloud API | past.dev self-hosted on the machine of the run |

[REPORT.md](REPORT.md) gives the full setup of each run and the reason for each choice.

## Reproduce

To run the own agent, you need these items:

- A past.dev account ([sign up](https://sso.past.dev/sign-up)) and its organization key.
- An [OpenRouter](https://openrouter.ai) key, for the agent and the judge.
- A checkout of DolphinBench at commit `81cb6f8`, next to a clone of this repository.

Run these commands:

```bash
git clone https://github.com/pastdotdev/dolphinbench-results.git
git clone https://github.com/mem0ai/dolphinbench.git && cd dolphinbench
git checkout 81cb6f8
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r ../dolphinbench-results/requirements.txt
cp ../dolphinbench-results/scripts/past-full.yaml .
export PYTHONPATH=../dolphinbench-results
export PAST_API_URL=https://api.past.dev PAST_MANAGEMENT_KEY=... OPENROUTER_API_KEY=...
export AZURE_OPENAI_API_KEY=... AZURE_OPENAI_ENDPOINT=...
python ../dolphinbench-results/judge_relay.py &

python -m harness.runner prepare --config past-full.yaml
python -m harness.runner ingest --config past-full.yaml --confirm-paid-calls
python -m harness.runner evaluate --config past-full.yaml --confirm-paid-calls
python -m harness.runner package --config past-full.yaml
```

The harness makes one past.dev project for each user, three in each run. If your account allows
fewer than three projects, you cannot run all three users.

| Run | Cost | Run time |
|---|---:|---|
| Own agent | $15.77 | Not recorded in these files. The median test took 9.8 s. |
| Hermes Agent | $196.72 | About 3 days of ingestion (October 2 to 5, 2026), then about 4 hours for the 600 tests, three at a time |

The Hermes run also needs Docker, a Hermes checkout with the past.dev plugin, and a past.dev
deployment that the agent container can reach. [REPORT.md](REPORT.md#run-it) gives each variable and
script.

## Check the saved results

You do not need an account or a key to check the scores. Each `tests.json` file holds the grading
checks of each test. A test passes when it has at least one check and all its checks passed. Run this
command from the root of this repository:

```bash
python3 - results/hermes-gpt-5.6-luna <<'EOF'
import json, sys
from pathlib import Path
run, total = Path(sys.argv[1]), 0
for persona in ("morgan", "alex", "riley"):
    tests = json.loads((run / persona / "tests.json").read_text())["tests"]
    checks = [test["grading"]["checks"] for test in tests]
    passed = sum(1 for c in checks if c and all(check["passed"] for check in c))
    print(persona, passed, "of", len(tests))
    total += passed
print("total", total)
EOF
```

It prints 173, 148 and 169, which is 490 in total. With `results/own-agent-gpt-5.6-luna`, it prints
182, 168 and 170, which is 520 in total.

| Path | Contents |
|---|---|
| `results/<run>/README.md` | The score, the cost and the latency for each user |
| `results/<run>/configuration.json` | The settings of the harness, the model, the memory and the runtime |
| `results/<run>/cost.json` | The cost of the agent and of the memory, for each user |
| `results/<run>/<user>/tests.json` | For each test: the request, the memory, the app calls, the answer, the checks, the latency and the cost |
| `results/<run>/<user>/ingestion.json` | The reply of the agent to each history message |

## Disclosures and limitations

- past.dev ran both results itself. They are not on the official DolphinBench leaderboard. past.dev
  asked Mem0 to run the Hermes configuration officially. If that occurs, this README will change.
- past.dev submitted the own-agent run to the DolphinBench site on October 6, 2026. The submission
  shows as queued, because the hosted validation ran out of memory.
- The runs used DolphinBench commit `81cb6f8`. The Wilson 95% interval of the past.dev Hermes result
  is 78.4% to 84.6%.
- The past.dev team chose the toolset configuration after side experiments on the same tasks. There was no
  held-out set.
- The ingestion data of the Hermes run is 1,341.5 MiB of JSON. This is more than the DolphinBench
  limit of 512 MiB for each file. Thus the Hermes run has no submission package, and this
  repository and its release do not contain that data.
- The Hermes runs used past.dev self-hosted on the machine of the run, not the cloud API.

[REPORT.md](REPORT.md#disclosures) gives each difference from the official runs, with its count.

## Citation

If you use these results, cite the DolphinBench paper:

Soumil Rathi, Deshraj Yadav and Taranjeet Singh. "DolphinBench: Mapping the Pareto Frontier of
Agent Memory". [arXiv:2609.24971](https://arxiv.org/abs/2609.24971), 2026.

To cite this repository, use [CITATION.cff](CITATION.cff).

## License

The code of past.dev in this repository is under the MIT License ([LICENSE](LICENSE)). The past.dev
harness uses DolphinBench by Mem0, under the Apache License 2.0. The parts adapted from DolphinBench
and the DolphinBench content in `results/` keep those terms. Hermes Agent is by Nous Research, under
the MIT License. This repository contains no Hermes code. [NOTICE.md](NOTICE.md) gives the details.

## Links

- [past.dev](https://past.dev)
- [past.dev documentation](https://past.dev/docs)
- [past.dev/benchmarks/dolphinbench](https://past.dev/benchmarks/dolphinbench)
- [pastdotdev/benchmarks](https://github.com/pastdotdev/benchmarks), the BEAM harness of past.dev
- [Full run report](REPORT.md)
