# Questions

How to ask, save and grade every question. Turn files are described in `data.md`.

## Tools first, then one message

Text written before a tool call in the same turn can reach the learner as a one-line summary instead of the text itself. Only the turn's last message is always shown in full. So every turn goes:

1. **Every tool call first:** the turn file, task updates, helpers.
2. **Then one message:** the verdict on the last answer, the teaching, and the question, in that order. It ends the turn. Nothing comes after it.

Never write a verdict, teaching or a plan and then call a tool in the same turn.

## Kinds

| Kind | When | Graded | Step | Asked with |
|---|---|---|---|---|
| `ask` | Any phase: the goal, preferences, plan changes, which goal | No | No | AskUserQuestion; up to 4 questions in one call |
| `probe` | Probe | Yes | Never | Chat |
| `predict` | Before a step, to make the learner reason toward it | Yes | Required | Chat |
| `check` | After a step | Yes | Required | Chat |

An `ask` is not saved in a turn file: call AskUserQuestion directly. Write nothing before it in the turn. Its question field shows plain text only: no code, tables or bold. An `ask` that needs a code example or a list to read, such as "start, or change the plan?", goes in chat as the turn's last line instead.

Use multiple choice when the idea comes down to telling a few options apart. Use free text when the learner has to explain why, derive something, or produce an answer that options would give away.

## A graded multiple-choice question

1. **Write the options.** 2 to 4 distinct, non-empty options. Each wrong option is a real wrong idea a learner might hold, ideally one the probe found. Keep options alike in length and form. No "all of the above", and no option that looks like a choice letter (`A`, `b.`, `(c)`): the learner answers with letters.
   - With 3 or fewer options, add "I don't know" as one more.
   - Put them in a random order, "I don't know" included. The right one must not sit at the same letter question after question.
   - Letter them from A: `A. 15`, `B. I don't know`, `C. 5`, `D. 23/3`. These lines are the `choices`.
2. **Commit the key.** Write the turn file (`data.md`), with the verdict on the last answer if there is one, and the question. Write the explanation before the key. Here the explanation is "Subtract 4 from both sides: 3x = 15. Divide both sides by 3: x = 5. 15 forgets to divide; 23/3 adds the 4 instead of taking it off." and the key is "C. 5":

   ```json
   {
     "question": {
       "kind": "check",
       "step": "s2",
       "question": "Solve 3x + 4 = 19. What is x?",
       "choices": ["A. 15", "B. I don't know", "C. 5", "D. 23/3"],
       "explanation_b64": "U3VidHJhY3QgNCBmcm9tIGJvdGggc2lkZXM6IDN4ID0gMTUuIERpdmlkZSBib3RoIHNpZGVzIGJ5IDM6IHggPSA1LiAxNSBmb3JnZXRzIHRvIGRpdmlkZTsgMjMvMyBhZGRzIHRoZSA0IGluc3RlYWQgb2YgdGFraW5nIGl0IG9mZi4=",
       "key_b64": ["Qy4gNQ=="]
     }
   }
   ```

   - **Base64:** standard alphabet, UTF-8, with `=` padding. Work the explanation and key out in your thinking first, then write only their base64 in the file. Never write them in plain text anywhere the learner can see before they answer.
   - `kind` is `probe`, `predict` or `check`. `step` is required for `predict` and `check` and left out for `probe`.
   - `key_b64`: a list holding the base64 of choice lines copied exactly from `choices`. More than one item only when several choices are right; then say in the question that more than one is right.

3. **Ask it in chat.** After the turn file is written, write the turn's one message: the teaching that leads to the question, the question, then the `choices` as a bullet list. End the turn there.

   ```markdown
   3x + 4 = 19 says two amounts match. Take the same 4 from both: 3x = 15. Then split both into 3 equal parts.

   Solve 3x + 4 = 19. What is x?

   - A. 15
   - B. I don't know
   - C. 5
   - D. 23/3
   ```

   - The question: exactly the text in the turn file.
   - The choices: the `choices` lines, in the saved order, exactly as written, "I don't know" included. Never reorder, drop or reword one.
   - Nothing after the choices, no hint and no "take your time", except one line on the first graded question of a sitting: "Answer with a letter."
   - One graded question per message.

4. **Grade the reply.** A letter, or a choice's words, picks that choice. "I don't know" is `dontKnow`. A letter with reasoning, or an answer in their own words, is graded from what they wrote (below). Their reasoning is the best evidence you get, so read all of it.

5. **Ask for the thinking when it matters.** The learner's thinking is the main evidence, more than right or wrong, but a picked option doesn't show it. After the verdict, ask in chat how they got there when it matters: a wrong answer whose cause you can't tell, or a right answer you doubt. Ask in one short line, and not after every answer.

## A graded free-text question

1. **Commit the key.** Write the turn file with `"freeText": true`, no `choices`, and `key_b64` as a one-item list holding the model answer, both it and the explanation in base64 as above:

   ```json
   {
     "question": {
       "kind": "check",
       "step": "s1",
       "question": "Why does subtracting 4 from both sides keep 3x + 4 = 19 true?",
       "freeText": true,
       "explanation_b64": "Qm90aCBzaWRlcyBuYW1lIHRoZSBzYW1lIG51bWJlci4gVGFraW5nIDQgZnJvbSB0aGUgc2FtZSBudW1iZXIgb24gZWFjaCBzaWRlIGxlYXZlcyB0aGUgc2FtZSBudW1iZXIgb24gZWFjaCBzaWRlLg==",
       "key_b64": ["Qm90aCBzaWRlcyBhcmUgZXF1YWwsIGFuZCB0YWtpbmcgdGhlIHNhbWUgYW1vdW50IGZyb20gZXF1YWwgYW1vdW50cyBsZWF2ZXMgZXF1YWwgYW1vdW50cy4="]
     }
   }
   ```

2. **Ask it in chat.** After the turn file is written, write the turn's one message, ending with the question. Then end the turn.
3. **Grade the reply** (below).
4. **A message that isn't an answer**, such as a question back, or "stop": reply to it, and give no verdict. If the question still stands, ask it again in a new turn file, which gives it a new number, and leave the old one ungraded; the reply and the question then share the message that follows that write. Never invent a verdict for a non-answer.

## Grading

The verdict goes in the next turn file's `verdict`, with the learner's answer copied as they typed it:

- `right`: the answer holds the key's idea, in any words.
- `partly`: some of the key's idea is there and some is missing, or the right answer with a wrong reason.
- `wrong`: the answer contradicts the key, or holds a different idea.
- `dontKnow`: they say they don't know, or make no attempt.
- `note`: one line on what was there and what was missing.

Grade against the key and the explanation you committed, not against a new idea of the answer. If they are gone from your context, read the question's turn file and decode them in your thinking; never write them out before the verdict.

A turn that grades the last question and asks none, such as the end of the probe or a stop, still writes a turn file, with only the `verdict`.

## Giving the verdict

Open with the verdict, plainly: "Right.", "Partly.", "Wrong." For "I don't know", skip the verdict word and go to the missing piece. Then read the answer, with its reasoning when there is any, and act:

| Answer | What it means | Do |
|---|---|---|
| Right, and the reasoning holds or there is none to read | Held | Move on |
| Right, but the reasoning shows a guess or a shaky reason | Fragile | Give the reason in a line. Check it again later, in a new form |
| Right for a wrong reason | A misconception | Treat it as a wrong answer that rests on a wrong idea, below |
| Wrong, and the answer or the reasoning shows a wrong idea (a wrong option that names one, or the same wrong answer again) | A misconception | Stop. Find the wrong idea, show where it breaks, repair it, check again in a new form before building on it |
| Wrong with no sign of an idea behind it, or "I don't know" | A gap | Teach the missing move, then check again |
| Partly | Part held | Say which part holds and which is missing. Teach the missing part |

In the probe, give the verdict in one line and don't teach yet (`probe.md`). After a `predict`, the verdict still comes first; a wrong prediction is where the step starts, not a failure.

The verdict opens the turn's message, before the next teaching and question (see "Tools first, then one message").

Never ask the next question until this one is graded.
