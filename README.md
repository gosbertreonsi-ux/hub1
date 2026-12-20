# hub1

## Architecture and flow

```mermaid
flowchart LR
N0["React App"] --> N1["Feed and discovery components"] --> N2["Local UI state"]
```

## Actual selected project structure

```text
hub1/
src/{App.tsx,components/,data/,index.css,main.tsx,types.ts,utils/}
.env.example
.gitignore
bun.lock
index.html
metadata.json
package.json
package-lock.json
tsconfig.json
vite.config.ts
README.md
```

Braces group actual siblings; unexpanded directories omitted.

## Engineering findings

App imports chat, reels, moderation, subscription and auth UI. Backend integration not established. Review privacy, moderation, real authentication and client API key exposure. Bind dev server to loopback.

## Local verification

Use compatible maintained Node.js and isolated test data.

```powershell
npm.cmd ci
npm.cmd run lint
npm.cmd run build
npm.cmd run dev -- --host 127.0.0.1
```

Review security findings before startup or deployment. No verified public URL. Genuine screenshots and runtime verification pending; no application changes made.
