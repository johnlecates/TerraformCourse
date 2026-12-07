<!-- MYTASKPLANNER-POLICY-START -->
## Default MyTaskPlanner policy
Use MyTaskPlanner by default for task planning. Inspect the repository, state assumptions, propose a small ordered plan, identify risks and tests, and wait for approval before implementation. Keep plans concise, repository-specific, and consistent with existing conventions.
<!-- MYTASKPLANNER-POLICY-END -->

<!-- MYTASKPLANNER_POLICY_START -->
Use MyTaskPlanner for EVERY task by default.
Scope: This policy applies only in CaptainAmerica and CodeServer IDE environments.
Explicit exclusion: Do not apply or enforce this policy in BestBuy IDE environments.
Planning and reasoning must use Ollama with the best available model auto-selected.
Execution, coding, edits, and tests must use GitHub Copilot with the best available model auto-selected.
For trivial one-step tasks, still default to MyTaskPlanner unless the user explicitly opts out.
<!-- MYTASKPLANNER_POLICY_END -->
