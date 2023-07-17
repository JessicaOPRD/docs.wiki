A code formatter is a program that adjusts written code to match a particular code style, ideally specified in a project configuration file that can be shared among teammates. It helps to standardize code so that it is easier for developers to work with each other's code, and to jump back into old code too.

Much has been written about issues surrounding lack of coding style for teams.

## Unopinionated Options

Unopinionated code formatters adopt the philosophy that an individual team is responsible for configuring its code style. This likely derives from when structured and resourced teams would dedicate development time to writing and maintaining a formal code style guide. Writing the guide was one thing — following it was another. An unopinionated code formatter can help teams enforce their code style guide, as they see fit.

🟢 Allows full control, enabling team to determine own code style

🟢 Widely supported across languages and IDEs via Editorconfig, a popular configuration file format

🔴 Need to spend time debating with team about code style, ideally upfront, and this can be an emotional process from some developers who have strong opinions

🔴 Time-consuming and detailed configuration that may need to be tweaked over time — changes in development might require many file changes (although a "code cleanup" tool or command line can help do this in a single commit)

## Opinionated Options

Opinionated code formatters...