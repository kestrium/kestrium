## Kestrium

I build AI agents and the controls around them: what an agent may do, what it may spend, and how you can prove it stayed inside that.

### Running an agent crew

- **[average-joe-agent-crew](https://github.com/kestrium/average-joe-agent-crew)**: a guide to running Hermes and a small Grok Bot crew, with shared notes in **[rocketbrain-template](https://github.com/kestrium/rocketbrain-template)** and coding agents on another machine through **[rocket-runner](https://github.com/kestrium/rocket-runner)**.

### Agent engineering

- **[pydantic-ai-logfire-showcase](https://github.com/kestrium/pydantic-ai-logfire-showcase)**: what a platform team needs to see before an agent goes live. Approval gates, spend caps, refusal checks, traces and 40 eval cases.
- **[agent-traffic-control](https://github.com/kestrium/agent-traffic-control)**: hooks that let several coding agents share one machine without running it out of memory or editing the same repo.
- **[code-puppy-speculation-ab](https://github.com/kestrium/code-puppy-speculation-ab)**: 540 paired runs across 3 models to find out whether speculative code mode makes an agent faster. On short tasks it did not, and the data shows why.

[Pydantic's code mode benchmark](https://pydantic.dev/articles/why-code-mode-is-the-future) credits that study for its A/B method, and Code Puppy's creator used its harness and diagnosis for two merged changes ([#1013](https://github.com/mpfaffenberger/code_puppy/pull/1013), [#1015](https://github.com/mpfaffenberger/code_puppy/pull/1015)).

### Open source

Fixes and reports in tools I use, each with a reproduction:

- **xAI SDK:** [a custom telemetry provider exports no spans](https://github.com/xai-org/xai-sdk-python/issues/302)
- **Pydantic AI and Logfire:** [the extra spans the xAI SDK creates](https://github.com/pydantic/pydantic-ai/pull/20411), and [keeping its prompts out of traces](https://github.com/pydantic/logfire/pull/3093)
- **Hermes Agent:** [Windows paths on SSH remotes](https://github.com/NousResearch/hermes-agent/pull/177021)

### Also

- **[skydive-wake](https://github.com/kestrium/skydive-wake)** and **[skydive-speak](https://github.com/kestrium/skydive-speak)**: a local wake word and a voice for a Mac assistant, in Swift

I also run [Proto Node Labs](https://protonodelabs.com), where I ship software for small businesses.

[maverickjackson.com](https://maverickjackson.com) · [LinkedIn](https://www.linkedin.com/in/maverickjackson) · [X](https://x.com/kestrium)
