## General
Quiz Maker is a terminal-like program, meaning it uses directories and commands to function. The user enters a command, and the program executes some task based on the command. Some commands can have arguments added to them, which are prepended with a hyphen/dash (`-`). Certain commands can only run in certain directories, and certain commands can only have certain arguments.

## Commands
`q` / `quit`  
Quits the program, asks for confirmation.  
Valid in any directory.
***
`q!` / `quit!`  
Force quits the program.  
Valid in any directory.
***
`v` / `version`  
Shows the version of the application.  
Valid in any directory.
***
`root`   
Sends you back to the root directory, exiting the quiz you are currently working on. Asks for confirmation.  
Valid in any directory.
***
`help`  
Displays simple help message.  
ARGUMENTS: `-more`: Displays a detailed table of all commands.  
Valid in any directory.
***
`docs`  
Opens documentation in browser.  
Valid in any directory.
***
`tut`  
Opens tutorial in browser.  
Valid in any directory.
***
`create`  
Creates a new quiz, asking for a name.  
Valid only in root directory.
***
`sca`  
Show Correct Answer - allows changing whether quiz shows correct answer when the user gets an answer incorrect.  
Valid only in quiz directory.
***
`rename`  
Renames quiz to whatever the user inputs.  
Valid only in quiz directory.
***
`addq`  
Adds a question, asking for type.  
ARGUMENTS: `-mc`, `-wr`, `-tf`: create question of type multiple choice, written, or true/false. This skips asking for type.  
Valid in only quiz directory.
***
`insq`  
Inserts a question at a number of the user's choosing. Does not replace the question in that place, instead pushes it back, as well as all the questions after it.  
ARGUMENTS: same as `addq`  
Valid in only quiz directory.
***
`listq`  
Lists all questions with their numbers.  
ARGUMENTS: `-more`: Lists questions with their numbers, choices (if applicable), and answers.  
Valid in only quiz directory.
***
`editq`  
Edits a question number of the user's choosing, asking which aspects of the question to edit.  
ARGUMENTS: `-q`, `-c`, `-a`: edit question, choices (if applicable), and/or answer. This skips asking which aspects of the question to edit. You may use multiple of these arguments.  
Valid in only quiz directory.
***
`delq`  
Deletes a question number of the user's choosing, pulling back all the questions after it.  
Valid in only quiz directory.
***
`swapq`
Swaps 2 questions of the user's choosing.  
Valid in only quiz directory.
`take`  
Takes the quiz.  
Valid in only quiz directory.
***
`clr`    
Clears screen.  
Valid in any directory.
***
`save`  
Saves quiz to path of the user's choosing.  
Valid in only quiz directory.
***
`load`  
Loads quiz from path of the user's choosing.  
Valid in only root directory.
***

## Get Started
The best method to learn is to do, so get started with the [Tutorial](https://github.com/jopo86/QuizMaker/wiki/Tutorial)!