# NVIDIA Responses gateway for Codex (Coolify)

This service runs LiteLLM as a small OpenAI-compatible gateway. It translates Codex Responses requests to NVIDIA NIM's chat-completions endpoint.

## Deploy in Coolify

1. Create a **new** Docker Compose resource in Coolify and point it at this repository. This does not modify the existing InsForge resource.
2. Set the Compose file to `compose.yaml` and add these environment variables as secrets in Coolify:
   - `NVIDIA_API_KEY`: enter it directly in Coolify. Never commit it or paste it into chat.
   - `LITELLM_MASTER_KEY`: create a long random value beginning with `sk-` and enter it directly in Coolify. Treat it as an administrator credential.
3. Assign a new HTTPS domain to service `litellm`, port `4000`, and deploy.
4. The gateway base URL is that HTTPS domain, without `/v1` (for example `https://gateway.example.com`).

## Connect Codex

In `~/.codex/config.toml`, merge:

```toml
model = "moonshotai/kimi-k3.1-pro"
model_provider = "nvidia_gateway"

[model_providers.nvidia_gateway]
name = "NVIDIA via Coolify gateway"
base_url = "https://YOUR_GATEWAY_DOMAIN/v1"
env_key = "NVIDIA_GATEWAY_API_KEY"
wire_api = "responses"
```

In `~/.config/nvidia/agent.env`, keep the existing `NVIDIA_API_KEY` entry and add one `NVIDIA_GATEWAY_API_KEY` entry whose value is exactly the `LITELLM_MASTER_KEY` configured in Coolify. Do not share either value in chat. LiteLLM's master key has admin access; for a single-user private gateway, keep the domain private or restrict access at the Coolify proxy/firewall. A separate limited virtual key requires LiteLLM's database-backed key management.

After Coolify reports the service healthy and the HTTPS domain is assigned, load the secret file in the terminal used to start Codex:

```bash
set +x
set -a
. "$HOME/.config/nvidia/agent.env"
set +a
```

Then restart Codex from that shell. Verify by selecting the `moonshotai/kimi-k3.1-pro` model and sending a short prompt.
