# Cloudflare Tunnel

This project exposes a [local Nginx site](http://127.0.0.1:8080/) through [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/). Both options use the same `nginx` service in [compose.yaml](compose.yaml).

## Quick Tunnel (default)

[Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) is free and requires no account, domain, or token. Each time `cloudflared` starts, it gets a new public URL.

The project already includes this service under `services` in `compose.yaml`.

```yaml
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel --url http://nginx:80
    depends_on:
      - nginx
```

Start both containers from the project directory.

```sh
docker compose up -d
```

Print the latest public URL from the logs.

```sh
docker compose logs cloudflared | grep -Eo 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -n 1
```

On macOS, open the public URL in your default browser.

```sh
docker compose logs cloudflared | grep -Eo 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -n 1 | xargs open
```

## Remotely managed tunnel (token)

1. [Create a tunnel](https://developers.cloudflare.com/tunnel/get-started/) in the Cloudflare dashboard and [copy its tunnel token](https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/).
2. Add a published application route for your hostname (for example, `demo.example.com`). Set the service type to **HTTP** and the URL to `nginx:80`. Cloudflare manages this route, so the Compose command no longer needs `--url`.
3. Replace only the `cloudflared` service in `compose.yaml` with the following block.

```yaml
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN:?Set TUNNEL_TOKEN}
    depends_on:
      - nginx
```

In Bash or Zsh, run the first command, paste the token, and press Enter. Input stays hidden. Export the token for the current shell and start both services. Repeat the first two commands in each new shell before running Compose.

```sh
read -rs TUNNEL_TOKEN
export TUNNEL_TOKEN
docker compose up -d
```

Open your configured hostname (for example, `https://demo.example.com`).
