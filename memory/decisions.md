# Decisions Log

## Decision Template

### Date
YYYY-MM-DD

### Decision
Describe decision

### Reason
Why this decision was made

### Date
2026-11-28

### Decision
Added `ALLOWED_DOMAINS` (`["music.youtube.com"]`) in `background.js` generating priority-2 `declarativeNetRequest` `allow` rules (`||${domain}^`) alongside priority-1 `redirect` rules.

### Reason
`youtube.com` uses `urlFilter: "||youtube.com"`, which blocks all subdomains including `music.youtube.com`. Using a higher-priority `allow` rule exempts `music.youtube.com` without unblocking `youtube.com` itself.
