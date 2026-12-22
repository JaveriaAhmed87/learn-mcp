# Step 00: Readiness check — my notes

## Tool versions (checked 2026-12-23)

- `node`: v24.24.0
- `npm`: 11.21.3
- `git`: 2.56.1.windows.1
- `npx cf`: 1.3.0
- `python`: 3.14.11 (installed for the work-checker and practice-questions skills)

## Setup done

- Forked the bootcamp and cloned my fork with GitHub Desktop: `JaveriaAhmed87/learn-mcp`.
- Added Node.js and Git folders to my Windows user PATH (they were installed but not on PATH).
- Set PowerShell execution policy to `RemoteSigned` for my user account so `npm` and `npx` work.
- Installed Python 3.14 (winget) so the two bootcamp skills can run.
- Using the free route: OpenCode Desktop with a free model instead of Claude Code in a Claude project.
- Added OpenCode permission rules (`~/.config/opencode/opencode.jsonc`): ask before commands and edits, allow read-only git, deny `git commit`/`push`/`tag` and Wrangler deploy/secret commands. I commit, tag and push in GitHub Desktop myself.

## Readiness checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | Not yet — fork and clone done; commit, tag and push test still to do in GitHub Desktop | — |
| 2. The terminal | Yes — ran `node`, `npm`, `git`, `npx cf` versions; explained that an environment variable set in one PowerShell window does not carry to a new window | — |
| 3. Reading TypeScript | Not yet | To read: 13.1, 13.3, 13.6, 14.2, 14.4, 14.5, 14.8, 14.9 |
| 4. HTTP, JSON and APIs | Not yet | To read: 14.7 |
| 5. SQL basics | Not yet | To read: 19.2, 19.3 |
| 6. Keeping secrets safe | Not yet | To read: 14.7, 17.8, field guide F0, F1, F6 |
| 7. Working with my agent (free route: OpenCode instead of a Claude project) | Partly — OpenCode works in my local clone, the five skills are loaded, permissions config written. Skill self-tests hit Windows bugs in the bootcamp's own scripts (see below) | — |

### Check 7 notes (free route)

- The five skills (`build-mcp-server`, `build-mcp-app`, `build-mcpb`, `work-checker`, `practice-questions`) are available in OpenCode.
- `work-checker` self-test on Windows: 32 of 34 passed. The two failures are the "saved report seal" checks: the self-test reads a UTF-8 file with the Windows default code page. The checker itself reads UTF-8 correctly.
- `practice-questions` self-test on Windows crashes with `FileNotFoundError` for `step-24-timed-practice/work/mock-c/my-answers.md`: the script checks for `/work/` with forward slashes, while Windows paths use backslashes. Basic use works (`count step-01-hello-world` reports 15 questions).
- Both are bugs in the bootcamp's scripts on Windows, not in my setup. To report as an issue.

## Reflection

- **What I learned:** (to write in my own words at the end)
- **What was hard and how I got past it:** (to write in my own words at the end)
- **What I will learn next on my own:** (to write in my own words at the end)
