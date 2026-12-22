# POD-14005: Valideer Python 3.14 support

Status: Implemented and verified locally.

Scope: `podio/valideer` only. Keep Python 3.9 compatibility for the staged rollout. No publishing or changes to API.

Validation:

- CPython 3.14.6: `python -B -m unittest discover` in a 3.14 virtual environment; 188 passed.
- CPython 3.14.6: `python -m tox --workdir "$runtime_dir/tox" -e py314`; package built and installed locally, 188 passed with `coverage run --source=valideer -m unittest discover`.
- CPython 3.9.25: `python -B -m unittest discover` in `python:3.9-slim` with a read-only workspace mount; 188 passed.

No library blockers remain. The `utcfromtimestamp()` deprecation warning on 3.14 is unchanged. The `pdlc-quick` skill was not available in this checkout/session; the requested work pack was recorded here.
