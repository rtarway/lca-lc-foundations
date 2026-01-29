# Upstream Contribution Guide: Fix for langchain-google-genai

The issue we fixed is a clear regression in `langchain-google-genai` version 4.0.0. Here is everything you need to contribute this fix back to the project.

## Repository Information
- **URL**: [https://github.com/langchain-ai/langchain-google](https://github.com/langchain-ai/langchain-google)
- **Target File**: `libs/genai/langchain_google_genai/chat_models.py`

---

## Suggested PR Description

**Title**: Fix: Filter OpenAI-specific kwargs and map `response_format` to Gemini native parameters

**Problem**:
Since the migration to the new `google-genai` SDK in version 4.0.0, unknown keyword arguments are passed directly to `GenerateContentConfig`. Because `GenerateContentConfig` is a Pydantic model with `extra='forbid'`, passing standard LangChain arguments like `strict` or `response_format` (often injected by `create_agent` or `with_structured_output`) causes a `ValidationError`.

Additionally, when `response_format` is provided via the standard LangChain interface, it is ignored by the Gemini model because it isn't mapped to Gemini's native `response_mime_type` and `response_schema`.

**Solution**:
Updated `ChatGoogleGenerativeAI._prepare_request` to:
1. Detect OpenAI-style `response_format` and map it to `response_mime_type="application/json"` and `response_schema`.
2. Filter out `strict` and `response_format` from the `kwargs` before they are passed to the `GenerateContentConfig` constructor.

**Verification**:
Verified that `create_agent(model, ..., response_format=MySchema)` no longer crashes and correctly returns structured output.

---

## Required Code Changes

In `libs/genai/langchain_google_genai/chat_models.py`, update `_prepare_request`:

```python
<<<<
        max_retries = kwargs.pop("max_retries", None)
        if max_retries is None:
            max_retries = self.max_retries

        # Get generation parameters
        # (consumes thinking kwargs into params.thinking_config)
        params: GenerationConfig = self._prepare_params(
            stop, generation_config=generation_config, **kwargs
        )
====
        max_retries = kwargs.pop("max_retries", None)
        if max_retries is None:
            max_retries = self.max_retries

        # Map response_format to Gemini native parameters
        response_format = kwargs.get("response_format")
        if response_format and isinstance(response_format, dict):
            if "response_mime_type" not in kwargs:
                kwargs["response_mime_type"] = "application/json"
            if "response_schema" not in kwargs and "json_schema" in response_format:
                kwargs["response_schema"] = response_format["json_schema"].get("schema")

        # Get generation parameters
        # (consumes thinking kwargs into params.thinking_config)
        params: GenerationConfig = self._prepare_params(
            stop, generation_config=generation_config, **kwargs
        )
>>>>
```

And update `_consumed_kwargs` to include the filtered keys:

```python
<<<<
        _consumed_kwargs = {
            "thinking_budget",
            "thinking_level",
            "include_thoughts",
            "response_modalities",
        }
====
        _consumed_kwargs = {
            "thinking_budget",
            "thinking_level",
            "include_thoughts",
            "response_modalities",
            "strict",
            "response_format",
        }
>>>>
```

---

## Standalone Reproduction Script

Include this in the PR to help maintainers reproduce the issue:

```python
from langchain.agents import create_agent
from langchain_google_genai import ChatGoogleGenerativeAI
from pydantic import BaseModel

class CapitalInfo(BaseModel):
    name: str

llm = ChatGoogleGenerativeAI(model="gemini-1.5-flash")

# This call crashes in 4.0.0 because of 'strict' and 'response_format' kwargs
agent = create_agent(
    llm,
    response_format=CapitalInfo,
)

# This invocation fails to return JSON in 4.0.0 even if filtering is applied without mapping
result = agent.invoke({"messages": [("human", "What is the capital of France?")]})
print(result["structured_response"])
```
