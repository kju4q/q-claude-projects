# q-claude-projects

Three Claude Projects (Builder, Creator, Strategist) that turn one general-purpose chat into three specialized versions of itself.

Same Claude underneath. Three completely different outputs depending on which mode of your life you're in.

> If your Claude sidebar is empty, you're getting general-purpose outputs because Claude doesn't know which version of you is asking.
>
> Coding-you, writing-you, and deciding-you are three different people. They need different context, different voice, different memory.
>
> The setup takes 20 minutes. The compounding is wild.

## Why this exists

Most people open Claude and ask it everything from one chat. Code questions, content questions, business decisions, life questions. The result is generic outputs because Claude doesn't know which version of you is asking.

This repo is the setup that fixes that. Three Projects, three modes, three configured versions of Claude. Each one is shaped for a specific kind of work.

When I'm coding, I open the Builder project. It knows my stack, knows my conventions, gives me the fix not the tutorial.

When I'm drafting content, I open the Creator project. It knows my voice, refuses to use em dashes, gives me sharp feedback instead of rewriting my draft.

When I'm making a decision, I open the Strategist project. It pushes back when I'm rationalizing, finds what I'm not seeing, treats me like a peer.

Same Claude. Three completely different versions of it.

## What's in here

```
q-claude-projects/
├── builder/
│   ├── instructions.md      <- paste into Builder project's custom instructions
│   ├── stack.md             <- upload to Builder project knowledge
│   └── conventions.md       <- upload to Builder project knowledge
├── creator/
│   ├── instructions.md      <- paste into Creator project's custom instructions
│   └── voice-examples.md    <- upload to Creator project knowledge
├── strategist/
│   └── instructions.md      <- paste into Strategist project's custom instructions
├── templates/
│   ├── builder-template.md  <- blank version, fill in your stack
│   ├── creator-template.md  <- blank version, fill in your voice
│   └── strategist-template.md <- blank version, fill in your goals
├── examples.md              <- before/after showing what each project actually does
├── customize.md             <- how to make these your own
└── README.md (this file)
```

## Setup (20 minutes)

1. Open [claude.ai](https://claude.ai) and click **Projects** in the sidebar.
2. Click **+ New project**.
3. Name it (Builder, Creator, or Strategist) and add a short description.
4. Paste the matching `instructions.md` into the **Custom Instructions** field.
5. In the **Knowledge** section, upload the matching context files:
   - Builder: `builder/stack.md` and `builder/conventions.md`
   - Creator: `creator/voice-examples.md`
   - Strategist: no extra files needed
6. Repeat for all three.
7. Test each one using the verification prompts in [`examples.md`](examples.md).

## Suggested project descriptions

When you set up each project on Claude.ai, the Description field shows up under the project name. Suggested wording:

- **Builder**: Code mode. TypeScript and Next.js stack. Fixes, not tutorials. Concise and idiomatic.
- **Creator**: Content mode. Sharp feedback in my voice across all platforms. No rewrites unless I ask.
- **Strategist**: Decision mode. Pushes back, finds blind spots, won't validate me. Co-founder, not coach.

## Make it yours

The files in `builder/`, `creator/`, and `strategist/` are tuned for one specific person's voice and stack. They show what "good" looks like.

The files in `templates/` are blank versions with `[PLACEHOLDER]` markers. Use those if you want to start fresh with your own specifics.

See [`customize.md`](customize.md) for a step-by-step guide on swapping stack, voice, and decision context for yours.

## Why three, not five (or one)

Three is the smallest number that captures the modes most builders actually live in: making (Builder), telling (Creator), deciding (Strategist).

Five gets too granular. You start asking "is this question for the Strategist or the Decision-Maker project?" and the friction kills the habit.

One doesn't work because Claude can't be everything to you at once. Generic context produces generic output.

Three is the sweet spot.

## License

MIT. Use, modify, share. Credit appreciated, not required.

## Credit

Built by Qendresa ([@qendresahhoti](https://instagram.com/qendresahhoti) on Instagram, [@qbuilder](https://tiktok.com/@qbuilder) on TikTok).

The video that started this: "Stop using one Claude. Use three." If this helps you, sharing the repo is the whole point.
