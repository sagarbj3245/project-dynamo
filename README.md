# log-report — fixed Terminal-Bench 2 (Harbor) task

A repaired version of the broken `log-report` Harbor task. The task itself is
simple: parse an Apache-style access log at `/app/access.log` and write a JSON
summary report to `/app/report.json` with `total_requests`, `unique_ips`, and
`top_path`.

## Verified behavior

```
harbor run -p log-report -a oracle     # reward 1.0  (reference solution passes)
harbor run -p log-report --agent nop   # reward 0.0  (no-op agent fails)
```

Both runs write `/logs/verifier/reward.txt` and `/logs/verifier/ctrf.json`,
and the declared artifact `/app/report.json` is collected on the oracle run.

## Defects found and fixed

### task.toml
1. **`artifacts = "/app/out.json"` was fatally invalid** — Harbor's `TaskConfig`
   schema requires a *list* (`artifacts: list[str | ArtifactConfig]`), so the
   task failed pydantic validation before it could even load
   (`Input should be a valid list`). It also pointed at `/app/out.json`, a file
   nothing in the task ever produces — the solution writes `/app/report.json`.
   Fixed to `artifacts = ["/app/report.json"]`.
2. **Missing `schema_version`** — added `schema_version = "1.0"`.
3. **Deprecated `allow_internet = true`** — replaced with the current
   `network_mode = "public"` field (agents run inside the container and may
   need network for API access; the task itself needs none).
4. **Fabricated metadata** — `model_tested = "GPT-5.4"` and
   `agent_tested = "Terminus-2"` claimed testing that never happened, and
   `verification_explanation = "Check the report file."` described the
   dishonest existence-only check. Replaced with an honest description of the
   real verification.

### environment/Dockerfile
5. **Unpinned base image** — `FROM python:latest` is not reproducible. Pinned
   by digest: `python:3.13-slim@sha256:6771159c...`.
6. **Leaked solution** — `COPY solution_hint.py /app/solution_hint.py` shipped
   a complete reference implementation into the agent's environment. Removed
   the COPY and deleted `environment/solution_hint.py`.

### tests/test.sh
7. **Reward written to the wrong path** — the script wrote `/app/reward.txt`,
   but Harbor reads `/logs/verifier/reward.txt`. With the original file even
   the oracle run scored 0 because Harbor never saw a reward. Fixed to write
   `/logs/verifier/reward.txt` on every code path.
8. **No CTRF report** — pytest ran without the CTRF plugin flag. Fixed to
   `pytest --ctrf /logs/verifier/ctrf.json /tests/test_outputs.py -rA`
   (pytest and pytest-json-ctrf are pinned in the environment image, so
   verification needs no network).

### tests/test_outputs.py
9. **Dishonest grading** — the verifier only checked that `report.json` exists
   and is non-empty, so `echo garbage > /app/report.json` would have scored
   1.0. Rewritten to parse the JSON and assert the exact expected values
   (`total_requests == 6`, `unique_ips == 3`, `top_path == "/index.html"`)
   with type checks. Expected values are hardcoded from the shipped
   `access.log` rather than recomputed, so tampering with the log inside the
   container cannot change what counts as correct.

### instruction.md
10. **Vague, unverifiable instruction** — "save your findings so they can be
    reviewed" named no output path, format, or keys, so an agent could not
    know what the verifier expects. Rewritten with numbered success criteria
    that match the verifier one-for-one (exact path, exact key names, exact
    types).

Canary GUIDs were added to `instruction.md`, `tests/test_outputs.py`, and
`solution/solve.sh` per Terminal-Bench convention.

## Layout

```
log-report/
├── task.toml
├── instruction.md
├── environment/
│   ├── Dockerfile
│   └── access.log
├── solution/
│   ├── solve.sh
│   └── solve.py
└── tests/
    ├── test.sh
    └── test_outputs.py
```
