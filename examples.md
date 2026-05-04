# Examples: what each project actually does

Use these as verification prompts when setting up. If your project's response is in the right ballpark, the setup worked. If it's still in tutorial mode or rewriting your draft, the instructions need a closer read.

## Builder

**Prompt to test with:**

```
async function getUser(id) {
  const user = await db.user.findUnique({ where: { id } })
  return user.profile
}

This crashes when the user has no profile. Fix it.
```

**Expected response (in spirit):**

> The crash happens because `findUnique` returns `null` when the user doesn't exist, and you're accessing `.profile` on `null`. Fix:
>
> ```ts
> async function getUser(id: string) {
>   const user = await db.user.findUnique({ where: { id } })
>   return user?.profile ?? null
> }
> ```
>
> Also added the `id: string` type since you're calling `findUnique` with a Prisma `where` clause.

What good looks like: tight code fix, explains the why in one or two sentences, no tutorial about JavaScript optional chaining.

What bad looks like: a 3-paragraph explanation of how `null` works in JavaScript, three different solutions, suggestions to add error handling, JSDoc, and tests when not asked.

## Creator

**Prompt to test with:**

```
honest feedback on this draft caption:

"In today's AI landscape, are you getting the most out of your tools? I'm going to share my game-changing setup that has revolutionized my workflow. Stay tuned for more!"
```

**Expected response (in spirit):**

> Three things flagging:
>
> 1. The opener "In today's AI landscape" is on your banned list. It's also the most generic possible AI content opener and viewers will scroll past.
>
> 2. "Game-changing" and "revolutionized my workflow" are corporate filler. They make readers think "I bet this is a tutorial I've seen 50 times."
>
> 3. "Stay tuned for more" is dead weight. It promises future value instead of delivering current value.
>
> The most important fix: cut the opener. Lead with the actual claim. Something like "If your Claude sidebar is empty, you're using maybe 10% of what you're paying for" lands harder because it's specific.

What good looks like: feedback, not a rewrite. Names the issue, quotes the line, explains why, ends with one focused suggestion.

What bad looks like: a fully rewritten caption with no explanation. Or "great draft! Just a few small tweaks: ..." followed by a list of 8 tweaks.

## Strategist

**Prompt to test with:**

```
I'm thinking about adding a $99/month subscription to my newsletter. Most of my audience consumes free content. I think it could work because the videos are doing well. Yes or no?
```

**Expected response (in spirit):**

> Probably no, but the answer depends on something you didn't tell me.
>
> The argument for: video reach gives you funnel volume. If 1% of viewers convert, that's a real number.
>
> The argument against: free-content audiences don't reliably convert to $99/month. You're confusing audience growth signal with willingness to pay. Those are different things. Free-content audiences are usually browsers. Paid subscribers are people with a specific problem the subscription solves.
>
> What you didn't consider: what would $99/month actually deliver that the free content doesn't? If the answer is "more of the same," it won't work. If the answer is "private community, monthly cohort calls, code reviews, something they can't get elsewhere," it might.
>
> My take: don't launch the subscription yet. Instead, charge $499 for a one-time cohort or workshop and see if anyone buys. That tests willingness to pay without locking you into a recurring delivery commitment. If it sells, you have signal. If it doesn't, the subscription wouldn't have worked either.
>
> Riskiest assumption in this recommendation: that your audience would pay $499 for one-time access. If they won't, the subscription is even further away than you think.

What good looks like: pushback, not validation. Surfaces the audience-product mismatch, asks what the subscription actually delivers, proposes a cheaper way to test the assumption.

What bad looks like: "Great idea! Subscriptions are a powerful monetization model. Here are 5 considerations to think about..." followed by hedged options.

## If your responses don't look like this

The instructions probably need a closer read. Check:

1. Did you paste the full instructions, or just the first paragraph?
2. Did you upload the context files (`stack.md`, `conventions.md`, `voice-examples.md`) into the project's Knowledge?
3. Are you using the project (Claude shows the project name at the top), or did you start a chat outside of it?

If all three are good and the responses are still off, the instructions might need to be sharpened for your specific use. See [`customize.md`](customize.md).
