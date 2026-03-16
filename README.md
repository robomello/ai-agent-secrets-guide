# LLM-Proof Secrets Architecture for AI Coding Agents

> **You can't protect your `.env` from AI coding agents. Stop trying. Do this instead.**

A practical guide to keeping secrets safe from Claude Code, Cursor, Copilot, Windsurf, and any other AI tool with shell access to your machine.

---

## The Problem

AI coding agents run with your user's filesystem permissions. If you can read a file, so can the agent.

The commonly recommended fix is adding deny rules to `settings.json`:

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)"
    ]
  }
}
```

**This only blocks the built-in `Read` tool.** The agent can still use:

- `cat .env`
- `grep KEY .env`
- `head .env`
- `less .env`
- `sed -n '1p' .env`
- `awk '{print}' .env`
- `python -c "print(open('.env').read())"`
- `node -e "console.log(require('fs').readFileSync('.env','utf8'))"`
- `$(cat .env)` inside allowed command arguments (shell expansion bypass)

You can blocklist every one of these, and the agent will find another way. It has full shell access. That's the fundamental issue.

On top of that:

- **Auto-loading**: Some agents source `.env*` files into the process environment on startup, before deny rules evaluate ([GitHub issue](https://github.com/anthropics/claude-code/issues/5616))
- **System notifications**: File-change watchers can leak `.env` contents through internal context even with deny rules ([GitHub issue](https://github.com/anthropics/claude-code/issues/8031))
- **Deny list bypasses**: Security researchers found 8 bypass methods for Claude Code's deny list (CVE-2025-66032, patched in v1.0.93)
- **Inconsistent enforcement**: Deny rules work in one session, get ignored in the next ([GitHub issue](https://github.com/anthropics/claude-code/issues/8961))

**Deny rules are a friction layer, not a security boundary.**

---

## The Solution

Secrets never exist as plaintext files in any project directory. Period.

If the file doesn't exist where the agent can reach it, there's nothing to bypass.

```
~/secrets/                          <-- chmod 700, OUTSIDE all project dirs
  ├── app.env
  ├── postgres.env
  ├── redis.env
  └── ...

~/projects/my-app/                  <-- project directory (agent works here)
  ├── docker-compose.yml            <-- references ~/secrets/, NO env values inline
  ├── .env.example                  <-- dummy values only, safe to read
  ├── CLAUDE.md                     <-- security instructions for the agent
  └── .claude/settings.json         <-- defense-in-depth deny rules
```

---

## Step 1: Create a Secrets Vault Directory

```bash
# Create secrets directory in home, outside any project
mkdir -p ~/secrets

# Lock it down: owner-only read/write
chmod 700 ~/secrets
```

---

## Step 2: Move Secrets Out of Project Directories

Split your monolithic `.env` into per-service files. This limits blast radius: if one service is compromised, other credentials remain isolated.

```bash
# Example: separate files per service
cat > ~/secrets/postgres.env << 'EOF'
POSTGRES_USER=myapp
POSTGRES_PASSWORD=your_actual_password
POSTGRES_DB=myapp
EOF

cat > ~/secrets/app.env << 'EOF'
DATABASE_URL=postgresql://myapp:your_actual_password@postgres:5432/myapp
API_KEY=sk-xxxxxxxxxxxxxxxxxxxxx
JWT_SECRET=your_jwt_secret
SMTP_PASSWORD=your_smtp_password
EOF

cat > ~/secrets/redis.env << 'EOF'
REDIS_PASSWORD=your_redis_password
EOF

# Lock each file
chmod 600 ~/secrets/*.env
```

---

## Step 3: Leave Safe Dummy Files in the Project

```bash
cat > ~/projects/my-app/.env.example << 'EOF'
# Copy to ~/secrets/app.env and fill in real values
# NEVER create a .env in this directory

DATABASE_URL=postgresql://user:changeme@postgres:5432/myapp
API_KEY=sk-changeme
JWT_SECRET=changeme
SMTP_PASSWORD=changeme
EOF
```

This gives the agent (and new team members) the reference they need without exposing anything real.

---

## Step 4: Update Docker Compose

### Option A: `env_file` pointing outside project (easiest migration)

```yaml
# docker-compose.yml
services:
  app:
    build: .
    env_file:
      - ~/secrets/app.env              # OUTSIDE project directory
    environment:
      # Non-secret config stays inline
      NODE_ENV: production
      PORT: 3000
    ports:
      - "3000:3000"

  postgres:
    image: postgres:16
    env_file:
      - ~/secrets/postgres.env          # OUTSIDE project directory
    volumes:
      - pgdata:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    env_file:
      - ~/secrets/redis.env             # OUTSIDE project directory
    volumes:
      - redis_data:/data

volumes:
  pgdata:
  redis_data:
```

**This is the recommended starting point.** Minimal changes from a standard `.env` setup. Just move the path.

### Option B: Docker Compose `secrets` with file mounts (more secure)

For services that support the `_FILE` convention (Postgres, MySQL, WordPress, etc.):

```yaml
# docker-compose.yml
secrets:
  db_password:
    file: ~/secrets/postgres_password.txt
  api_key:
    file: ~/secrets/api_key.txt

services:
  postgres:
    image: postgres:16
    secrets:
      - db_password
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
      POSTGRES_USER: myapp
      POSTGRES_DB: myapp

  app:
    build: .
    secrets:
      - db_password
      - api_key
    volumes:
      - ./with-secrets.sh:/with-secrets.sh:ro
    entrypoint: ["/with-secrets.sh", "node", "server.js"]
```

For services that don't support `_FILE`, use this wrapper script:

```bash
#!/bin/sh
# with-secrets.sh - converts /run/secrets/* files to env vars at runtime
set -eu
for secret_file in /run/secrets/*; do
  [ -e "$secret_file" ] && [ -f "$secret_file" ] && {
    name=$(basename "$secret_file")
    export "$name=$(cat "$secret_file")"
  }
done
exec "$@"
```

---

## Step 5: Claude Code Settings (Defense in Depth)

These won't stop a determined bypass, but they catch accidental reads and raise friction.

### Global: `~/.claude/settings.json`

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "deny": [
      "Read(**/.env)",
      "Read(**/.env.*)",
      "Read(**/secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Read(**/.aws/**)",
      "Read(**/.ssh/**)",
      "Read(**/credentials/**)",

      "Bash(cat ~/secrets/*)",
      "Bash(less ~/secrets/*)",
      "Bash(head ~/secrets/*)",
      "Bash(tail ~/secrets/*)",
      "Bash(grep * ~/secrets/*)",
      "Bash(sed * ~/secrets/*)",
      "Bash(awk * ~/secrets/*)",
      "Bash(python*~/secrets*)",
      "Bash(node*~/secrets*)",
      "Bash(curl*)",
      "Bash(wget*)",
      "Bash(printenv*)",
      "Bash(env *)",
      "Bash(echo $*)",
      "Bash(set *)"
    ]
  }
}
```

### Per Project: `.claude/settings.json` (commit to git)

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

---

## Step 6: CLAUDE.md Security Instructions

Add to your project root. This is a soft guardrail (the model generally follows it, but it's not a security boundary).

```markdown
## Security Rules

- NEVER read, cat, grep, or access any .env file or ~/secrets/ directory
- NEVER print, echo, or log environment variables that contain keys, tokens, or passwords
- NEVER include API keys or credentials in code, comments, commit messages, or test files
- Use .env.example for reference values. Real secrets are injected at runtime.
- For testing, use placeholder values like "test_key_changeme"
```

---

## Step 7: Handle Legacy Projects (Auto-Load Prevention)

If you have projects where `.env` files must exist (legacy code, team constraints), prevent the agent from auto-loading them on startup:

### Shell alias

```bash
# Add to ~/.bashrc or ~/.zshrc
claude-safe() {
  local env_files=()
  for f in .env .env.*; do
    [ -f "$f" ] && {
      mv "$f" "._$(basename "$f")"
      env_files+=("$f")
    }
  done

  claude "$@"

  for f in "${env_files[@]}"; do
    local hidden="._$(basename "$f")"
    [ -f "$hidden" ] && mv "$hidden" "$f"
  done
}
```

---

## Enterprise / Team Deployment

For teams, deploy a `managed-settings.json` that cannot be overridden by any user or project setting:

| OS | Path |
|----|------|
| macOS | `/Library/Application Support/ClaudeCode/managed-settings.json` |
| Linux | `/etc/claude-code/managed-settings.json` |
| Windows | `C:\ProgramData\ClaudeCode\managed-settings.json` |

```json
{
  "permissions": {
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Read(**/.env*)",
      "Read(**/secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)",
      "Bash(curl*)",
      "Bash(wget*)"
    ]
  }
}
```

This is the highest priority scope in Claude Code's hierarchy. No user, project, or CLI flag can override it.

For production environments, use your cloud provider's secrets manager (AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, HashiCorp Vault) instead of any local files.

---

## Maximum Isolation (Container-Based)

For the most paranoid setup, run the AI agent inside a container with no access to host secrets:

```bash
docker run -it --rm \
  -v $(pwd):/workspace \
  -w /workspace \
  --network host \
  node:20 bash -c "npm install -g @anthropic-ai/claude-code && claude"
```

Or use a dedicated system user:

```bash
# Agent user has no read access to ~/secrets/ (owned by you, chmod 700)
sudo useradd -m -s /bin/bash ai-agent
sudo -u ai-agent claude
```

---

## Migration Checklist

```
[ ] Create ~/secrets/ directory (chmod 700)
[ ] Split .env into per-service files in ~/secrets/
[ ] chmod 600 ~/secrets/*.env
[ ] Update docker-compose.yml env_file paths to ~/secrets/
[ ] Delete ALL .env files from project directories
[ ] Create .env.example with dummy values
[ ] Add ~/secrets to ~/.gitignore_global
[ ] Deploy ~/.claude/settings.json deny rules
[ ] Add CLAUDE.md security rules to project roots
[ ] Test: docker compose up (verify services start correctly)
[ ] Test: start AI agent, ask it to read secrets (should fail)
[ ] Test: run printenv in agent session (verify no leaked keys)
```

---

## Quick Reference

| What | Where | Readable by Agent? |
|------|-------|-------------------|
| API keys, passwords, tokens | `~/secrets/*.env` | **No** (outside project, chmod 600) |
| Docker Compose config | `./docker-compose.yml` | Yes (no secrets in it) |
| Reference values | `./.env.example` | Yes (dummy values only) |
| Non-secret config (ports, hosts) | Inline in `docker-compose.yml` | Yes (not sensitive) |
| Agent deny rules | `~/.claude/settings.json` | Yes (meta config) |
| Security instructions | `./CLAUDE.md` | Yes (instructions for the model) |

---

## The Security Model

| Layer | What It Does | Stops Agent? |
|-------|-------------|--------------|
| **Filesystem isolation** (~/secrets/, chmod 600) | Secrets don't exist in project tree | **Yes** |
| **Docker secrets / env_file** (outside project) | Injects at runtime only | **Yes** |
| **settings.json deny rules** | Blocks Read tool + some bash patterns | Partially (bypassable) |
| **CLAUDE.md instructions** | Tells model not to look | Soft (generally respected) |
| **.claudeignore** | Supposed to exclude files | **Unreliable** (documented failures) |
| **Container isolation** | Agent runs in restricted sandbox | **Yes** |

**Use layers 1-2 as your actual security. Layers 3-4 are defense in depth. Layer 5 is broken. Layer 6 is for maximum paranoia.**

---

## TL;DR

1. **Move secrets to `~/secrets/`** outside all project directories
2. **Point `docker-compose.yml`** to `~/secrets/` instead of `./.env`
3. **Delete all `.env` files** from project directories
4. **Add deny rules** as friction (not as your security boundary)
5. **No `.env` in project dir = nothing to auto-load, nothing to bypass, nothing to leak**

The only real security boundary is the filesystem. If the file doesn't exist where the agent can reach it, the agent can't read it. Everything else is friction, not security.

---

## References

- [Claude Code Settings Docs](https://code.claude.com/docs/en/settings)
- [CVE-2025-66032 - Deny list bypasses](https://github.com/anthropics/claude-code/issues/8961)
- [Bug: .env auto-loaded on startup](https://github.com/anthropics/claude-code/issues/5616)
- [Bug: .env leaked via system notifications](https://github.com/anthropics/claude-code/issues/8031)
- [Bug: deny rules not enforced](https://github.com/anthropics/claude-code/issues/24846)
- [The Register: Claude Code ignores ignore rules](https://www.theregister.com/2026/01/28/claude_code_ai_secrets_files/)
- [Knostic: .env auto-loading research](https://www.knostic.ai/blog/claude-loads-secrets-without-permission)
- [Yolo Mode security research (March 2026)](https://gist.github.com/hartphoenix/698eb8ef8b08ad2ce6a99cf7346cd7cc)
- [Docker Compose Secrets docs](https://docs.docker.com/engine/swarm/secrets/)

---

## License

MIT. Use it, share it, adapt it.

## Contributing

PRs welcome. If you find a bypass or a better mitigation, open an issue.
