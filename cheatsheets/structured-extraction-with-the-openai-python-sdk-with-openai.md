# Structured extraction with the OpenAI Python SDK with openai

_Grounded in JasonLo's repos as of 2026-12-07. Current practice is from the [OpenAI Structured Outputs guide](https://developers.openai.com/api/docs/guides/structured-outputs) and the openai-python 3.x changelog._

## Reference snippet

```python
# responses.parse() returns a typed Pydantic instance via output_parsed.
from openai import OpenAI, Timeout
from pydantic import BaseModel

class ExtractionResult(BaseModel):
    name: str
    tags: list[str]

client = OpenAI(timeout=Timeout(600.0, connect=30.0))

response = client.responses.parse(
    model="gpt-4o",
    input=[{"role": "user", "content": "Extract from: ..."}],
    text_format=ExtractionResult,
)
result = response(output_parsed  # ExtractionResult instance
```

## Typical usage patterns

- **Typed one-off extraction.** Use `client.responses.parse(text_format=MyModel)` to get a typed Pydantic instance. Access the result with `response.output_parsed`. (seen in `UW-Madison-DSI/agentic-web-extraction:agentic_web_extraction/providers/openai_provider.py`)

- **Compatible endpoint.** Pass `base_url` and `api_key` to `OpenAI()` to route requests to any OpenAI-compatible backend. Use this pattern with self-hosted or proxy models.

- **Async concurrent calls.** Use `AsyncOpenAI` for async calls in concurrent workloads such as batch LLM pipelines.

## Learnings

- **JSON mode** → **Responses API.** `response_format={"type": "json_object"}` returns unvalidated text that you parse manually. `responses.parse(text_format=SomeModel)` returns a validated `BaseModel` instance in `response.output_parsed`.

- **`httpx.Timeout`** → **`openai.Timeout`.** openai 3.0.0 uses httpx2 as its HTTP library. httpx2 2.17+ rejects an `httpx.Timeout` given to `OpenAI()`. (seen in `UW-Madison-DSI/agentic-web-extraction:agentic_web_extraction/providers/openai_provider.py`)

- **Assistants API for extraction** → **Responses API.** The Assistants API uses persistent threads and is for stateful agents. Use `responses.parse()` for a single structured extraction call.

## Agent rules

- ALWAYS import `Timeout` from `openai`, not from `httpx`, when you configure a timeout on `OpenAI()` or `AsyncOpenAI()`.
- ALWAYS use `client.responses.parse(text_format=YourModel)` for structured extraction and access `response.output_parsed` for the typed result.
- NEVER use `response_format={"type": "json_object"}` with `json.loads()` for structured extraction when the Responses API is available.
- NEVER use the Assistants API for a single structured extraction call.
