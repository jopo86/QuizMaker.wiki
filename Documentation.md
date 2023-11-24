## General
Quiz Maker is a terminal-like program, meaning it uses directories and commands to function. The user enters a command, and the program executes some task based on the command. Some commands can have arguments added to them, which are prepended with a hyphen/dash (`-`). Certain commands can only run in certain directories, and certain commands can only have certain arguments. The `help` command gives a list of available commands with their descriptions, and the `help -more` command (the help command but with one argument, "more") gives a table of each command, a description, its arguments, a description for its arguments, and its valid directory. Alternatively, see this same table below.

## Commands
```
(may have to expand window to see table correctly)\n");
-------------------------------------------------------------------------------------------------------------------------------
|     COMMAND     |          EXPLANATION          |     ARGUMENTS    |             ARGS EXPLANATION             |  DIRECTORY  |
|-----------------------------------------------------------------------------------------------------------------------------|
|     q / quit    |         quit program          |         -        |                    -                     |     any     |
|    q! / quit!   |       force quit program      |         -        |                    -                     |     any     |
|   v / version   |        show app version       |         -        |                    -                     |     any     |
|      root       |      go to root directory     |         -        |                    -                     |     any     |
|      help       |      display help message     |       -more      |       more detailed help msg (this)      |     any     |
|      docs       | open documentation in browser |         -        |                    -                     |     any     |
|      tut        |   open tutorial in browser    |         -        |                    -                     |     any     |
|     create      |        create new quiz        |         -        |                    -                     |     Root    |
|       sca       |  show correct answer setting  |         -        |                    -                     |     Quiz    |
|     rename      |          rename quiz          |         -        |                    -                     |     Quiz    |
|      addq       |          add question         |   -mc, -wr, -tf  |   multiple choice, written, true/false   |     Quiz    |
|     listq       |       list all questions      |       -more      |            more detailed list            |     Quiz    |
|     editq       |        edit a question        |    -q, -c, -a    |   edit question, choices, and/or answer  |     Quiz    |
|     delq        |       delete a question       |         -        |                    -                     |     Quiz    |
|      take       |           take quiz           |         -        |                    -                     |     Quiz    |
|      clr        |          clear screen         |         -        |                    -                     |     Root    |
|      save       |       save quiz to path       |         -        |                    -                     |     Quiz    |
|      load       |      load quiz from path      |         -        |                    -                     |     Root    |
|                 |                               |                  |                                          |             |
-------------------------------------------------------------------------------------------------------------------------------
```

## Get Started
The best method to learn is to do, so get started with the [Tutorial](https://github.com/jopo86/QuizMaker/wiki/Tutorial)!