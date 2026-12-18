# AI / LLM application security

Frameworks: OWASP Top 10 for LLM Applications (2025), OWASP Top 10 for Agentic Applications
(2026 edition), NIST AI RMF and its Generative AI Profile (NIST AI 600-1, 2024).

## Core facts

- **Prompt injection is not solved.** Any text the model reads — user input, web pages, emails,
  PDFs, tool results, repo files, image text — can carry instructions. Indirect injection (via
  fetched content) is the dangerous case for agents. Design assuming the model **can** be
  talked into anything its tools allow.
- Therefore security comes from **what the model is allowed to do**, not from the prompt.

## Controls

1. **Least-privilege tools**: give each tool the narrowest scope (read-only where possible,
   specific folders, specific APIs). Separate read tools from write/send/pay tools.
2. **Human approval** for consequential actions: sending messages, payments, deleting, publishing,
   changing permissions, running code outside a sandbox.
3. **Break the lethal trifecta**: an agent that has (a) access to private data, (b) exposure to
   untrusted content and (c) a way to send data out (web requests, email, image URLs in
   rendered markdown) can be made to exfiltrate. Remove at least one leg per session.
4. **Treat model output as untrusted input**: encode before rendering (no raw HTML/markdown
   images from model output on your origin), validate against schemas before executing, never
   `eval` it or pass it to a shell/SQL without parameterisation (LLM05).
5. **Secrets never in prompts or system prompts** (assume system prompts leak — LLM07); keys live
   server-side and the tool layer adds them.
6. **Unbounded consumption** (LLM10): per-user rate limits, max tokens, max tool calls per
   request, spending caps and alerts on the provider account.
7. **RAG/vector stores**: enforce document-level permissions at retrieval time (don't let one
   user's query retrieve another user's documents); sanitise ingested content; track sources.
8. **MCP servers and plugins**: install only from trusted publishers; review the tools and
   permissions they expose; pin versions; be aware a malicious or compromised server can return
   injected instructions or exfiltrate data passed to it.
9. **Logging and review**: log prompts, tool calls and outputs (minus secrets/PII) for abuse
   investigation; red-team your own app with injection test cases before launch.
10. **User-facing honesty**: label AI output, give a way to report bad output, keep humans in
    the loop for high-stakes advice (medical, legal, financial).

## Using AI coding agents safely on your own machine

- Run agents in a project folder, not your whole home directory; don't grant access to
  password-manager exports, SSH keys, browser profiles or wallet files.
- Review diffs and commands before approving; be suspicious when an agent wants to install an
  unfamiliar package, disable a security setting or fetch a script from a URL.
- Keep production credentials out of the agent's environment; use separate dev keys.
