# Installation

Complete installation guide for marktoflow.

---

## Method 1: Install from npm (Recommended)

```bash
npm install -g marktoflow
```

- Fast installation from official npm package
- Easy updates with `npm update -g marktoflow`

## Method 2: Use npx (No Installation)

```bash
npx marktoflow version
npx marktoflow init
npx marktoflow run workflow.md
```

- No installation required
- Always runs the latest version
- Great for CI/CD environments

## Method 3: Install from GitHub

```bash
npm install -g github:marktoflow/marktoflow#main
```

- Latest unreleased features
- Requires git

## Method 4: Install from Source

```bash
git clone https://github.com/marktoflow/marktoflow.git
cd marktoflow
npm install -g pnpm
pnpm install
pnpm build
cd packages/cli
npm link
marktoflow version
```

---

## Verifying Installation

```bash
marktoflow version    # Check version
marktoflow --help     # Available commands
marktoflow doctor     # Check environment
```

## PATH Configuration

If `marktoflow` command is not found:

```bash
# Find npm's global bin directory
npm bin -g

# Add to PATH (bash/zsh)
export PATH="$PATH:$(npm bin -g)"

# Add to ~/.bashrc or ~/.zshrc to persist
```

### Common PATH Locations

| Platform | Typical Path |
|----------|-------------|
| macOS/Linux | `/usr/local/bin` |
| macOS/Linux | `~/.npm-global/bin` |
| nvm users | `~/.nvm/versions/node/vX.X.X/bin` |
| Windows | `C:\Users\<username>\AppData\Roaming\npm` |

## Troubleshooting

### "command not found: marktoflow"

npm's global bin directory is not in PATH. See PATH Configuration above, or use `npx marktoflow` instead.

### "npm ERR! code EACCES" (Permission Denied)

```bash
# Option 1: Use npx (recommended)
npx marktoflow version

# Option 2: Configure npm user directory
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH="$PATH:$HOME/.npm-global/bin"
npm install -g marktoflow
```

### "Module not found" errors

```bash
npm install -g --force marktoflow
```

## Uninstallation

```bash
npm uninstall -g marktoflow
rm -rf ~/.marktoflow  # Optional: remove config
```

## System Requirements

- Node.js 18 or higher
- npm 7+ (for workspaces support)
