# Token Compression Hooks (v0.2.0+)

NeuralMind v0.2.0 introduced **PostToolUse compression hooks** for Claude Code. These hooks run automatically after every tool call and reduce the tokens that Claude actually sees — **without** changing how Claude issues the call.

This page covers what the hooks do, how they install, how to bypass, and how to debug them.

---

## What gets compressed

| Tool | Hook | Compression | Typical savings |
|------|------|-------------|----------------|
| `Read` | `compress-read` | Raw source → graph skeleton | ~88% |
| `Bash` | `compress-bash` | Full output → errors + last 3 lines + summary | ~91% |
| `Grep` | `cap-search` | All matches → first 25 + "N more hidden" | varies by match count |

Each compression leaves a clear marker in the output (e.g., `[neuralmind: bash compressed, exit=1]`) so you always know a transform ran.

---

## Installation

### Per-project (recommended for teams)

```bash
cd my-project
neuralmind install-hooks .
```

Writes `<project>/.claude/settings.json` — lives with the repo, opt-in per project. Gets committed alongside code.

### Global (all projects, Pith-style)

```bash
neuralmind install-hooks --global
```

Writes `~/.claude/settings.json` — affects every Claude Code session on this machine.

### Uninstall

```bash
neuralmind install-hooks --uninstall            # project
neuralmind install-hooks --uninstall --global   # global
```

The uninstaller **only removes neuralmind's hooks** — other tools' hooks (Prettier, Black, etc.) stay intact.

---

## Behavior

### `compress-read` (file reads)

When Claude calls `Read` on a file that's in the NeuralMind index:

1. Hook intercepts the raw file content
2. Calls `NeuralMind.skeleton(file_path)` — returns function list, line numbers, rationales, call graph, cross-file edges (see [[Skeleton-View]])
3. Emits the skeleton as `additionalContext` to Claude

Files under 1500 chars are never compressed (no win). Files not in the index pass through unchanged (**fail-open**).

### `compress-bash` (bash output)

When Claude runs `Bash`:

1. If `exit_code == 0` and total output < 3000 chars → pass through
2. Else: extract every line matching ERROR/WARNING/summary patterns, add last 3 lines of each stream
3. Always preserves exit code

Tuned for pytest, cargo, ffmpeg, webpack, tsc, npm.

### `cap-search` (grep/find)

If output has more than 25 match lines, truncate with a `[N more hidden]` pointer.

---

## Bypass

Set `NEURALMIND_BYPASS=1` in the environment to disable all compression temporarily:

```bash
NEURALMIND_BYPASS=1 claude-code "show me the full voiceover.py"
```

Useful for:
- Debugging issues where a truncated line matters
- Reading binaries or non-code files
- Verifying what the hook transformed

---

## Architecture

The hooks follow Claude Code's [PostToolUse hook protocol](https://code.claude.com/docs/en/hooks-guide):

1. Tool runs (e.g., `Read tools/voiceover.py`)
2. Claude Code serializes `{tool_name, tool_input, tool_response}` as JSON and pipes to the hook command
3. `neuralmind _hook <action>` reads from stdin, transforms, writes `{hookSpecificOutput: {additionalContext: "..."}}` to stdout
4. Claude Code uses `additionalContext` to augment (or replace) what the model sees

Every transform is **fail-open** — if anything goes wrong, the hook prints nothing, Claude Code uses the raw output, no tool call is ever broken.

---

## Debugging

### Check installed hooks

```bash
cat .claude/settings.json               # project
cat ~/.claude/settings.json             # global
```

Look for `PostToolUse` entries with `"command": "neuralmind _hook ..."`.

### Manual hook test

```bash
echo '{"tool_name":"Bash","tool_response":{"stdout":"FAIL","stderr":"","exit_code":1}}' \
  | neuralmind _hook compress-bash
```

Should emit JSON with compressed output.

### Check neuralmind is on PATH

```bash
which neuralmind                        # POSIX
where neuralmind                        # Windows
```

If missing, Claude Code hooks will silently no-op.

### Verify the graph is built

```bash
neuralmind stats .
```

If `Built: False`, file-read compression falls back to raw content.

---

## Coming from Pith?

NeuralMind v0.2.0 covers the same compression surface as [Pith](https://github.com/abhisekjha/pith) plus retrieval:

| Feature | Pith | NeuralMind v0.2.0 |
|---------|------|-------------------|
| File-read compression | ✅ (regex-based) | ✅ (graph-backed, more accurate) |
| Bash output compression | ✅ | ✅ |
| Search result capping | ✅ | ✅ |
| Large payload offload | ✅ | ✅ (via `offload_if_large`) |
| Semantic retrieval | ❌ | ✅ (`query`, `skeleton`, `wakeup`) |
| MCP server | ❌ | ✅ |

To migrate:

```bash
# Remove pith (if installed globally)
rm -rf ~/.claude/hooks/pith*

# Install neuralmind
pip install neuralmind
neuralmind install-hooks --global
```

See [[Migrating-from-Pith]] for a side-by-side config comparison.
