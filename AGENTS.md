# AGENTS.md

## Project overview
Home Assistant custom integration showing real-time arrivals for an Israeli public-transport bus line at a given stop. Status: a config entry is one stop plus one line. Setup validates it through the arrival source, shares a 60 s coordinator per stop, and creates a sensor whose state is the minutes until the next arrival.

## Build & test
```bash
pip install -r requirements_test.txt
ruff check .
ruff format --check .
pytest
```

## Repo layout (current)
- `custom_components/public_transport_il/` - Home Assistant integration package. Domain `public_transport_il`. Modules: `__init__.py` (setup and unload share one coordinator per stop), `config_flow.py` (user and options flows), `sensor.py`, `coordinator.py` (one 60 s coordinator per stop), `source.py` (arrival-source interface and `async_get_source`), `parser.py`, `curlbus.py`, `const.py`, `manifest.json` (`config_flow` true), `strings.json`, and `translations/en.json`.
- `hacs.json` (repo root) - HACS metadata: `name`, `render_readme`, and `homeassistant`.
- `tests/` - pytest suite (`test_init.py`, `test_manifest.py`, `test_parser.py`, `test_client.py`, `test_coordinator.py`, `test_config_flow.py`, `test_sensor.py`, `test_readme.py`). Tests read `tests/fixtures/` or use fakes and do not call the network.
- `.github/workflows/ci.yml` - hassfest, HACS validation, ruff, and pytest.
- `requirements_test.txt` and `pyproject.toml` - test and lint toolchain.

## Known issues
- curlbus.app is an unofficial single-maintainer service. A bad response or an outage makes the entities unavailable until the next successful poll.
- HACS brand validation stays ignored until `custom_components/public_transport_il/brand/icon.png` is added. That icon is outside the config flow and sensor work.

## Plan
1. Restructure to `custom_components/public_transport_il/` + root `hacs.json`. Done.
2. Async curlbus client (aiohttp) with a 60 s `DataUpdateCoordinator`. Done.
3. Config flow: stop code + line number. Done. The options flow can change them later.
4. Sensor: minutes to next bus; upcoming arrivals as attributes. Done.

## Data sources
- curlbus.app: live, no key, but a one-person hobby service - may disappear; keep the client swappable.
- Official MOT SIRI feed: requires approval and a fixed IP.
- Open Bus Stride: lags ~25 min; not suitable for live arrivals.

## Code style
Python 3.12+, HA conventions, type hints, `ruff` for lint/format.

## Dev process
Follow the meny-ai-skills Cursor plugin (https://github.com/ZeMeny/meny-ai-skills), with `dev-loop` as the orchestrator. If those skills are not in your skill list (API-launched cloud agents), read them from `~/.cursor/plugins/cache/zemeny-meny-ai-skills/*/*/skills/<name>/SKILL.md` before starting. If they can't be found either, stop and report rather than guess. Never push to `main`.

## Definition of done
- [ ] Acceptance criteria met; tests pass; hassfest + HACS validation clean
- [ ] README updated if behavior/config changed

## Do not
- Use blocking I/O or `hassapi`
- Commit tokens, HA credentials, or server addresses
- Hammer curlbus: poll no faster than 60 s

## Requests and bug reports (issue flow)
Work can start two ways that feed the same loop:

- (a) The human opens a GitHub issue using the Feature request or Bug report form and assigns it to `meny-bot`. The assignment is what starts the agent. The labels `feature-request` and `bug` are only for sorting.
- (b) The human asks the assistant in chat, which opens the issue itself and then continues the same flow.

Every request must have an issue so work is tracked.

Each stage is recorded as a comment on the issue.

The labels `feature-request` and `bug` must exist in the repo.
