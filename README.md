# Emerson Tooling

Claude Code skills for working with [Emerson](https://github.com/tuliptreetech/emerson), the Dockerized SoC emulator driven by the `emerson` command.

## What's here

- **`.claude/skills/emerson-init`**: the core skill. Run `/emerson-init` (optionally followed by a task) at the start of a session. It captures the current project's emulator state (`emerson info`, `emerson ctl state`), reads the project's `.emerson/` files, and covers the `emerson` command: projects, containers, sessions, `emerson ctl` runtime control, `emerson run`, `.emerson/files.yaml` and `.emerson/peripherals.yaml`. Claude also loads it on its own whenever Emerson comes up.
- **`.claude/skills/emerson-python`**: the `emerson` Python library that ships in the `emerson-server` image, run with `emerson run script.py`. Use it for polling loops, conditionals and parsing that a single `emerson ctl` call can't express.
- **`.claude/skills/emerson-js`**: Emerson views. A view is a single HTML page in a project's `.emerson/views/` that Franklin, Emerson's web UI, lists and runs against the open session using the Emerson JS library (`/lib/emerson.js`).

Runtime control is `emerson ctl <cmd>`; there is no separate `emctl` command.

## Using these skills

With Emerson installed, run `emerson skills pull` from your project. It writes the skills that match your installed Emerson version into `./.claude/skills`, overwriting any existing copies.

Or copy (or symlink) the `.claude/skills/emerson-init`, `.claude/skills/emerson-python` and `.claude/skills/emerson-js` directories into your project's `.claude/skills/` folder.

Claude Code picks them up automatically.

If you used an earlier version of these skills, delete the old `.claude/skills/emerson` directory from your project; `emerson-init` replaces it.

Questions or issues? Join the [Tulip Tree Tech Community](https://tuliptreetechcomm.slack.com) on Slack, or file a bug at [emerson-issues](https://github.com/tuliptreetech/emerson-issues).
