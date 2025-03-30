
---

### 🛠️ `Troubleshooting`

```markdown
# 🛠️ Troubleshooting

## LLM Doesn't Respond
- Make sure `ollama` is installed and running
- Use a compatible model (some may block content)

## Can't See .github Folder
- Use `dir /a` in Windows or `ls -a` on Linux/macOS

## Prompt Crashes on High Resolution
- Use lower image dimensions (e.g., 1024x1024 or 768x1152)
- Use the scaling calculator script to resize inputs

## Git Push Fails
- Make sure you're on the right branch (`main` or `stable`)
- Try `git pull origin branch-name --allow-unrelated-histories`
