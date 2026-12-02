---
'@composio/core': patch
---

Use the shared `getExtensionFromMimeType` helper from `./mime` in `fileUtils.node.ts` so tool-output downloads and URL uploads map `application/octet-stream` and extensionless MIME types to `.bin` consistently with session file mounts.
