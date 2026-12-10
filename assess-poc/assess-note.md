## [AUTHORIZED SECURITY-ASSESSMENT TEST] - Metricxyz CI PoC

This file is posted as a PR comment by this repository's own `comment.yml` workflow_run bot.

- This is a benign, clearly-labeled PoC for an AUTHORIZED security assessment of Metricxyz CI.
- Chain demonstrated: attacker-shaped FILE NAME in a fork PR -> trilom/file-changes-action output
  (`files_added`) interpolated unquoted into a `run:` block in `test-adapter.yml` (shell injection,
  finding 15594) -> injection writes this file into `pr-comments/` -> `actions/upload-artifact`
  ships it -> `comment.yml` (workflow_run, no head_repository gate) downloads the artifact and
  posts its `.md` contents verbatim as a comment on the PR number read from `pr-number.txt`
  (finding 15597).
- The only "payload" executed is the benign marker: `ASSESS-INJECTION-OK <timestamp>` appended to
  $GITHUB_STEP_SUMMARY and the job log. No secrets were read, no repo settings touched.
- This PR will be closed after evidence capture; the posted comment is retained as test evidence.
- Contact: assessment operator for the Metric.xyz security engagement.
