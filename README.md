# 🚀 AgentRouter + OpenCode Setup Guide for Windows

Get started with AgentRouter and connect it to OpenCode in a few simple steps.

### What you'll do
- ✨ create an AgentRouter account
- 🔑 generate an API key
- 🟢 install OpenCode on Windows
- ⚙️ configure the connection
- 🚀 start using supported models in VS Code

## 🧩 Supported Models

- `gpt-5.6-sol`
- `Claude-opus-4-8`
- `Claude-opus-5`

---

## 1) 📝 Sign up on AgentRouter

1. Open: https://agentrouter.org/login
2. Sign in with GitHub
3. Complete your registration
4. You will receive a welcome bonus, including $125 and additional rewards when using models

![AgentRouter signup page](./images/image.png)

---

## 2) 🔐 Create an API Key

1. Go to the API key section in your dashboard
2. Click Create
3. If available, set it to never expire and use unlimited quota
4. Copy the key and save it safely

![API key page](./images/image-1.png)
![Create API key](./images/image-2.png)

> 🔒 Keep your API key secure. Do not share it publicly.

---

## 3) 🪟 Install OpenCode on Windows

1. Download Node.js from:
   https://nodejs.org/dist/v24.19.0/node-v24.19.0-x64.msi
2. Install Node.js
3. Open PowerShell as Administrator
4. Run:

```bash
npm install -g opencode-ai
```

This installs the OpenCode CLI globally.

---

## 4) ⚙️ Configure OpenCode

Open the config file in VS Code:

```powershell
cd ~
code .config/opencode/opencode.jsonc
```

Replace the file content with the following:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "agentrouter-openai": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "AgentRouter (OpenAI Compatible)",
      "options": {
        "baseURL": "https://agentrouter.org/v1"
      },
      "models": {
        "gpt-5.6-sol": {
          "name": "gpt-5.6-sol"
        }
      }
    },
    "agentrouter-claude": {
      "npm": "@ai-sdk/anthropic",
      "name": "AgentRouter (Anthropic)",
      "options": {
        "baseURL": "https://agentrouter.org"
      },
      "models": {
        "claude-opus-4-8": {
          "name": "claude-opus-4-8"
        },
        "claude-opus-5": {
          "name": "claude-opus-5"
        }
      }
    }
  },
  "model": "agentrouter-openai/gpt-5.6-sol"
}
```

> ✅ This connects OpenCode to AgentRouter and sets the default model to GPT-5.6.

---

## 5) 🗝️ Add Your API Key

Open the auth file:

```powershell
cd ~
code .local/share/opencode/auth.json
```

Add your keys like this:

```json
{
  "agentrouter-openai": {
    "type": "api",
    "key": "sk-"
  },
  "agentrouter-claude": {
    "type": "api",
    "key": "sk-"
  }
}
```

> ⚠️ Replace the placeholder values with your real AgentRouter API keys and save the file with `Ctrl + S`.

---

## 6) 🚀 Create a Project and Start OpenCode

1. Create a new folder and open it in VS Code
2. Open a new terminal

![Open terminal in VS Code](./images/image-3.png)

3. Run:

```bash
opencode
```

4. You should now see the OpenCode terminal and the selected model output

![OpenCode running in terminal](./images/image-4.png)

---

## 7) ✅ Test the Setup

1. A sample prompt is available in [prompt.md](prompt.md)
2. Open that file and use it to test whether your AgentRouter setup is working correctly
3. If everything works, you should see responses from your selected model

![OpenCode test setup success](./images/image-5.png)

---

## 💡 Quick Notes

- Use the model you want from the list above in your config
- If you change providers, update both the config and auth files
- For Windows, PowerShell is the easiest terminal to use
- Keep your API keys private and avoid committing them to source control

---

## 🔄 Helpful Tip

If you want to switch the default model from GPT to Claude, simply change:

```json
"model": "agentrouter-openai/gpt-5.6-sol"
```

to a Claude model like:

```json
"model": "agentrouter-claude/claude-opus-5"
```

---

## 📁 Project Files

- [README.md](README.md) — setup guide
- [prompt.md](prompt.md) — example prompt for testing OpenCode
- [images](images) — screenshots used in the guide
