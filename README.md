# SHELL
Created this shell project under the mentorship of Professor Samantha Foley... CS441 Operating Systems project.

# CS441/541 Shell Project

## Author(s):

*- Brady Siegersma*

*- Alex White*


## Date:

03/11/25


## Description:
This is a simple Unix shell. The shell will work just like Bash or any other terminal: When a command that is implemented, it executes, and then it waits/executes the next one. It handles both **interactive mode** (typed commands in real-time) and **batch mode** (reads and executes a list of commands from a file).
One of the big part of the shell is process management. The shell creates and manages child processes using `fork()` and `execvp()`, and it handles running commands **in sequence** (separated by `;`) or **in the background** (with `&`). It also keeps track of jobs that are running, supports bringing background jobs back to the foreground (`fg`), and can wait for all background jobs to finish (`wait`).
It includes some **built-in commands** like `exit`, `history` (which lists previously run commands), `jobs` (which shows running background jobs), and `fg` (to bring a background job back to the foreground). Other than those, it will execute any command normally run in a terminal, like `ls` or `pwd`.

## How to build the software
The included Makefile is used to build (compile and link) this software. It can be used as follows:

To build the software, run "make" from the command line.
To build the software and run the given tests, run "make check" from the command line.
To build the software and run the given tests in a specific mode, use "make check-interactive" or "make check-batch"
To clean the directory, run "make clean" from the command line.


## How to use the software
You can use this software in two different ways. One way is the Interactive mode which is ran simply running the binary executeable file without any other files attached. The second way is the Batch mode which is ran by supplying the program a batch file upon execution. [`./mysh (batchFile)`].

*Interactive Mode:*
When in interactive mode, you will know by a message telling you so. The shell will prompt `mysh$` which is a key indicator that you are now in the interactive mode. After the prompt you can run various different types of commands, when you press `ctrl-D` you will exit and results will print.

*Batch Mode:* 
When supplying the commandline with one or more batch files, the shell will start. The shell will read each line of the batchfile which consists a list of commands. After the shell has executed each command in the batchfile, the results of the commands after running will print and exit.


## How the software was tested
  Below is the test I did for stdin file redirection. With this test I simply entered Interactive Mode which I then created a simple c program called hello_name which requests string input for a name. The program will print out the entered name.
  Using this file I created a text file called name which contains a name. In this test, I ran the program and typed in a name just to show it works even without redirection. Then I used the redirection and it shows that it takes in the name file. `ctrl-D` prints accurate results.
  
  <img width="479" alt="StdIn" src="https://github.com/user-attachments/assets/262f1499-817d-4691-bb17-709006269924" />

Below is the test I did for StdOut file redirection. With this test I entered Interactive Mode and proceeded to run `ls` to show the current Directories/Files without running any of the redirections. Afterwards I then ran a hello program that simply prints "Hello" to stdout. Using the redirection notation `./hello > out` I then used `ls` to show that a file was created names out in my current working directory. Finally I used `cat` to print the contents of out.

  <img width="975" alt="StdOut" src="https://github.com/user-attachments/assets/c29ce867-46de-48b2-bc8a-950f14d5697e" />

Below is the test I did for the fg builtin function. With this test I entered Interactive Mode to manually check if the fg implmentation works properly. First I used `fg` right away to check if the shell will catch the fact that there are no currently running background Jobs. Afterwards I proceeded to create a background job `sleep 20 &` and then ran fg. After running `fg` I ran `Jobs` to check if it finished the background job and none are running in the background. `ctrl-D` prints accurate results.

  <img width="483" alt="fg builtin test" src="https://github.com/user-attachments/assets/343bd344-e14f-4171-b478-8999e093413a" />

Below is the test I did for the wait builtin function. With this test I entered Interacitve mode to manually check if the wait implmentation is working properly. I first created a background job `sleep 10 &` then quickly checked if it is currently running by using the `jobs` builtin in function. Within the same timeframe, I quickly ran the `wait` command which the shell hung correctly and waited until the background job finished. I ran `jobs` to see if it finished which it shows that there are no background jobs.

  <img width="567" alt="Screenshot 2025-03-10 at 9 13 08 PM" src="https://github.com/user-attachments/assets/724c4d04-e9ad-436a-a1de-7aa3dba54997" />



## Known bugs and problem areas

~Most Known Bugs Resolved~
