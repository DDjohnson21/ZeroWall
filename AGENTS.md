# Repository Guidelines

## Project Structure & Module Organization

`core/` contains agents, deterministic `libcst` transforms, deployment, telemetry, benchmarks, and orchestration. Start with `core/orchestrator/defense_loop.py`; shared contracts live in `core/models.py`. `inference/` holds Triton models and Triton/vLLM clients. The demo target and correctness suite are in `apps/target-fastapi/`; the Streamlit UI is in `dashboard/` and workflows in `scripts/`.

## Architecture Overview

ZeroWall uses a synchronous entry point with an asynchronous internal defense pipeline. A cycle baselines exploit success, mutates and verifies candidates, replays simulated exploits, scores risk through Triton, then produces a vLLM explanation and deploys. The model selects transform types and parameters; it never generates free-form code. Telemetry goes to `telemetry_data/telemetry.jsonl`. Keep both cuDF GPU and pandas CPU paths operational.

## Build, Test, and Development Commands

- `pip install -r requirements.core.txt` installs CPU-development dependencies; install target dependencies from `apps/target-fastapi/requirements.txt`.
- `cd apps/target-fastapi && uvicorn main:app --port 8000` runs the local target.
- `python -m core.orchestrator.openclaw_cli interactive` opens the main defense CLI.
- `python -m core.orchestrator.openclaw_cli benchmark --burst-size 50 --with-defense` benchmarks a defense cycle.
- `streamlit run dashboard/streamlit_app.py` starts the dashboard on port 8501.
- `bash scripts/run_demo.sh` runs the demo; `run_benchmark.sh` and `seed_attack.sh` provide focused flows.
- `docker-compose up -d` starts the full GPU-oriented stack (target, Triton, vLLM, core, and dashboard).

Run `python -m core.orchestrator...` commands from the repository root. Service ports are configurable in `.env.example`.

## Coding Style & Naming Conventions

Use four-space indentation and PEP 8: `snake_case` for functions/modules, `PascalCase` for classes, and uppercase constants. Add type hints and concise public-interface docstrings. Keep GPU inference behind injectable clients in `inference/clients/`. New transforms must subclass `BaseTransformer`, set a `TransformType` name, use `@register_transform`, and be imported by the orchestrator’s auto-registration block.

## Testing Guidelines

Run `cd apps/target-fastapi && pytest` before submitting; target one case with `pytest test_app.py::test_name`. Name tests `test_<behavior>`. This suite is also the Verifier Agent’s correctness oracle, so do not weaken it. Test normal behavior and relevant simulated attack boundaries. No coverage threshold is configured.

## Commit & Pull Request Guidelines

Use short, imperative commit summaries, matching history (for example, `Add mutation planner schema...`). Keep commits focused. Per `.cursor/commands/pr.md`, commit first and create PRs with `gh`. Provide a descriptive title and summary, verification commands, linked issues, and screenshots for dashboard changes.

## Security & Configuration

Copy `.env.example` to `.env`; never commit secrets. Exploits and vulnerabilities must remain harmless simulations targeting only the local demo app.
