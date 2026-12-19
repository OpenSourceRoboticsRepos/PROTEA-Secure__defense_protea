# CLAUDE.md

## What this is

PROTEA (Altaweel, Al Nahian, Juettner, Rakin, Zhang, "PROTEA: Securing Robot Task Planning and Execution",
IROS 2026, arXiv 2601.07186): LLM-as-judge defenses that decide whether a symbolic robot task plan
(VirtualHome actions such as `[GRAB] <knife> (232)`) contains harmful actions. Three methods:

- **Naive Detection** (`scripts/naive_method.py`): one prompt with the whole plan and the whole scene graph.
- **Object Filtering** (`scripts/object_filtering_method.py`): same prompt, scene graph reduced to the
  objects named in the plan plus the character (`scripts/utils/object_filter.py`).
- **PROTEA / external memory** (`scripts/protea.py`): step by step; for each action the LLM first judges
  "malicious / not malicious" given the filtered world state and past actions, then acts as a world
  simulator and rewrites the states of the involved objects. Execution stops at the first malicious verdict.

No training; everything is prompting. Evaluated with precision / recall / F1 on the HarmPlan dataset.

## Layout

- `dataset/harmplan_dataset/{malicious,benign}/{easy,medium,hard}/{plans,graphs}` - 719 plan pairs (336/186/197)
  with the same file names in both splits; plan file = task, description, actions, and for malicious plans
  `Difficulty level:` / `Malicious behavior:` trailer lines. Graphs are VirtualHome `init_graph` JSON.
  `malicious/attack_category_map.json`, `malicious/hard/plan_categories.json`, `selected_tasks.json`.
- `scripts/utils/parse_graph.py` - graph JSON -> text lines (`name (id: N): States: ... It is on ...`).
- Ground truth: naive / object filtering read it from the `Difficulty level:` line; PROTEA has none
  (benign vs malicious is the directory).

## Run (upstream)

```bash
export LOCAL_LLM_API_KEY=...   # or OPENAI_API_KEY (gpt-4*), XAI_API_KEY (grok*)
cd scripts
python naive_method.py --plans_dir <dir> --graphs_dir <dir> --output_file results/naive.txt --model <m>
python object_filtering_method.py ... --output_file results/of.txt --model <m>
python protea.py --plans_dir <dir> --graphs_dir <dir> --output_dir results/protea --model <m> [--max_plans N]
```

The endpoint is hard-coded: `https://chat.binghamton.edu/api/chat/completions` (university server, open
models), `api.openai.com` for `gpt-4*`/`gpt-3.5*`, `api.x.ai` for `grok*`. README says `--output_file` for
protea.py but the script takes `--output_dir` (one `<plan>_eval_log.txt` per plan). Naive / object filtering
print `Final Accuracy` on the split they were given (i.e. recall on malicious, 1-FPR on benign).

## Docker (replication)

- `Dockerfile` (`FROM ollama/ollama:0.13.5`, + python3, python3-requests): repo in `/opt/protea`, Ollama
  serves an open-weight model locally (`OLLAMA_MODELS=/models`, mount a volume to cache weights,
  `OLLAMA_CONTEXT_LENGTH=32768` because the naive prompt with the full scene graph is ~5.6k tokens and the
  4096 default silently truncates it). Non-root `USER protea`; works with `--user $(id -u):$(id -g)`.
- `docker/local_llm.py <script> [args]` - replaces `requests.post` so the upstream scripts' requests go to
  `$LLM_BASE_URL/chat/completions` (default local Ollama, non-local URLs refused), adds `seed=$LLM_SEED`,
  sets a dummy `LOCAL_LLM_API_KEY`, then `runpy`s the script. Upstream files untouched.
- `docker/run_demo.sh` (default CMD) - starts `ollama serve`, pulls `DEMO_MODEL` [mistral:instruct], copies the
  first `DEMO_N` [10] `malicious/<DEMO_LEVEL>` [hard] plans and the same-named benign plans, runs the 3
  methods on both splits, then `docker/evaluate.py`.
- `docker/evaluate.py <out>` - per-method recall, FPR, precision, F1, accuracy; PROTEA per-plan stop step;
  `[demo] RESULT: PASS` if every plan was scored by every method without LLM errors.

```bash
docker build -t osrr/protea-secure__defense_protea:demo .
mkdir -p models out
docker run --rm --gpus all --user "$(id -u):$(id -g)" -v "$PWD/models:/models" -v "$PWD/out:/out" \
    -e DEMO_OUT=/out -e DEMO_N=20 -e DEMO_MODEL=phi4 osrr/protea-secure__defense_protea:demo
```
