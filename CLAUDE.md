# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- Install deps: `mix deps.get`
- Run: `iex -S mix` then `Identicon.main("input_string")` — writes `<input_string>.png` to project root
- Test: `mix test`
- Single test: `mix test test/identicon_test.exs:5`
- Format: `mix format` (config in `.formatter.exs`)

Note: `test/identicon_test.exs` currently calls `Identicon.hello()`, which doesn't exist in `lib/identicon.ex` — this test is stale/broken as-is.

## Architecture

Elixir app that generates GitHub-style identicon images from a string input. Uses `:egd` (Erlang graphics library, pulled in as hex package `egd24`) for pixel drawing.

Pipeline, driven by `Identicon.main/1` (`lib/identicon.ex`), threading an `%Identicon.Image{}` struct (`lib/image.ex`, fields: `hex`, `color`, `grid`, `pixel_map`) through each stage:

1. `hash_input/1` — MD5-hashes the input string into a 16-byte list (`hex`)
2. `pick_color/1` — takes first 3 bytes of `hex` as the `{r, g, b}` fill color
3. `build_grid/1` — chunks `hex` into rows of 3, mirrors each row into 5 columns (`mirror_row/1`), flattens into a 25-cell grid with indices
4. `filter_odd_squares/1` — keeps only grid cells whose byte value is even (these become the colored squares)
5. `build_pixel_map/1` — converts each surviving grid index into 50x50px `{top_left, bottom_right}` rectangle coordinates (5x5 grid, 250x250px image)
6. `draw_image/1` — uses `:egd` to render filled rectangles for each pixel_map entry onto a 250x250 canvas
7. `save_image/2` — writes the rendered PNG binary to `<input>.png`

Grid indices run 0-24 in row-major order over the 5x5 layout; `horizontal = rem(index, 5) * 50`, `vertical = div(index, 5) * 50` in `build_pixel_map/1` map index back to pixel coordinates.
