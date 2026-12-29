# Notes

## CLAUDE.md

**What I put in:** a one-line description, the commands for running, testing and linting the API, five conventions, and a short architecture note. I wrote the conventions as "use X, not Y" so Claude can follow them without asking. I focused on things Claude could easily get wrong here, such as using Jest instead of `node:test`, or expecting `.env` to be loaded when nothing loads it.

**What I left out:** a file-by-file listing and the list of endpoints, because Claude can see both in the code. I also left out the course instructions, general coding advice, and the introductory sentence that `/init` adds, because none of them help with work on this project. The file is loaded in every session, so each line should earn its place.

## Permission rules

| Type | Rule | Why |
|---|---|---|
| Allow | `npm test` | Safe and run often, so approving it each time only slows things down |
| Ask | `git push` | It changes the shared repo, so I want to confirm it first |
| Deny | Reading `.env` | Real secrets would live there |
| Deny | `git push --force` and `git push -f` | They can overwrite other people's work |

**What could go wrong without the deny rules:** Claude could read `.env` while debugging, and the secrets in it would become part of the conversation. A force-push could erase commits on the remote branch.

**Their limit:** the force-push rules match the start of a command, so `git push origin main --force` gets past them. The ask rule still catches it, because it covers every `git push`.

## Also changed

I fixed `.gitignore`. Some lines were indented, and Git treats leading spaces as part of the name, so `.env` and `.claude/settings.local.json` were not being ignored.

## Checks

- `claude --version` runs (2.1.358)
- Asked "How do I run the tests here?", Claude answered with the commands from `CLAUDE.md` without any explanation from me
- `npm test` passes (4 tests) and `npm run lint` reports no problems
- In a new session, `/memory` showed the project `CLAUDE.md` as loaded
- `/permissions` showed my allow, ask and deny rules
