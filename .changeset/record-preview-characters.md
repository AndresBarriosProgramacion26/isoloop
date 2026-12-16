---
'@isoloop/devtools': patch
'@isoloop/protocol': patch
'isoloop': patch
---

Devtools and the MCP record tools now describe the record preview limit as 2,048 characters, not 2 KB. The protocol counts UTF-16 code units. The full byte size and the shorter 240-character glance in the Messages view are unchanged.
