# Week 1 Reflection: Python Fundamentals Reasoning: Traces & Predicts

**Name:**
**Date:** Friday 12/4
**Breakout partner(s), first names:**

Most of this gets done in class. Finish it before you leave.

## 1. The goal in my own words

Yoodli scores **Traces & Predicts** as part of Python Fundamentals Reasoning. In one or two sentences, what does a 5 sound like?

> With clearly defined data types, catching unexpected errors and explaining the high-level overview of the program while giving low-level nuances as to how specific exceptions are handled.

## 2. My round as the candidate

| | |
|---|---|
| Exhibit (A, B or C) | |
| What I predicted, before running it | |
| What it actually printed | |
| The bug: which line, and why | |
| My fix | |
| The test I'd run to prove it | |
| Hints I needed | |

I predicted that A would be problematic because len(scores) is 1-based indexing and iterating through that will render us a scores[i] call that exceeds the actual items within our scores list. Meaning that we will fall into an IndexError at the last item, the way to fix this is to simply do `len(scores) - 1`.

I didn't catch the IndexError on my first pass until my interviewer asked me what I would change about the code

## 3. Feedback I received

Write down the glow and grow you got from your observer (or your interviewer, in a pair). They used the [feedback checklist](feedback-checklist.md#observer-checklist).

- **Glow** (You were strongest when…): using precise language and techincal reasoning, being thorough
- **Grow** (Next time, try…): taking a moment to pause and look first for errors

## 4. Feedback I gave

Use the [feedback checklist](feedback-checklist.md#giving-feedback) to name the behavior, not the person.

One glow or grow I gave a classmate, and which move it was about (Read, Predict, Trace, Find & fix or Test):

> Glow: Had a strong high level overview of how all the functions interacted with each other
> Grow: Missed the self.number error and the fixed PIN code for multiple locker objects

## 5. The move I skip

Check the move you skip most, then write one thing you'll do about it.

- [ ] Read
- [ ] Predict
- [x] Trace
- [ ] Find & fix
- [ ] Test

> I will adopt a 'how can this code break?' mindset and look for errors-first. 

## 6. Self-check

How would Yoodli score your **Traces & Predicts** right now?

| Score | What Yoodli hears |
|---|---|
| 1 | Explains only after being told the result, or guesses |
| 3 | Predicts the normal path but misses a crash or an edge case |
| 5 | Predicts the exact output, including crashes and error types, traces line by line and explains why |

**My score (1–5):** idk
**Why:** I predicted the exact output and made clear the fact that > 70 would not include ints like `70` or `65`. But I did miss the IndexError on my first pass and I could've done better.
