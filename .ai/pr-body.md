## Summary

Port of Jean v1.1.1 [20432c7](https://github.com/coollabsio/jean/commit/20432c7) ("read numbered inline questions as questions, not options") into the notch text-question parser, so the notch shows a question card exactly when Jean shows buttons. Orbit: JN-15.

```diff
 cuedLists(lines)
   for each line
-    if line is "N. text"  → option of the current list
+    if line is "N. text" and not a numbered question → option of the current list
+
+isNumberedQuestion(line)
+  line is "N. text" and
+    (line has the reply cue
+     or next non-blank line is a cue (not an item) and the line after it is "1. …")
```

Message that broke before:

```text
1. OSS threshold: are we registered? Reply with a number:
1. Yes
2. No
2. Exchange rate: which rule?
Reply with a number:
1. Original rate
2. Rate on the correction day
3. Ask the adviser
3. Index gap: how do we check it? Reply with a number:
1. Run the test
2. Skip it
```

## Evidence

- **Before:** the notch read `3. Index gap: …` as an option of question 2. The third question lost its title.
  **After:** 3 questions with the correct titles and options, the same as Jean's test.
- New test `jeanReadsNumberedQuestionsAsQuestionsNotOptions` is a port of Jean's v1.1.1 test case.
- `inlineQuestionsFollowJeansParserRules`: the `sharedCue` case now expects `["A?"]`. `1. Reply with a number` has the cue, so it is a question, and `2. Z` alone is not a list. Jean v1.1.1 gives the same result.
- I could not run `swift test` locally in this session. CI runs the suite.

## Merge Danger

**Door:** two-way

Revert the commit to go back.

**Blast Radius:** experimental

Only the **Answer Questions in the Notch** experimental item (off by default) uses this parser. It changes only messages that number their question lines.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

## Release notes

- Questions asked as text: when a message numbers its questions ("1. …", "2. …"), the notch no longer reads a question line as an option of the list above it. This matches Jean v1.1.1. Applies to the experimental **Answer Questions in the Notch** item.
