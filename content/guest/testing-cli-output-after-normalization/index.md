---
title: "My CLI exited successfully and printed one byte"
date: 2026-12-27
categories: [guest]
tags: ["nodejs", "testing", "cli"]
summary: "A punctuation-only argument exposed a gap between a formatter and its command-line wrapper, even with 300 passing examples."
slug: "testing-cli-output-after-normalization"
draft: true
author:
  name: "kongwen686"
  bio: "I maintain Visual Prompts and its open-source collection of bilingual image prompt exercises."
  url: "https://visualprompts.ai/en/tools/prompt-generator"
  github: "kongwen686"
---

I pointed a command-line prompt builder at a blue iris and gave it an override containing only whitespace and punctuation. The process exited with status 0. The file it wrote contained a single line feed.

That is an awkward result for a tool people can pipe into another command. A script checking the exit code would continue. A script checking whether the file had a nonzero size would continue too.

I found this while testing the public CLI for a bilingual image prompt collection. The normal test run covered 30 scenes, two languages and five output formats. It even checked how the formatter handled a blank subject. The interesting part was the gap between that test and what the shell saw.

## Reproduce it without an image model

I used Node.js 22.16.0 on macOS. The example uses [Node's built-in TypeScript support](https://nodejs.org/download/release/v22.16.0/docs/api/typescript.html) and needs no installed packages. Pin the [original implementation](https://github.com/kongwen686/awesome-visual-prompts/tree/dd5dae7ba37119b235742b8609c2e5151150e289) so later changes to the CLI won't change the example.

```sh
git clone https://github.com/kongwen686/awesome-visual-prompts.git
cd awesome-visual-prompts
git switch --detach dd5dae7ba37119b235742b8609c2e5151150e289
node --experimental-strip-types test.mjs
node --experimental-strip-types cli.mjs botanical-study en Universal '  ，。,.  ' > result.txt
echo "$?"
od -An -tx1 result.txt
```

The last two commands print `0` and `0a`. The first number is the exit status. The second is the entire file in hexadecimal. A TypeScript warning may appear on the terminal. It goes to standard error, which we left out of the file.

## Follow the value through the wrapper

The fourth argument overrides the default subject. Omit it and the tool uses the iris from the exercise. Pass a string of spaces and the wrapper rejects it with `subject?.trim() === ''`.

Try the mixed punctuation again. After trimming, the wrapper sees `，。,.` and lets it through. The formatter trims the same input and removes a trailing run of Chinese and English commas and periods. That leaves an empty string. The formatter returns early, and the wrapper calls `console.log('')`. There's the byte.

The empty string makes sense for an interactive preview. Someone who clears a text box expects the preview to clear. A shell command has to tell its caller whether it produced a usable record. Those are two different contracts for the same value.

## Put a test on the process boundary

Save this as `cli-output.test.mjs` beside `cli.mjs` and run `node --test cli-output.test.mjs`. The test uses the same Node executable as the runner and passes each argument separately. No quoting rules from the shell are involved.

```js
import assert from 'node:assert/strict'
import { spawnSync } from 'node:child_process'
import { test } from 'node:test'

function run(...args) {
  const child = spawnSync(process.execPath, [
    '--experimental-strip-types', 'cli.mjs',
    'botanical-study', 'en', 'Universal', ...args
  ], { encoding: 'utf8', cwd: new URL('.', import.meta.url) })
  if (child.error) throw child.error
  assert.equal(child.signal, null)
  return child
}

test('omitting the subject selects the exercise', () => {
  const r = run()
  assert.equal(r.status, 0)
  assert.match(r.stdout, /blue iris/)
})

test('preserve punctuation inside a real subject', () => {
  const r = run('Iris, study 2.5.')
  assert.equal(r.status, 0)
  assert.match(r.stdout, /^Iris, study 2\.5\. Natural photography/)
})

for (const value of ['', '   ', '  ，。,.  ', '...']) {
  test('empty result for ' + JSON.stringify(value), () => {
    const r = run(value)
    assert.equal(r.status, 1)
    assert.equal(r.stdout, '')
    assert.match(r.stderr, /Usage:|Empty subject/)
  })
}
```

Four tests passed and two failed on the pinned version. Both failing inputs survived the wrapper's first check. Checking the diagnostic matters here. If the script path were wrong, the child might exit with 1 and no standard output for a completely unrelated reason.

## Let the formatter decide what survives

Inside the final `else` in `cli.mjs`, replace the single line that prints the result with this block. Leave the earlier argument validation intact.

```js
const result = composePrompt(entry, subject ?? entry.subject[lang],
                             lang, format, exclude)
if (!result.trim()) {
  console.error('Empty subject after formatting')
  process.exitCode = 1
} else {
  console.log(result)
}
```

Now all six process tests pass. I ran the original test suite again and compared the bytes of the default prompts across the 300 combinations. All 300 stayed the same. Only the wrapper changed in the test copy.

I considered copying the punctuation pattern into the CLI. That would make the argument check more precise today and give me two rules to keep in sync tomorrow. Checking the returned string also covers a future formatter that produces only whitespace.

## Decide what you haven't promised

Try `'， 。'` with a space between the marks. The formatter strips the last period, leaves a comma and a space, and continues building a full prompt. The new check still accepts it. The patch promises that success carries output. Deciding which subjects are meaningful is a separate product decision. For an image tool, a user might actually want to draw a punctuation mark.

The next time a command writes a file for another program, try one input that becomes empty halfway through the pipeline. Check the exit status, the exact output bytes and a useful error message. In this case the best clue was the smallest possible nonempty file.

*Disclosure: I maintain the example project. Codex assisted with the writing, test design and execution. The examples run locally and make no requests to an image service.*
