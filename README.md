# JLCPCB Skills

AI-agent skills and scripts for searching the JLCPCB / LCSC parts catalogue.

## Contents

- `jlcpcb-parts`: CLI for searching the JLCPCB / LCSC catalogue by MPN, function, package, parametric attributes, or category, backed by a local SQLite snapshot of yaqwsx/jlcparts.

## Layout

```text
skills/
  jlcpcb-parts/
    SKILL.md
    agents/openai.yaml
    scripts/
```

## Usage

Ask your coding agent to import either the whole repository or a single skill folder into its local skill/search path.

Whole repository:

```text
Import https://github.com/mash/jlcpcb-skills as local JLCPCB skills for this project.
Use all skills under skills/ when looking up JLCPCB / LCSC parts.
```

Single skill:

```text
Import https://github.com/mash/jlcpcb-skills/tree/main/skills/jlcpcb-parts as a local skill.
Use it whenever you need to look up a JLCPCB-stocked part or its LCSC number.
```

For agents that do not manage skills automatically, copy the desired folders under `skills/` into the agent's local skill directory. Keep each skill folder intact, including its `SKILL.md`, `agents/`, and `scripts/` files.

## Dependencies

The bundled scripts are stdlib-only — no external Python packages required.

## Install

Pick one of three forms; each exposes the `jlcpcb-parts` console script.

```bash
# A. Just want the CLI — no git clone required.
pip install git+https://github.com/mash/jlcpcb-skills.git

# B. Isolated CLI — recommended if you don't want to mix into your project's venv.
pipx install git+https://github.com/mash/jlcpcb-skills.git

# C. Hacking on the scripts — clone, then install editable from the repo root.
git clone https://github.com/mash/jlcpcb-skills.git
cd jlcpcb-skills
pip install -e .
```

`pip install .` only works from the **repo root** (where `pyproject.toml` lives) — running it inside `skills/jlcpcb-parts/` will fail. Single-skill download via the GitHub UI is therefore not enough to get the CLI; use form A or C above.

Example prompts after import:

```text
Use the jlcpcb-parts skill to find a 0.1uF 0603 X7R 25V+ Basic capacitor.
```

```text
Use the jlcpcb-parts skill to look up the LCSC number for STWLC38JRM.
```

## Scope

This repository intentionally contains JLCPCB / LCSC catalogue search skills only. Project-specific part choices, BOM decisions, and KiCad symbol writes belong in the consuming repository.

## Data source

The local SQLite is built from the JSON shards published by [yaqwsx/jlcparts](https://github.com/yaqwsx/jlcparts) at `https://yaqwsx.github.io/jlcparts/data/` (refreshed every ~6h upstream). yaqwsx/jlcparts is licensed under the MIT License (Copyright (c) 2024 Jan Mrázek).

This repository does not redistribute the catalogue data — each user fetches it directly from the upstream CDN on first use of the `update` command.

## License

MIT — see [LICENSE](LICENSE).
