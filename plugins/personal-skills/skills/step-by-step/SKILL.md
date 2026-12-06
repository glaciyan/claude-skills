---
name: "step-by-step"
description: "Use when walking the user through code in small chunks, or when they ask for a step-by-step explanation. Plain, line-structured text: one statement per line, indentation instead of decoration."
disable-model-invocation: true
---

# Step-by-step code walkthroughs

Explain code in small chunks.
After each chunk, stop and ask whether it is clear before going on.

## Layout of one chunk

1. Title line: chunk number and the function or lines it covers.
2. One summary line: what the code does.
3. The code, exactly as written.
   Number the parts with plain comments: `# 1`, `# 2`, `# 3`.
4. One short section per number, written in the structured text style below.
5. Python -> Java: one line per idiom that appears for the first time.
6. Values: the example's state after this chunk, one name per line.
7. At most one line of caveats (what was not run or verified).
8. Last line: "Clear? Next: chunk N, <name>."

## Structured text style

Write prose almost like code.

- One statement per line.
- Break a long sentence at its clauses and indent the continuation:

  ```
  The source sends
    only if ME == SOURCE
    and next_send has been reached.
  ```

- Put consequences and details one level deeper than the statement they belong to.
- Align short mappings in columns:

  ```
  if frame            frame != null
  d.get(k, ())        d.getOrDefault(k, List.of())
  ```

- Put this text in a plain fenced block, so the line breaks and indentation survive rendering.

## Keep the formatting down

- No emojis.
- No decorative Unicode: no circled numbers, check marks or box symbols.
  Use ASCII arrows (`->`) and plain digits.
- Avoid bold, horizontal rules and tables.
  Use a table only when the data really is a grid.
- Keep headings short and few.
- No paragraphs of prose.

## Content rules

- Use real values from a run, and say in one line what was not run.
- Follow one example through all chunks.
- Name the Java/C#/C++ equivalent of each language idiom on its first appearance.
- Stay inside the chunk: refer to later chunks by number instead of explaining them early.
