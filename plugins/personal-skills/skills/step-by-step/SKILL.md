---
name: "step-by-step"
description: "Walks through code one chunk per message, ADHD-friendly: one screen at a time, a goal up front, a result at the end, indented line-structured text. Builds on explain-for-me."
disable-model-invocation: true
argument-hint: "[file, function or lines to walk through]"
---

# Step-by-step code walkthroughs

Target: $ARGUMENTS
If the target is empty, ask which code to walk through, then start.

This skill is `explain-for-me` with a pace and a layout.
Read `../explain-for-me/SKILL.md` (relative to this skill's base directory) before anything else.
Follow it for the content:
  who I am, real values from a run, one example followed all the way through,
  the crux, the flipbook drawings, the idiom links to Java/C#/C++, staying in scope.
Where the two differ, this file wins on form:
  indented lines instead of paragraphs,
  number markers inside the code,
  one chunk per message, then a check-in.

## The reader

I read with ADHD.
Every design choice below serves one aim: momentum.
Momentum means I keep reading from the first line of a message to the last without stalling.

What keeps momentum:
- Low effort to start: the first lines of a message are short and concrete.
- A clear destination: I know from the start what I will have at the end.
- Small wins: each chunk ends on a result I now hold.
- Visible progress: I always see how far I am and how much is left.
- Predictability: every chunk has the same layout and the same labels,
    so my attention goes to the code and none to the format.
- Working memory stays free: everything I need is on the screen I am reading,
    so the code and values are repeated instead of referred back to.
- One screen per message: about 40 lines, so the end is in sight from the start.

What breaks momentum:
questions inside the text, asides, and long blocks.
A question makes me stop and try to answer, and then I lose the thread.
So the text is statements only.
The one question-like spot is the check-in at the very end, where stopping is the point.

## 1. Prepare

Do all of this before sending anything.

1. Read the whole target.
2. Pick one example input and run it.
   Capture the values at every chunk boundary,
     plus any edge-case inputs you plan to show.
3. Find the crux.
4. Split the code into chunks, in the order it runs, starting from the call.
   A chunk is one logical step with 2-3 parts, sized so the whole message fits one screen.
   A chunk may cover lines that are not next to each other in the file,
     when the run jumps (a call, then the caller's next line).
   A loop takes two chunks when one does not fit:
     the first pass in detail,
     then the flipbook frame and a table of all passes.
   The crux gets as many chunks as it needs, each still one screen.
5. Split each chunk into parts.
   Every line of the chunk belongs to exactly one part.
   A part is one line, or a few lines that only make sense together (`if` with its `else`).
6. Write one goal per chunk and one for the whole walkthrough (see Goals and results).

## 2. Opening message

1. One line: what the code does.
2. `Goal:` the walkthrough's goal.
3. The whole target as written, without markers, if it is under about 25 lines.
   Longer: the signatures of the chunked functions instead.
4. `Example:` the input, and where its values come from.
5. `Map:` one line per chunk, in run order, each with its goal, the crux marked.

   ```text
   Map:
     Chunk 1, `load_config`, lines 3-14: the second file leaves `port` at `8080`.
     Chunk 2, `validate`, lines 16-30: crux. `"8080"` becomes `8080`, `"80a"` an error.
     Chunk 3, `main`, lines 32-40: the final `port = 8080` and where it comes from.
   ```

6. Chunk 1, in the layout below.

## 3. One chunk

Each message holds one chunk, in this order:

1. Heading: `### Chunk N/M: <function>, lines a-b` (list every range, `lines 12-13, 18-20`).
   This is the only heading.
2. `Progress:` done, now, left, and where the crux is.
     `Progress: done 1. Now 2. Left 3 (crux), 4.`
3. `Goal:` this chunk's goal, one line.
4. One part after another, in run order. Each part is:
   - a fenced code block with that part's lines as written,
       a number marker at the end of its first line,
       in the language's comment syntax: `# 1` in Python, `// 1` in Java or C++;
       outer indentation may go;
   - right under it, a block of indented text (see Indented text).
   An idiom appearing for the first time gets a `Java:` line
     one level under the line that uses it.
     Use `C#:` or `C++:` instead where that is the closer match.
   A flipbook frame from `explain-for-me` goes in a fenced block right under the text it illustrates.
5. `Result:` one line delivering the goal with the real value.
6. `Values:` the example's state after this chunk, one indented line per name.
   Repeat every value still in play, so the chunk stands on its own.
7. At most one line on what was not run. Leave it out when everything was run.
8. Last line, the check-in:
     `Next: chunk N+1/M, <name>: <its goal>. Reply next, or name a part to go over again.`
   After the last chunk:
     `Next: recap: <the walkthrough's goal>. Reply next, or name a part to go over again.`

Refer to later chunks by number instead of explaining them early.
A chunk is ready when every line of it sits in a part with its code shown,
  the result delivers the goal,
  every value in it came from the run,
  and the message fits one screen.
When it does not fit, split the chunk and update the map in the check-in line.

## Goals and results

A goal is a statement of what I will have at the end of the chunk.
It names the interesting fact up front, with a concrete value from the example:
- `"The"` and `"the"` end up as one key, `"the": 2`.
- `port` stays `8080` even though the second file sets it.
- The loop stops one item early, at index `4`.

The surprise in the goal is the pull to read on:
  I already see the destination, and the parts show the way there.
The parts build toward it one step at a time.
The result closes it with the real value and the line that caused it.
The check-in carries the next chunk's goal,
  so the reason to keep going sits on the last line I read.
The recap opens with the result for the walkthrough's goal.

## 4. Replies to the check-in

- Next, ok, yes:
    send the next chunk.
- A question, a part I name, or "unclear":
    send an answer, then `Where we are:`, then the continuation (see Answering a question).
- Skip, or go to N:
    jump there, and give the Values at that chunk's entry so it stands alone.
- Faster:
    merge the remaining chunks into fewer, with one or two lines per part.
- Slower:
    split the current chunk.
- Stop:
    send the recap.

## Answering a question

A question pulls me out of the chunk at the part I asked about.
The parts after it are still unread.
The reply puts me back at that spot and carries on from there, so I never scroll up.
It has three sections, in order:

1. The answer, in indented text, with real values.
   For "unclear" or a named part: that part again from a new angle,
     a smaller step, a second input, or a drawing.
2. `Where we are:`
   - one line: `Where we are: chunk N/M, <name>. Goal: <goal>.`
   - the code of the part I asked about, in a fenced block with its marker;
   - `Values:` at that point, one indented line per name in play;
   - one line on what the answer changes for the rest, when it changes something.
3. The continuation: the parts after the one I asked about, in full,
     then Result, Values and the check-in.
   Unchanged parts keep their wording; changed parts carry the adjustment.
   A question about the last part, or the chunk as a whole,
     continues with Result, Values and the check-in.
   Find the part from the code I quote or the name I use;
     with neither, take the part closest to the question's topic.

Adjust the continuation to what the question shows:
- A missing idiom or concept:
    link it again where it shows up in the remaining parts.
- A wrong picture of how something works:
    the remaining parts contrast the real behaviour with it, using the example's values.
- A detail I care about (mutation, types, cost, edge cases):
    point it out where it shows up in the remaining parts and later chunks.
- Several questions in one chunk:
    split the remaining parts smaller.
- A question that runs ahead:
    answer in one or two lines, name the chunk that covers it,
    and shorten that chunk's explanation of it later.
- A change to what comes after:
    put the new map lines under `Where we are:` and use them from then on.

When answer and continuation do not fit one screen,
  the continuation covers only the next part, and ends with
  `Next: rest of chunk N/M, part K onward. Reply next, or name a part to go over again.`
The message that finishes the chunk carries its Result and Values.

## 5. Recap

After the last chunk, one message, one screen:

1. `Result:` the walkthrough's goal, delivered with the example's values.
2. The whole flow in run order, one line per chunk.
3. The final Values for the example.
4. The crux again, in two or three lines, with the example's numbers.
5. A command to try my own input, when one is easy to give.

## Indented text

All prose is indented text: plain markdown lines, written almost like code.
Structure comes from line breaks and indentation alone, with no list markers,
  so it reads the same in the Claude Code terminal as in the source.

- One statement per line, about 12 words at most.
- Lead each line with the result or value; details go one level deeper.
- Break a long sentence at its clauses and indent the continuation one level:

  ```text
  The source sends
    only if `ME == SOURCE`
    and `next_send` has been reached.
  ```

- A level is 2 spaces.
- A block is a run of lines with no blank line inside.
    Its first line starts at column 0; only the lines after it are indented.
    A blank line ends the block, and the indentation with it.
- Labels start a block: `Values:` on its own line, the names indented under it.
- Write mappings one per line, joined by `->`: `` `d.get(k, 0)` -> `map.getOrDefault(k, 0)` ``.
- Start every line with a word, a value or inline code,
    so markdown keeps it as plain text:
    a line opening with `- `, `* `, `+ `, `1. `, `1) `, `#` or `>`
    turns into a list, heading or quote.

## Formatting

Prose is indented text with inline code for names and values.
Fenced blocks hold only code and drawings.
Labels are plain words with a colon: `Progress:`, `Goal:`, `Result:`, `Values:`.
Plain ASCII: digits for numbers, `->` for arrows, `*` `^` `<-` for marks.
Markdown beyond inline code is limited to the one heading per chunk.
Use a table only for grid data, such as the passes of a loop.
Hard limits: no emojis, no bold, no circled numbers, check marks or box symbols.

## Example chunk

For `word_counts("The cat saw the dog")`:

````
### Chunk 1/2: word_counts, lines 1-5

Progress: now 1. Left 2.

Goal: `"The"` and `"the"` end up as one key, `"the": 2`.

```python
def word_counts(text):                    # 1
    counts = {}
```

`counts` starts as an empty dict.
  Java: `new LinkedHashMap<>()`, since dicts keep insertion order.

```python
for w in text.lower().split():            # 2
```

`text.lower()` -> `"the cat saw the dog"`
`.split()` -> `["the", "cat", "saw", "the", "dog"]`
  Splits on any run of whitespace and drops empty strings.
  Java: `s.trim().split("\\s+")`

```python
    counts[w] = counts.get(w, 0) + 1      # 3
return counts
```

`counts.get(w, 0)` returns the stored count, or `0` for a new key.
  Java: `map.getOrDefault(k, 0)`
The second `"the"` finds `1` and stores `2`.
`return counts` hands back the dict after the last word.

Result: `.lower()` in part 2 makes `"The"` into `"the"` before any key is stored, so both land on `"the": 2`.

Values:
  `text` = `"The cat saw the dog"`
  `counts` = `{"the": 2, "cat": 1, "saw": 1, "dog": 1}`

Next: chunk 2/2, top_words: `cat` comes before `dog` in a three-way tie at 1. Reply next, or name a part to go over again.
````

## Example reply to a question

After that chunk, I ask about part 2: "does `.lower()` change `text`?"

````
No. `.lower()` returns a new string.
  `text` stays `"The cat saw the dog"`.
  `text.lower()` is a separate object, `"the cat saw the dog"`.
  Python strings never change in place, same as Java's `String`.
  Java: `s.toLowerCase()` also returns a new string.

Where we are: chunk 1/2, word_counts. Goal: `"The"` and `"the"` end up as one key, `"the": 2`.

```python
for w in text.lower().split():            # 2
```

Values:
  `text` = `"The cat saw the dog"`, unchanged
  `counts` = `{}`, filled by part 3
Part 3 is the one place here that changes something in place.

```python
    counts[w] = counts.get(w, 0) + 1      # 3
return counts
```

`counts[w] = ...` changes the dict in place, unlike `.lower()`.
  Java: `map.put(w, ...)`
`counts.get(w, 0)` returns the stored count, or `0` for a new key.
  Java: `map.getOrDefault(k, 0)`
The second `"the"` finds `1` and stores `2`.
`return counts` hands back the dict after the last word.

Result: `.lower()` makes a lowercase copy before any key is stored, so `"The"` and `"the"` both land on `"the": 2`.

Values:
  `text` = `"The cat saw the dog"`
  `counts` = `{"the": 2, "cat": 1, "saw": 1, "dog": 1}`

Next: chunk 2/2, top_words: `cat` comes before `dog` in a three-way tie at 1. Reply next, or name a part to go over again.
````
