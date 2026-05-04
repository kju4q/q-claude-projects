# Customize: make these your own

The files in `builder/`, `creator/`, and `strategist/` are tuned for one specific builder's stack, voice, and goals. They're meant to be customized.

This guide walks through what to swap so they fit you.

## Builder

### `builder/stack.md`

Replace with your actual stack. Be specific. List the real tools, frameworks, and services you use day to day, not the ones you wish you used.

If you don't know what to put: take a look at your most recently committed project. The stack is whatever's in the dependencies.

### `builder/conventions.md`

Replace with your real conventions. The point is to give Claude enough context that it stops asking "should I use X or Y?" because the answer is already documented.

Common things to encode:
- File and folder naming patterns
- Component organization (server vs client, where types live, etc.)
- Error handling style
- Test layout
- Performance defaults

If your team has a style guide, paste the relevant parts. If you're solo, write down the rules you actually follow.

### `builder/instructions.md`

Mostly fine as-is. The main thing to customize:
- The "Stack they work in" bullet list at the top should match your real stack
- The "Code style preferences" section should reflect your actual preferences

## Creator

### `creator/voice-examples.md`

This is the file that does the most work for you. Replace every example with your own.

What to put in:
- 5 to 10 lines you've written that worked (saved, shared, performed well)
- 3 to 5 openers that pulled viewers in
- 3 to 5 closers that earned the save or share
- A list of phrases you'd never use ("In today's fast-paced world..." is mine, yours might be different)

Don't paste examples from people you admire. Paste your own. The point is to give Claude your actual voice, not a generic "good content voice."

### `creator/instructions.md`

Replace:
- The platforms you actually post on (if you only do LinkedIn and Newsletter, drop the others)
- The banned phrases list. Add your own pet peeves. Remove ones that don't apply.
- The "What they do NOT want" section, customized for your relationship with feedback

## Strategist

### `strategist/instructions.md`

The main customization is the "Context to remember" section near the bottom. Replace the placeholder with your actual context:

- Active projects and where they stand
- Long-term goals that should inform every decision
- Active offers, products, services, and how they're performing
- Audience size, growth direction, where you're focused
- Recent wins and losses (what worked, what didn't)

The richer this section, the better the Strategist gets at calling out decisions that conflict with your real strategy.

You can also add:
- Lines from past decisions you wish you'd made differently
- Your typical rationalization patterns ("I always think more research will help when really I'm avoiding the decision")
- Specific patterns to call out for you ("If I bring up audience size as the reason to do something, push back")

## Iteration

Don't try to get it perfect on day one. Set up the projects with reasonable defaults, use them for a week, then refine based on where they fell short.

A rule of thumb: if you find yourself correcting Claude the same way three times, that correction belongs in the instructions.

## Sharing your version

If you build a setup you love, consider open-sourcing your version too. The pattern compounds when builders share what works. Tag the original repo and link your fork.
