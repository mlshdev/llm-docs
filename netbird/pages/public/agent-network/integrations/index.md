> Pinned source for NetBird v0.85.0: [netbirdio/docs@5cc034de4ba41fd83324c94e3d42432dc77c715e:src/pages/agent-network/integrations/index.mdx](https://github.com/netbirdio/docs/blob/5cc034de4ba41fd83324c94e3d42432dc77c715e/src/pages/agent-network/integrations/index.mdx)

# Integrations

These guides show how to point common AI tools and gateways at your
[agent network endpoint](https://docs.netbird.io/agent-network/how-it-works#llm-apis-and-ai-gateways). In every
case the client holds no provider API key. NetBird authorizes the request against your
[policies](https://docs.netbird.io/agent-network/policies) and injects the upstream key server-side.

Replace `<your-endpoint>` in the snippets below with the endpoint shown on the
**Agent Network → Agents → Providers** page after you connect your first provider.

## In This Section

- [Claude Code](https://docs.netbird.io/agent-network/integrations/claude-code): route Claude Code through NetBird.
- [Codex](https://docs.netbird.io/agent-network/integrations/codex): point the Codex CLI at the endpoint.
- [LiteLLM](https://docs.netbird.io/agent-network/integrations/litellm): use a LiteLLM gateway with identity-based
  attribution and budgets.
- [agentgateway](https://docs.netbird.io/agent-network/integrations/agentgateway): route OpenAI and Anthropic
  requests through a private listener with trusted NetBird identity headers.
- [vLLM](https://docs.netbird.io/agent-network/integrations/vllm): connect a self-hosted, OpenAI-compatible vLLM
  server.
- [Google Vertex AI](https://docs.netbird.io/agent-network/integrations/vertex-ai): connect Gemini and Claude on
  Vertex AI with a Google Cloud service account.
- [AWS Bedrock](https://docs.netbird.io/agent-network/integrations/bedrock): connect Claude, Llama, and Nova on
  Bedrock with a Bedrock API key.
- [Kimi (Moonshot AI)](https://docs.netbird.io/agent-network/integrations/kimi): connect Moonshot's Kimi models and
  point Kimi CLI or Claude Code at the endpoint.
