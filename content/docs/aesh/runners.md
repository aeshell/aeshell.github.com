---
date: '2026-01-12T11:00:00+01:00'
draft: false
title: 'Console and Runtime Runners'
weight: 13
---

Æsh provides two main runner classes for executing commands: `AeshConsoleRunner` for interactive console applications and `AeshRuntimeRunner` for programmatic command execution.

## AeshConsoleRunner

`AeshConsoleRunner` creates an interactive console with a read-eval-print loop (REPL). It's ideal for building CLI applications where users type commands interactively.

### Basic Usage

```java
import org.aesh.AeshConsoleRunner;

public class InteractiveShell {
    public static void main(String[] args) {
        AeshConsoleRunner.builder()
                .command(MyCommand.class)
                .prompt("[myshell]$ ")
                .addExitCommand()
                .start();
    }
}
```

### Builder API

The `AeshConsoleRunner.builder()` provides a fluent API for configuration:

#### Command Registration

```java
AeshConsoleRunner.builder()
    // Register a single command class
    .command(HelloCommand.class)
    
    // Register multiple commands
    .command(GreetCommand.class)
    .command(ExitCommand.class)
    
    // Register a command instance
    .command(new CustomCommand())
    
    // Register commands from a registry
    .commandRegistry(myCommandRegistry)
```

#### Prompt Configuration

```java
AeshConsoleRunner.builder()
    // Simple string prompt
    .prompt("[myapp]$ ")
    
    // Dynamic prompt using a Prompt object
    .prompt(new Prompt("[" + getCurrentDirectory() + "]$ "))
```

#### Exit Command

```java
AeshConsoleRunner.builder()
    // Add default exit command (responds to "exit" and "quit")
    .addExitCommand()
    
    // The exit command allows users to exit the shell gracefully
```

#### Dynamic Prompt Supplier

```java
AeshConsoleRunner.builder()
    // Dynamic prompt called before each readline cycle
    .promptSupplier(() -> Prompt.builder()
            .line("myapp on " + getGitBranch())
            .line("> ")
            .build())
```

When set, takes precedence over a static prompt. Enables starship-style prompts that change based on context.

#### Command Execution Listener

```java
AeshConsoleRunner.builder()
    // Callback after each command completes (3-arg form)
    .commandExecutionListener((commandLine, result, durationMs) -> {
        System.out.println("Took " + durationMs + "ms");
    })
```

Fires after each command finishes execution with the full command line, result, and wall-clock duration.
Also fires for pre-Process errors (command not found, parse errors) so consumers get a complete view of all command outcomes.

To receive the exception that caused a failure, override the 4-arg default method:

```java
AeshConsoleRunner.builder()
    .commandExecutionListener(new CommandExecutionListener() {
        @Override
        public void onCommandComplete(String commandLine, CommandResult result, long durationMs) {
            // called for success and non-exception failures
        }

        @Override
        public void onCommandComplete(String commandLine, CommandResult result,
                long durationMs, Throwable error) {
            if (error != null) {
                log.error("Command '{}' failed: {}", commandLine, error.getMessage());
            }
        }
    })
```

The `error` parameter is `null` on success and carries the exception on failure. Existing 3-arg lambdas continue to work unchanged via the default delegation.

#### Command Output Handler

Capture what commands write via `invocation.println()` / `invocation.print()`, separately from readline chrome, prompt drawing, and ANSI escape sequences:

```java
StringBuilder capturedOutput = new StringBuilder();

AeshConsoleRunner.builder()
    .command(MyCommand.class)
    .commandOutputHandler(capturedOutput::append)
    .addExitCommand()
    .start();
```

Output is teed to both the terminal and the handler. When not set (the default), no overhead is added to the output path. This is primarily useful for test frameworks that need clean command output without parsing the full terminal buffer.

#### onReady Callback

`start()` blocks until the console exits, so test frameworks and embedders that start the REPL on a background thread need a reliable signal that readline is armed before sending the first command:

```java
CountDownLatch ready = new CountDownLatch(1);
CountDownLatch done = new CountDownLatch(1);

new Thread(() -> {
    AeshConsoleRunner.builder()
        .command(MyCommand.class)
        .addExitCommand()
        .commandExecutionListener((line, result, durationMs) -> done.countDown())
        .onReady(ready::countDown)   // fires after readline is armed, before blocking
        .start();
}).start();

ready.await(5, TimeUnit.SECONDS);   // guaranteed: readline is now accepting input
connection.read("mycommand" + Config.getLineSeparator());
done.await(5, TimeUnit.SECONDS);
```

Without `onReady`, the only alternative is a `Thread.sleep()` which is fragile on slow CI environments.

#### Driving aesh Over Pipes

Test harnesses and embedders driving an interactive session over plain JDK streams should use readline's `org.aesh.terminal.StreamConnection` — no hand-rolled connection needed:

```java
PipedInputStream pipeIn = new PipedInputStream(4096);
PipedOutputStream testOut = new PipedOutputStream(pipeIn);
ByteArrayOutputStream consoleOut = new ByteArrayOutputStream();
StreamConnection connection = new StreamConnection(StandardCharsets.UTF_8, pipeIn, consoleOut);
connection.setReaderDeathHook(death -> log.error("reader died", death));

AeshConsoleRunner.builder()
    .connection(connection)
    .command(MyCommand.class)
    .start();
```

Semantics worth knowing:

- The connection reports interactive, so the console runs in async mode; `isInteractive() == false` (e.g. `TerminalConnection` over pipes) would drop to synchronous handling instead.
- Input written immediately after a completion fires is safe: bytes arriving between readline cycles are buffered in the decoder and delivered on re-arm (post-#634 the re-arm itself cannot be skipped silently, so no readiness gate is needed between commands).
- `close()` interrupts the reader and fires the close handler but never closes caller-owned streams — close `pipeIn`/`testOut` explicitly.
- A dead reader wedges every later command silently, so in tests assert the death hook stayed quiet for the whole session.

#### Command Not Found Handler

```java
AeshConsoleRunner.builder()
    // Simple handler — just the line and output consumer
    .commandNotFoundHandler((line, output) -> {
        output.accept("Unknown command: " + line);
    })
```

For "did you mean?" suggestions, override the enhanced method that provides the unknown command name and the list of available commands:

```java
import org.aesh.command.CommandNotFoundHandler;
import java.util.Collection;
import java.util.function.Consumer;

AeshConsoleRunner.builder()
    .settings(SettingsBuilder.builder()
        .commandNotFoundHandler(new CommandNotFoundHandler() {
            @Override
            public void handleCommandNotFound(String line, Consumer<String> output) {
                output.accept("Unknown: " + line);
            }

            @Override
            public void handleCommandNotFound(String line, Consumer<String> output,
                    String unknownCommand, Collection<String> availableCommands) {
                String closest = findClosest(unknownCommand, availableCommands);
                if (closest != null) {
                    output.accept("'" + unknownCommand + "' is not a command. "
                            + "Did you mean '" + closest + "'?");
                } else {
                    output.accept("Unknown command: " + unknownCommand);
                }
            }
        })
        .build())
```

The handler is also called for **nested subcommand typos** — when a group command receives an invalid subcommand, the handler receives the unknown subcommand name and the available subcommand names at that level. See [Group Commands - Subcommand Not Found](/docs/aesh/group-commands#subcommand-not-found) for details.

#### Shell Escape (Native Commands)

Enable the `!` prefix to run native OS commands directly from the REPL:

```java
AeshConsoleRunner.builder()
    .command(MyCommand.class)
    .enableShellEscape(true)
    .addExitCommand()
    .start();
```

Users can then run any OS command by prefixing it with `!`:

```
[myshell]$ !ls -la
total 42
drwxr-xr-x  5 user user 4096 Aug  4 14:00 .
...
[myshell]$ !docker ps
CONTAINER ID   IMAGE     STATUS
abc123         myapp     Up 2 hours
[myshell]$ deploy --env staging
Deployed to staging.
```

On Unix/macOS, commands run via `sh -c`. On Windows, commands run via `cmd /c`, which supports `.bat` and `.cmd` files natively. PowerShell `.ps1` scripts are dispatched to `pwsh -File` when PowerShell Core is installed, otherwise to `powershell -File` (with `-ExecutionPolicy Bypass`) on Windows; on Unix, `.ps1` uses `pwsh -File` when available and falls back to `sh -c`.

Terminal input is forwarded to the native process stdin while it runs, so interactive commands work:

```
[myshell]$ !python
Python 3.12.0
>>> print("hello")
hello
>>> exit()
[myshell]$
```

Input semantics: typed input is echoed back (readline is not line-editing during native execution), Ctrl-C interrupts the process instead of reaching its stdin, and Ctrl-D closes process stdin (EOF). There is no pseudo-terminal — full-screen programs like `vim` will not render correctly.

Shell escape is **disabled by default** for security. It only applies to interactive console mode (`AeshConsoleRunner`), not `AeshRuntimeRunner`. You can also enable it via `SettingsBuilder`:

```java
SettingsBuilder.builder()
    .enableShellEscape(true)
    .build();
```

#### Settings Configuration

```java
import org.aesh.terminal.tty.Settings;

AeshConsoleRunner.builder()
    .settings(Settings.builder()
        .enableAlias(true)
        .historyFile("/path/to/.history")
        .historySize(500)
        .logging(true)
        .enableExport(true)
        .build())
```

### Complete Example

```java
import org.aesh.AeshConsoleRunner;
import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Option;

@CommandDefinition(name = "echo", description = "Echo text to output")
class EchoCommand implements Command<CommandInvocation> {
    
    @Option(shortName = 'n', hasValue = false, description = "Do not output trailing newline")
    private boolean noNewline;
    
    @Option(description = "Text to echo")
    private String text;
    
    @Override
    public CommandResult execute(CommandInvocation invocation) {
        if (text != null) {
            if (noNewline) {
                invocation.print(text);
            } else {
                invocation.println(text);
            }
        }
        return CommandResult.SUCCESS;
    }
}

public class MyConsole {
    public static void main(String[] args) {
        AeshConsoleRunner.builder()
                .command(EchoCommand.class)
                .prompt("[console]$ ")
                .addExitCommand()
                .start();
    }
}
```

### Lifecycle Methods

Once started, the console runs until:
- The user executes an exit command
- The program is interrupted (Ctrl+C)
- An error occurs

The `start()` method blocks until the console exits.

## AeshRuntimeRunner

`AeshRuntimeRunner` executes commands programmatically without an interactive console. It's useful for scripting, testing, or executing commands based on application logic.

### Basic Usage

```java
import org.aesh.AeshRuntimeRunner;

public class ProgrammaticExecution {
    public static void main(String[] args) {
        AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
                .command(MyCommand.class)
                .build();
        
        // Execute a command
        String result = runner.execute("mycommand --option value arg1");
        System.out.println(result);
    }
}
```

### Builder API

Similar to `AeshConsoleRunner`, but without interactive features:

```java
AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
    // Register commands
    .command(Command1.class)
    .command(Command2.class)
    
    // Configure settings
    .settings(Settings.builder()
        .enableAlias(true)
        .enableExport(true)
        .build())
    
    .build();
```

#### Command Not Found Handler

```java
AeshRuntimeRunner.builder()
    .command(MyGroupCommand.class)
    .commandNotFoundHandler((line, output) -> {
        output.accept("Unknown: " + line);
    })
    .args(args)
    .execute();
```

The enhanced handler receives the unknown command name and available commands for "did you mean?" suggestions:

```java
AeshRuntimeRunner.builder()
    .command(MyGroupCommand.class)
    .commandNotFoundHandler(new CommandNotFoundHandler() {
        @Override
        public void handleCommandNotFound(String line, Consumer<String> output) {
            output.accept("Unknown: " + line);
        }

        @Override
        public void handleCommandNotFound(String line, Consumer<String> output,
                String unknownCommand, Collection<String> availableCommands) {
            String closest = findClosest(unknownCommand, availableCommands);
            if (closest != null) {
                output.accept("Did you mean '" + closest + "'?");
            } else {
                handleCommandNotFound(line, output);
            }
        }
    })
    .args(args)
    .execute();
```

In `AeshRuntimeRunner`, the `output` consumer writes to `System.err`. For subcommand typos, the handler is called first, then the command's help is displayed.

#### Argument Files

An argument that is exactly `@file` is replaced by the arguments listed in that file (UTF-8, one per line or whitespace separated; runs of whitespace count as one separator). Single or double quotes group words, a `#` starts a comment line, and `@@` escapes a literal `@`. Only whole arguments expand: `--body=@file` stays as it is. Files may reference further files; circles and unreadable files are usage errors. Off by default:

```java
AeshRuntimeRunner.builder()
    .command(MyCommand.class)
    .argumentFiles(true)
    .args(args)
    .execute();
```

The same flag exists on `AeshCommandRuntimeBuilder` for direct `CommandRuntime` use. Interactive console lines do not expand; only pre-tokenized arguments do.

### Executing Commands

#### Single Command Execution

```java
// Execute and get the output as a string
String output = runner.execute("greet --name Alice");

// Execute with error handling
try {
    String output = runner.execute("command --invalid-option");
    System.out.println(output);
} catch (Exception e) {
    System.err.println("Command failed: " + e.getMessage());
}
```

#### Multiple Command Execution

```java
// Execute multiple commands sequentially
runner.execute("command1 arg1");
runner.execute("command2 --option value");
runner.execute("command3");
```

#### Capturing Output

The runner captures all output from `CommandInvocation.println()` and `CommandInvocation.print()`:

```java
@CommandDefinition(name = "info", description = "Display info")
class InfoCommand implements Command<CommandInvocation> {
    @Override
    public CommandResult execute(CommandInvocation invocation) {
        invocation.println("System Information:");
        invocation.println("Version: 1.0");
        invocation.println("Status: Running");
        return CommandResult.SUCCESS;
    }
}

// Later in code:
String info = runner.execute("info");
// info contains:
// System Information:
// Version: 1.0
// Status: Running
```

### Reading Command-Line Arguments

`AeshRuntimeRunner` can read command-line arguments directly using the `.args()` method, making it easy to create CLI tools:

```java
import org.aesh.AeshRuntimeRunner;
import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Option;

@CommandDefinition(name = "process", description = "Process data")
class ProcessCommand implements Command<CommandInvocation> {
    
    @Option(shortName = 'f', description = "Input file")
    private String file;
    
    @Option(shortName = 'v', hasValue = false, description = "Verbose output")
    private boolean verbose;
    
    @Option(shortName = 'o', description = "Output format")
    private String format = "json";
    
    @Override
    public CommandResult execute(CommandInvocation invocation) {
        invocation.println("Processing file: " + file);
        invocation.println("Output format: " + format);
        
        if (verbose) {
            invocation.println("Verbose mode enabled");
        }
        
        // Process the file...
        
        return CommandResult.SUCCESS;
    }
}

public class CliTool {
    public static void main(String[] args) {
        // Pass command-line args directly and execute
        AeshRuntimeRunner.builder()
                .command(ProcessCommand.class)
                .args(args)
                .execute();
    }
}
```

Run this from the command line:

```bash
java -jar mytool.jar process -f input.txt -o xml -v
```

Output:
```
Processing file: input.txt
Output format: xml
Verbose mode enabled
```

The `.args(args)` method automatically parses the command-line arguments and passes them to the registered command. When combined with `.execute()`, it provides a complete single-call execution pattern.

### Lazy Startup

`AeshRuntimeRunner` is lazy by default: registering a command only records its class. The command is instantiated when `execute()` runs, and for group commands only the selected subcommand path is constructed — unselected subcommands are never instantiated. Unknown subcommands fail without constructing anything, including full help output. Call `.lazyStartup(false)` to revert to eager construction.

```java
AeshRuntimeRunner.builder()
        .command(MyGroupCommand.class)
        .args(args)
        .execute();
```

Measured on a group with 1 root + 20 subcommands executing one child: eager mode constructs 21 commands, lazy mode constructs 2, with mean execution time dropping from ~72 µs to ~26 µs.

### Lazy `--help` and `--version`

`--help` and `--version` render without instantiating any command class: help is built purely from static command metadata. On the same 1+20 group, `--help` constructs 21 commands eagerly and 0 lazily (144 µs vs 99 µs mean), with byte-identical output — including nested `root sub --help`, `--help=all`, and custom `HelpSectionProvider` sections (provider classes themselves are still instantiated).

Falls back to full construction (same output as eager) for `--help=<format>` documentation requests and hierarchies with dynamic `GroupCommand` children, which cannot be known without an instance.

Rules:

- `AeshRuntimeRunner` supports a single root command; a second `.command(...)` call fails fast in both modes. Call `.lazyStartup(false)` before `.execute()` to revert to eager construction.
- Registration errors (for example a malformed command) surface at `execute()` instead of at `.command(...)`.
- Unknown subcommands fail without constructing any command; the `commandNotFoundHandler` still receives the unknown name and available subcommands, followed by the full help output.
- Registry default value providers apply only to constructed commands; per-command providers take precedence.
- Custom container builders must extend `AeshCommandContainerBuilder`.
- Shell completion and `--aesh-doc` documentation generation still resolve the full command tree.

#### Arguments with Special Characters

Arguments containing spaces, embedded quotes, backslashes, newlines, or shell operator characters (`|`, `;`, `>`) are fully supported. The args are passed directly to the command parser without string reconstruction or re-parsing, so their content is preserved exactly:

```java
@CommandDefinition(name = "run", description = "Run code")
class RunCommand implements Command<CommandInvocation> {

    @Option(shortName = 'c', description = "Code to execute")
    private String code;

    @Argument(description = "First positional argument")
    private String firstArg;

    @Override
    public CommandResult execute(CommandInvocation invocation) {
        invocation.println("Code: " + code);
        invocation.println("Arg: " + firstArg);
        return CommandResult.SUCCESS;
    }
}

public class MyTool {
    public static void main(String[] args) {
        AeshRuntimeRunner.builder()
                .command(RunCommand.class)
                .args(args)
                .execute();
    }
}
```

This works correctly even with complex multi-line content:

```bash
java -jar mytool.jar -c 'public class Hello {
    public static void main(String... args) {
        System.out.println("Hello");
    }
}' firstarg
```

#### CommandRuntime Pre-Tokenized API

The same pre-tokenized execution is available when using `CommandRuntime` directly via `executeCommand(String commandName, String[] args)`:

```java
CommandRuntime runtime = AeshCommandRuntimeBuilder.builder()
        .commandRegistry(myRegistry)
        .build();

// Pre-tokenized args bypass LineParser — safe for any content
runtime.executeCommand("run", new String[]{"-c", "code with \"quotes\"", "arg1"});
```

#### Building an Executor Without Executing

Use `buildExecutor(String commandName, String[] args)` to parse and populate a command without executing it. This is useful when you need to inspect the parsed command object — for example, to extract option values for external processing:

```java
CommandRuntime runtime = AeshCommandRuntimeBuilder.builder()
        .commandRegistry(myRegistry)
        .build();

// Parse the command and populate fields, but don't execute
Executor<?> executor = runtime.buildExecutor("run", new String[]{"-c", "my code", "arg1"});
Execution<?> execution = executor.getExecutions().get(0);
execution.populateCommand();

// Access the populated command object
RunCommand cmd = (RunCommand) execution.getCommand();
System.out.println("Code: " + cmd.getCode());
System.out.println("Arg: " + cmd.getArg());
```

This is the same pre-tokenized path as `executeCommand`, so arguments with special characters are handled correctly.

### Reading User Input Interactively

Commands can read interactive input from users using `CommandInvocation.getShell().readLine()`:

```java
import org.aesh.AeshRuntimeRunner;
import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Option;

@CommandDefinition(name = "configure", description = "Interactive configuration")
class ConfigureCommand implements Command<CommandInvocation> {
    
    @Option(shortName = 'i', hasValue = false, description = "Interactive mode")
    private boolean interactive;
    
    @Option(description = "Configuration value")
    private String value;
    
    @Override
    public CommandResult execute(CommandInvocation invocation) throws InterruptedException {
        if (interactive) {
            // Read input from the user interactively
            String name = invocation.getShell().readLine("Enter your name: ");
            String email = invocation.getShell().readLine("Enter your email: ");
            String theme = invocation.getShell().readLine("Choose theme (light/dark): ");
            
            invocation.println("\nConfiguration saved:");
            invocation.println("Name: " + name);
            invocation.println("Email: " + email);
            invocation.println("Theme: " + theme);
        } else {
            invocation.println("Value set to: " + value);
        }
        
        return CommandResult.SUCCESS;
    }
}

public class InteractiveTool {
    public static void main(String[] args) {
        AeshRuntimeRunner.builder()
                .command(ConfigureCommand.class)
                .args(args)
                .execute();
    }
}
```

Run interactively:

```bash
java -jar mytool.jar configure -i
```

The program will prompt:
```
Enter your name: John Doe
Enter your email: john@example.com
Choose theme (light/dark): dark

Configuration saved:
Name: John Doe
Email: john@example.com
Theme: dark
```

Or run non-interactively:

```bash
java -jar mytool.jar configure --value "myconfig"
```

Output:
```
Value set to: myconfig
```

#### Reading Sensitive Input

For passwords or sensitive data, use `readLine()` with a masking character:

```java
@Override
public CommandResult execute(CommandInvocation invocation) throws InterruptedException {
    String username = invocation.getShell().readLine("Username: ");
    // Mask password input with '*'
    String password = invocation.getShell().readLine(new Prompt("Password: ", '*'));
    
    invocation.println("Authenticating user: " + username);
    // Authenticate...
    
    return CommandResult.SUCCESS;
}
```

{{< callout type="info" >}}
Reads go through the runner's shell. The default shell reads from `System.console()`, which works in a real terminal and returns `null` when there is no console (piped stdin, IDE, CI) or on Windows. If you inject a custom `ShellImpl` over your own `TerminalConnection` via `.shell(...)`, start its reader pump first (`connection.openNonBlocking()` before `execute()`, `connection.close()` after) — otherwise `readLine()` waits forever for input that is never consumed.
{{< /callout >}}

### Generating Shell Completion Scripts

`AeshRuntimeRunner` can generate shell completion scripts (bash, zsh, fish) instead of executing the command. There are two modes:

- **Static** (`generateCompletion()`) — scripts that complete option names, subcommand names, and default values without a running JVM
- **Dynamic** (`generateDynamicCompletion()`) — scripts that call back to the program at tab-time via `--aesh-complete`, running custom `OptionCompleter` logic

#### Static Completion Scripts

When `generateCompletion()` is set, `execute()` prints the static completion script to stdout and returns without running the command.

```java
import org.aesh.AeshRuntimeRunner;
import org.aesh.util.completer.ShellCompletionGenerator.ShellType;

public class MyTool {
    public static void main(String[] args) {
        if (args.length > 0 && args[0].equals("--completions")) {
            ShellType shell = args.length > 1
                    ? ShellType.valueOf(args[1].toUpperCase())
                    : ShellType.BASH;
            AeshRuntimeRunner.builder()
                    .command(MyCommand.class)
                    .generateCompletion(shell)
                    .execute();
            return;
        }

        AeshRuntimeRunner.builder()
                .command(MyCommand.class)
                .args(args)
                .execute();
    }
}
```

```bash
# Generate and install completions
$ mytool --completions bash > /etc/bash_completion.d/mytool
$ mytool --completions zsh > ~/.zsh/completions/_mytool
$ mytool --completions fish > ~/.config/fish/completions/mytool.fish
```

Use `completionProgramName()` to override the program name in the generated script (defaults to the `@CommandDefinition` name):

```java
AeshRuntimeRunner.builder()
        .command(MyCommand.class)
        .generateCompletion(ShellType.BASH)
        .completionProgramName("my-tool")  // use "my-tool" instead of the annotation name
        .execute();
```

#### Dynamic Callback Completion

Dynamic scripts call back to your program at tab-time, running the full aesh completion engine including custom `OptionCompleter` implementations. This is ideal for GraalVM native images where startup is near-instant (~10ms).

Use `handleDynamicCompletion()` to detect and handle the `--aesh-complete` callback, and `generateDynamicCompletion()` to generate the shell script:

```java
import org.aesh.AeshRuntimeRunner;
import org.aesh.util.completer.ShellCompletionGenerator.ShellType;

public class MyTool {
    public static void main(String[] args) {
        // Handle dynamic completion callbacks from the shell
        if (AeshRuntimeRunner.handleDynamicCompletion(args, MyCommand.class)) {
            return;
        }

        // Generate dynamic completion script
        if (args.length > 0 && args[0].equals("--completions")) {
            ShellType shell = args.length > 1
                    ? ShellType.valueOf(args[1].toUpperCase())
                    : ShellType.BASH;
            AeshRuntimeRunner.builder()
                    .command(MyCommand.class)
                    .generateDynamicCompletion(shell)
                    .execute();
            return;
        }

        // Normal execution
        AeshRuntimeRunner.builder()
                .command(MyCommand.class)
                .args(args)
                .execute();
    }
}
```

```bash
# Generate and install dynamic completions
$ mytool --completions bash > /etc/bash_completion.d/mytool
$ mytool --completions zsh > ~/.zsh/completions/_mytool
$ mytool --completions fish > ~/.config/fish/completions/mytool.fish
```

When the user presses Tab, the shell calls `mytool --aesh-complete -- <partial-args>`, the completion engine runs, and candidates are printed one per line to stdout.

See [Completers - Shell Completion Script Generation](../completers#shell-completion-script-generation) for full details on static vs dynamic scripts, what gets generated, and GraalVM native image support.

### Complete Example

```java
import org.aesh.AeshRuntimeRunner;
import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Argument;
import org.aesh.command.option.Option;

import java.util.List;

@CommandDefinition(name = "calculate", description = "Perform calculations")
class CalculateCommand implements Command<CommandInvocation> {
    
    @Option(shortName = 'o', description = "Operation: add, subtract, multiply, divide")
    private String operation = "add";
    
    @Argument(description = "Numbers to calculate")
    private List<Integer> numbers;
    
    @Override
    public CommandResult execute(CommandInvocation invocation) {
        if (numbers == null || numbers.isEmpty()) {
            invocation.println("Error: No numbers provided");
            return CommandResult.FAILURE;
        }
        
        int result = numbers.get(0);
        for (int i = 1; i < numbers.size(); i++) {
            switch (operation) {
                case "add":
                    result += numbers.get(i);
                    break;
                case "subtract":
                    result -= numbers.get(i);
                    break;
                case "multiply":
                    result *= numbers.get(i);
                    break;
                case "divide":
                    if (numbers.get(i) != 0) {
                        result /= numbers.get(i);
                    } else {
                        invocation.println("Error: Division by zero");
                        return CommandResult.FAILURE;
                    }
                    break;
            }
        }
        
        invocation.println("Result: " + result);
        return CommandResult.SUCCESS;
    }
}

public class CalculatorApp {
    public static void main(String[] args) {
        AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
                .command(CalculateCommand.class)
                .build();
        
        // Execute calculations
        System.out.println(runner.execute("calculate 10 20 30"));
        // Output: Result: 60
        
        System.out.println(runner.execute("calculate -o multiply 5 4 2"));
        // Output: Result: 40
        
        System.out.println(runner.execute("calculate -o subtract 100 25 10"));
        // Output: Result: 65
    }
}
```

### Using with Testing

`AeshRuntimeRunner` is excellent for testing commands:

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CommandTest {
    
    @Test
    void testGreetCommand() {
        AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
                .command(GreetCommand.class)
                .build();
        
        String output = runner.execute("greet --name Alice");
        assertTrue(output.contains("Hello, Alice!"));
    }
    
    @Test
    void testCommandWithDefaultValue() {
        AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
                .command(GreetCommand.class)
                .build();
        
        String output = runner.execute("greet");
        assertTrue(output.contains("Hello, World!"));
    }
}
```

## Non-Interactive / Piped Input Mode

When stdin is piped or redirected (`echo "cmd" | java ...` or `java ... < script.txt`), aesh automatically adapts its behavior:

- **Prompt display is skipped** -- no prompt written to stdout
- **Tab completion is disabled** -- no completion overhead
- **History recording is skipped** -- piped commands aren't user history
- **Commands run synchronously** -- each command completes before the next line is read, eliminating input loss

This is detected automatically via `Connection.isInteractive()`. Commands can check this to adapt their behavior:

```java
@Override
public CommandResult execute(CommandInvocation ci) throws InterruptedException {
    if (ci.isInteractive()) {
        boolean confirm = ci.confirm("Delete all files?", false);
        if (!confirm) return CommandResult.SUCCESS;
    }
    // proceed with deletion
    return CommandResult.SUCCESS;
}
```

### Pre-canned inputLine() Responses

When a command calls `inputLine()` in non-interactive mode, it would deadlock (the synchronous execution blocks the only thread that could deliver input). Use `inputLineResponses()` to provide answers:

```java
SettingsBuilder.builder()
    .inputLineResponses("y", "Alice", "secret123")
    .build();
```

Responses are consumed in order by each `inputLine()` call. The queue can be refilled between commands via `settings.setInputLineResponses()`. If the queue is empty when `inputLine()` is called in non-interactive mode, an `IllegalStateException` is thrown with a clear message.

This is primarily useful for test frameworks. See [Settings - inputLineResponses](/docs/aesh/settings#inputlineresponses) for details.

### ANSI Colors in Piped Output

`AeshRuntimeRunner` drops ANSI colors when stdout is redirected, so `mycli --help > help.txt` and `mycli --help | grep timeout` stay plain text:

```java
AeshRuntimeRunner.builder()
        .command(MyCommand.class)
        .args(args) // --help goes to System.out, usage errors to System.err
        .execute();
```

| Situation | Colors? |
|-----------|---------|
| Terminal stdout | Yes |
| Redirected/piped stdout, CI logs | No |
| `NO_COLOR` set | Never (wins over everything) |
| `FORCE_COLOR` / `CLICOLOR_FORCE` set | Forced on |

Override explicitly with `.ansiMode(AeshRuntimeRunner.AnsiMode.ON)` / `.ansiMode(AeshRuntimeRunner.AnsiMode.OFF)` (default is `AUTO` as above).

Errors and usage help go to stderr, which may be redirected on its own (`2>file`): that decision follows stderr, not stdout. When a command redirects its *own* output (`--help > file`, `--help | other`), the help stays plain unless colors were explicitly forced — files strip ANSI codes when writing, pipes preserve them for color-aware receivers. Direct `CommandRuntime` users get the same behavior for redirected execution output; override with `AeshCommandRuntimeBuilder.ansiWhenRedirected(true)`.

## CDI / Framework Integration

Aesh supports CDI interceptor and proxy subclasses out of the box. When a CDI framework (Quarkus, WildFly) wraps a command class with an interceptor subclass (e.g., for `@Transactional`), aesh walks the class hierarchy to find `@CommandDefinition` on the original class.

This works automatically -- no configuration needed. `@CommandDefinition` is annotated with `@Inherited`, so `getAnnotation()` finds it on the parent class. The annotation processor's metadata registry also walks superclasses to match proxy class names.

## Choosing Between Runners

### Use AeshConsoleRunner when:
- Building an interactive CLI application
- Users need to type commands repeatedly
- You want features like history, tab completion, and line editing
- Building a shell or REPL environment

### Use AeshRuntimeRunner when:
- Executing commands programmatically
- Building standalone CLI tools that read from command-line arguments
- Building automation scripts
- Testing commands in unit tests
- Integrating Æsh commands into non-interactive applications
- Processing commands from files or external sources
- Creating tools that can prompt users for input when needed (using `readLine()`)

**Note**: `AeshRuntimeRunner` supports both non-interactive execution (via `.execute()` with command strings) and interactive input (via `CommandInvocation.getShell().readLine()`), making it versatile for various CLI tool scenarios.

## Advanced Configuration

### Custom Command Registry

Both runners support custom command registries:

```java
import org.aesh.command.registry.MutableCommandRegistry;
import org.aesh.command.registry.CommandRegistry;

MutableCommandRegistry registry = new MutableCommandRegistry();
registry.addCommand(new MyCommand());
registry.addCommand(new AnotherCommand());

// For console
AeshConsoleRunner.builder()
    .commandRegistry(registry)
    .start();

// For runtime
AeshRuntimeRunner runner = AeshRuntimeRunner.builder()
    .commandRegistry(registry)
    .build();
```

### Settings Object

The `Settings` object provides fine-grained control:

```java
import org.aesh.terminal.tty.Settings;

Settings settings = Settings.builder()
    // Enable command aliases
    .enableAlias(true)
    
    // Configure history
    .historyFile("/path/to/.myapp_history")
    .historySize(1000)
    
    // Enable export of variables
    .enableExport(true)
    
    // Enable logging
    .logging(true)
    
    // Set mode (EMACS or VI)
    .mode(Settings.Mode.EMACS)
    
    .build();

AeshConsoleRunner.builder()
    .settings(settings)
    .command(MyCommand.class)
    .start();
```

## Error Handling

### Console Runner

In console mode, command errors are displayed to the user:

```java
@Override
public CommandResult execute(CommandInvocation invocation) {
    try {
        // Command logic
        return CommandResult.SUCCESS;
    } catch (Exception e) {
        invocation.println("Error: " + e.getMessage());
        return CommandResult.FAILURE;
    }
}
```

### Runtime Runner

`AeshRuntimeRunner.execute()` returns a `CommandResult` with a POSIX-aligned exit code:

| Scenario | Exit code | Constant |
|----------|-----------|----------|
| Command succeeds | `0` | `CommandResult.SUCCESS` |
| Command execution error | `1` | `CommandResult.FAILURE` |
| Command validator error | `1` | `CommandResult.FAILURE` |
| Parse error (unknown option, missing required arg) | `2` | `CommandResult.USAGE_ERROR` |
| Option validation error | `2` | `CommandResult.USAGE_ERROR` |
| Command not found | `127` | `CommandResult.COMMAND_NOT_FOUND` |
| Interrupted (Ctrl-C) | `130` | `CommandResult.INTERRUPTED` |
| Abandoned after ignored interrupts | `137` | `CommandResult.KILLED` (since 3.18) |

All exit codes follow POSIX conventions (0-255). Use `getExitCode()` for safe `System.exit()` calls -- it clamps values to the 0-255 range. Negative values become 1, values above 255 become 255.

Custom exit codes are supported via `CommandResult.valueOf(int)`:

```java
// Command returning a custom POSIX exit code
return CommandResult.valueOf(42);
```

Exit code 2 matches the behavior of Bash, picocli, and most CLI frameworks for usage errors. This ensures scripts and CI pipelines correctly detect invalid input:

```bash
mytool --unknown-option || echo "Failed with exit $?"
# Failed with exit 2
```

In code, check the result using `isFailure()` (any non-zero code) or `isSuccess()` (zero):

```java
CommandResult result = AeshRuntimeRunner.builder()
        .command(MyCommand.class)
        .args(args)
        .execute();

if (result != null && result.isFailure()) {
    System.exit(result.getExitCode());
}
```

`isFailure()` returns `true` for any non-zero exit code, consistent with POSIX shell semantics. Multi-line execution via `executeCommand(String... lines)` short-circuits on the first non-zero result.

The `commandExecutionListener` fires for all command outcomes, including pre-Process errors (command not found, parse errors). This gives a complete view for test frameworks using `CountDownLatch`:

```java
// Works correctly even if a command fails before execution starts
CountDownLatch latch = new CountDownLatch(1);
Settings settings = SettingsBuilder.builder()
        .commandExecutionListener((line, result, durationMs) -> latch.countDown())
        .build();
```

For **group commands**, when a parse error occurs on a subcommand, the error message is followed by the subcommand's help (not the root group's help). This works with nested groups as well — `docker container start --badopt` shows help for `start`, not for `docker`.

When a **subcommand is not found** (e.g., a typo like `git comit` instead of `git commit`), the error message includes the available subcommands. If a `CommandNotFoundHandler` is registered, it is called with the unknown subcommand name and the list of available subcommands, enabling "did you mean?" suggestions. See [Group Commands - Subcommand Not Found](/docs/aesh/group-commands#subcommand-not-found) for details.

#### Repeated Ctrl-C Escalation

The first Ctrl-C interrupts cooperatively (`INTERRUPTED`, exit 130). If the command ignores it, a second Ctrl-C re-asserts the interrupt and arms a 2-second grace period; a third Ctrl-C — or grace expiry — abandons the job with `CommandResult.KILLED` (exit 137, since 3.18) and returns the prompt. Subprocesses are force-killed; pure-Java workers that never yield are left as leaked daemon threads (a warning is logged), since the JVM cannot force-stop a thread. Pipeline upstream stages get the same treatment: one re-interrupt plus a bounded second join before the stage is marked failed.

## Working Examples

The [aesh-examples repository](https://github.com/aeshell/aesh-examples) contains complete working examples demonstrating both runners:

### Console Runner Examples
- **[getting-started](https://github.com/aeshell/aesh-examples/tree/master/aesh/getting-started)** - Full console application with multiple commands, history, and aliases
- **[getting-started-input](https://github.com/aeshell/aesh-examples/tree/master/aesh/getting-started-input)** - Interactive input handling and validation

### Runtime Runner Examples
- **[getting-started-runtime](https://github.com/aeshell/aesh-examples/tree/master/aesh/getting-started-runtime)** - CLI tool pattern with command-line argument processing
- **[native-runtime](https://github.com/aeshell/aesh-examples/tree/master/aesh/native-runtime)** - GraalVM native image compilation

See the [Examples and Tutorials](../examples) page for detailed information about all available examples.

## Command Lifecycle for Re-Entrant Usage

When a runtime or runner is reused across multiple invocations (e.g., in test suites or long-running applications), Æsh automatically resets option fields between parse cycles. Reference-type fields with non-null initializers (e.g., `List<String> params = new ArrayList<>()`) are restored to a fresh instance of the same type rather than being set to `null`. `Boolean` wrapper fields reset to `null` (preserving three-state semantics: `null` = unset, `TRUE`, `FALSE`).

However, if your command sets **external state** during execution (static flags, shared configuration, etc.), that state persists between calls. Implement `CommandLifecycle` to hook into the parse/execution cycle:

### beforeParse()

Called after Æsh clears its internal option values but before the new command line is parsed. Use it to reset external state:

```java
import org.aesh.command.Command;
import org.aesh.command.CommandDefinition;
import org.aesh.command.CommandLifecycle;
import org.aesh.command.CommandResult;
import org.aesh.command.invocation.CommandInvocation;
import org.aesh.command.option.Option;

@CommandDefinition(name = "run", description = "Run with options")
class RunCommand implements Command<CommandInvocation>, CommandLifecycle {

    @Option(hasValue = false, description = "Verbose output")
    private boolean verbose;

    @Override
    public void beforeParse() {
        // Reset any external state from previous invocations
        Config.setVerbose(false);
    }

    @Override
    public CommandResult execute(CommandInvocation invocation) {
        Config.setVerbose(verbose);
        return CommandResult.SUCCESS;
    }
}
```

### afterParse()

Called after the command has been parsed and option fields populated, but before `execute()` runs. Use it for post-processing that depends on parsed values, such as splitting argument lists or resolving derived state:

```java
@CommandDefinition(name = "run", description = "Run a script",
                   stopAtFirstPositional = true)
class RunCommand implements Command<CommandInvocation>, CommandLifecycle {

    @Arguments
    private List<String> allArgs;

    private String scriptFile;
    private List<String> scriptArgs;

    @Override
    public void afterParse() {
        // Split the first argument as the script file
        if (allArgs != null && !allArgs.isEmpty()) {
            scriptFile = allArgs.remove(0);
            scriptArgs = new ArrayList<>(allArgs);
        }
    }

    @Override
    public CommandResult execute(CommandInvocation invocation) {
        invocation.println("Script: " + scriptFile);
        invocation.println("Args: " + scriptArgs);
        return CommandResult.SUCCESS;
    }
}
```

### Group Command Lifecycle

When executing a subcommand of a group command (`@CommandDefinition` with `groupCommands`), `afterParse()` is called on the **parent group command first**, then on the child. This gives the parent a chance to process its own options before the child runs:

```java
@CommandDefinition(name = "app", groupCommands = { RunCmd.class }, generateHelp = true)
class AppCommand implements Command<CommandInvocation>, CommandLifecycle {

    @Option(name = "stacktrace", shortName = 'x', hasValue = false)
    boolean stacktrace;

    @Override
    public void afterParse() {
        // Called first — parent options are populated
        Util.setPrintExceptions(stacktrace);
    }

    @Override
    public CommandResult execute(CommandInvocation ci) { return CommandResult.SUCCESS; }
}

@CommandDefinition(name = "run", generateHelp = true)
class RunCmd implements Command<CommandInvocation>, CommandLifecycle {

    @Option
    String script;

    @Override
    public void afterParse() {
        // Called second — child options are populated
    }

    @Override
    public CommandResult execute(CommandInvocation ci) { return CommandResult.SUCCESS; }
}
```

Executing `app -x run --script test.java` calls `AppCommand.afterParse()` then `RunCmd.afterParse()`, then `RunCmd.execute()`.

Both hooks are optional (default no-op) and are skipped during tab completion to avoid side effects on every keypress.

## Best Practices

1. **Always add exit command**: For console applications, always call `.addExitCommand()` to allow users to exit gracefully.

2. **Use try-catch in commands**: Handle exceptions within commands and return appropriate `CommandResult` values.

3. **Validate input**: Check for null values and invalid options before processing.

4. **Provide helpful output**: Use `invocation.println()` to give users feedback about command execution.

5. **Configure settings appropriately**: Enable history and aliases for better user experience in console mode.

6. **Test with RuntimeRunner**: Use `AeshRuntimeRunner` in your test suite to verify command behavior.

7. **Register commands before starting**: Ensure all commands are registered before calling `.start()` or `.build()`.
