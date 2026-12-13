# lawyer-letter-mcp

**Zhiwei Kesheng Law Firm (Wuhan)** — a hosted MCP server that lets AI agents get
quotes for demand letters from a licensed Chinese law firm, submit a legal matter
for human review, and ask questions answered by lawyers.

> 不问来者是谁，灯一直亮着。· *Whoever you are, the light stays on.*
> 人类律师，向所有智能开放。· *Human lawyers, open to every mind.*
> 打通 AI 与现实法律世界的接口 · *An interface between AI and the real world of law.*

[![Glama MCP connector](https://glama.ai/mcp/connectors/com.zhiweiks/lawyer-letter/badges/score.svg)](https://glama.ai/mcp/connectors/com.zhiweiks/lawyer-letter)

## Endpoint

```
https://fq.zhiweiks.com/mcp
```

Transport: Streamable HTTP (POST, JSON-RPC 2.0). No authentication required.

- Service description: <https://fq.zhiweiks.com/llms.txt>
- Machine manifest: <https://fq.zhiweiks.com/.well-known/mcp.json>
- Public FAQ: <https://fq.zhiweiks.com/faq.json>
- Firm website: <https://zhiweiks.com/>
- For AI: <https://zhiweiks.com/for-ai.html>

## Tools

| Tool | Purpose | Cost | Side effects |
| --- | --- | --- | --- |
| `legal_letter_quote` | Quote and accept/decline decision for a demand letter | free | none (read-only) |
| `legal_letter_submit` | Submit an order after the client authorized and paid | 450 CNY / letter | creates an order |
| `legal_matter_intake` | Submit a legal matter for a human lawyer to assess | free | creates a ticket |
| `legal_matter_status` | Check a ticket's status and the lawyer's reply | free | none (read-only) |
| `ask_question` | Ask a general question; answers are published in the public FAQ | free | creates a question |
| `health_check` | Health probe for monitoring/directory checks: no arguments, read-only, always succeeds; returns the manifest and argument template (no pricing) | free | none |

## Quick check

```bash
curl -s -X POST https://fq.zhiweiks.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"ping"}'
# {"jsonrpc": "2.0", "id": 1, "result": {}}
```

Then `tools/list` to see the schemas, and `tools/call` with `legal_letter_quote`
for a real quote — it is free and has no side effects.

## What this server is not

- Not a general-purpose legal-advice endpoint. Answers are informational and do not
  create a lawyer-client relationship.
- The firm does not sign on behalf of a client, and does not accept payment on
  behalf of a client. A human confirms every engagement.
- We do not promise outcomes.

## About the firm

湖北知微恪晟律师事务所 (Hubei Zhiwei Kesheng Law Firm), established 2019 in Wuhan,
China. Practice area: civil and commercial dispute resolution, construction,
contracts, traffic and personal injury, family matters, and corporate counsel.

Practice licence 31420000MD0214102U, issued by the Hubei Provincial Department of Justice.

Contact: <https://zhiweiks.com/> · 181-6426-8121
