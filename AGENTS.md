# Type a Beat: agent and contributor guide

Make music in Ableton Live 12 by typing or talking. The core is `abl`, a fast command line with
no AI in the loop. Around it sit a song analyzer and three Claude Code skills. Users may have no
music theory, so explain results in plain words.

<!-- project-sync:start v1 -->
## Sync protocol (every agent, every tool, every task)

People and AI tools take turns on this repo. These files are their only shared memory.

**Before work:** run `git pull --ff-only`, then read `docs/HANDOFF.md` and `NEXTSTEPS.md`.

**A task is finished only after these steps, however small or rushed it was:**

1. `NEXTSTEPS.md`: delete finished items, add work you discovered, and move anything the owner
   just decided out of "Waiting on the owner".
2. `docs/HANDOFF.md`: update the date, what works / is half-done / is broken, new decisions with
   their reason, and what you verified.
3. `AGENTS.md`: update it if commands, structure, conventions or gotchas changed.
4. Commit the work and these files together, then push the current branch. The owner has already
   approved this for every task, so do it without being asked and without asking. One exception:
   if this file says that pushing needs the owner's OK or triggers a deploy, commit but do not push.
5. End your reply with this line:
   `Synced: <files updated> | <pushed, or "not pushed: reason">`

Stopping midway? Do the same steps and write down where you stopped and the next action.
Answered a question without changing or deciding anything? There is nothing to sync.
Never write secrets or personal details in these files.
<!-- project-sync:end -->

## Commands

```bash
scripts/install.sh               # macOS: abl on PATH, skills, AbletonMCP, voice model
scripts/install.sh --analyzer    # also the recreate models (about 3 GB)

uv run pytest                    # abl tests, against an in-memory fake of Live
uv run pytest --cov=abl          # the same, with coverage
cd analyzer && uv run pytest --ignore=tests/test_e2e_synthetic.py   # analyzer unit tests
```

Opt-in tests, skipped by default:

- `ABL_LIVE=1 uv run pytest -m live -s` talks to a real, running Live (makes a scratch track).
- `ABL_SLOW=1` in `analyzer/` runs the whole pipeline, Demucs included.

There is no build or lint step. `scripts/install.sh` changes the machine: Homebrew packages, a uv
tool, links in `~/.claude/skills`, an MCP registration and Live's User Library. Do not run it just
to test a change.

## Architecture

| Path | What it does |
| --- | --- |
| `abl/wire.py` | JSON over TCP to the AbletonMCP Remote Script (loopback, port 9877) |
| `abl/commands.py` | The grammar: one line in, one `Command` out |
| `abl/actions.py` | One command becomes one `batch` to Live, and one line of text back |
| `abl/session.py` | Tracks, which ones abl created, which clips it wrote |
| `abl/theory.py`, `patterns.py` | Chords and voicings; drum, bass and keys patterns |
| `abl/catalog.py`, `library.py`, `picker.py` | Sound URIs, browser rescan, sound choice |
| `abl/importer.py`, `recreate.py` | `import`; running the analyzer and laying a song into Live |
| `abl/voice.py` | Microphone capture and whisper.cpp transcription |
| `abl/fallback.py` | Sends a line the grammar rejects to `claude -p` |
| `abl/cli.py` | One-shot mode and the REPL |
| `tests/conftest.py` | `FakeLive`, the in-memory stand-in for Live |
| `analyzer/` | Separate uv project; writes `~/.abl/cache/<song>/analysis.json` |
| `skills/` | Claude Code skills, linked into `~/.claude/skills/` by the installer |
| `claude/mcp.json` | AbletonMCP server config, pinned version |

Full grammar, engines and fallbacks: [docs/abl-reference.md](docs/abl-reference.md).

## Conventions

- Test first. New Live behaviour goes into `FakeLive` too.
- `abl/` is Python 3.12 and standard library only. Heavy dependencies belong in `analyzer/`
  (Python 3.11), which abl calls as a subprocess.
- One command is one `batch`, so one undo reverts it.
- Never modify a clip abl did not write (its clips are named `abl ...`), and never delete a track
  it did not create.
- Change tempo only when the user gives a number.
- Check Live Lite's 8-track and 8-scene caps before changing anything.

## Gotchas

- **`abl "<line>"` acts on whatever Live set is open.** Use the tests for checking code.
- A line the grammar rejects calls the `claude` CLI. Set `ABL_NO_LLM=1` or pass `--no-llm` to stop that.
- If every command times out, a dialog is probably open in Live.
- NATTEN 0.14 does not build on Apple Silicon with a current PyTorch, so
  `analyzer/ablanalyze/natten_shim.py` re-implements the parts All-In-One needs.
- `madmom` comes from its Git source in `analyzer/pyproject.toml`. Keep it declared: All-In-One needs it.
- ADTOF needs TensorFlow, so `analyzer/setup.sh` gives it its own `analyzer/.venv-adtof`.
- A YouTube 403 usually means yt-dlp is old: `brew upgrade yt-dlp`.
- The sound catalog describes one Live 12 Lite install. Run `abl catalog` on yours.

Current state: docs/HANDOFF.md. What to do next: NEXTSTEPS.md
