# reinvent26-planner

- the git remote named `fork` is `reinvent26-attendee-planner`; `origin` is this repo. open pull requests against `origin`
- python 3.10+ stdlib only. never run bare `python -m`; use the project invocation (the pre-push hook rejects it)
- pre-push hook `.githooks/pre-push`: secret-shape scan, compileall, pytest, offline demo. enable with `git config core.hooksPath .githooks`; the global hooksPath otherwise runs first and may skip it
- the awsevents mcp needs sign-in on every call. token refresh is `bin/awsevents-mcp-refresh`. `AWSEVENTS_SSM_PROFILE` routes token writes; a read-only role broke it before (e15ff75)
- seat booking is real and consequential. never book or cancel unless the task says so
- the premise is ai-free planning: code plans, models only rank
- api enums are in `docs/api-field-notes.md`
- output publishes to bryanchasko.com/reinvent26. the event is date bound; decommission after the conference
