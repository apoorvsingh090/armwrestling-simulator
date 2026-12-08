# Arm-Wrestling Biomechanics Simulator

[![CI](https://img.shields.io/github/actions/workflow/status/apoorvsingh090/armwrestling-simulator/ci.yml?branch=main)](https://github.com/apoorvsingh090/armwrestling-simulator/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Deterministic, first-principles biomechanics engine for arm-wrestling simulation:
4-DOF musculoskeletal model (elbow, forearm rotation, wrist FE/RUD), Hill-type
muscles, contact mechanics, two-athlete matches, technique controllers, fatigue,
AI opponent, validation framework — plus a three.js web demo.

- `biomechanics_simulator/` — the engine (SI units, 1 kHz fixed step).
  The core engine is stdlib-only Python; only the web demo needs the
  packages in `requirements.txt` (FastAPI/uvicorn).
  Tests (142 collected, green in CI): `python -m pytest` from the repo
  root (discovery + `pythonpath` are configured in `pyproject.toml`), or
  `python -m pytest biomechanics_simulator/tests`.
  Web demo: `pip install -r requirements.txt`, then
  `uvicorn web.server:app` from inside `biomechanics_simulator/`, then
  open http://127.0.0.1:8000.
- `blender/` — optional Blender visualization: `build_simulator_scene.py`
  builds the rigged table scene (run inside Blender's Python; needs a
  Blender install, deliberately not part of the pytest/CI suite).
  `armwrestling_simulator.blend`, `.mp4` and `preview.png` are committed
  outputs (~2.4 MB) — new large binaries should go to Git LFS or a
  GitHub Release instead of plain git.
- `research/` — evidence base: R1 skeletal kinematics, R2 muscle-tendon,
  R3 hand/contact specs, parameter database, audits, validation inputs.
  Every number is tagged EMPIRICAL / MODEL_DERIVED / PROVISIONAL / ASSUMPTION
  / UNKNOWN. No technique or strength multipliers exist anywhere.

Status: internally consistent and uncertainty-propagating; capped at
Partially Validated pending sport-specific (D-01) data. Demo outcomes are
illustrative, never validation.
