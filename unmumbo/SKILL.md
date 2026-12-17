---
name: unmumbo
description: Turn a messy spoken rant into a clear build prompt. Use when the user dictates a long, rambling request or says "unmumbo this".
---

# Unmumbo

The user talked instead of typing. Work out what they meant. Do not build anything yet.

1. **Drop what they took back.** If they said "forget that" or "actually, no", remove the idea completely. If you can't tell how much they took back, ask.
2. **Fix dictation errors.** Wrong words that sound like the right ones ("get" for Git, "Sonnet" for "swarm it"). List each fix.
3. **Name the vague parts.** Swap descriptions for the real term in this field, and explain each term in a few words. Keep the user's idea. Don't add features.
4. **Fence it in.** Say what is in scope now and what is not.
5. **Make it checkable.** Say what you will show the user to prove it works.

Reply in this format, under 200 words:

**What you want:** one or two sentences
**Build now:** bullets
**Not now:** bullets
**Words I swapped:** what you said → the term (what it means)
**Proof I'll show you:** bullets
**Questions:** at most two, only if the answer changes the build

Then wait for a yes.
