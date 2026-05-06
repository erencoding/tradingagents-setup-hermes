# TradingAgents Working Models (2026-05-05 Session)

## Verified Working Models (OpenRouter)

| Model | Status | Cost | Notes |
|-------|--------|------|-------|
| `tencent/hy3-preview:free` | ✅ Working | Free | No region restrictions, good for testing |
| `anthropic/claude-opus-4.6-fast` | ✅ Working | Paid | Fast inference, reliable |
| `anthropic/claude-opus-4.7` | ✅ Working | Paid | Latest version |

## Non-Working Models (OpenRouter)

| Model | Issue | Error Message |
|-------|-------|----------------|
| `openai/gpt-4o` | 403 Forbidden | "This model is not available in your region" |
| `gpt-5.4` | No access | "No available channel for model" |
| `gpt-5.5` | No access | "No available channel for model" |

## Configuration Example

```python
config = DEFAULT_CONFIG.copy()
config['llm_provider'] = 'openrouter'
config['deep_think_llm'] = 'tencent/hy3-preview:free'
config['quick_think_llm'] = 'tencent/hy3-preview:free'
```

## Key Findings

1. **OpenRouter is OpenAI-compatible**: Use `OPENAI_API_KEY` and `OPENAI_BASE_URL=https://openrouter.ai/api/v1`
2. **Free models work**: `tencent/hy3-preview:free` is reliable for testing
3. **Region restrictions exist**: Some OpenAI models are blocked by region on OpenRouter
4. **Always unset proxies**: Prevents SOCKS proxy errors with `unset HTTP_PROXY HTTPS_PROXY ALL_PROXY`
