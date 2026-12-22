# predict-test

A Claude Code skill that reads your class materials, predicts what's likely on your next test and writes a mock test in your teacher's style.

It only uses files you give it, and every predicted topic names the files behind it. After the real test, it scores its own predictions and uses the result next time.

These are predictions, not the real test. Study everything your teacher told you to.

## Install

In Claude Code:

```
/plugin marketplace add SpyGuyTuck/predict-test
/plugin install predict-test@predict-test
```

Or copy `skills/predict-test` into `~/.claude/skills/`.

## Use

1. Put your materials in one folder. A topic list and one returned test are enough to start.
2. Open Claude Code in that folder.
3. Run it with your test name and date:

```
/predict-test:predict-test Predict my Unit 2 test on 2027-01-05
```

If you copied the folder instead of installing the plugin, the command is `/predict-test`.

## What you get

A file in `predictions/` with:

- a topic table (High, Med or Low, with the files behind each one)
- a study plan up to the test date
- 10 likely questions
- a mock test with worked answers, folded so you don't see them by accident

See the [example prediction](examples/intro-stats/predictions/Unit%202%20test.md), made from a [small made-up course](examples/intro-stats). The answers fold in Obsidian. On GitHub they show as quoted text.

## After the test

Run it again and say what was on the test. It marks each prediction Hit, Close or Miss, and saves what it learned about your teacher in `predictions/Teacher style.md`.

## Limits

- It can't see anything that isn't in your folder.
- It can get an answer wrong. Check anything that looks off.
- Claude reads your files to do this, so leave out anything you don't want sent to it.
- Follow your school's rules on AI. Don't use leaked tests or upload materials you aren't allowed to share.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Example courses for other subjects are the most useful thing to add.

## License

MIT
