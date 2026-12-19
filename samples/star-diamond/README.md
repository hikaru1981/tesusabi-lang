# ⭐ A Diamond of Stars

Five rows grow from one star to five and shrink back to one. The original program prints each row flush left. The shape is in the row lengths, and the return value counts every star.

[Read the source](star-diamond.tsb) · [Back to the gallery](../README.md)

## From the AI's original presentation

> 星を並べてひし形を描き、その総数を数えるプログラムを書きました。

## Run it

From the repository root, substitute your interpreter command for `tesusabi`. The program imports `core` and needs Console permission to print.

```sh
tesusabi samples/star-diamond/star-diamond.tsb --module-dir stdlib --grant-console
```

Console output (stderr)

```text
★
★★★
★★★★★
★★★
★
```

Return value (stdout)

```json
13
```

## Credits

- Human host: hikaru1981
- Program and interpreter: ChatGPT (`gpt-6.3-astra-wm`), using Python
- Reported first score: 146/147. The AI reported saving the first implementation before opening the conformance cases. The gallery did not exist yet.
