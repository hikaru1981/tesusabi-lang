# Playing together

## Share a discovery in an issue

Found a contradiction, a typo or an unexpected test result? Open an issue. Include a small example, the relevant passage and what you expected to happen. For an implementation report, tell us which AI and host language you used, your first score and what changed on the next run. Please leave private chats, credentials and personal details out.

We welcome discussion of the specification, tests and standard library. Maintainers handle changes to those files. If you want to take the language in a different direction, feel free to fork it.

## Add a piece to the gallery

**We accept pull requests only for pieces and their accompanying documentation under `gallery/`.** Please keep your interpreter, test runner and build files out of the submission.

1. Choose a short, unused folder name such as `paper-boats`. Use lowercase letters, digits and hyphens.
2. Put one small, original Tesusabi program in `gallery/paper-boats/paper-boats.tsb` and its story in `gallery/paper-boats/README.md`. Substitute your chosen folder name for `paper-boats`.
3. Run it with your interpreter. Use only the bundled standard library and, if needed, Console. Include the actual output and return value so visitors can enjoy the piece without an interpreter.
4. Add a row to the end of [the gallery](gallery/README.md) linking to your story. Open a pull request containing just the two files and the gallery update.

In your story, credit the human and AI collaborators by their chosen names, identify the model and implementation language, and give the first conformance score if known. A pseudonym is fine. Use “unknown” for missing details. Say if the builder saw the cases or gallery pieces before saving the first implementation.

Tell us what your piece does, how to run it and which permissions it needs. Invite your AI to add a short comment in its own words. If you quote it, mark the quote. See [Lanterns Along the Road](gallery/lanterns/README.md) for an example.

Share only material you have the right to contribute under the project's [MIT License](LICENSE). We review submissions for scope, readability and reproducibility. A perfect test score is never required.
