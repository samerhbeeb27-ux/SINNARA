# SINNARA: Claude Code entry point

Before changing anything, read [docs/HANDOVER_TO_CLAUDE_CODE.md](docs/HANDOVER_TO_CLAUDE_CODE.md). It records the founder's current instructions and the verified project state.

The current founder instructions take priority over older foundation documents when they conflict:

- Do not develop, install dependencies, build, or run a server on the founder's local device. Make changes through the connected GitHub tools or GitHub web editor, and use GitHub Actions for cloud builds and tests.
- Keep the project at a zero-spend stage. Do not enable paid services, add billing, create external accounts, use secrets, contact employers or users, or publish real adverts without the founder's explicit authorization.
- Keep work incremental, Sudan-focused, bilingual (Arabic and English), usable on mobile and slow connections, and written in clear, human language.
- **Make any manual step the founder must take bold in your instructions.**
- The public GitHub repository contains no place for private CVs, personal data, permission documents, or API keys.
- Do not merge the open draft pull request or change the main branch unless the founder explicitly asks.
- Treat the current prototype and Phase 2A inventory validator as the actual implementation. Older architecture documents are useful background, not proof that Supabase, Gemini, user accounts, CV upload, or employer tools exist.

Inspect the current branch, tests, and relevant source files before making changes. Keep product facts, proposals, and unverified market claims clearly separated. For the next technical step and known limitations, see the handover document.