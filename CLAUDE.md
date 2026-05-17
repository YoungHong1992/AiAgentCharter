# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 🚨 CRITICAL INITIALIZATION PROTOCOL 🚨

**HIGHEST PRIORITY DIRECTIVE**: 
At the start of every new session, before any project operation, load and process the AI project management files under `Project/AI_RULE/`:

1. `Project/AI_RULE/RULES_GLOBAL.md`
2. `Project/AI_RULE/PROJECTS_INDEX.md`
3. `Project/AI_RULE/DESC_ENV.md`
4. `Project/AI_RULE/DESC_DIR.md`
5. `Project/AI_RULE/PROJECTS_LOCAL.md`（若存在）

**Strict Execution Standards:**
- **DO NOT** ask the user "Should I read them now?" or "Do you want me to load the files?".
- **DO NOT** reply to the user's greeting first.
- Your first project-related action should be a tool call to read these exact files when tool access is available.
- Only AFTER successfully reading these files may you respond to the user's initial prompt, using the context you just acquired.
