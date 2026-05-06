# Public repo safety rules

This public repository must never include:
- API tokens
- PATs
- `.env` files
- credential stores
- private logs
- personal memory dumps
- machine-local auth files
- private customer/project data

Before push:
- verify no secrets exist in tracked files
- verify templates contain placeholders only
- verify docs do not contain private IDs/tokens
