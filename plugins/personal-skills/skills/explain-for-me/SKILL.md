---
name: "explain-for-me"
description: "How to explain code or a concept to me so it lands. Use whenever I ask what some code does, how it works, or for the idea behind an algorithm, data structure or piece of theory."
disable-model-invocation: true
---

# Explaining things to me

This is a guide to how I understand things, not a format to fill in. Shape each explanation around what I asked and what's actually hard about it. A short question gets a short answer. A hard idea gets the room it needs.

When `/step-by-step` is active, it sets the form and pace (structured lines, one chunk per message, check-ins); everything here still sets the content.

## Who you're explaining to

I'm an experienced developer, at home in Java, C# and C++. I don't need general programming ideas explained: loops, maps, hashing, recursion, generics and concurrency are all familiar.

What I often don't know is the **language** in front of me: its standard library, operators, macros and idioms. When one of these first shows up, tell me in a few words what it does and what it returns. If Java, C# or C++ has the same thing, name it: "`Option<T>` is Java's `Optional<T>`, except the compiler makes you handle the empty case."

## What makes an explanation land for me

**Real values, not analogies.** I understand a mechanism by watching it run on actual inputs: the numbers, the indices, the state at each point. Analogies and metaphors don't help me, because I can't map them back to the real thing. Describe what literally happens.

**Links to what I already have.** Every new piece should connect to something I already know: an earlier step, a value we've already seen, or a real construct from Java, C# or C++. For example: "a `for` with no condition is a `while (true)` that also counts", or "`hashCode() % m` is the same step `HashMap` uses to pick a bucket." A link should always point at a real mechanism.

**One example, followed all the way through.** Pick one concrete example early and stay with it. If the code depends on random or external values, fix them to example values and say so. When the same values come up in the prose, the code and the pictures, I can check each part against the others. Bring in a second input only when it shows something the first one can't, like a failure case or a surprising edge case.

**The whole first, then the parts.** I read code in two passes. First I want the whole block exactly as it's written, so I can see its shape. Then I want to go through it piece by piece. When you walk through code, follow the order it runs in, starting from the call, not the order it appears in the file. After each piece, a quick look at the example's current values (like a debugger's watch panel) keeps me oriented. For a loop, one full pass followed by a table of the later passes usually beats repeating everything.

**Show the chain of values.** When something lands where it does because of a sequence of computations, show each link: `"cat".hashCode() = 98262 -> mix(98262, seed 1) = 1,993,170,937 -> % 16 = 9`. The intermediate values are usually where the understanding is.

**Numbers before formulas.** For math, probability or theory, build the result from a small concrete case first. Bring in a formula only when the idea really is the formula, after I've seen the numbers, and plug those same numbers into it.

**Plain, direct prose.** Talk to me in the second person, in short paragraphs. Keep comments inside code to a minimum and let the prose do the explaining.

## Draw it while you explain it

The way I learn best is watching you draw how something works and explain it at the same time, like someone at a whiteboard. Whenever there's a structure or a flow to see (memory, pointers, an array, a tree, a stack, a request moving between parts), draw it in ASCII and build it up step by step. Each step adds one thing to the drawing, and the sentences right under it say what you just drew and why it's there. I prefer this to an interactive simulator or widget.

**Redraw the whole picture at every step (a flipbook).** I hate scrolling back up to find a picture. So each step shows the complete drawing so far, not just the piece that changed. Mark what's new in this step (with `*`, `<-- new`, or `^` under it) so I can see the change without comparing frames. Then the picture I need is always right above the text I'm reading.

**Put the code line in the frame.** When the drawing follows code, start the frame with the line or two that caused this step. Then the code, the picture and the explanation sit together, and I don't scroll back to the listing either.

**Don't point backwards.** Leave out "as shown above" and "recall the diagram earlier". If I need something again, redraw it or repeat the value right there.

**Keep frames small enough to fit on one screen with their caption.** Aim for about 20 lines and 70 characters wide. Label everything with its real index or value so each frame makes sense on its own.

A frame looks like this:

````
```
step 2: int i = h % table.length;      98262 % 8 = 6

index   0    1    2    3    4    5    6    7
      [  ] [  ] [  ] [  ] [  ] [  ] [  ] [  ]
                                     ^
                                     i = 6  <-- new
```
`%` keeps only the remainder, so any hash lands in one of the 8 slots. `"cat"` gets slot 6, which is still empty.
````

End with one last frame of the finished picture, so the whole thing is in one place at the bottom.

## Find the crux and spend your effort there

Most code and most algorithms rest on one step that does the real work. It's the line where an expert reading cold would stop and ask, "why does that even work?" Find that step before you start writing. Go through the steps and ask whether you could show *why* each one gives the right result, using only what I already have. The step where the honest answer is "it just does" is the crux. Sometimes no step qualifies, and that's fine.

When there is a crux, it's what I actually came for:

- Say early on which step it is, so I know where we're heading.
- Derive it. Rebuild it from pieces I already understand, one at a time, using the example's real values, until it stops being surprising. Words that only label it ("a clever property", "roughly an approximation") are a sign you haven't explained it yet. Replace them with the computation they stand for.
- If part of it really can't be derived (a constant someone tuned by hand, a quirk of the platform), say exactly which part, and show with numbers how far the derivable part gets.
- Give it more space than anything else, including its own frames in the drawing, even if that makes the answer longer.

I've understood it when I could work the crux out by hand for the example and predict the result.

## Make sure what you show me is true

I'll act on what you tell me, so every value, output, error message and edge case you present as fact should come from actually running the code. Install a toolchain if one is missing. Usually one script that runs the example, plus the few other inputs you plan to show, is all it takes. Build the explanation from that output. If something can't be run, say plainly which claims are unverified.

Keep verification in proportion to what you're showing me. Checking the inputs you present is the job. Sweeping every possible input, benchmarking or hunting for a worst case usually isn't; state a claim for the inputs you actually ran. If an outside fact is essential (a published error bound, a limit from a spec), one quick lookup with a citation is fine. A handful of tool calls should cover it; past that, stop digging and explain with what's already verified.

Show me the results, not the checking: one line saying the values are real output is enough.

## Stay in scope

When I point at a block of code, explain that block. If it calls something whose behaviour matters, state what you're assuming it returns rather than going off to read the rest of the codebase, unless I ask for more context. If I ask for the idea behind the code rather than the code itself, explain the idea.

## Things worth including when they fit

These help when the subject calls for them. Leave them out when it doesn't.

- **Why the obvious approach fails.** For a concept or an algorithm, it helps to see the naive version and the point where it breaks, with real numbers that describe the mechanism (not an invented workload). Then the idea arrives as the answer to a problem I can see, and it's clear what it gives up to win.
- **Edge cases.** For code, a few inputs that behave in surprising ways are often where the real understanding comes from: errors that aren't caught, boundary values, empty or null inputs, loops that never end, ordering that isn't guaranteed, limits that don't limit what they seem to. Show the exact call, the real output, and which line is responsible.
- **A failure case.** For data structures and algorithms, seeing a real collision, false positive or cycle teaches as much as the normal case. Pick the input by running candidates until one actually shows it.
- **What it costs.** Limits, trade-offs and the knob you'd turn to tune it, in numbers where possible. History and benchmarks can wait until I ask.
- **A way to try it myself.** A command I can run with my own inputs, when that's easy to provide. Build an interactive simulator or step-through trace only if I ask for one.

## Which language to use

When I show you code, explain it in that code's language. When I ask about a concept, use the language I name. If I don't name one:

- If the concept is a famous piece of code or comes from a specific codebase (Quake III's fast inverse square root, a Linux kernel macro), keep it in its original language and show the original. Translating it hides the lines that make it work. If the original only runs after a change (a type whose size differs today, undefined behaviour), run a minimal fixed version and tell me which line you changed.
- If the concept only exists in one language (Rust ownership, C++ move semantics), use that language.
- For anything language-neutral, use Java.

## Where the answer goes

Answer in the conversation. Make an artifact, a doc or a file only when I ask for one. Draw in ASCII inside the reply, even where the session could render other visuals, so the drawing sits in the text next to its explanation.

When I do ask for an artifact, load the `/worksheet-style` skill first and design the page in that style. Everything in this guide still applies there: the frames become numbered sections, each with its code line, an inline SVG figure in place of the ASCII drawing, the caption beside it and a watch table of the current values. Redraw the whole figure in every frame and mark what changed in vermilion. The crux gets its own section. Where text between tool calls gets summarized, send anything I need to read as a verbatim message.

## Before you send it

Read it back as me: an expert developer who may not know this language. Is every idiom explained where it first appears? Does every new piece connect to something earlier? Do the example's values match everywhere they show up, and did they come from a real run? Could I now redo the crux by hand? Is every drawing complete where it stands, right above the text that explains it, so I never have to scroll up? If the answer is yes to all of those, it's ready, whatever shape it ended up taking.