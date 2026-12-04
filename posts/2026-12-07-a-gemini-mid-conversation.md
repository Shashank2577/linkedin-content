# Mid-conversation instructions. Prompt cache intact.

**MON 2026-12-07 · 8:30am IST · Slot A · NEWS ANALYSIS · Hook #10 The Receipt · Status: DRAFTED**

**Format:** text
**Anchor:** [Google: Introducing mid-conversation instructions in the Gemini API (Dec 3, 2026)](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
**People named:** Google, Gemini  |  **Tag:** no
**Strategy stack:** brandjack: Gemini API launch, redirected to production reliability + hot take: orchestration control, not a security boundary + trend-ride: dynamic permissions on a live agent

---

## Post body (copy from here)

Mid-conversation instructions. Prompt cache intact.

Google's Gemini API now lets you change system instructions or tools mid-session, in public preview across all Gemini 4 models through the Interactions API (v1beta). Published December 3.

Until now you had two bad options. Sneak new rules in as a user message, which carries less authority and can be spoofed. Or rewrite the top-level system instruction, which invalidates the cache: the model re-reads the whole conversation, and you pay for it in tokens and latency.

The new system_input step sits before user_input at any turn. Same authority as your top-level instruction. Takes precedence over user messages. Earlier turns stay cached. Keep your top-level system_instruction unchanged and use added_tools / removed_tools to change which function tools are callable.

No separate fee. Standard input rates. Cached-token rates still apply. Only function tools, not MCP servers.

The catch Google prints itself: system_input is an orchestration control, not a security boundary. Authorize every function call on the backend. Keep untrusted external or end-user content out of system_input.

Before you wire this up, audit which instructions must stay immutable.

Source:
https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/

---

## First comment (paste right after posting)

_none planned_

## Strategy notes (never part of the post)

Google's Gemini API (public preview, Dec 3, all Gemini 4 models, Interactions API v1beta) lets you change system instructions or function tools mid-session with a system_input step without invalidating the prompt cache. Previously you sneaked rules in as user messages (lower authority, spoofable) or rewrote top-level instructions (cache invalidated, full re-read, more tokens and latency). No separate fee; standard input rates; cached-token rates still apply; only function tools, not MCP; app must still authorize every call on the backend; keep untrusted content out of system_input.
