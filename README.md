# AI Evaluation Task: Laboratory Data Recovery

Repair a Python/SQLite research application so that corrected evidence, queued analyses, historical reports and recovery from incomplete migrations all agree.

This is a self-contained programming task for scientific data analysis. The application, measurements and incident histories are synthetic; the studies, instruments and sites are invented.

## Engineering problem

Corrected instrument deliveries can contain different scientific evidence despite identical numerical measurements. Fixing future imports leaves suppressed historical deliveries unrepaired. A migration must reconstruct retained source bytes, reconcile queued jobs to their submission context, adopt verifiable partial recovery, and preserve completed results and reviews.

Allocated revision numbers and the currently published evidence can diverge during recovery. Legacy transfer formats, incomplete provenance, immutable history, backup safety and repeat runs make the repair cross multiple modules: persistence, ingestion, scheduling and reporting.

```mermaid
flowchart LR
    B[Retained source bytes] --> I[Manifest validation and ingestion]
    I --> D[(Immutable SQLite datasets)]
    D --> J[Dataset-pinned jobs and worker leases]
    J --> A[Scientific analysis]
    A --> R[JSON, HTML and CSV reports]
    R --> V[Review decisions and historical provenance]
    B --> M[Recovery planner]
    E[Append-only event journal] --> M
    M --> T[Backup and transactional apply]
    T --> D
    T --> J
```

## What is here

- `TASK.md`: the task statement.
- `app/`: the faulty checkout the task starts from: source, public tests, documentation, examples and a Dockerfile. `app/ISSUE.md` is the operator report and `app/docs/evidence-recovery.md` describes the recovery interface.
- `app/examples/recovery-incident/study.db`: the supplied incident database. Work on a copy.

Not included: the reference solution and the verifier. Every repair is checked against independent evidence histories, so a passing public test run does not establish that the task is solved.

## Package status

| Check | Where it lives | What it tells you |
|---|---|---|
| Public tests in `app/tests/` | This repository | The checkout installs and its documented behaviors run. A pass does **not** show that the repair is done. |
| Independent evidence histories | Private verifier | Whether a submitted repair is correct |

This repair exercise intentionally starts with a faulty application.

## Run

**Before running recovery, copy the supplied incident database to a new, unused location.** Keep the original unchanged and choose a separate, unused backup destination.

Run the public tests with Python 3.12 or newer from `app/`:

```sh
uv sync --frozen
uv run pytest
```

To run the example analysis with Docker, start from the repository root.

```sh
docker build -t lab-data-recovery app
docker run --rm --network none lab-data-recovery analyze /app/examples/screening.json
```

## Reference solution and verifier

The reference solution, held-out cases and grading code remain private. The public package contains only the materials intended for participants.

## Review boundaries

This is research software and synthetic task data. It is not a validated clinical, manufacturing or production system.
