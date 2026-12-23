# Current state

As of 2026-12-22.

## Works

- The `abl` command line: grammar, patterns, sessions, import, recreate push, voice parsing. Covered
  by tests against a fake Live.
- The analyzer's own logic: chords, rhythm, drums, kits, pitch, sections, and the NATTEN shim.

## Known limits

- Chords are good for pop, hip-hop and house, and weak for jazz.
- Keys and lead are transcriptions to edit, not finished parts.
- Live Lite's 8-scene cap means long songs are merged into 8 sections.
- The bundled sound catalog matches one specific Live 12 Lite install.

## Decisions

| Decision | Why |
| --- | --- |
| abl talks to the Remote Script socket directly | Speed, and it can run alongside the MCP server |
| One batch per command | A round trip is about 400 ms, and one undo reverts the command |
| abl only touches its own clips and tracks | Safety rule; full list in [abl-reference.md](abl-reference.md) |
| The analyzer is a separate project | It needs Python 3.11 and heavy models; abl stays standard library only |
| ADTOF runs in its own environment | It needs TensorFlow |
| All-In-One runs through a PyTorch shim | NATTEN 0.14 does not build on Apple Silicon |

## Verification, 2026-12-22

| Check | Result |
| --- | --- |
| `uv run pytest --cov=abl` | 378 passed, 2 skipped (need Live), 91% coverage |
| Analyzer unit tests | 58 passed, in an existing environment, not a fresh `uv sync` |

Not verified: `scripts/install.sh`, `analyzer/setup.sh`, the `ABL_LIVE=1` and `ABL_SLOW=1` tests,
voice capture, and real imports or recreations. They need Live, a microphone, large downloads, or
they change the machine.

## Next

See [NEXTSTEPS.md](../NEXTSTEPS.md).
