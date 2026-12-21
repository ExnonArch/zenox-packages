# Zenox community packages

Open a pull request here with your signed library in `libraries/<name>/`. Include an entry in `registry-index.json` and follow the review checklist. The official registry belongs to [Zenox](https://github.com/ExnonArch/Zenox/tree/main/packages). This registry is for independent authors.

Install a reviewed package with `zenox pkg install community:NAME` and inspect the publisher fingerprint with `zenox pkg info NAME`. Commit your project's `zenox.lock`. Review the author's code and requested permissions before allowing any access.

## Run your first workflow

Study [Zenox Guard and TradeLedger](https://github.com/ExnonArch/Zenox/tree/main/software/) to see how four reusable libraries work together. The [six runnable proofs](https://github.com/ExnonArch/Zenox/tree/main/proofs/) include an allowlisted Python bridge and a timed prime count. The [official packages](https://github.com/ExnonArch/Zenox/tree/main/packages/) stay in the distribution repository.

Try [362 short lessons](https://github.com/ExnonArch/Zenox/tree/main/learning/) or [eight flagship applications](https://github.com/ExnonArch/Zenox/tree/main/examples/flagships/). From the folder containing both directories, run `zenox run learning/01_basics/01_ticket.znx` to calculate a train fare, then `zenox run examples/flagships/verify_all_flagships.znx` to exercise the signed examples. Each program includes its expected output.

## 10-second MCP setup for Claude Desktop, Cursor or VS Code

With Zenox on PATH, copy the relevant block. Replace `/ABSOLUTE/PATH` with the folder containing `learning`, for example `C:/work/Zenox` on Windows. Keep the neighbouring signed vault. Merge the `zenox` entry if you already have other servers. The editor starts the process for you.

**Claude Desktop or Cursor** — use the local MCP settings in `claude_desktop_config.json` or your project's `.cursor/mcp.json`.

~~~json
{
  "mcpServers": {
    "zenox": {
      "command": "zenox",
      "args": ["mcp","serve","/ABSOLUTE/PATH/learning/06_ai_agents_and_mcp/01_tools.znx","--transport","stdio"]
    }
  }
}
~~~

**VS Code** — save this as `.vscode/mcp.json`.

~~~json
{
  "servers": {
    "zenox": {
      "type": "stdio",
      "command": "zenox",
      "args": ["mcp","serve","/ABSOLUTE/PATH/learning/06_ai_agents_and_mcp/01_tools.znx","--transport","stdio"]
    }
  }
}
~~~

Review the command, reload the client and start or approve the server. Ask it to call `cartons` with `units=59` and `capacity=5`. Expect **12**. To check the tool without an editor, run `zenox run learning/06_ai_agents_and_mcp/02_client.znx` from the project root. It prints `cartons 12`. If the editor cannot find Zenox, set `command` to the full executable path.

[Local MCP setup](https://modelcontextprotocol.io/docs/develop/connect-local-servers) · [VS Code MCP settings](https://code.visualstudio.com/docs/agent-customization/mcp-servers)

## One task, four approaches

For a receipt, add 0.10 and 0.20 exactly. In each version the check must pass before the receipt is released.

| Task | Zenox 1.6.3 | Python / Node.js | C | Nim |
| --- | --- | --- | --- | --- |
| Limit a tool to local data | Narrow the signed vault with `@require(net=false)` | Isolate the process or configure runtime permissions | Apply an OS sandbox or broker | Restrict the host process or use a broker |
| Keep a credential out of output | `@secret` plus a checked redactor | Use a wrapper, logging filter or static analysis | Track buffers and audit output functions | Use distinct types and output hooks |
| Add exact amounts | Decimal operators and currency checks | Python Decimal or JS BigInt minor units | Checked integer minor units | Checked integer minor units or a decimal library |
| Check a < 1 ms target | Run the [timing proof](https://github.com/ExnonArch/Zenox/blob/main/proofs/02_rust_speed_benchmark.znx) | Time the same algorithm after warmup | Time an optimized build | Time a release build |
| Review the same source across machines | The examples use one indented call style and a packaged CLI | Agree on interpreter versions, packages and formatters | Pin the compiler, flags and platform headers | Agree on call syntax and pin the backend toolchain |

## Parallel computing in Zenox, Mojo, Codon and CUDA

| Decision | Zenox 1.6.3 | Mojo | Codon | CUDA |
| --- | --- | --- | --- | --- |
| Where does work run? | CPU tiles and scoped workers on Windows, Linux, macOS and ARM64 Termux. The offline Wasm runtime schedules callbacks serially. | CPU and GPU kernels on [supported targets](https://docs.modular.com/mojo/) | [Native Python compilation](https://github.com/exaloop/codon) with parallel loops | [NVIDIA GPU kernels](https://docs.nvidia.com/cuda/cuda-programming-guide/) plus a host application |
| Who grants access? | The signed ML-DSA-65 vault limits what each @require declaration can request. | Apply host and process permissions | Set deployment and Python permissions | Set host and device permissions |
| How do I reuse Python? | Import signed .znx packages or opt into individual Python modules with pyimport on native hosts. | [Import Python modules](https://docs.modular.com/mojo/manual/python/) using an installed interpreter | Call CPython for unsupported modules | Use host bindings such as CUDA Python |
| What ships commercially? | The CPU path needs no GPU SDK. Check the distribution licenses and any imported dependencies. | Review [component licenses](https://github.com/modular/modular) | Review the [compiler and runtime licenses](https://github.com/exaloop/codon) | Review the [toolkit redistribution terms](https://docs.nvidia.com/cuda/eula/index.html) |

## Run a batch without a GPU

~~~znx
a = [[1,2],[3,4]]
v = std.tensor.view(a,1,1)
print(std.tensor.sum_axis(v,1)[0] == 7)
print(std.parallel.fused_reduce([1,2,3],fn(x) => x*2,fn(x) => x>2,0,fn(a,b) => a+b))
~~~

~~~output
True
10
~~~

Both std.simd and std.tensor offer batch_dot and batch_cosine on corresponding rows, sum_axis on axis 0 or 1, and matmul_tiled with 64-element tiles. A native view reads an immutable slice of the recorded input. Use @fast_math: around a floating-point kernel to permit fused multiply-add rounding. Decimal money and ledger entries retain exact arithmetic.

std.parallel.map_chunks passes a list to each callback. For ordered work, create s = std.parallel.stream(), queue s.enqueue(fn(x) => x+1,[4]) and call s.sync() in the same budget scope. Native workers start on enqueue. Sync joins the jobs in submission order. In the browser, callbacks run sequentially. The Python bridge is native only. Approved Python modules reuse separate child processes for one evaluator session. Grant access only to trusted modules. Process separation does not sandbox arbitrary Python extensions.

[Lessons 36–57](https://github.com/ExnonArch/Zenox/tree/main/learning/07_official_libraries) cover the new signed packages. Use jwt_kit for HS256 with a high-entropy key of at least 32 bytes and a trusted clock. Check audience and issuer in your application. Use uuid_kit for random v4 and timestamped v7 identifiers. Seeded variants are for reproducible fixtures. toml_lite reads nested and inline tables, arrays of tables, comments and multiline values. cron_parser uses numeric five-field UTC schedules. markdown_lite escapes raw HTML and supports headings, quotations and tilde code blocks. qr_matrix supports QR-L versions 1–40 with alphanumeric and UTF-8 byte encoding, mask 0 and SVG or ASCII output. url_router matches static and parameterized paths and ASCII percent escapes. Keep the returned state for rate_limiter and cache_lru. graph_algo handles weighted adjacency maps. semver_kit compares versions and solves comparator, caret, tilde and alternative ranges.

~~~znx
price = std.decimal.new("0.10") + std.decimal.new("0.20")
guard(price == std.decimal.new("0.30"), "Receipt mismatch")
print("ready")
~~~

~~~python
from decimal import Decimal
if Decimal("0.10") + Decimal("0.20") != Decimal("0.30"):
    raise ValueError("Receipt mismatch")
print("ready")
~~~

~~~js
// Node.js, integer cents
if (10n + 20n !== 30n) throw Error("Receipt mismatch");
console.log("ready");
~~~

~~~c
#include <stdio.h>
int main(void) {
    if (10LL + 20LL != 30LL) return 1;
    puts("ready");
}
~~~

~~~nim
if 10'i64 + 20'i64 != 30'i64:
  quit("Receipt mismatch")
echo "ready"
~~~

The result is `ready`. The small integer examples assume one currency and two decimal places. A real ledger also needs overflow checks, rounding rules and audit records. Python, Node.js, C and Nim can implement these workflows. Combining a signed permission policy, information-flow checks, a local tool server and an audit trail takes additional integration. The timing proof uses fast doubling and a separate loop. Its millisecond counter can report zero for a short interval. Run it on your hardware before drawing a performance conclusion.

[Submit a library](CONTRIBUTING.md)

## Formal Verification, Proven `Vec` & Zero-Bounds-Check Safety

Check a shelf lookup before it reaches production. The verifier checks vector length and proves the range of `i` using integer constraints. An out-of-range constant or an unproven index produces `ProofFailureError`. The closed range-loop optimizer consumes successive values by iterator. General access and updates retain Rust safety checks.

~~~znx
port: int where port>=1 and port<=65535 = 8080
ghost count = 4
static_assert count > 0
stock: Vec[int, 4] = [3,4,5,6]
total = 0
for i in range(0,stock.len()):
    invariant i>=0
    total = total+stock.at(i)
print(total,port)
~~~

~~~output
18 8080
~~~

Use `Vec.new()` or `Vec.with_capacity(8)` for a growable vector. Capacity starts with zero initialized elements. Call `v.push(42)`, `v.set(0,7)`, then `v.pop()` to retrieve 7. A fixed-length vector cannot grow. Keep changes to length outside conditional paths. Write loop invariants at the start of a straight-line loop body. The solver checks entry and preservation. Its supported fragment includes affine inequalities and simple nonnegative squares. Use a lemma to state a relationship once.

~~~znx
lemma grows(n: int):
    proof:
        assert n+1>n
prove:
    assert grows(9)
print("checked")
~~~

~~~output
checked
~~~

`static_assert` and ghost bindings are erased after checking. Ordinary `assert` runs in the program. Use `zenox check --allow-holes demo.znx` for a draft with a standalone `hole()`. A development `admit("draft")` produces a warning. Release builds reject it unless explicitly invoked with `--allow-admit`. Keep admissions out of published proofs. Use `zenox info demo.znx:7:5` or editor hover to inspect the available bindings and goals. Successful checks store SHA3-256 fingerprints under `.zenox/verify_cache.json`. The file is advisory. Changing a local cache cannot grant capabilities.

Read immutable windows with `std.tensor.view(t, start, count)` and `std.bytes.slice_view(packet, start, count)`. In a native session, stream workers start at enqueue and results come back in submission order at sync. Use `std.time.monotonic_ns()` for short local measurements. Compare repeated runs on the same hardware. See [the additional lessons](https://github.com/ExnonArch/Zenox/tree/main/learning/08_real_world_patterns).

## Docker & GitHub Codespaces Quickstart

Open the distribution repository in a dev container or build on Linux amd64 or arm64. For private downloads set `GH_TOKEN` to a read-only token with access to the distribution and pass it as a BuildKit secret. Never place credentials in a Dockerfile or a build argument. The build verifies release files against the SHA3-256 manifest in the checkout. An installer or archive for another architecture cannot substitute for the selected target.

~~~sh
docker build --secret id=github_token,env=GH_TOKEN -t zenox:1.6.3 .
docker run --rm zenox:1.6.3 zenox --version
docker run --rm zenox:1.6.3 zenox run learning/08_real_world_patterns/30_proven_inventory.znx
~~~

The image includes the compiled CLI, VSIX, 24 official packages, proofs, flagships, software and 362 lessons. Python interoperability requires a separate trusted Python installation. The dev container uses a non-root account. Use a writable workspace for your own projects.

With Zenox 1.6.3, test both sides of invariant branches. Every compiler stage checks cached arithmetic evidence before reusing it. A cached project cannot grant a library permissions.
