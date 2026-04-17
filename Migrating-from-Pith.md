# Migrating from Pith to NeuralMind

[Pith](https://github.com/abhisekjha/pith) is a token-optimization layer for Claude Code that compresses tool outputs via PostToolUse hooks. NeuralMind v0.2.0 provides **the same compression surface plus graph-backed retrieval** — effectively a superset.

This page walks you through migrating.

---

## Why migrate?

| Feature | Pith | NeuralMind v0.2.0 |
|---------|------|-------------------|
| File-read compression | Regex-extracted skeleton (imports + signatures) | **Graph-backed skeleton** with rationales, call graph, cross-file edges |
| Bash output compression | Errors + 3-line summary | Errors + 3-line summary |
| Search result capping | Yes | Yes |
| Large payload offload | Yes | Yes |
| Semantic code retrieval | ❌ | ✅ `query`, `search`, `wakeup` |
| MCP server for LLM agents | ❌ | ✅ 7 MCP tools |
| Project vs global install | Global only | **Both** (`--project` is safer for teams) |
| Git post-commit auto-rebuild | ❌ | ✅ `neuralmind init-hook` |
| One package | ✅ | ✅ |

**The big win:** NeuralMind's skeletons know about *semantic* structure that Pith's regex can't see — cross-file dependencies, documented rationales, call graphs. For most Python/TS projects this means less "Claude misunderstood the file and asked to re-read it" back-and-forth.

---

## Migration steps

### 1. Remove Pith

```bash
# If Pith was installed globally
rm -rf ~/.claude/hooks/pith*
# Remove Pith's entries from ~/.claude/settings.json (manual or:)
pith uninstall    # if the CLI provides this
```

### 2. Install NeuralMind

```bash
pip install neuralmind graphifyy
```

### 3. Build the graph (one-time per project)

```bash
cd my-project
graphify update .     # ~1-5 min first time, faster on re-runs
neuralmind build .    # ~30s
```

No graph? No problem — NeuralMind's bash/search compression still works without one. Only `compress-read` degrades gracefully to passthrough.

### 4. Install hooks

```bash
# Per-project (recommended — lives with the repo)
neuralmind install-hooks .

# OR global (Pith-style, affects all projects)
neuralmind install-hooks --global
```

### 5. Verify

```bash
# Check hooks are installed
cat .claude/settings.json | grep neuralmind

# Dry-run a compression
echo '{"tool_name":"Bash","tool_response":{"stdout":"test","stderr":"","exit_code":0}}' \
  | neuralmind _hook compress-bash
```

---

## Config equivalence

### Pith global settings.json

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Read|Edit|Write",
        "hooks": [{"type": "command", "command": "pith hook"}]
      },
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": "pith hook bash"}]
      }
    ]
  }
}
```

### NeuralMind global settings.json

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Read",
        "hooks": [{"type": "command", "command": "neuralmind _hook compress-read"}]
      },
      {
        "matcher": "Bash",
        "hooks": [{"type": "command", "command": "neuralmind _hook compress-bash"}]
      },
      {
        "matcher": "Grep",
        "hooks": [{"type": "command", "command": "neuralmind _hook cap-search"}]
      }
    ]
  }
}
```

(The `install-hooks --global` command writes this automatically.)

---

## Behavior differences

### File-read compression

| Aspect | Pith | NeuralMind |
|--------|------|------------|
| Parsing | Regex on raw source | Lookup in pre-built graph |
| Output quality | imports + function signatures | imports + functions + rationales + call graph + cross-file |
| Handles Python decorators | Partial | Full (via graphify AST extraction) |
| Handles dynamic imports | No | Yes (graphify captures) |
| Speed | Runs per Read | O(1) lookup (graph pre-built) |
| Works offline | Yes | Yes (after `neuralmind build`) |

### Bypass

| Pith | NeuralMind |
|------|------------|
| `PITH_DISABLE=1` env var | `NEURALMIND_BYPASS=1` env var |

### Uninstall

| Pith | NeuralMind |
|------|------------|
| Manual edit of settings.json | `neuralmind install-hooks --uninstall` (idempotent, preserves other hooks) |

---

## Rollback

If NeuralMind doesn't work out, rolling back is clean:

```bash
neuralmind install-hooks --uninstall             # remove project hooks
neuralmind install-hooks --uninstall --global    # remove global hooks
pip uninstall neuralmind
```

No residual state other than `graphify-out/` in the project (which is also useful for graphify itself).

---

## Getting help

- **Issues:** https://github.com/dfrostar/neuralmind/issues
- **See also:** [[Token-Compression-Hooks]], [[Skeleton-View]]
