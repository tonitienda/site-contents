# Agent Smith

Agent Smith is a provider-agnostic coding agent written in Go: a single binary that works with Anthropic, OpenAI, and OpenAI-compatible endpoints.

The bet is that model intelligence is becoming a commodity, so the lasting value of an agent is its harness: context engineering, cost and speed control, observability, and portability.

Every session is an append-only event log, and the context the model sees is a projection over it. That makes context editable and every edit reversible: see what fills the window, remove what's no longer relevant, and learn from past sessions.

[Agent Smith on GitHub](https://github.com/tonitienda/agent-smith)
