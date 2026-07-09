# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- Initial release: Overseerr / Jellyseerr / Seer authentication decoders and
  rules for Wazuh.
- **Decoders** `overseerr` / `overseerr-auth`: content-based parsers for the
  `Failed sign-in attempt {"ip":...,"email":...}` and
  `[Auth]: Successfully logged in/out user {"userId":N}` app-log lines. Lines
  decode without a syslog header; a leading `::ffff:` on IPv4-mapped IPv6
  source addresses is stripped.
- **Rules 110600-110602**:
  - Successful auth (`110600`) — login / logout / authenticated / signed in,
    emitted at debug level.
  - Failed sign-in attempt (`110601`, T1078).
  - Brute force (`110602`, T1110): 5 failures / 120 s from the same source IP.
- Dedicated rule ID block **110600-110602**.
- Documentation of the debug-level caveat: successful logins are only logged
  when the app log level includes debug (the default in many deployments).
- `tests/sample_logs.txt`, `wazuh/ossec-overseerr.conf.snippet`, MIT LICENSE,
  .gitignore.
