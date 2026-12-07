# Docker Usage

Run the Next.js frontend with Docker while keeping `node_modules` and `.next` build artifacts inside named Docker volumes so local edits hot-reload cleanly.

## Prerequisites

- Docker Desktop / Docker Engine running

---

## Development Mode (Hot-Reload)

```bash
cd Multi-Agent-System-Frontend
docker compose up frontend
```

- Code changes hot-reload immediately in the Next.js dev server at `http://localhost:3000`.
- Press `Ctrl+C` to stop.

---

## Standalone Docker Commands

Build the image from the repository root:

```bash
docker build -t mas-frontend:latest .
```

Populate the named dependency and build volumes:

```bash
# Linux / macOS
docker run --rm -it -v "${PWD}:/app" -v mas-node-modules:/app/node_modules -v mas-next:/app/.next -w /app node:20-alpine sh -c "npm install -g pnpm && pnpm install --no-frozen-lockfile && pnpm build"

# Windows PowerShell
docker run --rm -it -v "${PWD}:/app" -v mas-node-modules:/app/node_modules -v mas-next:/app/.next -w /app node:20-alpine sh -c "npm install -g pnpm && pnpm install --no-frozen-lockfile && pnpm build"
```

Run the production container:

```bash
docker run --rm -it -p 3000:3000 -v "${PWD}:/app" -v mas-node-modules:/app/node_modules -v mas-next:/app/.next mas-frontend:latest
```

---

## Cleanup

```bash
docker compose down
docker volume rm mas-node-modules mas-next
```
