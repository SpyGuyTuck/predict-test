# Contributing

## Good first contributions

- An example course for another subject, such as history, chemistry or a language. Write the materials yourself. Don't use real tests, textbook pages or anyone's personal details.
- A bug report with a small made-up course that shows the problem.
- A fix to the rules in `skills/predict-test/SKILL.md`.

## Test a change

Copy an example course somewhere else, open a terminal there and run:

```
claude --plugin-dir /path/to/predict-test
```

Then check that:

1. every file the prediction cites exists
2. each High topic cites at least 2 files
3. there are exactly 10 likely questions
4. the answers are correct
5. the course files haven't changed

In your pull request, say what you ran and what changed in the output.
