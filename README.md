# tele33776-lab17-agentgateway

Lab 17: Secure AI Gateway with agentgateway

Course: TELE33776 Applied Network Security

Part 2.1

I set temperature to 0.2 because the main uses are coding and tool calls, where reliable, repeatable output matters more than variety. I set max_tokens to 2048 so thinking models like qwen3 have room to reason and still answer, while capping response time and cost on a laptop.

Part 2.2

Full prompt logging gives excellent visibility for auditing, debugging and investigating misuse, but the log database becomes a concentrated store of everything users typed, which can include source code, internal details and anything the guardrails missed. Metadata logging keeps usage, cost, user and model, which is enough for billing and rate analysis, but it cannot show what was actually sent. For a real company I would choose metadata by default, because it limits what an attacker or insider can steal from the logs and reduces privacy and compliance exposure. I would enable full logging only temporarily or for specific high-risk keys, with masking on, restricted access to the database and a short retention period.
