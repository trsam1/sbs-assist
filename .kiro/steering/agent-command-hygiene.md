# Agent command hygiene

Rules for avoiding safety-policy blocks and wasted approval prompts.

## Git
- Run `git push origin <literal-branch-name>` as its own command. Do not chain it behind `&&` and do not use `$VAR` or `{...}` in the push target.
- Never push to main, mainline or master.
- To sync main: `git checkout main`, then `git pull --ff-only origin main`. Do not use `git reset --hard`; it is blocked.

## PRs and issues
- Write the body with the file-write tool, then pass `gh pr create --body-file <path>` (same for `gh issue create`).
- Do not put the body in a heredoc.

## AWS
- For AWS reads (CloudWatch, Bedrock, IAM, CloudFormation), use the AWS MCP tool `aws___run_script`. It needs no shell approval.
- Check identity with `aws sts get-caller-identity`. Never read files under `~/.aws`.
- Keep AWS CLI commands simple. Do not mix env-var expansion with git or grep in one compound command.
- No destructive AWS operations (delete, terminate).

## Approvals
- If an approval prompt expires, do not re-issue the same command. State which permission is needed and continue with non-gated work (for example, reading files directly).

## Debugging order
- Backend AI or feature path looks broken: check the Lambda's CloudWatch invocation count first. Zero invocations means the fault is in the frontend or wiring.
- A handoff names a specific blocker: verify it against live state before acting on it.
- CDK deploy fails with a bootstrap version error: it is environment drift. Re-bootstrap that environment; do not change app code.
