# Zenox community packages

Open a pull request here with your signed library in `libraries/<name>/`. Include an entry in `registry-index.json` and follow the review checklist. The official registry belongs to [Zenox](https://github.com/ExnonArch/Zenox/tree/main/packages). This registry is for independent authors.

Install a reviewed package with `zenox pkg install community:NAME` and inspect the publisher fingerprint with `zenox pkg info NAME`. Commit your project's `zenox.lock`. Review the author's code and requested permissions before allowing any access.

## Run your first workflow

Study [Zenox Guard and TradeLedger](https://github.com/ExnonArch/Zenox/tree/main/software/) to see how four reusable libraries work together. The [six runnable proofs](https://github.com/ExnonArch/Zenox/tree/main/proofs/) include an allowlisted Python bridge and a timed prime count. The [official packages](https://github.com/ExnonArch/Zenox/tree/main/packages/) stay in the distribution repository.

Try [332 short lessons](https://github.com/ExnonArch/Zenox/tree/main/learning/) or [eight flagship applications](https://github.com/ExnonArch/Zenox/tree/main/examples/flagships/). From the folder containing both directories, run `zenox run learning/01_basics/01_ticket.znx` to calculate a train fare, then `zenox run examples/flagships/verify_all_flagships.znx` to exercise the signed examples. Each program includes its expected output.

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

| Task | Zenox 1.5.1 | Python / Node.js | C | Nim |
| --- | --- | --- | --- | --- |
| Limit a tool to local data | Narrow the signed vault with `@require(net=false)` | Isolate the process or configure runtime permissions | Apply an OS sandbox or broker | Restrict the host process or use a broker |
| Keep a credential out of output | `@secret` plus a checked redactor | Use a wrapper, logging filter or static analysis | Track buffers and audit output functions | Use distinct types and output hooks |
| Add exact amounts | Decimal operators and currency checks | Python Decimal or JS BigInt minor units | Checked integer minor units | Checked integer minor units or a decimal library |
| Check a < 1 ms target | Run the [timing proof](https://github.com/ExnonArch/Zenox/blob/main/proofs/02_rust_speed_benchmark.znx) | Time the same algorithm after warmup | Time an optimized build | Time a release build |
| Review the same source across machines | The examples use one indented call style and a packaged CLI | Agree on interpreter versions, packages and formatters | Pin the compiler, flags and platform headers | Agree on call syntax and pin the backend toolchain |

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
