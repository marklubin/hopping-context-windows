# Hopping Context Windows

**Seamless Context Continuity for LLM Agents at Zero Incremental Inference Cost**

Mark Lubin — Synix — February 24, 2026

Every production LLM agent performs stop-the-world compaction when the context window fills: pause, summarize, resume. We observe this is unnecessary. By applying checkpoint + WAL replay — equivalently, hopping windows from stream processing — to LLM context, we achieve seamless context continuity at zero incremental LLM inference cost.

**[Read the paper (PDF)](hopping-context-windows.pdf)**

## The mechanism in 6 lines

```
T:     Agent at ~70% capacity. Summarize history into checkpoint.
       Create back buffer = [checkpoint].

T..T': Agent continues normally.
       Each message also appended to back buffer.

T':    Agent hits context limit.
       Swap: back buffer becomes active context. Done.
```

No pause. No extra LLM calls. The back buffer is just a list of messages — zero compute cost until cutover.

## License

CC BY 4.0
