# EmberEx

Elixir port of the [Ember framework](https://github.com/pyember/ember) for composing LLM-powered pipelines. Provides an operator abstraction, graph-based execution engine, and JIT optimization layer.

## Status

| Metric | Value |
|--------|-------|
| Version | 0.1.0 |
| Elixir | >= 1.14 |
| Runtime deps | 8 |
| Modules (.ex) | 89 |
| Test files | 12 (11 in test/, 1 in test_scripts/) |
| CI | No test CI workflow. Only a `self-improve.yml` action (last run passed, Nov 2025). |
| Hex published | No |

## What it does

- **Operators**: Composable units of computation. Includes LLM, Map, Sequence, Branch, Retry, Ensemble, MapReduce, MostCommon, Verifier, and SelectorJudge operators.
- **Specifications**: Input/output schema contracts using Ecto for validation.
- **XCS execution engine**: Builds a DAG of operators, schedules them sequentially, in parallel, topologically, or in waves.
- **JIT optimization**: Caches operator results, detects LLM calls, applies structural/trace/enhanced strategies to reduce redundant API calls.
- **Model providers**: OpenAI and Anthropic adapters. Configurable via `EmberEx.Config`.
- **MCP integration**: Basic MCP client (stdio transport) for tool discovery.
- **Metrics**: Prometheus exporter for operator execution telemetry.

## Project structure

```
lib/ember_ex/
  operators/        # 14 operator modules (LLM, Map, Branch, Retry, etc.)
  specifications/   # Schema generator, Ecto-based validation
  models/           # Provider adapters (OpenAI, Anthropic), usage tracking
  xcs/
    graph/          # DAG builder variants (structural, trace, LLM, enhanced)
    jit/            # JIT core, cache, profiler, strategy selector
    schedulers/     # Sequential, Parallel, Topological, Wave
    transforms/     # Mesh transform
  context/          # Execution context
  mcp/              # MCP stdio client, config loader
  metrics/          # Prometheus collector and storage
  config/           # Configuration manager
  examples/         # 8 example modules
benchmarks/         # 5 benchmark scripts
examples/           # 24 example scripts (.exs)
```

## Setup

```bash
git clone https://github.com/jmanhype/ember_ex_elixir
cd ember_ex_elixir
mix deps.get
mix test
```

Requires API keys for LLM features:

```bash
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
```

## Dependencies

| Dependency | Purpose |
|-----------|---------|
| instructor (git) | Structured LLM outputs |
| jason ~> 1.4 | JSON codec |
| ecto ~> 3.10 | Schema validation |
| finch ~> 0.16 | HTTP client |
| httpoison ~> 2.1 | HTTP client (legacy) |
| prometheus_ex ~> 3.0 | Metrics |
| prometheus_plugs ~> 1.1 | Metrics HTTP endpoint |
| plug_cowboy ~> 2.6 | HTTP server |

## Limitations

- No proper CI. The only workflow (`self-improve.yml`) is not a test runner.
- instructor dependency is git-sourced with no version pin or SHA. Builds can break.
- 2 HTTP client libraries (finch and httpoison) are both included; unclear which is canonical.
- 12 test files for 89 modules. Many operator and JIT strategy modules lack tests.
- 24 example scripts in `examples/` with overlapping names (e.g., `fixed_openai_integration.exs`, `updated_openai_integration.exs`, `simple_openai_example.exs`) suggest iteration without cleanup.
- A stale file exists: `lib/ember_ex/core/data/dataset.ex.new`.
- The upstream Ember (Python) framework it ports is itself not widely adopted.
- Not published to Hex.

## License

Not specified in mix.exs. Check repository for LICENSE file.
