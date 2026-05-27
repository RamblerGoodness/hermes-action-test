# hermes-action-test

Public throwaway repository used to verify the first end-to-end run of the `hermes-action` GitHub Action MVP (Kanban task t_dd8cf71c).

This repo exists only for testing the integration. It intentionally contains minimal content so Hermes has something safe and boring to analyze.

See the workflow under `.github/workflows/hermes-test-dispatch.yml`.

**Verification goal:** Trigger via workflow_dispatch with a harmless prompt → Hermes runs in Docker with safe toolsets → produces a markdown artifact + step summary without leaking secrets or requiring broad permissions.

## Current status

MVP implementation complete. Awaiting first manual trigger + inspection of logs/artifacts for:

- Clean output (no secret leakage in logs)
- Tool usage limited to safe,file
- Successful Docker execution of official image
- Artifact and summary present

Once verified, this test repo can be archived or deleted. The real action lives at https://github.com/RamblerGoodness/hermes-action
