# 🚀 Claude Code + Ollama Setup Guide

A complete guide to running **Claude Code locally with Ollama**, switching models, and integrating other AI providers.

---

## 🛠️ The Fix (Important)

If Claude Code isn't working correctly:

> The issue was caused by `~/.claude/settings.json` pointing to `localhost:4000`.

✅ Fix: Update it to use Ollama's default port:

```json
"http://localhost:11434"
```

---

## ⚙️ Initial Setup (Fresh Install)

### 1. Install Claude Code

```bash
curl -fsSL https://claude.ai/install.sh | bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc && source ~/.zshrc
```

---

### 2. Install & Verify Ollama

* Download: https://ollama.com/download
* On Mac, Ollama auto-starts

Verify it's running:

```bash
curl http://localhost:11434
```

---

### 3. Configure Claude Code to Use Ollama

```bash
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:11434",
    "ANTHROPIC_API_KEY": "ollama",
    "API_TIMEOUT_MS": "300000",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "permissions": {
    "defaultMode": "default"
  },
  "skipAutoPermissionPrompt": true
}
EOF
```

---

### 4. Pull Model & Run

```bash
ollama pull gemma4
claude --model gemma4
```

---

## 🔄 Switching Models

### Pull Models

```bash
ollama pull gemma4
ollama pull qwen3.5
ollama pull llama3.3
```

### Run Models

```bash
claude --model gemma4
claude --model qwen3.5
claude --model llama3.3
```

### Switch Inside CLI

```bash
/model gemma4
```

---

## 🧠 Local Ollama Models (Free)

| Model             | Command                      | Size      | Use Case           |
| ----------------- | ---------------------------- | --------- | ------------------ |
| Gemma 4 (default) | `ollama pull gemma4`         | 9.6GB     | General coding     |
| Gemma 4 Small     | `ollama pull gemma4:e2b`     | 7.2GB     | Fast, lightweight  |
| Gemma 4 Large     | `ollama pull gemma4:27b`     | 18GB      | Better quality     |
| Qwen 3.5          | `ollama pull qwen3.5`        | Varies    | Coding + reasoning |
| Llama 3.3         | `ollama pull llama3.3`       | 43GB      | Strong general use |
| Mistral           | `ollama pull mistral`        | 4.1GB     | Fast + capable     |
| DeepSeek Coder    | `ollama pull deepseek-coder` | 0.7–6.7GB | Code-focused       |

👉 Browse more: https://ollama.com/search

---

## ☁️ Ollama Cloud Models (No Download)

Run models without local GPU:

```bash
claude --model kimi-k2.5:cloud
claude --model glm-5:cloud
claude --model qwen3.5:cloud
claude --model minimax-m2.7:cloud
claude --model gemma4:31b-cloud
```

✅ Just add `:cloud` — no config changes needed.

---

## 🌐 Other AI Providers

---

### 🔹 OpenRouter (Multi-model Access)

* Get API Key: https://openrouter.ai

```bash
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api/v1",
    "ANTHROPIC_API_KEY": "your-openrouter-key-here",
    "API_TIMEOUT_MS": "300000"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
```

Run:

```bash
claude --model google/gemini-2.0-flash-exp:free
claude --model meta-llama/llama-3.3-70b-instruct:free
claude --model mistralai/mistral-7b-instruct:free
```

---

### 🔹 Google Gemini

* Get API Key: https://aistudio.google.com

```bash
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://generativelanguage.googleapis.com/v1beta/openai",
    "ANTHROPIC_API_KEY": "your-gemini-key-here",
    "API_TIMEOUT_MS": "300000"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
```

Run:

```bash
claude --model gemini-2.0-flash
```

---

### 🔹 Groq (Ultra-fast inference)

* Get API Key: https://console.groq.com

```bash
cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.groq.com/openai/v1",
    "ANTHROPIC_API_KEY": "your-groq-key-here",
    "API_TIMEOUT_MS": "300000"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
```

Run:

```bash
claude --model llama-3.3-70b-versatile
claude --model mixtral-8x7b-32768
```

---

## 🔁 Switching Providers Easily

Add these to `~/.zshrc`:

```bash
use-ollama() {
  cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:11434",
    "ANTHROPIC_API_KEY": "ollama",
    "API_TIMEOUT_MS": "300000",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
  echo "Switched to Ollama"
}

use-groq() {
  cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.groq.com/openai/v1",
    "ANTHROPIC_API_KEY": "your-groq-key-here",
    "API_TIMEOUT_MS": "300000"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
  echo "Switched to Groq"
}

use-openrouter() {
  cat > ~/.claude/settings.json << 'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api/v1",
    "ANTHROPIC_API_KEY": "your-openrouter-key-here",
    "API_TIMEOUT_MS": "300000"
  },
  "permissions": { "defaultMode": "default" },
  "skipAutoPermissionPrompt": true
}
EOF
  echo "Switched to OpenRouter"
}
```

Reload:

```bash
source ~/.zshrc
```

Usage:

```bash
use-ollama && claude --model gemma4
use-groq && claude --model llama-3.3-70b-versatile
use-openrouter && claude --model google/gemini-2.0-flash-exp:free
```

---

## 🧹 Environment Cleanup

```bash
unset ANTHROPIC_API_KEY
unset ANTHROPIC_BASE_URL
unset ANTHROPIC_AUTH_TOKEN
```

Verify:

```bash
echo $ANTHROPIC_API_KEY
echo $ANTHROPIC_BASE_URL
echo $ANTHROPIC_AUTH_TOKEN
```

Check leaks:

```bash
grep -n "ANTHROPIC" ~/.zshrc ~/.zprofile 2>/dev/null
```

---

## ✅ Summary

* Run Claude locally using Ollama (no API cost)
* Switch between multiple models easily
* Use cloud models when needed
* Integrate external providers like OpenRouter, Gemini, Groq
* Automate switching via shell functions

---

💡 **Pro Tip (M1 Max 32GB RAM)**

* `gemma4:e2b` → fastest
* `qwen3.5` → best balance
* `deepseek-coder` → best for coding

---
