# Code Mode: calling MCP tools from model-written code

Status: research note, written 2026-12-06. Nothing in this repository
implements Code Mode. The note records what Cloudflare proposes, what its
sources do and do not establish, and what it means for `vle-mcp`.

## The proposal in one paragraph

In classic MCP use, the client puts every tool definition into the model's
context and the model emits one tool call at a time. Cloudflare's Code Mode
keeps MCP as the connection, authorization, and schema layer but changes what
the model sees: the tools are presented as a typed programming API, the model
writes a short JavaScript program against that API, and the program runs in a
sandbox that can reach nothing except those tools. Only the program's final
result returns to the model.

## Classic tool calling versus Code Mode

```mermaid
flowchart TB
    subgraph Classic["Classic MCP tool calling"]
        direction LR
        M1["Model"] -->|"one call per turn"| C1["MCP client"]
        C1 -->|"tools/call"| S1["MCP server"]
        S1 -->|"every intermediate result"| M1
    end
    subgraph CodeMode["Code Mode"]
        direction LR
        M2["Model"] -->|"one program"| X["Sandbox (V8 isolate)"]
        X -->|"typed API calls"| S2["MCP server or HTTP API"]
        S2 --> X
        X -->|"final result only"| M2
    end
```

Cloudflare gives two reasons for the change:

1. **Composition.** With direct calls, each intermediate result passes through
   the model only to be copied into the next call. A program can loop, filter,
   and chain calls, and return one answer.
2. **Context cost.** Tool definitions consume context in proportion to the
   number of tools. A "run this code" tool has a fixed size.

The first post also argues that models write better code than tool calls
because they have seen far more real code than tool-call examples. That is an
argument, not a measurement: the post contains no benchmark for it.

## Three variants

| Variant | Who runs the sandbox | What the model sees | Source |
|---|---|---|---|
| Client-side | The agent or client | One code tool; the MCP schemas rendered as a TypeScript `codemode` API | Blog post, 2025-09-26 |
| Server-side, single tool | The MCP server | One `code` tool whose description holds generated TypeScript declarations for every upstream tool | `codeMcpServer()` |
| Server-side, search and execute | The MCP server | `search` (run code against an OpenAPI document) and `execute` (run code with a host-provided request function) | Blog post, 2026-02-20; `openApiMcpServer()` |

The client-side variant needs every agent to ship a secure sandbox. The
server-side variants need no client changes: any MCP client sees an ordinary
server with one or two tools.

Cloudflare's guide recommends the single-tool pattern for an existing MCP
server with a manageable number of tools, and search-and-execute for a large
API whose full schema should stay out of context.

A third delivery route is an MCP server portal, a gateway in front of several
upstream servers. A changelog entry dated 2026-03-26 says Code Mode is on by
default for portals and that the portal then exposes a single `code` tool
instead of every upstream tool.

## How the sandbox works

- The code runs in a fresh V8 isolate created through the Workers Dynamic
  Worker Loader, not in a container.
- Outbound network access is blocked by default (`globalOutbound: null`);
  `fetch()` and `connect()` fail. The code reaches the outside world only
  through the tool bindings or the host-provided request callback.
- Credentials stay on the host side. The host adds tokens to outbound
  requests; the sandboxed code never holds them.
- The executor's default timeout is 60 seconds, and responses are truncated to
  about 6,000 estimated tokens.
- The generated code is JavaScript. The host-side SDK (`@cloudflare/codemode`)
  is a TypeScript package for Workers.

Minimal wiring from Cloudflare's guide, wrapping an existing in-process
TypeScript `McpServer` named `upstream`:

```ts
const executor = new DynamicWorkerExecutor({ loader: env.LOADER });
const server = await codeMcpServer({ server: upstream, executor });
return createLegacyMcpHandler(server, { route: "/mcp" })(request, env, ctx);
```

## The numbers, and what they measure

All figures are Cloudflare's own, for its own API server.

| Figure | What it measures |
|---|---|
| Over 2,500 endpoints | Size of the Cloudflare API |
| About 1,000 tokens | The two-tool `search` + `execute` server's definitions |
| 1.17 million tokens | Stated cost of an equivalent server with one tool per endpoint |
| 99.9% | Input-token reduction against that 1.17 million baseline, "measured with tiktoken" |

Caveats:

- The same post's summary says a tool per endpoint "would consume over 2
  million tokens", while the body says 1.17 million. The post does not
  reconcile the two.
- The saving scales with catalogue size. It is a statement about a
  2,500-endpoint API, not about small servers.
- The first post (2025) gives no token figures at all.

## Limits and open questions

- Cloudflare's guide states: "Code Mode is experimental and may have breaking
  changes."
- **Code execution does not replace authorization.** The guide says neither
  wrapper provides per-call approval inside a program. A client that asks the
  user to approve each tool call now approves one opaque program instead.
  Authorization has to be enforced inside each upstream handler.
- Tool annotations such as `readOnlyHint` describe individual tools. A single
  `code` tool cannot carry them per operation.
- The server-side SDK requires Cloudflare Workers and the Worker Loader
  binding. The pattern itself is not Cloudflare-specific: the 2026 post names
  Anthropic's programmatic tool calling and Goose as implementations of the
  same idea, and discusses CLIs and dynamic tool search as alternatives.
- Whether the Cloudflare tooling can front a non-TypeScript server is not
  established by the pages read. `codeMcpServer()` takes an in-process
  TypeScript `McpServer`. The portal changelog does not say which upstream
  servers are supported.

## What this means for `vle-mcp`

**Measured footprint.** `vle-mcp` publishes 14 tools. Serialized as compact
JSON on 2026-12-06:

| Part of `tools/list` | Bytes |
|---|---|
| Names, descriptions, input schemas | 15,640 |
| Output schemas | 36,939 |
| Whole payload, including annotations | 54,006 |

Reproduce with:

```python
import asyncio, json
from vle_mcp.server import mcp

tools = asyncio.run(mcp.list_tools())
dumped = [t.model_dump(mode="json", exclude_none=True) for t in tools]
print(len(json.dumps(dumped, separators=(",", ":"))))
```

At a rough four characters per token, that is about 4,000 tokens for the input
side and about 13,500 for the whole payload. These are estimates, not
tokenizer counts, and how much of the payload a client places in context is
the client's decision.

**Assessment.**

- The context-cost argument is weak here. Fourteen tools are three orders of
  magnitude below the catalogue size Cloudflare measured.
- The composition argument is real. A pressure sweep of `mixture_flash`, or a
  comparison across many components, is a loop whose intermediate results the
  model does not need. Today each iteration is a separate tool call.
- Server-side Code Mode conflicts with this repository's rules. `AGENTS.md`
  requires tools that are narrow, typed, bounded, and read-only; a tool that
  executes model-written code is none of the first three. The official
  tooling is also TypeScript on Workers, while this server is Python by
  design (see [PLAN.md](../PLAN.md), section 2).
- This server is already a good upstream for someone else's Code Mode. Every
  tool is read-only, bounded, validated, and has a typed result. A client or
  gateway that implements Code Mode can wrap `vle-mcp` over Streamable HTTP
  without any change here, and the limits in
  [remote-http.md](remote-http.md) still apply to each call a program makes.

**Recommendation.** Do not add code execution to `vle-mcp`. Keep the granular
typed tools, and treat Code Mode as a client-side or gateway-side choice. If
sweeps become a common request, a bounded batch tool is the narrower fix and
stays within the repository's rules.

## References

- [Code Mode: the better way to use MCP](https://blog.cloudflare.com/code-mode/)
  (Cloudflare, 2025-09-26)
- [Code Mode: give agents an entire API in 1,000 tokens](https://blog.cloudflare.com/code-mode-mcp/)
  (Cloudflare, 2026-02-20)
- [Build a Code Mode MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/build-codemode-mcp-server/)
  (Cloudflare docs)
- [Code Mode API reference](https://developers.cloudflare.com/agents/tools/codemode/api-reference/)
  (Cloudflare docs)
- [Code Mode for MCP server portals](https://developers.cloudflare.com/changelog/post/2026-03-26-mcp-portal-code-mode/)
  (Cloudflare changelog, 2026-03-26)
- [Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
  (Anthropic; cited by the 2026 Cloudflare post, not read for this note)
