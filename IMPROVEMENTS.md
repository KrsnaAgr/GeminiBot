# GeminiBot Improvement Proposal

This document collects potential improvements for GeminiBot so they can be discussed before implementation.

## Goals

- Make GeminiBot more codebase-aware.
- Improve answer quality for chat, generation, refactoring, and autocomplete.
- Strengthen security, reliability, and maintainability.
- Keep the extension lightweight and easy to use inside VS Code.

## Proposed Improvements

### 1. Secure API Key Storage

The extension currently stores the Gemini API key in extension global state. VS Code `SecretStorage` would be a better fit for secrets because it is designed for sensitive credentials.

### 2. Workspace-Aware Context

The chat panel supports explicit `@file` references, but the assistant could become more useful by automatically gathering relevant workspace context:

- Current active file path and language.
- Nearby imports and exported symbols.
- Related files from the same module or package.
- Project metadata such as `package.json`, `README.md`, and config files.

### 3. Retrieval-Based Codebase Intelligence

For larger repositories, GeminiBot could index source files into chunks and retrieve relevant snippets for each question. This would help the assistant answer project-specific questions without sending the whole workspace.

Possible flow:

- Scan workspace files while respecting ignore patterns.
- Chunk code by file/function/class when possible.
- Store lightweight local metadata and embeddings.
- Retrieve top relevant chunks for chat, explain, generate, and refactor prompts.

### 4. Stronger Prompt Templates

The current prompts are simple. Dedicated prompt builders could improve consistency by including:

- User intent.
- Current file context.
- Project context.
- Language/framework hints.
- Output format constraints.
- Safety rules for code edits.

### 5. Better Autocomplete Behavior

Autocomplete should avoid unnecessary API calls and reduce noisy suggestions.

Potential improvements:

- Increase debounce/cooldown.
- Cancel stale requests when the cursor moves or the document changes.
- Cache recent suggestions.
- Trigger only after meaningful context exists.
- Include suffix context carefully so completions fit around existing code.

### 6. Safer Code Edits and Diff Review

Generate/refactor commands could use a richer review flow:

- Preview changes in a real VS Code diff view.
- Apply edits only after explicit acceptance.
- Support partial acceptance when possible.
- Preserve original selection formatting more reliably.
- Avoid formatting the whole document unless requested.

### 7. Better Error Handling

Gemini API errors should be translated into clearer user messages:

- Missing or invalid API key.
- Quota/rate limit exceeded.
- Model unavailable.
- Network failure.
- Empty or blocked response.

### 8. Configuration and Naming Cleanup

Some setting names use different casing, and a few files/messages contain typos such as `refractorCode`. Aligning names and messages would reduce confusion.

### 9. Test Coverage

Focused tests would make future changes safer:

- File reference parsing.
- API response parsing.
- Code block cleaning.
- Autocomplete formatting.
- Command behavior for empty selection, missing API key, and successful edits.

### 10. Live API Review

The Live API feature is promising, but it should be reviewed carefully for privacy, performance, and platform compatibility:

- Make audio/screen capture opt-in with clear status.
- Reduce screenshot frequency or make it configurable.
- Handle microphone/screen errors gracefully.
- Document platform requirements.

## Suggested Discussion

Before implementation, it would be useful to decide:

- Which improvements are in scope for the next release?
- Should workspace intelligence be local-only, Gemini-powered, or embedding-based?
- What privacy guarantees should the extension provide?
- Should generated/refactored code use a real VS Code diff workflow?
- Which models should be officially supported by default?
