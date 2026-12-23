# Pandora Reforged

- Develop in this repository, outside the installed game directory. Use [project context](docs/PROJECT-CONTEXT.md) and the [roadmap](docs/DEVELOPMENT-ROADMAP.md) to identify the approved phase.
- Phase 01A covers environment inspection, read-only SDK discovery and documentation. Obtain owner approval before implementing, installing or testing gameplay modifications. Phase 01C and Phase 02 have separate owner approval gates.
- Verify Unreal function names and signatures against the installed Enhanced build, published SDK source and runtime evidence. Document which evidence supports each finding and which tests remain blocked or unverified.
- Keep the SDK adapter, randomization, persistence and synchronization separate. Preserve shared definitions, original game binaries, third-party mods and vanilla weapon validation. Use backed-up disposable characters for approved persistence tests.
- The GitHub repository is public by owner authorization. Keep `main` as the default branch and use feature branches for development. Preserve existing history and configuration. Commit with descriptive messages and obtain owner approval before pushing, releasing or changing visibility. Review all commits being published and stop if sensitive material appears in the history.
- Exclude credentials, private user data, game files, player saves, persistence databases and logs from commits. Check third-party licenses before reuse. The owner will decide the project license.
- Update the project context and changelog as work progresses. Record evidence in the acceptance log before marking requirements passed.
