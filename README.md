# The Comprehension Decoder 🧩

A single self-contained HTML page that puts the **Java loop** you'd write
side-by-side with the **Python comprehension** that means the same thing — for
the six patterns that most make Python stop reading like Java.

No build step. No server. No dependencies. Double-click `index.html` and it works.

## Why

If you're a Java (or C#/Kotlin) developer picking up Python, comprehensions are
the single idiom that trips people up the most — and the one that, once it
clicks, makes the biggest difference to how "Pythonic" your code reads. This
page maps syntax you already know onto syntax you're learning, one idiom at a
time.

## The six patterns

| Pattern | Java (the "ceremony") | Python (the "fold") |
|---|---|---|
| map | `for` loop + `list.add(f(x))` | `[f(x) for x in xs]` |
| filter | `for` loop + `if` + `add` | `[x for x in xs if test(x)]` |
| map + filter | loop + `if` + `add(f(x))` | `[f(x) for x in xs if test(x)]` |
| nested loops | nested `for` loops | `[... for a in A for b in B]` |
| dict comprehension | loop + `map.put(k, v)` | `{k: v for ... }` |
| set comprehension | loop + `set.add(x)` | `{x for x in xs}` |

## The trick it teaches

Read a comprehension as a sentence, in this order:

```
[  answer      for each x      if test  ]
   what you        the loop      the
   collect                       filter
```

## Features

- **Live results.** The output chips under each Python example are computed by
  the page in your browser as you open it — you watch the list collapse instead
  of taking the docs' word for it.
- **Keyboard nav.** `←` / `→` flip between patterns.
- **Zero setup.** One file, all CSS and JS inline, no external CDN — works fully
  offline.

## Honest scope

It's a **teacher, not a REPL**. The output chips run the *same logic* in
JavaScript to demonstrate each example faithfully; the page does not execute
arbitrary Python you type. For that, reach for a real interpreter.

## Usage

```bash
git clone https://github.com/acke/comprehension-decoder.git
cd comprehension-decoder
open index.html    # macOS  (or just double-click it)
```

## License

MIT — see [LICENSE](LICENSE).
