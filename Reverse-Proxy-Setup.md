# Reverse Proxy Setup

Codexa serves plain HTTP. For HTTPS and a public-facing deployment, put it behind a reverse proxy such as **nginx**, **Caddy**, or **Traefik**.

## nginx Example

```nginx
server {
    listen 443 ssl;
    server_name books.example.com;

    location / {
        proxy_pass         http://127.0.0.1:3000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        client_max_body_size 200M;
    }
}
```

> `client_max_body_size 200M` is recommended to allow uploading larger EPUB files.

## Caddy Example

```bash
books.example.com {
reverse_proxy localhost:3000
}
```
## Notes

- Make sure `CORS_ORIGIN` is set to your public domain if accessing from a different origin.
- For KOReader sync to work correctly, the server must be reachable over HTTPS from your devices.