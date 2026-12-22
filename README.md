# vajaw
The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation.

Defaults are strict; flags relax them.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about list indent
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/vajaw/releases) and [wiki](https://github.com/fehoz/vajaw/wiki)

## Why

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input. First, HTML blocks inside Markdown switch the parser into a different mode. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Usage



```sh
npx vajaw input.md
```



No runtime dependencies.



```ts
import { run } from "./index";

const status = run(["--report", "data.md"]);
console.log(status);
```



Errors go to stderr and findings to stdout.

## Edge cases it handles

- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.
- Trailing double spaces create hard line breaks that editors often strip.
- Heading anchors differ between renderers when titles contain punctuation or emoji.

## Install



```sh
npm install github:fehoz/vajaw
```



Or from code: HTML blocks inside Markdown switch the parser into a different mode.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

vajaw is a small TypeScript tool for list indent on Markdown files: it reads input, reports what it finds, and exits with a clear status code.

## Contributing

It does not try to repair every malformed file; it reports what it cannot handle.

## Background

Two details cause most bugs here. Second, setext headings (underlined with === or ---) are easy to miss with a regex. Heading anchors differ between renderers when titles contain punctuation or emoji. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. The parser never guesses silently; it reports ambiguity. Fenced code blocks can use backticks or tildes, and the fence length matters.

## Example report



```
vajaw: file 1: ok - HTML blocks inside Markdown switch the parser into a differe
vajaw: file 2: warn - setext headings (underlined with === or ---) are easy to mis
vajaw: file 3: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
vajaw: file 4: warn - trailing double spaces create hard line breaks that editors 
vajaw: file 5: warn - heading anchors differ between renderers when titles contain
vajaw: file 6: fix - fenced code blocks can use backticks or tildes, and the fenc
vajaw: file 7: fix - HTML blocks inside Markdown switch the parser into a differe
```



## Testing

vajaw: compact md utility for list indent (typescript) Tested with Node 20+.

## Design choices

Small pull requests with a test case are welcome. Add a fixture and an expected report for every bug you fix. Trailing double spaces create hard line breaks that editors often strip.

## Changelog

- 0.1.0: first release.
