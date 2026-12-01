# Home lab

Personal security lab on a MacBook Pro (Intel i7, 16 GB) with Docker / OrbStack. Intentionally vulnerable apps for practising web attacks with Burp Suite. **Only for my own lab** — everything is bound to `127.0.0.1`, nothing is exposed to the network.

## Stage 1 — web targets (01.12.2026)

| App | URL | Login | What for |
|---|---|---|---|
| OWASP Juice Shop | http://127.0.0.1:3000 | register any user | modern SPA, OWASP Top 10, score board at `/#/score-board` |
| DVWA | http://127.0.0.1:8081 | `admin` / `password` → **Create / Reset Database** | classic PHP: SQLi, XSS, brute force, CSRF; security level low → impossible |
| OWASP WebGoat | http://127.0.0.1:8082/WebGoat | register any user | guided lessons with explanations |
| WebWolf | http://127.0.0.1:9090/WebWolf | same user as WebGoat | "attacker" mailbox and file host for WebGoat lessons |

```bash
docker compose up -d     # start
docker compose stop      # stop, keep data
docker compose down      # remove containers (progress resets)
```

Burp Suite proxy listens on `127.0.0.1:8080`, so WebGoat is on 8082. To send browser traffic through Burp, use Burp's built-in browser (Proxy → Open browser).

## Rules

- Publish ports only on `127.0.0.1` (`"127.0.0.1:PORT:PORT"`), never `"PORT:PORT"`.
- Attack only this lab and training platforms (TryHackMe, PortSwigger).
- Stop the lab when not using it.

## Next stages

2. Wazuh SIEM single-node + Ubuntu machine with agent and DVWA: attack → alerts → incident report.
3. Separate target over the network (old PC with Ubuntu Server / Metasploitable).
