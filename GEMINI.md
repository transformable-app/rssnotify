# Gemini CLI planning and review

Use Gemini CLI for planning before substantive implementation and for review before handoff.
Run this workflow from the repository root.

## Project rules

- Read `AGENTS.md` first. It is the authoritative project policy, especially for Payload access control, hook transactions, generated types, and admin import maps.
- Read `README.md` for project behavior, setup, and application-specific conventions.
- Run `sigmap ask` or `sigmap --query` before code searches.
- Inspect relevant source files and preserve unrelated changes and existing functionality.
- Do not assume paths, scripts, or architecture docs exist; verify them in this repository.
- Keep secrets in environment files outside prompts and supplied context. Never include `.env` contents, tokens, keys, raw auth settings, credential output, or raw database rows.

## Setup

Install the official CLI if it is not already available:

```sh
npm install --global @google/gemini-cli
gemini --version
```

Start Gemini from this directory:

```sh
gemini
```

On first use, trust this project directory at the workspace prompt. Sign in with Google if needed and keep credentials outside this repository. Use read-only plan mode for headless planning and review. Do not use `--yolo` or auto-edit mode.

## Planning

Before substantive implementation, ask Gemini for a plan:

```sh
gemini --approval-mode=plan --prompt 'Plan this task: <task>. Start with these reference files: <paths>. Read AGENTS.md, README.md, and code directly relevant to the task. Return affected files, implementation steps, access-control risks, and focused validation. Do not implement changes.'
```

Replace `<task>` with the actual requirements and constraints and `<paths>` with the nearest reference files, or state that no existing reference applies. Include expected behavior. Check the plan against the code before implementation and resolve material gaps. Do not launch another Gemini process from inside a Gemini session; use `/plan <task>` within Gemini instead.

## Review

After implementation and focused validation, ask Gemini to review the changes:

```sh
gemini --approval-mode=plan --prompt 'Review this task: <task>. Review only these changed files: <paths>. Validation results: <validation>. Read AGENTS.md and README.md, then inspect the supplied staged and unstaged diffs for those paths. Read listed untracked files directly. Inspect surrounding code or direct callers only to verify a concrete potential issue. Do not audit unrelated changes or scan the repository broadly. Report actionable bugs, regressions, access-control issues, and missing tests caused by these changes. Include severity, file, line, and reasoning. Do not edit files. State explicitly if there are no findings, and list inspection limits.'
```

Replace `<task>` with the expected behavior, `<paths>` with the explicit changed files for the task, and `<validation>` with completed checks and checks not run. Include relevant tests and untracked files in the paths. Supply sanitized diffs for the listed files through stdin or the prompt because plan mode can deny Git inspection. Exclude secrets and unrelated changes. For committed changes, give Gemini the exact base and head revisions and limit the diff to the listed paths. For generated files, include the relevant source and generated diff sections. Expand scope only to verify a concrete potential issue. Check findings against the code, fix confirmed problems within scope, and run relevant validation after fixes. Request another focused review after material fixes. Report unresolved findings and validation limits at handoff. Treat Gemini output as advice, not proof that the code is correct.

## Execution and troubleshooting

- Start Gemini from the repository root so `AGENTS.md`, `GEMINI.md`, `README.md`, and changed files are inside its workspace.
- Run application commands from their prescribed application directories.
- For headless planning and review, use `--approval-mode=plan` with `--prompt`.
- A sandbox run can exit 41 with `When using Gemini API, you must specify the GEMINI_API_KEY environment variable.` This alone does not prove that the user is logged out.
- If this sandbox error occurs, request the runner's standard execution approval for a host retry. After approval, retry the same read-only command with existing CLI auth. Do not bypass approval with another tool, ask for an API key, or change auth settings because of this sandbox error.
- If authentication also fails on the host, report the error without secrets. Use the existing interactive Google sign-in when appropriate. Do not rotate keys or change auth settings without authorization.
- Plan mode can deny shell commands, scripts, subagents, and Git inspection. If inspection is denied, have the parent agent supply sanitized status, diffs, and relevant code through stdin or prompts. Do not broaden Gemini permissions to bypass these limits.
- Wait for process completion and a substantive planning or review response before reporting success. During long runs, provide progress updates and poll with the runner's session API. If an interactive session hangs or produces only blank output, stop it cleanly.
- Report partial reviews, exact blockers, and omitted steps honestly.

If Gemini cannot run, report the exact blocker and the omitted planning or review step. Do not claim that Gemini completed a step without a successful response.

## Validation

Follow validation requirements in `AGENTS.md` and any task-specific guidance. For Payload schema changes, generate types; for admin component changes, regenerate the import map. Run the focused validation relevant to the change and report limits accurately.

## References

- [Official installation guide](https://geminicli.com/docs/get-started/installation/)
- [Authentication guide](https://geminicli.com/docs/get-started/authentication/)
- [Plan mode](https://geminicli.com/docs/cli/plan-mode/)
- [Configuration reference](https://geminicli.com/docs/reference/configuration/)
