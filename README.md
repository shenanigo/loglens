# LogLens

Client-side triage for web access logs. Drop an IIS W3C, Apache or Nginx log and see what is worth a closer look.

**Live:** https://shenanigo.github.io/loglens/

## What it does

- **Parses** IIS W3C (needs the `#Fields:` header) and Apache/Nginx common and combined formats
- **Overview:** timeline in UTC, top client IPs, paths, user agents and status codes
- **Flags:** path traversal, command execution, SQL and script injection, JNDI strings, file probes, scanner user agents, possible webshell POSTs, unusual methods, long queries, 401/403 and 404 bursts
- **Pivot:** click to filter, open the raw line, copy public IPs for IOCLens, export CSV

## Privacy and safety

Logs are processed in the browser and never uploaded. A Content Security Policy sets `connect-src 'none'`; the only external resource is the web font. Log content is rendered with `textContent` only, and CSV cells are guarded against formula injection.

## Limits

The rules are simple pattern matches for triage. Expect false positives, and do not read "no finding" as "clean". POST bodies and headers that are not logged cannot be checked. Times in IIS logs are taken as UTC. Very large files may freeze the tab.

## Part of the Lens toolset

[ThreatLens](https://threatlens-pied.vercel.app/), [IOCLens](https://shenanigo.github.io/ioclens/), [SyntaxLens](https://shenanigo.github.io/syntaxlens/) and LogLens. More at [shenanigo.github.io](https://shenanigo.github.io/).
