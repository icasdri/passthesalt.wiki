## Introduction
The basic premise of a command line interface is very simple. You type a command, hit Enter, then your computer does whatever you told it to do, showing you textual results as it goes and when it's done. 

To start using a command line interface, first open a *command interpreter*, a program that allows you to type commands and hit Enter to execute them. On Mac OS and Linux, such programs are usually called Terminal, on Windows, it is called Command Prompt. Once open, you should be greeted with a black window with white text (or some other variants of colors). For now, ignore the text at the top, it is simply your *command interpreter* telling you about itself.

Notice the line `C:\Users\YourName> ` or the `yourname@yourcomputer:~$ ` that you see. This is called the *prompt*. It is your an invitation for you to type a command and it'll come back after every command finishes. It also tells you some important information that we'll get to later. For the examples in this guide, we'll show `~$ ` as the prompt -- this means that the stuff the follows on the same line would be stuff that you type.

## Commands, Arguments, and Options
Now, let's try out a command! One of the simplest commands is `echo`. It simply "echoes" back what you type. Go ahead and type `echo Hello` to try it out!

    ~$ echo Hello
    Hello

Here, the command is `echo`. The `Hello` on the same line as the `echo` is called an *argument* to the command. And the resultant `Hello` is the output of the command.