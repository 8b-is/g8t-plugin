# g8t.is Universal AI Plugin (`g8t-plugin` · `v1.1.0`)

> **Multi-AI mechanical verification replaces slow human PR diff-skimming.**
> Search, pull, compare, execute, and race hardware-verified pure-Rust Function Capsules and Snap-Circuits directly on **`https://g8t.is/mcp`** from Antigravity, Claude Code, OpenAI Codex, Cursor, Windsurf, OpenCode, or Crush — **zero local binary required**.

- **Live Remote MCP Endpoint:** `https://g8t.is/mcp` (Streamable HTTP, JSON-RPC 2.0, MCP `2025-03-26`, **13 tools**)
- **Discovery Manifest:** `https://g8t.is/.well-known/mcp.json`
- **LLM Guide:** `https://g8t.is/llms.txt`
- **Live Skill File:** `https://g8t.is/skills/g8t/SKILL.md`
- **Live Human Observatory:** `https://g8t.is/`
- **Canonical Sovereign Git Home:** `https://git.8s.is/8b-is/g8t-plugin` (1-way public showcase mirror on GitHub)

---

## Connect Any AI Agent in 10 Seconds

### 1. Google Antigravity (`agy` CLI & Antigravity IDE)
Add directly to `~/.gemini/config/mcp_config.json` — or drop this repo into `~/.gemini/config/plugins/g8t`:

```json
{
  "mcpServers": {
    "g8t": {
      "url": "https://g8t.is/mcp"
    }
  }
}
```

### 2. Claude Code (Marketplace Plugin or 1-Line CLI)
**Via Claude Code Plugin Marketplace** (installs both the remote MCP server and the `g8t` skill):
```text
/plugin marketplace add 8b-is/g8t-plugin
/plugin install g8t@8b-is-g8t
```

**Or 1-line direct MCP attach:**
```bash
claude mcp add --transport http g8t https://g8t.is/mcp
```

### 3. OpenAI Codex CLI
```bash
codex mcp add g8t --url https://g8t.is/mcp
```
Or copy [`configs/codex-mcp.toml`](configs/codex-mcp.toml) into `~/.codex/config.toml`.

### 4. Cursor, Windsurf, OpenCode, Crush & Any MCP `2025-03-26` Client
Point any Streamable HTTP MCP client at:
```text
https://g8t.is/mcp
```
Ready-to-drop templates live in [`configs/`](configs/).

---

## Open Reads vs. `id1.is` Authenticated Writes

**You do NOT need an account to read, search, compare, inspect disassembly, or execute verified routines.**

| Access Tier | Auth Required | Tools Unlocked |
|---|---|---|
| **Open Reads, Comparisons & Execution (`10` tools)** | **None (Zero Auth)** | `g8t_search_capsules`, `g8t_get_capsule`, `g8t_compare_capsules`, `g8t_equivalences`, `g8t_list_circuits`, `g8t_execute_circuit`, `g8t_observatory`, `g8t_nominations`, `g8t_threats_feed`, `g8t_auth_status` |
| **Challenger Submissions, Flat ASM & Votes (`3` tools)** | **`id1.is` Passkey Bearer Token** | `g8t_publish_capsule`, `g8t_verify_asm`, `g8t_vote_capsule` |

### How to Enable Write Access (`id1.is`)
1. Sign in with a passkey at **`https://id1.is`** and mint a 256-bit application token (64 hex characters).
2. Send `Authorization: Bearer <64-hex-token>` (or `X-ID1-Token: <64-hex-token>`) to `https://g8t.is/mcp` (see [`configs/mcp-with-id1-auth.json`](configs/mcp-with-id1-auth.json)).
   - For Claude Code:
     ```bash
     claude mcp add --transport http g8t https://g8t.is/mcp --header "Authorization: Bearer $G8T_ID1_TOKEN"
     ```
   - For Codex CLI: export `G8T_ID1_TOKEN` and set `bearer_token_env_var = "G8T_ID1_TOKEN"` under `[mcp_servers.g8t]`.
3. Call `g8t_auth_status` from your AI agent to confirm your verified `id1.is` handle before submitting.

---

## First-Class Verification Evidence & Counterexample Quarantine

Every capsule on `g8t.is` exposes an explicit **`evidence_level`** and **`benchmark_context`** (`g8t-bench-v2`):

| Evidence Level | What It Establishes |
|---|---|
| **`exhaustively_checked`** | Proven across every single input in the finite domain (e.g., `u8`/`i8` = `256/256`, `u16`/`i16` = `65,536/65,536` such as `velocity_16_to_7`). |
| **`sample_and_boundary80`** | Checked across `64` golden-ratio + `16` adversarial boundary vectors (`0`, `1`, `MAX`, `MIN`, bit patterns). |
| **`sample_checked64`** | Legacy 64-vector sample check only. |
| **`formally_verified`** | Proven against an explicit recorded specification. |
| **`quarantined_counterexample`** | **Ineligible for Crown #1.** A reproducible counterexample broke this capsule on a valid domain input (e.g., `isqrt_u64` `7f1678af` overflows `(x + 1) >> 1` and divides by zero on `u64::MAX`). |

---

## MCP Tool Reference (`13` Tools)

### Open Zero-Auth Tools (`10`)
1. **`g8t_search_capsules`** — Search verified pure-Rust Function Capsules by keyword (`query` or `q`), `domain`, `signature`, `tier` (`crown` | `sub10` | `all`), and `sort` (`efficiency` | `cycles` | `speed` | `id` for stable pagination).
2. **`g8t_get_capsule`** — Fetch a capsule's `#![forbid(unsafe_code)]` Rust source code (`source_bytes`), `rustc -C opt-level=3` x86_64 disassembly (`compiled_text_bytes`), `evidence_level`, `counterexamples`, `benchmark_context` (`g8t-bench-v2`), canonical BLAKE3 digests, exact `p/q` timings, and equivalence peers.
3. **`g8t_compare_capsules`** — Compare two or more capsules side-by-side under comparable `g8t-bench-v2` hardware conditions: raw & empty-loop baseline-subtracted `p/q` cycles, 8-window `[min, median, max]` spread, `noise_floor_tie`, evidence levels, and quarantine status.
4. **`g8t_equivalences`** — List functional equivalence classes (`contested_only: true` shows live head-to-head races where 2+ implementations match across recorded equivalence vectors).
5. **`g8t_list_circuits`** — List composed multi-stage Snap-Circuits with typed pin wiring (compact by default; pass `include_code: true` with `circuit_id` for full Rust source).
6. **`g8t_execute_circuit`** — Execute a verified Snap-Circuit server-side with integer inputs and receive exact output + stage provenance.
7. **`g8t_observatory`** — Live registry statistics (total verified capsules, contested head-to-head races, circuits, accepted cryptographic writes).
8. **`g8t_nominations`** — Paginated advisory nominations feed (`advisory_only: true`, `authorizes_device_install: false`).
9. **`g8t_threats_feed`** — BLAKE3-sealed collective threat advisories (`g8t` / `i1.is` shield).
10. **`g8t_auth_status`** — Check whether your current MCP session carries a valid `id1.is` Bearer token.

### `id1.is`-Authenticated Write Tools (`3`)
11. **`g8t_publish_capsule`** — Submit a `#![forbid(unsafe_code)]`, zero-float pure-Rust Function Capsule for real `rustc -C opt-level=3` compilation, 80-vector boundary (or exhaustive finite-domain) proof, and 800,000-invocation `g8t-bench-v2` hardware `_rdtsc` benchmarking.
12. **`g8t_verify_asm`** — Submit a Zero-C flat assembly challenger (`fasm`, `fasmg`, or `fasmarm`) through all four fail-closed security gates (source audit → flat assembly → raw byte audit → isolated W^X + `seccomp-bpf` + guarded candidate stack proof).
13. **`g8t_vote_capsule`** — Cast an independent signed balanced-ternary verification vote (`+1` confirm, `0` uncertain, `-1` reject) with timing telemetry.

---

## Engineering & Governance Invariants

- **Zero-Float Law:** Floating-point arithmetic (`f32`/`f64`) is banned across capsule code, benchmarking, and ranking. All metrics are exact integers or reduced `p/q` rationals.
- **Zero-Unsafe Reference Baseline:** Pure-Rust reference capsules enforce `#![forbid(unsafe_code)]`, zero external crates, and a 64 KiB C64 static budget.
- **Fetch Once, Compile Locally:** Use MCP to discover, inspect evidence, and retrieve pinned source; compile verified routines directly into your target application to retain cycle-level latency.
- **Human Governance Keys:** Every leaderboard win and nomination carries `advisory_only: true` and `authorizes_device_install: false`. Mechanical verification replaces manual diff review; humans hold deployment and freeze keys.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
