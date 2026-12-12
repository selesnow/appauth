# Install skills for AI agents

The package ships two skills for AI agents (Claude Code, Codex and
others), written in English: `appauth` (function reference, database
schema, events, interface identifiers) and `appauth-secure-shiny`
(adopting `appauth`, migrating hand-written authentication, security
audit of an application). The function copies them from the installed
package into the skills directory of a project or of the user.

## Usage

``` r
aa_install_skills(
  path = NULL,
  agent = c("claude", "agents"),
  global = FALSE,
  overwrite = FALSE
)
```

## Arguments

- path:

  Directory to copy to. Computed from `agent` by default.

- agent:

  Which agent to copy for: `"claude"` (`.claude/skills`, Claude Code) or
  `"agents"` (`.agents/skills`, Codex, Posit Assistant and others).
  Ignored if `path` is set.

- global:

  Copy to the user's home directory (`~`) rather than to the current
  project.

- overwrite:

  Overwrite skills that are already installed (for example, after a
  package update).

## Value

An invisible vector of paths to the installed skills.

## Examples

``` r
# into a temporary directory, as into the current project for Claude Code
path <- file.path(tempdir(), ".claude", "skills")
aa_install_skills(path)
#> Skills installed: appauth, appauth-secure-shiny -> /tmp/RtmpmMdw2u/.claude/skills

# overwriting after a package update
aa_install_skills(path, overwrite = TRUE)
#> Skills installed: appauth, appauth-secure-shiny -> /tmp/RtmpmMdw2u/.claude/skills

unlink(path, recursive = TRUE)
```
