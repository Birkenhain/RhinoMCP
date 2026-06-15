---
title: Fix array-typed tool parameters (object → array schema)
linkTitle: Array param schema fix
weight: 7
prev: docs/developers
author: Birkenhain
keywords:
  - MCP
  - JSON schema
  - source generator
  - g1_apply_graph
  - g1_connect_many
  - WireSpec
---

## Symptom

The batch tools `g1_apply_graph` and `g1_connect_many` could not be called from
strict MCP clients. Passing the documented JSON array failed before reaching the
server, while passing a JSON object reached the plugin and then threw:

```
JsonException: The JSON value could not be converted to
RhMcp.Tools.GH1_ConnectManyTool+WireSpec[]. Path: $ | LineNumber: 0 | BytePositionInLine: 1
```

The plugin tools were correct — they expect `WireSpec[]` / `SliderSpec[]` /
`ComponentSpec[]`. The problem was the **schema the router published**: these
array parameters were advertised as `"type": "object"` instead of `"type":
"array"`. A client that validates arguments against the published schema rejects
a JSON array (it is neither `object` nor `null`), so the array never reaches the
server; and a JSON object that *does* pass that validation cannot deserialize
into an array at the plugin. The two requirements are mutually exclusive — the
tools become uncallable.

## Root cause

`RouterToolGenerator` (the incremental source generator that emits the
router-side proxy + MCP schema for every `[McpServerTool]`) only passes a fixed
set of primitive types through unchanged. Everything else maps to
`OpenObjectType` (`Dictionary<string, JsonElement>?`), which publishes `type:
object`.

The plugin's record-struct **arrays** (`WireSpec[]`, `SliderSpec[]`,
`ComponentSpec[]`) are not primitives, so they fell into that bucket and were
published as objects.

## Fix

Two changes, both in the router:

1. **`rhino/router/codegen/RouterToolGenerator.cs`** — add an `OpenArrayType`
   (`JsonElement[]?`). Any non-passthrough type that is an array now maps to it,
   so the published schema is `type: array`. The emitted proxy rebuilds a real
   `JsonArray` from the elements (each round-tripped through its raw JSON text),
   so the plugin receives a genuine JSON array.

2. **`rhino/router/RouterJsonContext.cs`** — register
   `[JsonSerializable(typeof(JsonElement[]))]`. The router uses STJ source
   generation; without this entry the new parameter type has no `JsonTypeInfo`
   and the server throws `NotSupportedException` at startup.

## Validation

- `dotnet build` / `dotnet publish -r win-x64 -p:RhinoTarget=R8` — clean.
- Generated proxy now declares `JsonElement[]? wires` (and `sliders` /
  `components`) → `type: array`.
- Router starts cleanly (no `NotSupportedException`).
- End-to-end: `g1_connect_many` accepts a bare JSON array of 41 wire descriptors
  and wires the graph in a single call.

> Deploy note: the schema lives in the **router**, not the plugin. Rebuild and
> replace `rhino-mcp-router` and reconnect the MCP client; the `.rhp` plugin does
> not need rebuilding.
