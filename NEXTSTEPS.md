# Roadmap

## Do next

1. [ ] Add a licence, so people know how they may reuse the code. (`LICENSE`, `README.md`)
2. [ ] Run the abl tests on every push. They need no Ableton and finish in seconds. (`.github/workflows/`)
3. [ ] Test `scripts/install.sh` from a fresh clone and fix whatever a new user trips over. (`scripts/install.sh`)

## To do

- [ ] Run the live tests against a current Live 12 and record the result. (`tests/test_live_integration.py`)
- [ ] Run the full analyzer pipeline from a fresh `analyzer/setup.sh`. (`analyzer/tests/test_e2e_synthetic.py`)

## Ideas

- [ ] Raise test coverage of voice input, the lowest module at 79%. (`abl/voice.py`)
- [ ] Fix the end-to-end test's docstring: it says `-m slow`, but the switch is `ABL_SLOW=1`. (`analyzer/tests/test_e2e_synthetic.py`)
- [ ] Update the guide's "everything lives in Session View" line, since `recreate` also fills Arrangement view. (`docs/beginner-guide.md`)
- [ ] Improve chord detection for jazz. (`analyzer/ablanalyze/chords.py`)
