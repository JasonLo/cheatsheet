# LLM client (Python) with anthropic

_Grounded in JasonLo's repos as of 2026-12-07. Current practice is from [platform.claude.com/docs/en/about-claude/models/overview](https://platform.claude.com/docs/en/about-claude/models/overview) and the [effort docs](https://platform.claude.com/docs/en/build-with-claude/effort)._

## Reference snippet

```python
from anthropic import Anthropic

client = Anthropic()  # Reads ANTHROPIC_API_KEY from the environment automatically

# Set output_config to control reasoning depth; each model has a different default
msg = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    output_config={"effort": "high"},  # Opus 5.5 and Haiku 5.5 default to "medium"
    system=[
        {"type": "text", "text": "You are a helpful assistant.",
         "cache_control": {"type": "ephemeral"}},
    ],
    messages=[{"role": "user", "content": "Hello"}],
)
print(msg.content[0].text)

# Stream the response
with client.messages.stream(
    model="claude-opus-5-5", max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{"role": "user", "content": "Tell me a story"}],
) as stream:
    for chunk in stream.text_stream:
        print(chunk, end="", flush=True)
```

## Typical usage patterns

- **Basic call.** The client `Anthropic()` reads `ANTHROPIC_API_KEY` from the environment, and `client.messages.create(model, max_tokens, system=..., messages=[...])` sends the request. The `system=` argument is top-level, not a `role: "system"` entry in the messages list. (seen in `JasonLo/best-in-slot:slots/python-ai/anthropic-sdk/`)
- **Prompt caching on a stable system prompt.** Pass `system=` as a list of blocks with `cache_control: {type: ephemeral}` on the stable block. Check cache hits with `usage.cache_read_input_tokens`. (seen in `JasonLo/best-in-slot:slots/python-ai/anthropic-sdk/CHEATSHEET.md`)
- **Effort control.** Pass `output_config={"effort": "high"}` on each request to steer reasoning depth. `claude-opus-5-5` and `claude-haiku-5-5` default to `"medium"`, and all other current models default to `"high"`.

## Learnings

- **A hard-coded model ID stays correct** → **Select the model from the current models list.** `claude-fable-5-1` is now old. Use `claude-fable-5-2` for demanding reasoning work and update all old IDs to the correct task tier. (seen in `JasonLo/best-in-slot:slots/python-ai/anthropic-sdk/example/anthropic_example/main.py`)
- **You adjust sampling parameters to control output quality** → **Use `output_config={"effort": ...}` to control reasoning depth.** SDK 1.0 removed `temperature`, `top_p`, and `top_k` from `messages.create()`. Effort levels are `"low"`, `"medium"`, `"high"`, `"xhigh"`, and `"max"`.
- **All current models default to `high` effort** → **Claude Opus 5.5 and Claude Haiku 5.5 default to `medium` effort.** Code that omits `output_config` on these two models runs at `"medium"`. Set `output_config={"effort": "high"}` when the task needs more reasoning.

## Agent rules

- ALWAYS use current model IDs: `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, or `claude-haiku-5-5`.
- NEVER write new code that uses old model IDs, for example `claude-fable-5-1`, `claude-opus-5`, `claude-sonnet-5`, `claude-haiku-4-5-20251001`, or `claude-opus-4-8`.
- ALWAYS set `max_tokens` in every `messages.create()` call.
- NEVER expect a default value for `max_tokens`.
- ALWAYS pass `system=` as a top-level argument.
- NEVER put a `{"role": "system", ...}` entry inside the `messages` list.
- ALWAYS set `output_config={"effort": "high"}` on `claude-opus-5-5` and `claude-haiku-5-5` when the task needs deeper reasoning.
- NEVER leave out `output_config` on `claude-opus-5-5` or `claude-haiku-5-5` and assume `high` effort.
- NEVER pass `temperature`, `top_p`, or `top_k` as direct arguments to `messages.create()` or `messages.stream()`.
- ALWAYS add `cache_control: {type: ephemeral}` to a stable system prompt that is above the minimum cacheable size.
- NEVER skip the `tool_result` message when `stop_reason == "tool_use"`.
