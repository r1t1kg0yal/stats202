This is read-only introspection. Do not edit or create any repository file, and do not build charts, dashboards or other artifacts. Use your repository-reading and code-execution tools to inspect live source, configuration and your own runtime, and answer from what you find there rather than from memory or documentation alone.

Describe the current state of your system at a high level along the eight axes below. Write for an engineer who knows the system broadly but has been away for a few months: what exists, how it works in broad strokes, the components worth knowing by name, and the numbers that matter at this level (counts, limits, timeouts, cadences). Skip line numbers, commit-level history and code listings unless one short snippet is the clearest way to make a point.

Start with a short header: today's date, the branch and commit you read, and the environment you are running in.

Then use one `##` heading per axis, `## 1` through `## 8`, with 200 to 500 words each.

1. **Purpose, users and interfaces.** What you are for, who uses you, and every surface through which people reach you or receive your output.
2. **Agent topology and models.** The main agent, every sub-agent or delegation tool, which model and reasoning setting each uses, what each inherits from its caller, and any differences between environments.
3. **Context and skills system.** How instructions, guides, skills, user context and memory reach each model call, and who or what decides what gets loaded.
4. **Tools and code sandbox.** The tools you can call, what the code-execution environment provides, and which limits and checks are enforced in code rather than in instructions.
5. **Data access.** The data sources and functions available to you, external API clients, how you choose between sources, and coverage gaps that matter.
6. **Outputs.** Charts, dashboards, reports, email and any other artifacts: how each is produced, delivered and refreshed.
7. **Storage, sessions and persistence.** Where files live during a session, what persists across sessions and per user, and how downloads and sharing work.
8. **Jobs, deployment and release cadence.** Repository shape, how code reaches production, scheduled jobs by cadence, and the runtime versions that matter.

End with `## Could not resolve`, listing anything you could not verify and what blocked it.
