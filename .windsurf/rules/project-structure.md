---
trigger: always_on
---

Follow the rules about routing and project structure described below.

- The project uses App Router with `/src` directory.
- Prefer using `kebab-case` for file naming over any other pattern.
- In the source folder there is `proxy.ts`, which executes provided function before every incoming request.