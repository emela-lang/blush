# Blush

Colors and styles for text in a terminal, for [Emela](https://github.com/emela-lang/emela). Named
after the red that the sun puts on the skin of an apple.

## Install

```toml
[dependencies]
"github.com/emela-lang/blush" = "v0.1.0" # x-release-please-version
```

## Usage

```emela
import Std.Process.{Process, Stdout}

import Blush.{Auto, bold, green, red}

fn main() {
  with Process() {
    with Auto(terminal: True) {
      out <- Stdout
      out.print_line("#{"ok" |> green |> bold} and #{red("not ok")}")
    }
  }
}
```

A style is a fn from text to text that uses the effect `Ink`. The handler decides whether the escape
sequences are written, so the code that styles text does not look at the environment:

| Handler | |
|---|---|
| `Auto(terminal:)` | Follows `NO_COLOR`, `FORCE_COLOR` and `TERM=dumb`, and then `terminal` |
| `Colored` | Always styles |
| `Plain` | Never styles. For tests |

Blush is pure Emela and runs on every target. It does not find out by itself whether the output is
a terminal, because Emela has no way to ask without an external function: the program passes it as
`terminal`.

## What there is

- Styles: `bold`, `dim`, `italic`, `underline`, `inverse`, `strike`
- Colors: `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `gray`, and `color(index)` and
  `background(index)` for the palette of 256
- `strip` takes the sequences out of a text
- `width`, `pad_end` and `pad_start` count columns: a style takes none, and a wide character such as
  `り` takes two

A color inside of another one gives the outer one back: in `red("a#{green("b")}c")`, `c` is red.

`examples/palette` shows them all.

## License

MIT
