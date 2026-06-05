---
'@modelcontextprotocol/core': patch
---

Fix `UriTemplate.match()` returning `null` for multi-variable path expressions like `{userId,format}`. The match regex now emits one comma-separated capture group per variable (mirroring `expand()`), so resources registered with multi-variable URI templates route correctly
instead of silently never matching.
