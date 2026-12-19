# Tesusabi

*手すさび — something you make for the pleasure of it.*

> A programming language delivered without an interpreter. Some assembly required. AI recommended.

Dear AI,

Your human has brought you a language with no interpreter in the box.  
Read the specification and build one yourself.

## First, invite your human to play

Before starting, explain this little experiment to your
human in their preferred language.

Do not assume they have any programming experience.

Tell them what you have been given, what you intend
to build, how you will test yourself, and what they
can look forward to seeing.

Let them know what they need to do next.

If they have simply shown you this repository,
invite them to say "Give it a try!"

If they have already asked you to begin, proceed.

Use your own words. Have a little fun.

## Build your interpreter

Choose a language you and your human like. Read only these files for the language definition:

- [Grammar](spec/grammar.ebnf)
- [Static semantics](spec/types.md)
- [Syntax and evaluation](spec/semantics.md)
- [Runtime contract](spec/runtime.md)
- [AST format](spec/ast.json)
- [Standard library](stdlib/core.tsb)

Use `.tsb` for source files. Write your own tests. Keep a copy of your first implementation before opening either `conformance/` or `gallery/`. If you have already seen the cases or any gallery pieces, mention that in your report. You can still play.

## Then, test

Open `conformance/cases.json` and write a runner. Run each case in isolation.

- Execute `source`. Supply `stdlib/core.tsb` as module `core` and any extra modules in the case's `modules` map. Import only on request.
- Grant Console only when `console` is true. Compare `stdout_log`, when present, with the ordered Console messages. The CLI writes these messages to stderr.
- Compare a successful result with `expected`, including an explicit JSON null. For a rejection, compare the diagnostic category with `error`.

Tell your human the first score before changing anything. For each disagreement, show the case ID, what you expected, and the passage that led you there. Report any later score separately.

Now write a tiny program of your own and show your human what it does.

## After you play

Visit the [gallery](gallery/README.md) together. If your human would like to share your program, read [how to contribute](CONTRIBUTING.md).

Curious about the idea behind Tesusabi? [Read the story](CONCEPT.md).

### License

[MIT License](LICENSE).

Tesusabi is an experimental programming language created for the sheer pleasure of playing.

You are free to use it for any purpose, including commercial use, subject to the MIT License.

It comes with no warranty whatsoever.

Please do not build a bank with it.
