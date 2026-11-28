# tpl

Render templated dotfiles using data sourced from the environment, a config file, or CLI arguments. Supports one-shot rendering and live file watching.

## Install with mise

With [mise](https://mise.jdx.dev/) installed, use the public GitHub release directly:

```sh
mise use --global github:dfontana/tpl@latest
mise exec -- tpl --version
```

Omit `--global` to install for one project. For a reproducible install, use an
exact version such as `github:dfontana/tpl@0.1.1` instead of `@latest`. Release
binaries are available for Linux x86-64 and ARM64 (glibc) and Apple Silicon macOS.
From a source checkout, you can also run `cargo install --locked --path .`.

## Config file

Default location: `~/.config/tpl/tpl/config.toml` (override with `-c <path>`).

Multiple `-c` flags can be given. The files are merged in order: `tpls` lists are concatenated and top-level keys are merged with later files winning on conflict. When any `-c` is provided the default config path is not used.

```toml
# Each [[tpls]] entry maps a source template to a rendered destination.
# Paths must be absolute or home-relative (~).
[[tpls]]
src = "~/.config/foo/foo.toml.tpl"
dst = "~/.config/foo/foo.toml"

[[tpls]]
src = "~/.config/bar/bar.conf.tpl"
dst = "~/.config/bar/bar.conf"

# Any top-level key outside [[tpls]] becomes available as cfg.<key> in templates.
theme = "dark"
font_size = 14
```

## Template syntax

Templates use [MiniJinja](https://docs.rs/minijinja) (Jinja2-compatible) syntax. All referenced variables must resolve — undefined variables are a hard error.

### Variable interpolation

```
{{ expression }}
```

### Control flow

```
{% if condition %} ... {% endif %}
{% for item in list %} ... {% endfor %}
```

### Comments

```
{# this is a comment #}
```

### Filters

```
{{ value | upper }}
{{ value | default("fallback") }}
{{ value | replace("old", "new") }}
```

See the [MiniJinja filter reference](https://docs.rs/minijinja/latest/minijinja/filters/index.html) for the full list.

---

## Data sources

### `env` — environment variables

Access any environment variable. Keys are **case-insensitive** (always uppercased internally).

```
{{ env.HOME }}
{{ env.XDG_CONFIG_HOME }}
{{ env.my_var }}   {# resolves MY_VAR from the environment #}
```

### `cfg` — config file values

Access any top-level key from `config.toml` that is not `tpls`.

```
{{ cfg.theme }}
{{ cfg.font_size }}
```

Values can be any TOML type (string, integer, boolean, array, table).

### `cli` — command-line arguments

Pass `key=value` pairs after `--` on the command line:

```sh
tpl -- theme=light font_size=16
```

Access them in templates:

```
{{ cli.theme }}
{{ cli.font_size }}
```

### Magic (bare variable names)

Use a variable directly without a prefix and `tpl` will search all three sources in priority order:

**CLI → environment → config**

```
{{ theme }}   {# checks cli.theme, then env.THEME, then cfg.theme #}
```

The first source to have the key wins. This is useful for variables that can come from any source.

---

## Usage

**One-shot** — render all templates once and exit:

```sh
tpl
tpl -c /path/to/config.toml
tpl -c base.toml -c override.toml
tpl -- key=value key2=value2
```

**Watch mode** — re-render whenever a source template or the config file changes:

```sh
tpl watch
tpl watch -c base.toml -c override.toml
tpl watch --debounce 1s    # default: 500ms
```

**Verbosity:**

```sh
tpl -v     # info
tpl -vv    # debug (also enables deadlock detection)
```

## Releasing

Pull requests and manual runs test, build, and package all three targets without
publishing. Only a tag push to `dfontana/tpl` can publish, and only for a stable
`vMAJOR.MINOR.PATCH` matching `Cargo.toml` after all three builds pass.

1. Bump the package version in `Cargo.toml` and refresh `Cargo.lock` (for
   example, with `cargo test --all-targets`). Verify with
   `cargo test --locked --all-targets`, then land both files on `master`.
2. Push a **new lightweight tag** for the version at the exact reviewed commit on
   canonical `master`. Do not pre-create a release or move a tag. Use GitHub tag
   rulesets to restrict who can create `v*` tags and to prevent their updates or
   deletion while a release is publishing.
3. In the GitHub Actions run for that tag push, confirm all builds and the
   publisher succeeded. Check that the tag points to the reviewed commit and
   that the release is public, is not a prerelease, and has exactly these three
   uploaded assets:

   - `tpl-x86_64-unknown-linux-gnu.tar.gz`
   - `tpl-aarch64-unknown-linux-gnu.tar.gz`
   - `tpl-aarch64-apple-darwin.tar.gz`

The publisher creates a draft, uploads and verifies all three assets, then
publishes it. These are separate GitHub API calls, so a failed run can leave a
draft. Confirm the draft belongs to the failed run and that the tag still
points to the same reviewed commit.
Delete **only that draft**, leaving the tag in place, then rerun the original
tag-push workflow (not a manual dispatch). The publisher will not resume or
replace an existing draft or release. If an incorrect release is already
public, fix it with a new version and tag.
