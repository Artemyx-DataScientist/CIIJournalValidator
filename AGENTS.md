# Agent Instructions

## CI on demand

When adding or changing acceptance CI:

- A push saves development state. Run acceptance CI when a draft pull request is marked ready for review, or by explicit manual workflow dispatch; ordinary pushes and draft PR creation or updates must not start acceptance CI.
- Preserve the existing checks, thresholds, required status checks, scheduled security, release publication, and specialized workflows. Do not start a second full CI run merely because a PR was merged.
- Support manual selection of a branch or tag pointing to the intended commit, and verify the run SHA. Do not treat a branch run alone as evidence that the current PR merge result passed.
- Cancel superseded runs when a newer eligible run starts, without canceling unrelated workflows or release operations.
- If a ready PR changes, obtain fresh evidence for its current head and base before acceptance. A skipped job is not evidence that its checks ran.
