# Installation

## Agent Skills CLI

Use the external [skills CLI](https://github.com/vercel-labs/skills)
(Node.js 22.20 or later). Preview and install the full bundle globally:

```bash
npx skills add 0x12th/0x12th-playbooks --list
npx skills add 0x12th/0x12th-playbooks -g
```

Select all four skills and the agents you use. For explicit targets, for example:

```bash
npx skills add 0x12th/0x12th-playbooks -g -a codex zed hermes-agent --skill '*'
```

Choose symlinks for one shared bundle, or `--copy` for independent agent copies.
Omit `-g` for project-local installation. See the upstream
[CLI reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)
and [agent paths](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

### Update

```bash
npx skills list -g
npx skills check -g --source 0x12th/0x12th-playbooks
npx skills update -g --source 0x12th/0x12th-playbooks
```

The source filter avoids updating skills from other repositories. Stop agents
before updating. Update the bundle together and verify the installed revisions,
including the supporting files, before restarting. Individual CLI installs and
updates do not inherit the retired installer's multi-home rollback guarantees.
Resolve partial updates before using a mixed bundle.

### Pinned versions and selected skills

To install the latest published release at its exact tag:

```bash
npx skills add 0x12th/0x12th-playbooks@v0.23.0 -g --skill '*'
```

To install only the review/delivery pair from that release:

```bash
npx skills add 0x12th/0x12th-playbooks@v0.23.0 -g --skill engineering-code-review engineering-delivery
```

Re-add a pinned bundle at the desired ref when changing versions. Keep
`engineering-code-review` and `engineering-delivery` on the same revision:
from `v0.14.0`, concrete review belongs to Code Review, and Delivery requires
its matching review skill for review tasks. Architecture and Product Evolution
can be installed independently. An unrelated skill named `code-review` may
compete for automatic selection; inspect its origin before removing or changing it.

## Migrate from install.sh

The shell installer and its tests are retired on `master`. Existing installed
copies remain on disk. Earlier tags, including
[v0.22.1](https://github.com/0x12th/0x12th-playbooks/blob/v0.22.1/docs/installation.md),
retain their matching installer and documentation. Old commands targeting
`master/install.sh` must be replaced with Skills CLI (or a manual install).

Stop agents before migrating. Inspect the four named skills in
`~/.agents/skills`, `~/.codex/skills`, `~/.claude/skills`, the active Hermes home,
and any project-local or nested copies. Back up existing copies and
customizations outside all skill roots. Move only obsolete copies out of those
roots; do not touch unrelated skills or other profiles. If an earlier
installation left a `.0x12th-playbooks.*` recovery directory, retain it until
manual recovery is complete.

Install through Skills CLI, verify all intended skills and supporting files, and
check which copy each agent loads in a fresh session. If migration fails, remove
only the new conflicting installs and restore the backed-up copies. Keep local
variants in a fork or a separately managed project skill. Do not alternate CLI
updates with manual copies for the same destination.

## Agent paths

| Agent | Global path | CLI identifier |
| --- | --- | --- |
| Codex | `~/.agents/skills` | `codex` |
| Zed | `~/.agents/skills` | `zed` |
| Claude Code | `~/.claude/skills` | `claude-code` |
| Hermes Agent | `~/.hermes/skills` by default | `hermes-agent` |

### Hermes Agent

Skills CLI v1.13.1 supports `HERMES_HOME` and `HERMES_DATA_DIR_SUFFIX` for
Hermes profiles. Set the intended home explicitly if it differs from the default:

```bash
HERMES_HOME=/absolute/path/to/profile npx skills@1.13.1 add 0x12th/0x12th-playbooks -g -a hermes-agent --skill '*'
```

Use the same profile environment for subsequent CLI operations. Check the actual
loaded path; do not assume a shell outside Hermes knows its active profile.
According to the [Hermes Skills System documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills#external-skill-directories),
project-local skills take precedence over profile-local skills, which take
precedence over configured external directories. [Profiles](https://hermes-agent.nousresearch.com/docs/user-guide/profiles)
have separate Hermes homes. Prefer one authoritative source per setup.
Symlink installations can share a canonical copy across agents and profiles;
updating that copy can affect every linked reader. For profiles requiring
independently pinned versions, manage separate manual copies instead. Do not
remove other profiles' skills during migration.

### Zed

Zed can import a single `SKILL.md` from a raw URL, but it does not include
supporting references, templates or examples. The core retains safety and
routing rules; full-folder installation remains preferred.

```text
https://raw.githubusercontent.com/0x12th/0x12th-playbooks/master/skills/engineering-architecture/SKILL.md
https://raw.githubusercontent.com/0x12th/0x12th-playbooks/master/skills/engineering-code-review/SKILL.md
https://raw.githubusercontent.com/0x12th/0x12th-playbooks/master/skills/engineering-delivery/SKILL.md
https://raw.githubusercontent.com/0x12th/0x12th-playbooks/master/skills/product-evolution/SKILL.md
```

If any agent does not discover installed skills, see [Agent Bootstrap](agent-bootstrap.md).

## Manual installation into an unsupported directory

Use this only if CLI does not manage the desired path, or if you need a
separately controlled copy. Clone the desired revision (omit `--branch` for
the default branch):

```bash
git clone --branch v0.23.0 --depth 1 https://github.com/0x12th/0x12th-playbooks.git
```

Stop readers and other writers. Choose a dedicated skills root, not an individual
skill directory, a symlink, or a path overlapping the clone. Back up the four
managed folders outside skill roots, preserving current contents. Move those
folders out of the destination before copying, so stale files cannot remain.
Leave all neighboring skills untouched. After confirming the chosen root and
that the four managed destinations are absent, copy the complete skill folders:

```bash
skills_root=/absolute/path/to/skills
mkdir -p "$skills_root"
cp -a 0x12th-playbooks/skills/engineering-architecture \
  0x12th-playbooks/skills/engineering-code-review \
  0x12th-playbooks/skills/engineering-delivery \
  0x12th-playbooks/skills/product-evolution "$skills_root/"
```

For a selected installation, copy only the matching review/delivery pair or
either independent skill. Verify the copied files against the chosen revision
and verify agent discovery before restarting. This procedure is manual, not
transactional: if any copy fails, restore the previous bundle before using it.
