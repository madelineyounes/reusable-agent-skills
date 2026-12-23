# Reusable agent skills

Keep skills here so multiple projects can use the same instructions and pin the revision they tested.

| Skill | When to use it |
| --- | --- |
| [`verified-coding`](skills/verified-coding/SKILL.md) | Make a focused repository change and report the checks that establish the fix and preserve existing behavior. |

The [evaluation harness pilot](https://github.com/madelineyounes/agent-eval-harness/tree/main/examples/skill-pilot-v1) used `verified-coding` at local tag `v0.1.0` in two repositories. The published skill is identical to that tested version.

## Install a pinned version

Clone this repository into a checkout for skill installs. The commands below pin and install `verified-coding` for Codex. Copy only the skill you intend to use.

```sh
git checkout --detach a16c25f54ebea323c5eb445f1d92d132de1cd21b
skill_home="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skill_home"
cp -R skills/verified-coding "$skill_home/"
git rev-parse HEAD
```

On PowerShell, run the following commands from the checkout.

```powershell
git checkout --detach a16c25f54ebea323c5eb445f1d92d132de1cd21b
$skillHome = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME ".codex" }
$skills = Join-Path $skillHome "skills"
New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -Recurse -Force skills/verified-coding -Destination $skills
git rev-parse HEAD
```

Start a new session and invoke `$verified-coding` with the task. Save the SHA printed by Git with any evaluation run. To reinstall the exact same revision, use that SHA in the checkout command. To update, fetch updates in the source checkout, check out the newer version, and repeat the copy.

## Add a skill

Put each skill in `skills/<name>/SKILL.md` and add it to the table above. Keep project-specific commands in the project that owns them. To test a new version, use it on a real task and save the skill commit and the observed check results.
