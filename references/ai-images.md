# Pictures of SkeekS AI engines: one shared generator (skeeks-ai-runner)

Verified 2026-12-20 against `skeeks-ai-runner`, branch `image-tool` (`src/executor/images.mjs`, `src/images/`,
`src/executor/tools.mjs`; `tests/image-scenarios.mjs` and `tests/folder-scenarios.mjs` with a test double of Codex,
on Windows without isolation and in the closed environment in WSL); the real Codex 0.179 on Windows without isolation by
a subscription: a 1254×1254 PNG in 33 s, left in its own home because its own sandbox refused the write into the
folder. Not run: the real Codex in the closed environment, references with the real Codex, the execution machine. Owner decision 20.12.2026: every picture on the execution machine comes from one shared tool of
the executor; for now by the studio's ChatGPT subscription through Codex (development and the studio's trials only),
later by a provider's API key for client services.

## Why one tool

An engine left to itself finds its own means: one without an image generator installed Blender and ran out of memory,
another sent prompts to free public sites. A shared MCP tool (`image_generate`) gives every engine (Codex, Claude,
Kimi through Claude Code, OpenCode) the same means, and the engine's rules forbid the others: no drawing or modelling
programs, no pictures drawn by code, no outside generators; a refusal is told to the employee, not worked around.
The rule lives in the executor's prompt of the folder mode and in the MCP server's instructions, and every refusal
text of the tool repeats it.

## Provider behind a thin layer

- A provider (`src/images/<kind>.mjs`) knows one way to make a picture: the command and its whole environment, the
  settings files of its own home, the prompt, the reader of its output (message, usage, error) and which texts are
  known refusals (no sign-in, a spent limit). Another provider (an API with a key) is another file of the same shape.
- The queue, the launch, the temporary folder, finding and checking the result, the draft and the accounting are the
  executor's (`src/executor/images.mjs`) and do not change with the provider.
- Settings: `images` of `executor.json`. Without the section the generator borrows the program, the sign-in folder and
  the provider hosts of the Codex engine in the folder mode with a subscription; with none — it is off and the tool
  refuses «not configured». `enabled: true` without a sign-in is a settings error.

## One generation

- **One at a time for the machine**: the machine is small and the launch counts in the common memory limit of the
  service user's launches. The line has a length and a wait limit; a stopped run leaves the line with its stop reason;
  the next one starts when the previous one ends, whatever happened.
- **Through `sandbox.run`**, like an engine, in an empty temporary folder of the project (`<project>/tmp/image-*`,
  removed after; a crash leftover goes with the project's temporary files): only copied references and the provider's
  own home with a copy of the sign-in file. No other folder of the project, no MCP server, no key gateway. Own time and
  memory limits.
- **The result is the executor's finding, not the provider's word**: `result.*` of the folder first, else the newest
  image file of the folder or of the provider's own home (Codex may leave it there), accepted only when its header
  bytes are PNG, JPEG or WebP and it fits the size limit.
- **Into the chat's draft** under the asked name with the extension of the real format; an existing file is never
  overwritten. The engine gets the path, format, size and seconds and attaches the file with `attach_to_answer`.
- **Refusals** are texts for the employee: no sign-in (before a launch when the file is missing), a spent limit, the
  provider refused, time, memory, an error exit, no picture; a reference not found or not a picture; a full line. What
  the provider said in its events may be quoted; its stderr is only recognised and goes to the journal with token-like
  words masked.
- **Accounting**: the run's progress events carry the seconds, the size and the generator's tokens (or the refusal and
  its seconds); the journal has `image.started`, `image.generated`, `image.failed`. The generator's tokens are not added
  to the run's engine usage: they belong to another model.
- **Readiness**: the program answers its version and the sign-in file is there. A generator that is not ready does not
  stop the service: `/health/ready` and the journal name the reason, the tool refuses with it, the check is repeated at
  most once a minute (the same pattern as the browser, [ai-installation.md](ai-installation.md)).

## Time of a tool call

A tool call lasts the wait in line plus the generation. MCP clients of the engines get room for it: Codex
`tool_timeout_sec = 900`, Claude Code `MCP_TOOL_TIMEOUT=900000`; the engine's own silence limit (`idleSeconds`, 1200)
stays above it. OpenCode 2.x's MCP call timeout is not verified.

The number of pictures made by a run reaches the service with its usage (`agentFinish.usage.images`) and is counted in
units — the contract is in [ai-units.md](ai-units.md), «The unit and where a run's units are counted».
