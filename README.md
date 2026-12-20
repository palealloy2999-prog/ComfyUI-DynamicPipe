# ComfyUI Dynamic Pipe

[日本語版 README](./README.ja.md)

These ComfyUI custom nodes pack any number of values of any type into a single dynamic pipe and unpack them elsewhere in the workflow.

<img width="1116" height="371" alt="image" src="https://github.com/user-attachments/assets/a079c353-561b-4809-8768-46fbb7d3b9b1" />

## Nodes

- `to Dynamic Pipe`: Packs IMAGE, MODEL, LATENT, STRING, and other values into one output.
- `from Dynamic Pipe`: Creates outputs with the same names, types, and order as the inputs on `to Dynamic Pipe`.
- `from Dynamic Pipe V2`: The first output passes the original `dynamic_pipe` to another receiver. The remaining outputs match `from Dynamic Pipe`.

## Usage

1. Add `to Dynamic Pipe` and `from Dynamic Pipe` from the `utils/pipe` category.
2. Connect a value to the `*` input on `to Dynamic Pipe`. A new empty `*` input is added automatically after each connection.
3. Connect the `dynamic_pipe` pins on the two nodes.
4. Use the named outputs created automatically on `from Dynamic Pipe`.

Each input adopts the name of its connected upstream output. Duplicate names receive a numeric suffix such as `_2` or `_3`.

## Subgraph support

Dynamic Pipe preserves the schema for each subgraph instance. When a value enters a subgraph, its input-slot name is retained in the pipe schema, so fields such as `positive` and `negative` remain distinct even when both receive `CONDITIONING`. The slot name and type are also retained when the parent-side connection is temporarily disconnected.

Disconnecting `dynamic_pipe` from `from Dynamic Pipe` preserves its last output layout and downstream connections. When it is connected to a different `to Dynamic Pipe`, downstream links are removed only from outputs whose name or type changed, preventing values from being routed incorrectly.

## Installation

```shell
cd ComfyUI/custom_nodes
git clone https://github.com/palealloy2999-prog/ComfyUI-DynamicPipe.git
```

Restart ComfyUI and reload the browser. No additional dependencies are required.
