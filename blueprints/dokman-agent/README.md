# Dokman Agent

Connects [Dokman](https://dokman.dev) to a Dokploy instance on a private network (Tailscale, Cloudflare Zero Trust, WireGuard, home LAN, etc.). Deploy one agent on the same Docker host as Dokploy. It connects outbound to Dokman and Firebase; no domain, published port, Docker socket, or Dokploy API key is required.

## Deploy

1. Go to <https://dokman-docs.web.app/> → **Get agent digest** → **Copy digest**. The same release supports Linux AMD64 and ARM64.
2. In **Environment**, set `DOKMAN_AGENT_IMAGE_DIGEST` to the entire `sha256:…` value. Paste only the digest, not the image name or tag.
3. Check `DOKPLOY_URL`. The default, `http://host.docker.internal:3000`, uses the Docker host gateway. If Dokploy is not reachable there, use a trusted private address reachable from the container. If Dokploy is only accessible on its Docker network, use the guide's **Raw Compose** installation instead. Do not open a public port.
4. Save and deploy. In the **dokman-agent** logs, wait for **Connected to Dokman, relaying requests.**

## Configuration

| Variable | Required | Default | Purpose |
| --- | --- | --- | --- |
| `DOKMAN_AGENT_IMAGE_DIGEST` | Yes | — | Signed image digest from the Dokman docs. |
| `DOKPLOY_URL` | No | `http://host.docker.internal:3000` | Dokploy address the agent relays to. |
| `DOKMAN_API_URL` | No | `https://app.dokman.dev/api` | Dokman API the agent registers with. Change only for another Dokman environment, with a release approved for it. |
| `DOKMAN_AGENT_STATE` | No | `/data/agent.json` | Agent identity stored on the `dokman-agent-data` volume. Deleting the volume requires pairing again. |

## Pair the agent

1. In the Dokman app, choose **Private network**.
2. Scan the QR code from the **dokman-agent** logs, or enter the **Agent ID** and **Pairing code** manually.
3. Sign in to Dokploy with your Dokploy email and password. Pairing needs both the pairing code and valid Dokploy credentials.
4. Keep the QR code, pairing code, and logs private.

To show the pairing details again, run inside the container:

```sh
node src/index.js pair
```

Or from the host:

```sh
docker exec <container> node src/index.js pair
```

## Upgrade

Copy the new stable digest into `DOKMAN_AGENT_IMAGE_DIGEST` and redeploy the existing service. Keep the volume mounted at `/data` to preserve pairing.

## Troubleshooting

- **Sign-in returns 502, or requests fail with `Dokploy is unreachable from the agent`:** check that `DOKPLOY_URL` is reachable from inside the agent container and that Dokploy is listening on that address and port. Fix that before resetting anything.
- **Dokman no longer recognises the agent:** delete the `dokman-agent-data` volume and restart the service to register a new agent, then pair it again.
