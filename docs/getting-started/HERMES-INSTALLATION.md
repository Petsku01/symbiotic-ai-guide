# Hermes Installation Guide

## Validated against

- **Validation basis:** [docs/VALIDATION-BASIS.md](../VALIDATION-BASIS.md)
- **Hermes docs/config assumptions:** 2026-07 baseline
- **Last validated:** 2026-07-01

> **Command drift guard:** validated against the 2026-07 baseline (Hermes v0.21.x,
> config_version 30). Hermes moves fast — if a command differs on your installed
> version, run `hermes --help` or `hermes <subcommand> --help` for the current CLI surface.

This guide walks through installing Hermes from scratch on different operating systems. Hermes is the foundation that enables symbiotic AI partnerships.

## What is Hermes?

Hermes is an AI gateway that provides:
- Multi-model AI access (Ollama Cloud, OpenAI, local models)
- Persistent memory and identity systems
- Tool access for file operations, web browsing, system commands
- Multi-channel communication (Telegram, Discord, Slack, WhatsApp, Signal, Email, SMS, Matrix, and more)
- Agent-to-agent collaboration capabilities

## Prerequisites

- **Node.js 18+** (Node.js runtime)
- **Git** (for installation and updates)
- **Terminal/Command Line** access
- **Text Editor** (VS Code, nano, vim, etc.)

## Installation Methods

> **Fix 16.10 (Sol-audit P0):** aiemmat npm-metodit olivat VÄÄRIN — npm-paketti
> `hermes` on kokonaan eri projekti (0.4.x, ei Nousin). Aito asennus =
> **PyPI `hermes-agent`** (versiot 0.13…0.19.0) tai git-clone + venv.

### Method 1: PyPI Installation (Recommended)

This installs Hermes from the official PyPI package `hermes-agent`:

```bash
# Recommended: isolated venv (avoids system python pollution) — Hermes is
# fast-moving; an isolated env makes updates safe.
python3 -m venv ~/.hermes-venv
source ~/.hermes-venv/bin/activate
pip install hermes-agent

# Verify installation
hermes --version

# Show available commands
hermes --help
```

**Pros:** Simple, official channel, version-pinnable (`==0.19.0`)
**Cons:** None known — this is the distribution channel the project uses

### Method 2: Git Clone + venv Installation

For development or customization (this is how production deployments run):

```bash
# Clone the repository
git clone https://github.com/nousresearch/hermes-agent.git
cd hermes-agent

# Create and activate a virtualenv
python3 -m venv venv
source venv/bin/activate

# Install the package in editable mode (deps + CLI)
pip install -e.

# Verify installation
hermes --version
```

For development, the repo's own venv conventions apply (`source.venv/bin/activate`
if present). Updates: `git pull` + `pip install -e.` again.

**Pros:** Full source access, customization, matches production installs
**Cons:** Manual updates; pin your checkout when stability matters

**Never use:** `npm install -g hermes` — that package is unrelated (0.4.x,
different project). The `hermes` name on npm has no connection to Nous Research.

## Platform-Specific Setup

### Linux (Ubuntu/Debian)

```bash
# Update system packages
sudo apt update

# Install Python 3.11+, git, build essentials
sudo apt-get install -y python3.11 python3.11-venv python3-pip git

# Install Hermes (isolated venv — recommended)
python3 -m venv ~/.hermes-venv
source ~/.hermes-venv/bin/activate
pip install hermes-agent

# Verify installation
hermes --version
```

### macOS

```bash
# Install Homebrew if not present
# Official Homebrew installer (verified domain: raw.githubusercontent.com/Homebrew/)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python and Git
brew install python git

# Install Hermes (isolated venv — recommended)
python3 -m venv ~/.hermes-venv
source ~/.hermes-venv/bin/activate
pip install hermes-agent

# Verify installation
hermes --version
```

### Windows

**Install Python 3.11+ from python.org** (tick "Add to PATH"), then in PowerShell:

```powershell
python -m venv $HOME\.hermes-venv
$HOME\.hermes-venv\Scripts\Activate.ps1
pip install hermes-agent
hermes --version
```

> Note: Hermes runs cross-platform, but the richest surface (gateway, daemon
> tooling, systemd units) is Linux-first. Linux (non-WSL) works well on Windows.

**Option B: Using Windows Subsystem for Linux (Linux (non-WSL))**

```bash
# Enable Linux (non-WSL) and install Ubuntu
wsl --install

# Restart and open Ubuntu terminal
# Follow Linux installation steps above
```

### Docker Installation

For containerized deployment:

```bash
# Pull Hermes Docker image (if available)
docker pull hermes/hermes:latest

# Or build from source
git clone https://github.com/nousresearch/hermes-agent.git
cd hermes
docker build -t hermes.

# Run Hermes in container
docker run -d \
 --name hermes \
 -p 3000:3000 \
 -v $(pwd)/config:/app/config \
 -v $(pwd)/workspace:/app/workspace \
 hermes
```

## Initial Configuration

### 1. Create Configuration Directory

```bash
# Create Hermes config directory
mkdir -p ~/.hermes

# Create initial workspace
mkdir -p ~/.hermes/workspace
```

### 2. Generate Initial Config

```bash
# Generate default configuration
# Create ~/.hermes/config.yaml manually (or from your own template)

# This creates ~/.hermes/config.yaml
```

### 3. Basic Configuration

Edit `~/.hermes/config.yaml`:

```yaml
config_version: 30

model:
 default: glm-5.2:cloud
 provider: custom:ollama

providers: {}

gateway:
 host: localhost
 port: 3000
 bind: 127.0.0.1

agent:
 workspace: /home/username/.hermes/workspace
```

## Add AI Model Provider

You'll need API access to at least one AI provider:

### Ollama Cloud (Recommended)

```yaml
config_version: 30

model:
 default: glm-5.2:cloud
 provider: custom:ollama

providers: {}
```

Ollama Cloud models (GLM-5.2, Kimi K2.6, DeepSeek V4 Pro, Qwen 3.5)
are available automatically with the `custom:ollama` provider.

**Getting Ollama Cloud API key:**
1. Go to https://ollama.com/cloud
2. Create account and add billing
3. Generate API key in settings
4. Add credentials via: `hermes auth add`

### OpenAI Alternative

```yaml
model:
 default: gpt-5.4
 provider: openai-codex
```

### Local Models (Ollama)

For privacy and cost savings:

```bash
# Install Ollama
curl -fsSL https://ollama.com/install | sh

# Pull a model
ollama pull qwen2.5:3b
```

Add to `~/.hermes/config.yaml`:

```yaml
providers:
 ollama:
 type: openai
 base_url: http://127.0.0.1:11434/v1
 api_key: ollama
 models:
 - qwen2.5:3b
```

## Start Hermes

### Method 1: Direct Run

```bash
# Start Hermes gateway
hermes gateway start

# Check status
hermes gateway status

# View logs (check logs section for details)
# Log location varies by platform; run: hermes gateway --help
```

### Method 2: System Service (Linux)

```bash
# Install as systemd service
sudo hermes gateway install

# Enable auto-start
sudo systemctl enable hermes

# Start service
sudo systemctl start hermes

# Check status
sudo systemctl status hermes
```

### Method 3: Development Mode

```bash
# Start with verbose logging
hermes gateway start --verbose

# Or with file watching for config changes
# Config watch mode may vary by version; run: hermes gateway --help
```

## Verify Installation

### Check Gateway Status

```bash
hermes gateway status
```

Should show:
- Gateway running on configured port
- At least one agent configured
- Model provider accessible

### Test Basic Interaction

```bash
# Send test message to agent
# CLI chat command varies by version; use your configured channel/UI for a first test message
```

### Web Interface (Dashboard)

The Hermes Dashboard is available at http://localhost:9119 when the gateway is running.

```bash
# Open the dashboard in your browser
hermes dashboard
```

## Post-Installation Setup

### 1. Set Up Memory System

Follow the [LOCAL-EMBEDDINGS-SETUP.md](LOCAL-EMBEDDINGS-SETUP.md) guide to enable local memory.

### 2. Configure Identity Files

Use templates from [examples/](../../examples/) to create:
- `~/.hermes/workspace/IDENTITY.md`
- `~/.hermes/workspace/SOUL.md`
- `~/.hermes/workspace/USER.md`
- `~/.hermes/workspace/BOOTSTRAP.md`

### 3. Add Communication Channels

Configure Discord, Telegram, or other channels in `~/.hermes/config.yaml`:

```yaml
channels:
 discord:
 enabled: true
 token: your-discord-bot-token
 targetAgent: main
```

## Common Installation Issues

### Permission Errors

```bash
# Fix npm permission issues (Linux/Mac)
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules

# Or use npm prefix
npm config set prefix ~/.local
export PATH=~/.local/bin:$PATH
```

### Port Already in Use

```bash
# Find what's using port 3000
sudo lsof -i:3000

# Kill the process or change Hermes port
# Edit ~/.hermes/config.yaml:
gateway:
 port: 3001
```

### Node.js Version Issues

```bash
# Check Node.js version
node --version

# Should be 18.0.0 or higher
# Update if needed using nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 18
nvm use 18
```

### Configuration Not Loading

```bash
# Check config file location
# Config file is typically ~/.hermes/config.yaml (verify via: hermes config --help)

# Validate JSON syntax
cat ~/.hermes/config.yaml | python3 -m json.tool

# Reset to defaults
# Reset manually: back up then replace your config file from a known-good template
```

### API Key Issues

```bash
# Test API key manually (key stays in $OPENAI_API_KEY env — never inline)
curl -H "Authorization: Bearer ${OPENAI_API_KEY}" \
 -H "Content-Type: application/json" \
 https://api.openai.com/v1/models (or Ollama Cloud)

# Check Hermes logs for API errors
# Log location varies by platform; run: hermes gateway --help
```

## Updating Hermes

### PyPI Installation (Recommended)

```bash
# Update to latest version
pip install -U hermes-agent

# Check version
hermes --version
```

### Git Installation (development)

```bash
cd hermes-agent
git pull origin main
source venv/bin/activate # tai.venv
pip install -e. # editable-install: deps + CLI uudelleen
# (ei npm-buildia — projekti on Python-pohjainen)
```

## Security Considerations

### File Permissions

```bash
# Secure config directory
chmod 700 ~/.hermes
chmod 600 ~/.hermes/config.yaml
```

### API Key Security

- Never commit API keys to git repositories
- Use environment variables for production deployments
- Rotate API keys regularly
- Monitor API usage for unexpected activity

### Network Security

- Keep Hermes behind firewall if running on server
- Use HTTPS in production environments
- Consider VPN access for remote management
- Regular security updates for Node.js and dependencies

## Advanced Installation Options

### Reverse Proxy Setup (Nginx)

```nginx
server {
 listen 80;
 server_name your-domain.com;

 location / {
 proxy_pass http://localhost:3000;
 proxy_set_header Host $host;
 proxy_set_header X-Real-IP $remote_addr;
 proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
 proxy_set_header X-Forwarded-Proto $scheme;
 }
}
```

### Environment Variables

```bash
# Set via environment instead of config file
export HERMES_PORT=3000
export HERMES_HOST=localhost
export HERMES_WORKSPACE=/path/to/workspace

hermes gateway start
```

### Multiple Instances

```bash
# Run multiple Hermes instances using profiles
hermes profile create work
hermes profile create personal

# Use a profile and start gateway
hermes profile use work
hermes gateway start

# Switch to another profile
hermes profile use personal
hermes gateway start
```

See `hermes profile --help` for more details on managing profiles.

## Additional Features

Hermes v0.17.0 includes several powerful subsystems worth exploring after installation:

- **Skills** - Installable capability modules: `hermes skills list`, `hermes skills install <name>`
- **MCP Servers** - Model Context Protocol integrations: `hermes mcp add/remove/list/test`
- **Dashboard** - Web-based UI at http://localhost:9119: `hermes dashboard`
- **Profiles** - Isolated configurations for multiple use cases: `hermes profile create/use/list`
- **Credential Pools** - Manage multiple provider credentials: `hermes auth add/list/remove`
- **Fallback Providers** - Automatic failover between AI providers: `hermes fallback add/remove`
- **Curator** - Automated memory and workspace maintenance: `hermes curator status/run`
- **Cron Jobs** - Scheduled task execution: `hermes cron list/create/edit`

## Next Steps

After successful installation:

1. **Follow Configuration Guide** - [HERMES-CONFIGURATION.md](HERMES-CONFIGURATION.md)
2. **Set Up Local Memory** - [LOCAL-EMBEDDINGS-SETUP.md](LOCAL-EMBEDDINGS-SETUP.md)
3. **Read Philosophy Guide** - [docs/reference/KUU-AI-SETUP-GUIDE.md](../../docs/reference/KUU-AI-SETUP-GUIDE.md)
4. **Customize Identity** - Use [examples/](../../examples/) templates
5. **Test Interaction** - Start building your AI partnership!

## Getting Help

- **Hermes Documentation**: Check built-in help with `hermes --help` and `hermes <subcommand> --help`
- **GitHub Issues**: https://github.com/nousresearch/hermes-agent/issues
- **Community**: Join Hermes Discord or forums
- **Configuration Problems**: Review [docs/reference/FAQ.md](../../docs/reference/FAQ.md)

---

*Once Hermes is running, you're ready to build a symbiotic AI partnership! The technical foundation enables the relationship magic.*
