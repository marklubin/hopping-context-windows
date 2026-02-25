# How We Got Here

## Start: agents die

We were designing a protocol for long-lived AI agents. The core problem: LLMs have finite context windows. When the window fills, the agent has to stop, compress its history into a summary, and restart. Every agent framework does this. It's called compaction.

Compaction works. But it stops the world. The user sits there waiting while the agent summarizes its own life story. And when it comes back, there's a discontinuity — the agent went from rich, detailed context to a lossy summary. It forgot things.

## Step 1: what if agents divided like cells?

We were already thinking about agents that divide — like biological cells. When an agent gets too specialized or too full, it spawns a child and hands off work. The child gets a compressed briefing of the parent's life.

But the briefing is a document. It describes what the parent knew. The child reads about the parent's experience instead of having its own. There's always a gap at the handoff.

## Step 2: what if the child overlapped with the parent?

What if instead of "parent dies, child reads briefing," the parent spawned the child earlier — while still healthy? The child could shadow the parent, observe how it works, develop its own understanding through real experience.

We called this "shadow division." A mentor-mentee model. The child learns by doing, not by reading.

## Step 3: wait, this is way simpler than that

Then we realized we were overengineering it. The "shadow" doesn't need to process anything independently. It doesn't need convergence metrics or progressive handoff fractions. It's not a second agent.

It's just a second list.

At 70% capacity, the agent summarizes its history and starts a back buffer: the summary plus copies of every new message going forward. The agent keeps working normally. When the agent hits the wall, you swap to the back buffer. Done.

The back buffer isn't an agent. It's a list of messages. Zero compute cost. No extra LLM calls. The one summarization call is the same call you'd make anyway in stop-the-world compaction — you just make it earlier, when the agent is still sharp.

## Step 4: we've seen this before

This is just double buffering. Graphics cards have done it since the 1970s. Draw to the back buffer while displaying the front buffer. Swap.

It's also checkpoint + write-ahead log replay. Every database since the 1980s. Take a snapshot, keep logging new writes, restore by replaying the log on top of the snapshot.

It's also a hopping window from stream processing. Kafka, Flink, etc. Windows that overlap — the new one starts before the old one ends, seeded with the old one's aggregate.

## Step 5: has anyone done this for LLMs?

We searched extensively. ~50+ sources: papers, frameworks, production systems, blog posts, repos.

Nobody has.

Every single system — Claude Code, Google ADK, OpenAI Agents SDK, MemGPT, LangChain, OpenHands — does stop-the-world compaction. Pause, summarize, resume.

The individual pieces are 40 years old. Nobody composed them for LLM context windows.

## Step 6: why not?

Probably because everyone thinks of an agent as "one conversation." One context window, one thread. When it fills up, you compress it. That's the only mental model in play.

But if you think of the agent as a stream processor with bounded memory — which is what it actually is — then checkpoint + WAL replay is the obvious answer. You'd never design a database that stops serving reads while it takes a checkpoint. Why would you stop an agent?

## The result

One page, one mechanism:

```
T:     Summarize history into checkpoint.
       Back buffer = [checkpoint].

T..T': Agent keeps working.
       Each message also appended to back buffer.

T':    Agent hits limit.
       Swap to back buffer. Done.
```

Zero extra inference cost. No user-visible pause. Worst case (burst right after checkpoint) degrades to exactly what everyone does today. The summary is actually better because you generate it at 70% capacity, not at the attention cliff.

The dumbest possible invention. Which is usually the best kind.
