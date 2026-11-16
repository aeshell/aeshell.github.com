---
date: '2026-11-06T09:00:00+01:00'
draft: false
title: 'Customizing Help Output'
weight: 5
---

Every knob that shapes `--help` in one place: what renders where, which attribute controls it, and what wins when several apply. (Spacing simplified in the samples below.)

## Where everything renders

A fully dressed `--help` looks like this, top to bottom:

```
Deploy an application                            <- description
Usage: deploy [OPTIONS] <artifact>               <- synopsis (collapseSynopsis)

Runs the deployment pipeline.                    <- header
Arguments:                                       <- argumentsSection = FIRST (or LAST: after Options:)
  <artifact>         The artifact to deploy
Options:                                         <- default Options section
  -h, --help             Display this help and exit
      --target=<target>  Target environment
Environments:                                    <- helpGroup (@Option)
      --prod             Deploy to production
Examples:                                        <- provider sections
  deploy app.jar       Deploy the jar
Documentation: https://example.com/deploy        <- helpUrl
For support, contact ops@example.com             <- footer
```

For group commands, a `<name> commands:` listing (or the named `helpGroup` sections plus `Other:`) is inserted after the options and before the footer. A group-level `-h` behaves like the subcommand's own: `app -h run` shows run's help instead of failing on its required options. The provider's additional sections merge into that listing: a section whose name matches a `helpGroup` is appended to the group instead of creating a duplicate heading.

## Which knob do I need?

| I want to… | Use |
|---|---|
| Collapse a long `Usage:` line to `[OPTIONS]` | `collapseSynopsis = Toggle.ON` |
| Show each option's default under its description | `showDefaultValues = Toggle.ON` |
| Print my own options before named groups | `defaultOptionsFirst = Toggle.ON` |
| Print the header before the `Usage:` line instead of after it (terminal `--help` only) | `headerBeforeSynopsis = Toggle.ON` |
| Reject a repeated single-value option | `failOnDuplicateOptions = Toggle.ON` |
| Give positionals their own `Arguments:` heading, first or last | `argumentsSection = ArgumentsSection.FIRST` (or `LAST`) |
| Sort options alphabetically | `sortOptions = true` |
| Static brand text or examples, top or bottom | `header` / `footer` |
| Dynamic or plugin-provided sections | `helpSectionProvider`, or implement `HelpSectionProvider` on the command itself |
| One provider serving many commands | A `HelpContext` overload, keyed by `context.fullName()` |
| This command listed under a heading in the parent | `helpGroup` on the *subcommand* (it renders in the parent, not here) |
| Show a positional inside an option group | `helpGroup` on `@Argument`/`@Arguments` (+ `order` to position it) |
| A docs link at the end of help | `helpUrl` |

## What wins

Each layer is stated once here; the individual attributes link back to this page.

- **Header/footer/sections:** an explicit `HelpSectionProvider` value beats the annotation `header`/`footer`. With no provider set, a command that implements `HelpSectionProvider` provides for itself. Headers and footers wrap at the help width like everything else, so providers can return plain sentences; explicit line breaks in the text are kept as-is. A line that starts with whitespace is never wrapped, so indent example commands to keep them copy-pasteable.
- **Toggles:** an explicit `ON`/`OFF` beats the parent group's resolved value, which beats the fleet default, which beats off. The arguments section works the same way with four states (`OFF`/`FIRST`/`LAST`), defaulting to off instead of a toggle:

```java
AeshCommandRegistryBuilder.<CommandInvocation>builder()
    .helpDefaults(EnumSet.of(HelpFeature.SHOW_DEFAULT_VALUES))
    .argumentsSectionDefault(ArgumentsSection.FIRST)
    .command(MyGroup.class)
    ...
```

Set the fleet defaults once on the registry builder; every container the registry builds inherits them. Only applications that hand-roll `AeshCommandContainerBuilder` instances outside a registry need to set them per builder.

`showDefaultValues` also governs the generated reference docs (AsciiDoc, Markdown, AI skill files): without it, no `Default` line or column is rendered. Rendered defaults always show the raw declared expression — a default of `${env:API_KEY:-}` is documented as-is, never the resolved secret from the generating shell.

## ANSI colors

Help uses ANSI colors on a terminal and plain text when stdout is redirected (`mycli --help > help.txt` stays plain), unless `FORCE_COLOR`/`CLICOLOR_FORCE` is set or `NO_COLOR` is present (`NO_COLOR` always wins). `AeshRuntimeRunner` applies this automatically. Applications that run commands through `CommandRuntime` directly resolve the same rule once and pass the boolean:

```java
boolean colors = AeshRuntimeRunner.AnsiMode.AUTO.resolve();
AeshCommandRuntimeBuilder.<CommandInvocation>builder()
    .commandRegistry(registry)
    .ansiColors(colors)
    .build();
```

## Capturing output

Everything aesh itself writes — command output and the generated `--help` — goes to the shell of the runtime (`invocation.println` writes to `invocation.getShell()`). To capture it without implementing `Shell` for its write methods, set a handler on the runtime builder or the runner:

```java
AeshCommandRuntimeBuilder.<CommandInvocation>builder()
    .commandRegistry(registry)
    .commandOutputHandler(captured::append)
    .build();
```

The handler tees: the shell still receives every string, and the handler additionally gets a copy. With no shell on the runtime the output goes to `System.out` as before, plus the handler copy.

## Grouped positionals

A positional with a `helpGroup` leaves the positional flow and renders inside that option group, sharing the group's `order` namespace with its options (lower prints first; ties keep options before positionals, positionals in index order). Ungrouped positionals are unaffected, so a command can mix both.

Generated reference docs (AsciiDoc, Markdown, AI skill files) render the same groups as subsections, with ungrouped options directly under the heading as before. Grouped positionals stay in the docs' `ARGUMENTS` section.

```java
@Option(description = "Target environment", helpGroup = "Environments", order = 1)
String target;

@Argument(description = "The artifact to deploy", helpGroup = "Environments", order = 2)
String artifact;
```

## Help width

Help wraps to the live terminal width when one answers, so the same `--help` reflows on narrow and wide terminals. Resolution order: the `aesh.help.width` system property, then the `COLUMNS` environment variable, then the terminal width, then 80 columns. Anything below 40 columns clamps up to 40.

## Usage errors

After a usage error (unknown option, missing value) the runner prints the error plus the full help by default. For commands with many options that scrolls the error away, so the runner can print the `Usage:` block alone instead — optionally collapsed — followed by a hint:

```
ERROR: The option --no-such-option is unknown.
Usage: camel ps [-h] [--sort=<sort>] [--json]
Try 'camel ps --help' for more information.
```

```java
AeshRuntimeRunner.builder()
    .command(MyCommand.class)
    .usageErrorMode(AeshRuntimeRunner.UsageErrorMode.COLLAPSED_USAGE)
    ...
```

| Mode | Prints after the error |
|---|---|
| `FULL_HELP` (default) | The full help, exactly as before, with no hint |
| `USAGE` | The `Usage:` block plus `Try '<command> --help' for more information.` |
| `COLLAPSED_USAGE` | The usage collapsed to `Usage: cmd [OPTIONS]`, plus the hint |
| `HINT_ONLY` | Only the hint, no usage |

`--help` itself always keeps the full list. To render the block yourself, `CommandLineParser.printSynopsis(collapsed)` returns the `Usage:` lines alone (honoring ANSI mode, with `[COMMAND]` for groups) — no need to cut it out of `printHelp()`.

## One command using several knobs

```java
@CommandDefinition(
    name = "deploy",
    description = "Deploy an application",
    generateHelp = true,
    header = "Runs the deployment pipeline.",
    footer = "For support, contact ops@example.com",
    helpUrl = "https://example.com/deploy",
    argumentsSection = ArgumentsSection.FIRST,
    showDefaultValues = Toggle.ON
)
public class DeployCommand implements Command<CommandInvocation> {

    @Option(description = "Target environment", defaultValue = "staging")
    String target;

    @Option(description = "Deploy to production", helpGroup = "Environments", hasValue = false)
    boolean prod;

    @Argument(description = "The artifact to deploy")
    String artifact;

    @Override
    public CommandResult execute(CommandInvocation invocation) {
        ...
    }
}
```

## Beyond the terminal

The same providers feed the generated docs (AsciiDoc, Markdown, AI skill files), where the `HelpContext` also carries the output format so content can differ per format. See [Documentation Generation](/docs/aesh/documentation-generation).
