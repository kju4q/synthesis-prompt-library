# Decision-making prompts

Before a hard decision, ask Claude to look across your chats and surface what you'd otherwise miss. The single most useful pattern in this library: don't make the call until you've run at least one of these.

## 1. The rationalization check

```
I'm thinking about doing X. Look across my recent chats. Have I been rationalizing this? What did I say earlier that contradicts the case I'm now making for it?
```

**When to run it**: when you're 80% sure of a decision. The 80%-sure feeling is often where rationalization lives.

**What you'll learn**: whether the case you're making for the decision is fresh thinking or a story you've been constructing to justify a conclusion you already reached.

**Most uncomfortable**: when Claude finds the version of you from 3 weeks ago who said the opposite, with reasons.

## 2. The option surface

```
I'm choosing between A and B for [decision]. Across our recent chats, what option did I consider and quietly drop that I should reconsider?
```

**When to run it**: any binary decision. Binary decisions usually have a third option you ruled out too quickly.

**What you'll learn**: the option you didn't include in the framing. Sometimes that's the right answer.

## 3. The future regret prompt

```
I'm considering [decision]. Imagine it's 12 months from now and this turned out to be the wrong call. Based on what I've said in our chats, what's the most likely reason it was wrong?
```

**When to run it**: before any decision with a 6-month or longer horizon.

**What you'll learn**: your specific failure mode for this kind of decision. Claude knows your patterns. The most likely "why it didn't work" is rarely something new; it's something you've shown you struggle with before.

## 4. The constraint check

```
For the decision I'm making about [topic], what real constraints have I been ignoring or pretending don't matter? Look at what I've actually said about my time, energy, and resources.
```

**When to run it**: when ambition and reality are at odds and you haven't admitted it yet.

**What you'll learn**: the gap between the version of you who's making this plan and the version of you who has to execute it.

## 5. The advice you'd give

```
If a friend came to me with the exact decision I'm facing right now, based on how I've talked about similar situations in our chats, what would I tell them?
```

**When to run it**: when you're stuck on yourself but think clearly about other people. Most of us do.

**What you'll learn**: the advice you'd give yourself if you weren't the one deciding. Often more direct than what you're giving yourself now.

## 6. The deadline pressure check

```
I keep saying I'll decide on [decision] by [date]. Look at our chats. Is the deadline real, or am I creating false urgency? And if it IS real, what am I avoiding by not deciding yet?
```

**When to run it**: when a deadline keeps moving.

**What you'll learn**: whether the deadline is structural (real external constraint) or self-imposed (you're using it to feel productive without committing). And if it's real, what you're avoiding.

## 7. The reverse question

```
What decision should I be making right now that I'm not even considering?
```

**When to run it**: quarterly. The biggest decisions are often the ones you haven't framed as decisions yet.

**What you'll learn**: the move that's hiding in plain sight. Often the answer is something you've been treating as a fixed constraint when it's actually a choice.
