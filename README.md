# Overseerr / Jellyseerr / Seer auth parser for Wazuh

**Decoders** and **rules** so Wazuh can ingest and analyze **authentication
events** from **Overseerr** and its forks **Jellyseerr** and **Seer**, parsed
straight from the app's own log file.

## What's included

| File | Purpose |
|------|--------|
| `wazuh/decoders/overseerr_decoders.xml` | Parse `Failed sign-in attempt` and `[Auth]: Successfully ...` log lines |
| `wazuh/rules/overseerr_rules.xml` | Successful auth, failed sign-in, brute-force correlation |
| `wazuh/ossec-overseerr.conf.snippet` | Example `localfile` (and `remote`) config |
| `tests/sample_logs.txt` | Sample lines for `wazuh-logtest` |

## Log format

Overseerr, Jellyseerr and Seer share the same Winston-based logger and write a
human-readable app log (default `.../config/logs/overseerr.log`, rotated daily
as `overseerr-YYYY-MM-DD.log`). The relevant lines look like:

```
<ts> [info][Auth]: Failed sign-in attempt {"ip":"<ip>","email":"<email>"}
<ts> [debug][Auth]: Successfully logged in user {"userId":<n>}
```

Fields extracted on a failed sign-in are `srcip` and `dstuser` (the attempted
email or username, when logged). Successful events include `seer_action` and
`seer_userid`.

The decoders are **content-based**: they match on the message text, not on a
syslog program name, so the lines decode **without** a leading
`Mon DD HH:MM:SS host` syslog header. A leading `::ffff:` on IPv4-mapped IPv6
source addresses is stripped so `srcip` is the bare IPv4 address.

> **Note - successful logins need debug logging.** Overseerr / Jellyseerr emit
> `Successfully logged in/out user {"userId":N}` at **debug** level
> (`[debug][Auth]: ...`). Rule `110600` only fires when the app log level
> includes debug, which is the **default** in many deployments
> (`LOG_LEVEL=debug`). If you raise the log level to `info`, successful logins
> disappear from the log; failed sign-in attempts are logged regardless.

## Rules

| Rule ID | Level | Detects | MITRE |
|---------|-------|---------|-------|
| 110600 | 3 | Successful auth (login / logout / authenticated / signed in) — debug level | — |
| 110601 | 6 | Failed sign-in attempt, including Quick Connect | T1078 |
| 110602 | 10 | Brute force (5 fails / 120 s, same IP) | T1110 |

Rule IDs use a dedicated **110600-110602** block to avoid clashes with other
rulesets.

## Deployment

```bash
sudo cp wazuh/decoders/overseerr_decoders.xml /var/ossec/etc/decoders/
sudo cp wazuh/rules/overseerr_rules.xml       /var/ossec/etc/rules/
sudo systemctl restart wazuh-manager
```

Then have a Wazuh agent (on the Overseerr / Jellyseerr / Seer host) tail the app
log by adding a `<localfile>` for the log directory — see
`wazuh/ossec-overseerr.conf.snippet`:

```xml
<localfile>
  <log_format>syslog</log_format>
  <location>/app/config/logs/overseerr-*.log</location>
</localfile>
```

Adjust the path to your install (Docker default is `/app/config/logs/`; a
host-mounted config volume lives wherever you mounted it). The glob keeps
following the current daily-rotated file.

## Testing

```bash
/var/ossec/bin/wazuh-logtest
```

Paste, for example:

```
2026-07-09T12:10:00.000Z [info][Auth]: Failed sign-in attempt {"ip":"203.0.113.10","email":"attacker@example.com"}
```

Expected: decoder `overseerr`, rule **110601** (authentication_failed, T1078)
with `srcip=203.0.113.10` and `dstuser=attacker@example.com`.

Or a successful login (needs debug-level logging):

```
2026-07-09T12:00:00.000Z [debug][Auth]: Successfully logged in user {"userId":1}
```

Expected: decoder `overseerr-auth`, rule **110600** (authentication_success).

The failed-auth decoder handles IPv4 and IPv6, including IPv4-mapped addresses.
It captures the source independently of the optional email or username, so an
IP-only record can still contribute to source-based correlation. The failure
rule covers Seerr's Quick Connect authentication errors and sign-in denials,
including the `jellyfinUsername` field when present.

See `tests/sample_logs.txt` for the full set, including how to trigger the
brute-force correlation (`110602`).

## Compatibility

- Wazuh 4.x (uses `pcre2`).
- **Overseerr** and its forks **Jellyseerr** and **Seer** — they share the same
  logger and `[Auth]` message format, so the same decoders and rules apply to
  all three.

## License

MIT — see [LICENSE](LICENSE).
