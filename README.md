# TeleSupport AI

LLM prototype for a telecom support desk. It does two things: turns raw customer messages into validated structured data, and runs a chat assistant that calls backend tools on its own to resolve queries.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/homaira/telesupport-ai/blob/main/TelesupportAI.ipynb)

## What it does

**1. Structured extraction**
- Pydantic `CustomerTicket` schema: name, phone, location, category, sentiment, urgency (1–5), summary.
- Strict validation with `Literal` types and `ge=1, le=5` constraints.
- Same extraction pipeline run on a cloud model (Gemini via the OpenAI SDK) and a local model (`gemma4:e4b` via Ollama's OpenAI-compatible API).
- Missing details default to `"Unknown"`; summaries are written by the LLM.

**2. Tool-calling assistant**
- LangChain agent with four tools: `get_balance`, `get_data_packages`, `create_support_ticket`, `check_network_status`.
- The agent decides per message whether to answer directly, call one tool, or call several.
- Interactive chat loop that runs until you type `exit`.

## Results

| | Cloud (`gemini-3.5-flash-lite`) | Local (`gemma4:e4b`, Ollama) |
|---|---|---|
| Schema-valid outputs | 5/5 | 5/5 |
| Name extraction accuracy | 5/5 | 5/5 |
| Average latency | ~1.05 s | ~5.89 s |

Both models extracted the same names, phones and locations. They differed only on judgement fields such as urgency. The tool-calling agent passed all four validation prompts, including the multi-tool case (data packages plus a support ticket).

## Tech stack

Python · Pydantic · OpenAI SDK · Google Gemini · Ollama · LangChain · pandas · Google Colab

## How to run

1. Open the notebook in Google Colab using the badge above.
2. Create a Gemini API key in [Google AI Studio](https://aistudio.google.com).
3. In Colab, open the 🔑 **Secrets** panel, add a secret named `GEMINI_API_KEY`, and turn on **Notebook access**.
4. *(Optional)* Switch to a T4 GPU runtime for faster local-model inference.
5. Run all cells. In the interactive chat cell, try the sample prompts, then type `exit`.

The API key is read through `google.colab.userdata`, so it is never stored in the notebook.

## Sample prompts

- `Hey, how are you?` → direct reply, no tool
- `What's the balance for 01712345678?` → `get_balance`
- `Show me 30-day packages, and my internet has been down for 2 days, my number is 01812345678` → `get_data_packages` + `create_support_ticket`
- `Is there any network problem in Uttara?` → `check_network_status`

## Notes

- All backend data (accounts, packages, network status) is mock data for demonstration.
- Model names change over time. If a model returns a 404, list the models your key can access with `cloud_client.models.list()` and update `CLOUD_MODEL`.
- The agent uses `langchain-google-genai`, because Gemini 3-family models require "thought signatures" to be passed back during tool calls.

## Author

Homaira Sharmin
