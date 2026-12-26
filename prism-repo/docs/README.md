# Bundled Prism AI handbook

This handbook belongs to the Prism AI copy in the web workspace. Use the [canonical Windows handbook](https://github.com/prismai-labs/Prism-Ai/tree/Main/docs) for current product guidance.

[First session](first-session.md) · [Installation](installation.md) · [Research workflow](research-workflow.md) · [LaTeX workflow](latex-workflow.md) · [Release index](releases/README.md)

## Repository maintenance

Run the repository checks from the project root. Node.js is needed for the browser-demo syntax check; Python 3.12 or newer is used for the repository tests:

```powershell
node --check demo.js
python -m unittest discover -s tests -v
python scripts/check_repo.py
python scripts/check_public_quotes.py
```

See [project structure](PROJECT_STRUCTURE.md) for file ownership and safe editing guidance.

## Documentation accuracy

Prism AI is an early-stage project. Guides should distinguish tested behavior from planned work, examples, and limitations. Distinguish browser sample mode from a verified local Ollama connection. Do not present an Ollama model or hardware configuration as tested with the released Windows applications unless it has been verified there.


## Community, support, and release history

- [Support policy and 24-hour acknowledgement target](support.md)
- [Good first issues](good-first-issues.md)
- [Show HN launch draft and benchmark checklist](SHOW_HN_DRAFT.md)
- [Historical v1.0.0 release notes](releases/v1.0.0.md)
