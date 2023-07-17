A code formatter is a program that adjusts written code to match a particular code style, ideally specified in a project configuration file that can be shared among teammates. It helps to standardize code so that it is easier for developers to work with each other's code, and to jump back into old code too.

Much has been written about issues surrounding lack of coding style for teams.

## Unopinionated Options

Unopinionated code formatters adopt the philosophy that an individual team is responsible for configuring its code style. This likely derives from when structured and resourced teams would dedicate development time to writing and maintaining a formal code style guide. Writing the guide was one thing — following it was another. An unopinionated code formatter can help teams enforce their code style guide, as they see fit.

🟢 Allows full control, enabling team to determine own code style

🟢 Widely supported across languages and IDEs via Editorconfig, a popular configuration file format

🟡 Formatting tends to be only as aggressive as the team takes time to make it, which can lead to loosely standardized code enforcement

🔴 Need to spend time debating with team about code style, ideally upfront, and this can be an emotional exercise from some developers who have strong opinions

🔴 Time-consuming and detailed configuration that may need to be tweaked over time — changes in development might require many file changes (although a "code cleanup" tool or command line can help do this in a single commit)

A popular opinionated code formatter that is controlled through a config file is **Editorconfig**.

## Opinionated Options

Opinionated code formatters adopt the philosophy that a larger development community for a language should make decisions surrounding code style. This offloads decision-making (and indecision/arguments) from a resource-strained team and standardizes practices across many development teams. While some options might exist, they are usually limited by design.

🟢 Almost fully offloads coding style from the team's plate

🟢 Tend to sync matching options (limited set) with Editorconfig format

🟢 Aggressive formatting leadings to very standardized code where it is hard to deviate from expectations

🟡 "Flavors" tend to emerge in specific domains, and depending on your stack it may be difficult to implement across the whole codebase (Prettier does not have a C# formatter, for example)

🟡 Can take the team time to adapt to a style they might not have chosen, but this is probably less charged than debating every detail of code style because the decision-makers are far removed from the team

🔴 Can be hard to know which formatter to choose when a clear leader does not exist in the space — and sometimes there isn't a popular option at all

A popular opinionated formatter is **Prettier**.