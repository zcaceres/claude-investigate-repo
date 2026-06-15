# claude-investigate-repo - archived

> [!IMPORTANT]
> **Moved to the skills collection:** [`zcaceres/skills`](https://github.com/zcaceres/skills)
>
> New home: [`skills/investigate-repo`](https://github.com/zcaceres/skills/tree/main/skills/investigate-repo)

This standalone repo is archived. The `investigate-repo` skill now lives in the
central skills collection.

## Install from the new home

```sh
npx skills add zcaceres/skills -s investigate-repo -g
```

Use `/investigate-repo [repo-url-or-path]` after installing.

## What it does

Given a GitHub URL (or other git repo URL), the skill:

1. Pulls repo metadata (age, stars, license, last push, author concentration)
2. Clones shallow into a temp dir — never the user's working directory
3. Maps the tree: file counts by extension, largest files, top-level layout
4. Reads the README, manifest (`package.json`, `pyproject.toml`, etc.), entry points, CI workflows, and install/postinstall scripts
5. Runs static-analysis sweeps for malicious patterns:
   - `eval` / `new Function` / `child_process` / `os.system` / pickle / yaml.load
   - Network beacons, exfil URLs, hardcoded credentials
   - Base64 / hex blobs, minified JS shipped as source
   - npm `preinstall` / `postinstall` hooks, Python `setup.py` `cmdclass`
   - Native binaries with no build script
6. Reviews dependencies for git/tarball URLs, typosquats, suspicious low-level deps
7. Sanity-checks git history (single-author, all-same-day, force-pushes)
8. Produces a structured report with **Verdict** (SAFE / SUSPICIOUS / DANGEROUS / INCONCLUSIVE) and findings cited by `path:line`

It never installs, builds, or executes anything from the target repo. Static analysis only.

Trigger it with phrases like:

- "investigate this repo: <url>"
- "is this repo safe?"
- "audit this GitHub repo for malicious code"
- "vet this dependency before I install it"

## Required tools on the host

- `git` — for cloning
- `gh` (optional) — for repo metadata; the skill falls back to web fetch if unavailable
- `rg` (preferred) or `grep` — for pattern sweeps
- `find` — macOS-aware (`stat -f` vs Linux `-printf`)

## Tool restrictions

The skill is declared with `allowed-tools: Read, Grep, Glob, Bash, WebFetch`. No `Edit` or `Write` to the target repo. The Bash usage is scoped to clone, list, grep, and git log — not to install or execute target code.

## Output

A markdown report inline in chat, structured as:

```
# investigate-repo: <owner>/<repo>

**Verdict:** SAFE / SUSPICIOUS / DANGEROUS / INCONCLUSIVE — one line of justification.

## Repo at a glance
## Findings
  ### 🔴 Critical
  ### 🟡 Concerning
  ### 🟢 Notes
## What I did NOT check
## Recommendation
```

## License

MIT
