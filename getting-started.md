# Getting Started with Agentic AI on Mac

A beginner-friendly guide to setting up your Mac for working with AI coding agents.

---

## What is Agentic AI?

Agentic AI tools are AI assistants that can **autonomously execute tasks** — not just suggest code, but actually run commands, edit files, create PRs, and iterate on problems. Think of them as a junior developer that lives in your terminal.

---

## Prerequisites

Before diving in, you should be comfortable with:

- Opening Terminal (⌘ + Space → type "Terminal")
- Basic file/folder navigation (`cd`, `ls`, `pwd`)
- What a text editor is (VS Code recommended)

---

## Step 1: Install Homebrew (Mac's Package Manager)

Homebrew lets you install developer tools with one command.

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify it works:

```bash
brew --version
```

---

## Step 2: Essential CLI Tools

### Git — Version Control

```bash
brew install git
```

Configure your identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

### GitHub CLI — Interact with GitHub from Terminal

```bash
brew install gh
gh auth login
```

### Node.js — Required by Many AI Tools

```bash
brew install node
```

### Python — Required by Many AI/ML Tools

```bash
brew install python
```

### VS Code — Code Editor

```bash
brew install --cask visual-studio-code
```

---

## Step 3: AI Agent Tools

### GitHub Copilot CLI

The agent you're reading about right now. Install via:

```bash
gh extension install github/gh-copilot
```

Usage:

```bash
gh copilot suggest "how to find large files in git history"
gh copilot explain "git rebase -i HEAD~3"
```

### Claude Code (Anthropic)

```bash
npm install -g @anthropic-ai/claude-code
```

Usage:

```bash
cd your-project
claude
```

### Cursor (AI Code Editor)

Download from [cursor.com](https://www.cursor.com/) or:

```bash
brew install --cask cursor
```

### Codex CLI (OpenAI)

```bash
npm install -g @openai/codex
```

---

## Step 4: API Keys

Most agent tools need API keys. Set them as environment variables in your shell profile (`~/.zshrc` on Mac):

```bash
# Add to ~/.zshrc
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
```

Then reload:

```bash
source ~/.zshrc
```

> ⚠️ **Never commit API keys to git.** Use `.env` files and add them to `.gitignore`.

---

## Step 5: Your First Agentic Workflow

### Example: Use an AI agent to build something

```bash
# 1. Create a project folder
mkdir ~/Play/my-first-agent-project
cd ~/Play/my-first-agent-project

# 2. Initialise git
git init

# 3. Start your AI agent (e.g., Claude Code)
claude

# 4. Ask it to do something
#    "Create a Python script that fetches the weather for Sydney
#     and prints it to the terminal"
```

The agent will:
- Create the file
- Write the code
- Suggest how to run it
- Fix errors if any

---

## Key Concepts to Understand

| Concept | What It Means |
|---|---|
| **Prompt** | The instruction you give the AI |
| **Context** | Files/code the AI can see and reference |
| **Tool use** | When the AI runs commands (bash, file edits, etc.) |
| **Iteration** | The AI tries → checks result → fixes → repeats |
| **Guardrails** | Limits on what the AI can do without asking you |

---

## Tips for Working with AI Agents

1. **Be specific** — "Add input validation to the email field in signup.ts" beats "fix the form"
2. **Start small** — Let it do one thing at a time, verify, then continue
3. **Review everything** — Agents make mistakes. Always read what they produce
4. **Use git** — Commit before asking an agent to make big changes (easy rollback)
5. **Provide context** — Point agents at relevant files, docs, or error messages
6. **Iterate** — If the first result isn't right, tell it what's wrong and let it try again

---

## Useful Terminal Commands to Know

```bash
# Navigation
cd ~/Play/my-project    # go to a folder
ls -la                  # list files (including hidden)
pwd                     # show current path

# Git basics
git status              # what's changed?
git add .               # stage all changes
git commit -m "msg"     # save a snapshot
git push                # upload to GitHub
git pull                # download latest

# Process management
ctrl+c                  # stop a running command
ctrl+z                  # suspend a command
jobs                    # list suspended commands

# File operations
cat file.txt            # view a file
mkdir new-folder        # create a folder
rm file.txt             # delete a file (careful!)
```

---

## Recommended Learning Path

1. ✅ Install tools (this guide)
2. 📖 Learn basic git ([git-scm.com/book](https://git-scm.com/book))
3. 🧪 Try one AI agent on a small personal project
4. 🔁 Practice the loop: prompt → review → iterate
5. 🚀 Use agents on real work tasks

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `command not found` | Run `brew install <tool>` or check your PATH |
| `permission denied` | Prefix with `sudo` or fix file permissions |
| Agent can't see my files | Make sure you're in the right directory (`pwd`) |
| API key errors | Check `echo $ANTHROPIC_API_KEY` — is it set? |
| Git push rejected | Run `git pull --rebase` first, then push again |

---

## What's Next?

Once you're comfortable with the basics:

- Explore **MCP (Model Context Protocol)** — lets agents use external tools
- Try **multi-agent workflows** — agents that delegate to other agents
- Build your own **custom instructions** (CLAUDE.md / AGENTS.md files)
- Set up **CI/CD agents** that fix PRs and respond to reviews automatically

---

*Happy hacking! 🤖*
