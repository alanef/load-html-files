# Dependency Audit: 1.2.1

**Date:** 2026-12-28T15:20:55Z
**Commit:** d36235c

| Tree | Policy | Exit | Result |
|---|---|---|---|
| plugin composer (no dev) | block | 0 | clean |
| root composer (tooling) | warn | 0 | clean |
| npm (dev env / build) | warn | 1 | advisories |

## plugin composer (no dev)
```
No security vulnerability advisories found.
```
## root composer
```
No security vulnerability advisories found.
```
## npm
```
### repository root (exit 1)
proxy-addr  1.1.0 - 2.0.7
Severity: critical
proxy-addr vulnerable to IP spoofing via IPv4-mapped IPv6 trust subnet - https://github.com/advisories/GHSA-jqcg-44mw-7w3h
fix available via `npm audit fix`
node_modules/proxy-addr

qs  2.2.5 - 6.16.0
Severity: moderate
qs array-limit bypass via bracket-key comma parsing - https://github.com/advisories/GHSA-x5fp-wj9c-mxmx
qs: Denial of Service via Attacker Controlled isBuffer - https://github.com/advisories/GHSA-4mjr-xmp4-gh2g
qs : qs.stringify with arrayFormat 'comma' throws an uncaught TypeError on array elements carrying a non-callable own toString (DoS) - https://github.com/advisories/GHSA-6pq8-jhm2-2vcw
fix available via `npm audit fix`
node_modules/qs

semver  7.0.0 - 7.8.5
Severity: moderate
node-semver has Regular Expression Denial of Service (ReDoS) in range parsing - https://github.com/advisories/GHSA-rfgr-cjwv-66j6
fix available via `npm audit fix`
node_modules/jsonwebtoken/node_modules/semver


ws  8.0.0 - 8.22.2
Severity: high
ws: Memory exhaustion DoS via unbounded automatic pong responses - https://github.com/advisories/GHSA-37g9-w4hg-h9qr
fix available via `npm audit fix`
node_modules/ws
  @php-wasm/node  0.1.18 - 3.1.68
  Depends on vulnerable versions of ws
  node_modules/@php-wasm/node
  @php-wasm/xdebug-bridge  2.0.2 - 3.1.68
  Depends on vulnerable versions of ws
  node_modules/@php-wasm/xdebug-bridge

24 vulnerabilities (10 moderate, 10 high, 4 critical)

To address issues that do not require attention, run:
  npm audit fix

To address all issues (including breaking changes), run:
  npm audit fix --force

```
