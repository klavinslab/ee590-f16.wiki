# Homework Two: DRAFT - TO BE FINALIZED FRIDAY OCT 7 at 5PM.

0. Make a new directory called "hw2" in your github repository.

0. Read K&R Chapters 5-8.

0. Similar to K&R exercise 4-4, write a program that takes two arguments: a file name and a string s. The input file is a csv file (ex. "stack.csv") which defines the elements of a stack. An example of a defined stack would look like:
    ```c
    1
    2
    3
    ```
    Here the number 1 is at the top of the stack and the number 3 is at the bottom. 
    Your program should take as input the csv file and a string command for manipulating the stack. 
    Your program should write the resulting stack to the same csv file.
 
    The 3 commands will be: pop, print_top, and swap_top 

    Be sure to write a function for each in your code.
    
    In addition to writing the result to the csv file, each command has also a screen output (print to console).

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

0. Similar to K&R exercise 5-9, write a program that converts the Day of Year to its corresponding Month and Day and vice versa (convert Month and Day to Day of Year). Read sections 5.7-5.9 and rewrite the routines day_of_year and month_day with pointers instead of indexing. (As always, I will be looking at your code.) As with the code in K&R you should take into account leap years. Results should be printed to the console.
    
    Your program should be called "day.c".

    Ex of Month/Day to DayofYear conversion: Inputs are the year (1988) and the day of year (60)
    ```c
    make day
    ./day 1988 60
    ```
    
    Correct output is Feb 29
    ```c
    2 29
    ```

    Ex of DayofYear to Month/Day conversion: Inputs are year (1988), month (2), and day of month (29)

    ```c
    ./day 1988 2 29
    ```

    Correct output is 60th day of the year
    ```c
    60
    ```

0. Matrix multiplication: TBA

0. Matrix Inverses: TBA

0. Matrix Powers: TBA
