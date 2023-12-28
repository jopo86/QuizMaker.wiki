# The Official Quiz Maker Tutorial
Learn all you need to know to get started right here! (Not all commands are covered here, but they are in the [documentation](https://github.com/jopo86/QuizMaker/wiki/Documentation). Check that out after going through this tutorial!)

## Get Started
To get started, you'll need to install Quiz Maker. To do this, either follow the instructions on the [home page](https://github.com/jopo86/QuizMaker), or see [installation](https://github.com/jopo86/QuizMaker/wiki/Installation) for more detailed instructions for beginners. Once properly installed, run QuizMaker.exe.

## Make a Quiz!
Creating a new quiz can be done with the `create` command. Simply type `create` and hit enter. You will be prompted to enter a name for the quiz. Choose anything you want, and hit enter. Notice, your directory is now "Quiz" (it says `Quiz>` on the left). You can rename the quiz later with the `rename` command.
***
Let's add our first question! Use the `addq` command, and you will be prompted to enter the type of question. We'll start with a written question, so enter `wr`. Now you may enter the question, and then the answer. 

Now let's add a multiple choice question. You can skip entering the type of question by just entering it as an argument, which means prefixing it with a `-`. So, let's enter `addq -mc` to add a multiple choice question. Like last time, you may enter the question, but then you must enter the choices for the question. Luckily, this is very simple. For each choice, type what you want, and hit enter. Once you are done, type `-` and hit enter. Then, you can enter the correct answer as a letter.

Lastly, we can add a true/false question. Enter the command - you guessed it - `addq -tf`. This process is the same as the written question, only the answer should start with T/t or F/f.

You can add as many questions as you want, but they all must be one of these three types. More types will be added later!

## Take the Quiz!
Taking your quiz is as simple as the `take` command. It's pretty intuitive - it will list each question, the choices if the question is multiple choice, and it will prompt you for the answer. For written questions, type your answer. For multiple choice questions, type your answer as a letter. For true/false questions, type your answer as t or f. Each question will tell you if you were correct or incorrect.

Side note: for multiple choice and true/false questions, it takes the first letter of your answer. So, if you type `cat` and the answer was c, you will get it correct. Likewise, if you type `true` and the answer was t, you will get it correct.

You may notice that if you get a question incorrect, it will show you what the correct answer was. This is a setting called "show correct answer," and you can change it with the `sca` command and entering y/n.

## Edit/Delete questions
If there's something you don't like about a question, you can edit that question or delete it. This is done by the `editq` and `delq` commands, respectively. These commands will ask for the question number to operate on, and you may not know what number you want, but you're in luck! You can use the `listq` command to list each question number and its question. (If you want more info for the question list, you can add the `more` argument, similar to the `help` command. What would this look like? That's right! `listq -more`.)
***
To edit a question, use the `editq` command and enter the question # to edit. You will then be asked what aspects of the question to edit. Once you have enter y/n for these prompts, it will give you the old question/choices/answer and ask you for the new ones. Entering y/n for those prompts is kind of annoying though, right? Well, not really. Nevertheless, you can skip this by using the `-q`, `-c`, and/or `-a` arguments for the `editq` command. Example: `editq -q -a`.
***
To delete a question, just use the `delq` command and enter the question # to delete. Be careful, this action cannot be undone.

Side note: when deleting a group of questions, remember that deleting a question has the effect of subtracting 1 from the # of all the questions after it. For example, after deleting question 'b' from a quiz with questions 1) a, 2) b, 3) c, the quiz will have questions 1) a, 2) c. Notice, question 'c' has gone from #3 to #2. So, when deleting a group of questions in a row, you actually should enter the same number every time.

## Save and Load Quizzes
Don't lose all your progress! You should save your quiz before exiting the program. This is done by the `save` command, but since this is your first time saving the quiz, you'll need the `new` argument to create a new file to save to. Enter `save -new` followed by entering a path to save your quiz to. If you don't know much about files, just enter some name that identifies your quiz (don't use spaces). Now, you can close the program safely using the `q` command, or use the `root` command to go back to the root directory (where you started) and stop working on this quiz.
***
Let's say you saved your quiz and closed the program a while ago, and you want to resume working on your quiz. Or, maybe, you saved your quiz and sent the file to someone else so they can take your quiz. Whatever the case may be, you want to load up a quiz from one that you saved. This can be done with the `load` command, followed by entering the path that the quiz is saved in. Make sure you include the ".qms" file extension here (it is optional for saving, but mandatory for loading). For example, if you typed "MyQuiz" when you saved the quiz, it was saved to a file called MyQuiz.qms, so you must enter `MyQuiz.qms` when loading the file up. QMS stands for Quiz Maker Save, and is a custom file format I made to save/load quizzes. Once you have entered the path, you can resume working on the quiz or take the quiz.

## More
Not all commands were covered here, but now that you have all the core commands down, you can browse the [documentation](https://github.com/jopo86/QuizMaker/wiki/Documentation) to see all of the available commands for the latest version!
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                