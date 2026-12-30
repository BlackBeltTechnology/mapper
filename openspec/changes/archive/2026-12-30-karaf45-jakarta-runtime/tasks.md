## Tasks for mapper

Part of feature: **karaf45-jakarta-runtime**

# mapper (rank 1)

Change `karaf45-jakarta-runtime`. Build and test on JDK 21.

The script is enough here; the module passed its tests with it (design D9). Keep the other `javax` packages.

- [x] Run `python openspec/changes/karaf45-jakarta-runtime/convert-jakarta.py <module>` from the superproject, in a commit of its own (design D2, D3). Changed only the Karaf version in `pom.xml`, `README.md`, `AGENTS.md`; not committed, the orchestrator commits
- [x] Existing Pax Exam test passes on Karaf 4.5.1 (test-plan #TP-6). It was `@Ignore`d since 2023, so earlier green builds did not run it. Enabled, and its configuration race with fileinstall fixed
- [x] The module build passes, with the command from the agent prompt

