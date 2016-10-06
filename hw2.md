# Homework Two

0. Make a new directory called "hw2" in your github repository.

0. Read K&R Chapters 5-8.

0. Similar to K&R exercise 4-4, write a program that takes two arguments: a file name and a string s. Make a csv file named "stack.csv" which defines the elements of a stack. An example of a defined stack would look like:
    ```c
    1
    2
    3
    ```
    Here the number 1 is at the top of the stack and the number 3 is at the bottom. 
    Your program should take as input the stack csv file and a string command for manipulating the stack. 
    Your program should write the resulting stack to the same stack.csv file.
 
    The 3 commands will be: pop, print_top, and swap_top 

    Be sure to write a function for each in your code.
    
    In addition to writing the result to stack.csv, each command has also a screen output (print to console).

    pop - pops the top element off the stack. screen output is popped element.

    print_top - prints the top element of the stack without popping it. screen output is the top element.

    swap_top - swaps the top two elements in the stack (if there are not enough elements to swap, leaves the 
    stack the same. screen output is the full stack.

    ```c
    make stack
    ./stack stack.csv pop
    ```
    Resulting screen output:
    ```c
    1
    ```
    Resulting stack.csv:
    ```c
    2
    3
    ```
    
    Another example:
    ```c
    ./stack stack.csv print_top
