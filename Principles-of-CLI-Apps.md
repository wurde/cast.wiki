# Principles of CLI Apps

* Author: Andy Bettisworth, Brandon Pampuch
* Updated: 2019-08-24

## Summary

Certain tasks are best done via a terminal, but others are not. Before writing any command-line interface (CLI) [[0]](https://en.wikipedia.org/wiki/Command-line_interface) app it’s important to answer the question, “is another interface more appropriate?”. Once you’ve confirmed a CLI app is appropriate then follow principles to write the best app possible.

## Reasons for using a Command-line Interface

A graphical user interface (GUI) [[1]](https://en.wikipedia.org/wiki/Graphical_user_interface) is unnecessary.
You write the same one-off task across multiple projects.
The work is well suited to be automated via a background process.

## Principles

* Design scripts that do one thing well. [[5]](https://en.wikipedia.org/wiki/Unix_philosophy)
* Write scripts to work well together. [[5]](https://en.wikipedia.org/wiki/Unix_philosophy)
* Plan early and often. By designing the script prior to writing code you save time.
* Think of the terminal as your user interface. Apply UX where possible.
* Think in abstraction. Hide what isn’t relevant to the user. Write your scripts as modules.
* Choose names carefully. Strive for accessibility for your target audience.
* Set sane defaults. Defaults that appeal the majority of cases are sane defaults.
* Don’t import a dependency when you don’t have to.
* Document where code isn’t implicitly clear. Try to communicate context.
* Gracefully handle offline execution (even if it’s to throw an error).
* Define a function of the same name as the file it’s defined in.
* Reuse popular naming conventions when designing flags and switches. (eg --help, -h)
* Know the difference between flags and switches. Flags accepts input, switches don’t.
* For executables use the appropriate shebang. [[4]](https://en.wikipedia.org/wiki/Shebang_(Unix))
* Provide CLI and web documentation for each command.
* Handle keyboard interrupts gracefully. (eg CTRL+C)
* Safeguard against destructive actions. Always ask for confirmation for risky commands.
* Use config specificity (default, config, environment, CLI flag/switch).
* Communicate state. Include animations to convey work is being done.
* Provide output that interfaces well with other common terminal commands (eg. grep).
* Always include output for --help and --version switches.
* Ensure inputs or flags can always be provided to bypass any prompt.

References:
* [0] https://en.wikipedia.org/wiki/Command-line_interface
* [1] https://en.wikipedia.org/wiki/Graphical_user_interface
* [2] https://www.d.umn.edu/~gshute/softeng/principles.html
* [3] https://developer.mozilla.org/en-US/docs/Web/API/console
* [4] https://en.wikipedia.org/wiki/Shebang_(Unix)
* [5] https://en.wikipedia.org/wiki/Unix_philosophy
