# Homework Two

0. Make a new directory called "hw2" in your github repository.

0. Read K&R Chapters 5-8.

0. Similar to K&R exercise 4-4, write a program that takes two arguments: a file name and a string s. Make a csv file named "stack.csv" which defines the elements of a stack. An example of a defined stack would look like:
    ```c
    1,
    2,
    3
    ```
    Here the number 1 is at the top of the stack and the number 3 is at the bottom. 
    Your program should take as input the stack csv file and a string command for manipulating the stack. 
    Your program should as its output print out the resulting stack to the console, as well as write the
    resulting stack to the same stack.csv file.
 
    The 4 commands will be: pop, print_top, and swap_top in your code.

    ```c
    make stack
    ./stack stack.csv pop
    ```
    Your program should output to the screen and write stack.csv the following:
    ```c
    2,
    3
    ```
