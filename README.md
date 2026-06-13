# Skills

A personal collection of agent skills for Codex and Claude.

This repository follows a lightweight skill-collection layout inspired by
`mizchi/skills`: each skill lives at `<category>/<skill-name>/SKILL.md` and can
be installed directly from that subdirectory. The repository root intentionally
does not require an `apm.yml` for now.

## Layout

```text
<category>/
  <skill-name>/
    SKILL.md
    agents/
      openai.yaml
```

The category is a repository convention, not an APM requirement. APM treats the
install target as a repository subdirectory that contains `SKILL.md`.

## Install

Install an individual skill with APM:

```sh
apm install -g <owner>/skills/coding/plan-change
apm install -g <owner>/skills/coding/plan-bugfix
apm install -g <owner>/skills/git/release-my-repo
```

Replace `<owner>` with the GitHub account or organization that hosts this
repository.

Project-local installs can be declared from another project's `apm.yml`:

```yaml
dependencies:
  apm:
    - <owner>/skills/coding/plan-change
    - <owner>/skills/coding/plan-bugfix
    - <owner>/skills/git/release-my-repo
```

## Usage

Codex discovers skills by the `name` field in each `SKILL.md`, not by the
directory path. Invoke these skills by name:

```text
$plan-change
$plan-bugfix
$release-my-repo
```

The directory path is for installation and organization. The skill name is for
invocation.

## Skills

| Skill | Install path | Use when |
| --- | --- | --- |
| `plan-change` | `coding/plan-change` | Planning a code change before editing files, including new features, refactors, behavior changes, enhancements, code additions, or other non-bugfix implementation work. |
| `plan-bugfix` | `coding/plan-bugfix` | Planning a bug fix before editing files, including errors, failing tests, regressions, unexpected behavior, broken workflows, or mismatches between expected and actual results. |
| `release-my-repo` | `git/release-my-repo` | Running a personal `VERSION`-based GitHub release branch cycle with an explicit approval gate before mutating git or GitHub state. |

## Authoring Notes

- Keep each skill self-contained under `<category>/<skill-name>/`.
- Use lowercase hyphen-case skill names.
- Keep `SKILL.md` concise and put trigger guidance in the frontmatter
  `description`.
- Add scripts, references, or assets only when the skill needs reusable
  resources.
- Prefer adding a root `apm.yml` later only if this repository needs bundled
  dependencies, root-level compilation, or package-level metadata.
