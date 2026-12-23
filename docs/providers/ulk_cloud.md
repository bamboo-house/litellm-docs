---
title: "ULK Cloud API with LiteLLM AI Gateway"
sidebar_label: "ULK Cloud"
description: "Use ULK Cloud standard, uncensored and abliterated GLM and DeepSeek models, plus its ULK 3 roleplay model, with tools, streaming and the Responses API through LiteLLM."
---

# ULK Cloud

Use [ULK Cloud](https://ulkcloud.com) through LiteLLM with the `ulk_cloud/` model prefix. LiteLLM reads `ULK_CLOUD_API_KEY` and sends requests to `https://api.ulkcloud.com/v1`.

<SinceVersion v="1.116.0" />

Provider support was added in [PR #60443](https://github.com/BerriAI/litellm/pull/60443). Use this version or a later build that includes the provider.

## Get started

Sign up in the [ULK Cloud console](https://console.ulkcloud.com), add prepaid credit on the Billing page, and create an API key on the API keys page. Keys start with `sk-ulk-`. Set `ULK_CLOUD_API_KEY` in your environment or secret manager. Install `litellm` for the Python SDK, or `litellm[proxy]` for the gateway.

```bash
export ULK_CLOUD_API_KEY="sk-your-key"
pip install litellm
```

```python
from litellm import completion

response = completion(
    model="ulk_cloud/glm-5.3",
    messages=[{"role": "user", "content": "Reply with hello."}],
)
print(response.choices[0].message.content)
```

A successful request returns an assistant reply and token usage. You do not need to set `api_base`. To send requests to a different endpoint, set `ULK_CLOUD_API_BASE` or pass `api_base`.

## Models

ULK Cloud bills per token from a prepaid USD balance and has no monthly fee. Rates follow upstream costs, so check the [models](https://ulkcloud.com/models) and [pricing](https://ulkcloud.com/pricing) pages for current prices. Prefix each model ID with `ulk_cloud/` in LiteLLM.

| Model ID | Type | Context | Max output |
| --- | --- | ---: | ---: |
| `ulk-3-abliterated` | Abliterated | 32,768 | 8,192 |
| `glm-5.3` | Standard | 1,000,000 | 131,072 |
| `glm-5.3-flash` | Standard | 1,000,000 | 131,072 |
| `deepseek-v4.1-flash` | Standard | 1,048,576 | 393,216 |
| `glm-5.3-uncensored` | Uncensored | Not published | 131,072 |
| `glm-5.3-abliterated` | Abliterated | Not published | 131,072 |
| `deepseek-v4.1-flash-abliterated` | Abliterated | Not published | 131,072 |

`ulk-3-abliterated` is ULK Cloud's own roleplay model, and it does not refuse. The uncensored and abliterated models have weakened refusal behavior, so review their outputs before you use them in an application. All models take text input only. ULK Cloud rejects a `max_tokens` above the model's max output with `400`. `GET https://api.ulkcloud.com/v1/models` lists the current model IDs.

## Gateway setup

Install the proxy with `pip install 'litellm[proxy]'`. Set `ULK_CLOUD_API_KEY` on the gateway process, and set `LITELLM_MASTER_KEY` to a strong key for gateway clients. The provider key authenticates upstream requests. The gateway key authenticates your client to LiteLLM.

Add this deployment to your existing configuration, or save it as `config.yaml` for a new gateway.

```yaml
model_list:
  - model_name: ulk-chat
    litellm_params:
      model: ulk_cloud/glm-5.3
      api_key: os.environ/ULK_CLOUD_API_KEY
  - model_name: ulk-roleplay
    litellm_params:
      model: ulk_cloud/ulk-3-abliterated
      api_key: os.environ/ULK_CLOUD_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

```bash
litellm --config config.yaml --port 4000
```

In a second terminal with `LITELLM_MASTER_KEY` set, send a request.

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_MASTER_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ulk-chat",
    "messages": [{"role": "user", "content": "Reply with hello."}]
  }'
```

Expect HTTP 200 with an assistant message in `choices[0].message.content` and counts in `usage`.

## Streaming

Set `stream=True` and request usage in the final chunk.

```python
from litellm import completion

stream = completion(
    model="ulk_cloud/glm-5.3",
    messages=[{"role": "user", "content": "Reply with hello."}],
    stream=True,
    stream_options={"include_usage": True},
)
for chunk in stream:
    if chunk.choices:
        print(chunk.choices[0].delta.content or "", end="")
    if getattr(chunk, "usage", None):
        print(chunk.usage)
```

Input that the upstream reads from its cache is reported in `usage.prompt_tokens_details.cached_tokens` and billed at the cached-input rate.

## Tools and reasoning

Chat Completions supports `tools`, `tool_choice`, and `parallel_tool_calls` on every model except `ulk-3-abliterated`. Use [LiteLLM function calling](../completion/function_call.md) for tool-result continuations. ULK Cloud does not support `response_format`, so JSON mode and structured outputs return `400`.

Each model runs at a fixed reasoning effort. ULK Cloud accepts `reasoning_effort` so that clients which always send it keep working, but the value has no effect. Reasoning text, when returned, is available as `message.reasoning_content`.

ULK Cloud rejects unknown top-level parameters with `400` instead of ignoring them. It also rejects a request whose content looks like an API key or private key, before the request reaches the model. To send such content on purpose, add the `X-ULK-Allow-Secrets: true` header, for example with `extra_headers={"X-ULK-Allow-Secrets": "true"}`.

## Responses API

LiteLLM routes `responses()` to the provider's native `/v1/responses` endpoint. Send conversation history in `input`. ULK Cloud does not store conversations, so it rejects `previous_response_id` and `store=True`.

```python
from litellm import responses

response = responses(
    model="ulk_cloud/glm-5.3",
    input="Reply with hello.",
)
print(response.output)
```

Gateway clients can send the same request to `/v1/responses` with the configured deployment name.

## Troubleshooting

For `401`, check the key in the gateway process environment. For `402`, add credit in the console or raise the API key's monthly limit. For `404`, compare the unprefixed model ID with `GET https://api.ulkcloud.com/v1/models`. For `429`, reduce the request rate for that key.
