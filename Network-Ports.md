# Network Ports

All ports used by TAK Server, Openfire XMPP, and Let's Encrypt.

---

## TAK Server

| Port | Protocol | Service |
|------|----------|---------|
| 8089 | TCP / TLS | Cursor-on-Target (CoT) — ATAK client connections |
| 8443 | TCP / HTTPS | WebTAK UI, REST API, admin console |
| 8446 | TCP / HTTPS | Client certificate enrollment |

---

## Let's Encrypt

| Port | Protocol | Service |
|------|----------|---------|
| 80 | TCP / HTTP | Certbot ACME challenge (required only during cert issuance/renewal) |

---

## Openfire XMPP (Optional)

| Port | Protocol | Service |
|------|----------|---------|
| 5222 | TCP | XMPP client (unencrypted / STARTTLS) |
| 5223 | TCP | XMPP client (TLS) |
| 5269 | TCP | XMPP server-to-server federation |
| 7070 | TCP / HTTP | HTTP binding |
| 7443 | TCP / HTTPS | HTTPS binding |
| 7777 | TCP | Openfire TAK plugin |
| 9090 | TCP / HTTP | Openfire admin console |
| 9091 | TCP / HTTPS | Openfire admin console (TLS) |

---

## Firewall Configuration

The installation scripts configure `firewalld` automatically. To verify:

```bash
sudo firewall-cmd --list-all
```

Key rules applied by the scripts:

- `RL9_tak5.7r8_install.sh` opens ports 8089, 8443, 8446.
- `openfire_takChat_install.sh` opens ports 5222, 5223, 5269, 7070, 7443, 7777, 9090, 9091.
- `takserver_createLECerts.sh` opens port 80 for ACME challenges.

---

## Related Pages

- [[Home]]
- [[Shell Scripts]]
- [[TAKInstall Module]]
