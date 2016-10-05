# Homework One

0. Set up a github user name and get the [Student Pack](https://education.github.com/pack). Among other things, this will allow you to make private repositories for your homework submissions.

0. Set up a github repository called ee590 for your homework with a sub-directory called hw1 with a README.md file in it. Make sure you can clone the repo to your local computer, make changes, commit them, and push the changes back to github. Also, add Eric (user name klavins) and Leli (username tamimeur) to the list of github users who can access your homework. Finally, email Leli a link to your homework repo.

0. Read K&R Chapters 1-4.

0. Similar to K&R exercise 1-20, write a program that takes two arguments: a file name and a number n. Print the file with all tabs replaced by n spaces. You may need to use the <stdlib.h> library function atoi to convert the number n passed as an argument in argv to an actual number. Usage should look like

    ```c
    make detab
    ./detab filename n
    ```

0. Write a program that takes as input a file specified on the command line and prints out the reverse of the file. Usage should look like

    ```c
    make reverse
    ./reverse file
    ```

0. Get the code from lecture 1 for the fsm and compile it. Try doing

    ```c
    make fsm
    ./fsm abbc
    ./fsm abbac
    ```

0. Extend the FSM example discussed in class to take an arbitrary FSM in a file and run it on a given string. You can assume the alphabet will not be larger than 100 characters, and the state machine matrix no larger than 100 X 100. You might want to use the <stdio.h> functions fopen and fscanf (see [here](https://www.tutorialspoint.com/c_standard_library/c_function_fscanf.htm). Usage should look like

    ```c
    ./fsm file string
    ```

    Use a comma separated value (.csv) file for the input. The first line should have the alphabet. The second line should list the accept states in the fsm. If there are multiple accept states, they should be comma separated. All other states should reject. The remaining lines should be state numbers, separated by commas. For example, the FSM we discussed in class would have an input file abc.csv:

    ```c
    abc
    2
    1,3,3
    3,1,3
    3,2,3
    ```

    and you would run 

    ```c
    ./fsm abc.csv abbbc
    ```

    for example. Try your code on the regular expression (xy)|(zy*x), computed by the following FSM. 

    ```c
    xyz
    3
    1,4,3,4
    4,3,2,4
    2,4,4,4
    ```

    Try drawing the FSM out to see what it does. Look up Finite State Machine on Wikipedia if you need more information.

0. Make an input file for your fsm program named fsm.csv that recognizes valid decimal numbers like 

    ```c
    1.0
    .0
    1
    -1.123
    +4.5123
    ```

    but not strings from the alphabet 0123456789+-. that do no represent valid numbers, like

    ```c
    0-.0
    ```
     