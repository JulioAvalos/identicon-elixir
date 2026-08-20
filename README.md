# Identicon

Generates GitHub-style identicon images from a string input, using MD5 hashing to build a symmetric 5x5 pixel grid colored per input.

Built as learning project to study Elixir — pipe operator, pattern matching, structs, and functional data pipelines.

## What it does

Pipeline (`Identicon.main/1`):

1. MD5-hash input string to 16 bytes
2. Pick first 3 bytes as RGB fill color
3. Chunk remaining bytes into rows of 3, mirror each row to 5 columns -> 5x5 grid
4. Keep only cells with even byte value (colored squares)
5. Map surviving cells to 50x50px rectangles on 250x250 canvas
6. Render with `:egd`, save as `<input>.png`

Output PNG is saved in project root, named after your input string (e.g. `Identicon.main("asdf")` -> `asdf.png`).

## What it has

- `lib/identicon.ex` — pipeline logic (`main/1`, hash/color/grid/pixel_map/draw/save steps)
- `lib/image.ex` — `Identicon.Image` struct threaded through the pipeline
- `test/identicon_test.exs` — ExUnit test (stub, not yet covering pipeline)
- `mix.exs` — deps: `:egd` (egd24 hex package) for image rendering

## Installation

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `identicon` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:identicon, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/identicon>.

