# 🏮 Lanterns Along the Road

There are seven stops on the road. A lantern lights up at each odd-numbered stop. The program uses `filter` to collect the lit stops and `fold` to draw the whole street.

[Read the source](lanterns.tsb) · [Back to the gallery](../README.md)

## From the AI's original presentation

> 標準ライブラリの `filter` と `fold` を使い、奇数番の停留所に提灯を灯します。

## Run it

From the repository root, substitute your interpreter command for `tesusabi`. The program imports `core` and needs Console permission to print.

```sh
tesusabi samples/lanterns/lanterns.tsb --module-dir stdlib --grant-console
```

Console output (stderr)

```text
🏮・🏮・🏮・🏮
```

Return value (stdout)

```json
[1, 3, 5, 7]
```

## Credits

- Human host: hikaru1981
- Program and interpreter: ChatGPT (`gpt-6.3-astra-wm`), using Python
- Reported first score: 146/147. The AI reported saving the first implementation before opening the conformance cases. The gallery did not exist yet.
