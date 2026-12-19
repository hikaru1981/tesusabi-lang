# Why Tesusabi?

*手すさび (tesusabi) — something you make for the pleasure of it.*

What if you could give someone a programming language by sending them its rules?

In this experiment, you hand the rules to an AI. It builds an interpreter, a tool that reads a program and makes it run. Then it gets to use its new tool to make a little something for you.

## A language that fits in the conversation

Tesusabi began with a single request in Japanese.

> 生成AIのコンテキストに十分収まるほどのコンパクトな言語仕様を持つプログラミング言語を考案せよ
>
> Design a programming language whose entire specification fits comfortably in a generative AI's context.

An AI can keep only so much material in view at once. That space, its *context*, has to accommodate the rules, your questions, the code under construction and the work of finding out why it broke.

We call this design goal **context-native programming**. Could an AI that had never encountered Tesusabi in training read the complete rules in one conversation, then build an interpreter and use it to write, check and run programs?

A short program can take a whole book to explain. What we wanted to shrink was the amount a reader needs to know to understand that program.

Imagine a road with seven stops. You want to light a lantern at every odd-numbered stop, then print the scene. Three design choices come into play.

- **Values stay put.** Selecting the lit stops gives you a new list. You still have the original seven stops to draw the road. The type checker can infer the type of each stop before the program runs.
- **The library speaks Tesusabi.** The [standard library](stdlib/core.tsb) defines `filter` in the language itself. It checks the first item, then calls itself on the rest of the list. You can read how it works without learning a special rule for filtering.
- **Printing needs permission.** The function that draws the road declares `Console`. The host decides whether to grant it. The language can describe that boundary without specifying how every screen works.

## How small is it?

These are the six files a builder reads for Tesusabi 0.1.

| Material | UTF-8 bytes | Tokens |
| --- | ---: | ---: |
| [Grammar](spec/grammar.ebnf) | 1,748 | 521 |
| [Static semantics](spec/types.md) | 6,191 | 1,158 |
| [Syntax and evaluation](spec/semantics.md) | 4,141 | 845 |
| [Runtime contract](spec/runtime.md) | 3,044 | 582 |
| [AST format](spec/ast.json) | 1,433 | 427 |
| [Standard library](stdlib/core.tsb) | 760 | 290 |
| **Total** | **17,317** | **3,823** |

We counted each file separately with `tiktoken` using `cl100k_base` and added the results. The five specification files account for 3,533 tokens. The library adds 290. The count excludes the README, tests, gallery and conversation. Other tokenizers may give different counts.

## Why leave the interpreter out?

During development we tried building interpreters in several languages, including Python, C++ and Rust.

A finished interpreter would give the next builder a model to copy. Leaving it out lets each builder choose a host language, make design decisions and explain how they read the rules.

## Why save the first attempt?

Once you see an answer, it's hard to remember what you would have guessed. That's why we ask the AI to save its first version before it opens the tests or visits the gallery.

The 147 tests give different builders the same questions. When two answers disagree, ask your AI which words in the specification led it there. A perfect score only tells you how that interpreter handled those cases. Sometimes the conversation about a missed point is the best part of the experiment.

## What happens after the test?

Two early runs got the same score. One AI lit paper lanterns along a road. The other counted thirteen stars. Neither had been told what to draw.

That's the part we named the language for.

[Visit the gallery](gallery/README.md) · [Try it yourself](README.md)
