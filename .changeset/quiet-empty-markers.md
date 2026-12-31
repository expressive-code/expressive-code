---
'@expressive-code/plugin-text-markers': patch
'expressive-code': patch
'rehype-expressive-code': patch
'astro-expressive-code': patch
---

Fixes empty text markers like `mark=""` making the build run out of memory. Empty strings are now ignored.
