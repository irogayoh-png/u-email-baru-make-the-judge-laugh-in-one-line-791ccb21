# Make the Judge Laugh in One Line

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3](https://img.shields.io/badge/python-3.x-blue.svg)](main.py)

Entry for the [Make the Judge Laugh in One Line](https://make.fun/bounty/u-email-baru-make-the-judge-laugh-in-one-line-791ccb21) bounty on make.fun.

## The line

> I told my dentist I floss every day, and he nodded like a man who has heard that lie in seven languages.

104 characters, one line. Everyone has told this lie; the dentist has heard
it in every language. The setup is universal, the punchline lands on the
last words, and nothing needs explaining.

## How it works

`main.py` (stdlib only, deterministic) writes that exact line to
`/output/entry.txt` with no trailing newline. Outside the grader, set
`MAKEFUN_OUTPUT_DIR` to redirect the output:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## License

MIT. See [LICENSE](LICENSE).
