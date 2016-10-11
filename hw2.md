# Homework Two

0. Make a new directory called "hw2" in your github repository. Make subdirectories with separate code and separate Makefiles for problems 3, 4, and 5. Call these directories prob3, prob4, and prob5. Note: **You should be testing all of your code on a variety of inputs to see if it works on each.** We will do the same, but you should not rely on us debug your code. We encourage you to put a README.txt file in each problem directory with a summary of how you tested your code and what were the results.

    Because we will be grading most of this homework with a script, please read through this entire assignment carefully and let us as soon as possible know if you see anything ambiguous or problematic.

    Also, because we may be compiling your code on a different OS, make sure there are no *.o files or binaries committed to github. You should only commit *.c, *.h, Makefiles, and potentially data files to github.

0. Read K&R Chapters 5-8.

0. Similar to K&R exercise 4-4, write a program that takes two arguments: a file name and a string s. The input file is a csv file (ex. "stack.csv") which defines the string elements of a stack. The stack will not be larger than 100 elements. You may also assume each element (line of the stack) will be no larger than 100 characters. An example of a defined stack would look like:
    ```c
    1
    abc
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
    stack the same). Screen output is the full stack.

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
    abc
    3
    ```

    We will test your code by first defining an arbitrary stack in a file and then calling your 'stack' with sequence of pops, prints and swaps. 

0. Similar to K&R exercise 5-9, write a program that converts the Day of Year to its corresponding Month and Day and vice versa (convert Month and Day to Day of Year). Read sections 5.7-5.9 and rewrite the routines day_of_year and month_day with pointers instead of indexing. (As always, I will be looking at your code.) As with the code in K&R you should take into account leap years. Results should be printed to the console.
    
    Your executable file should be called "day".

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

0. Copy the ee590/lec2 code into your prob5 directory, make and then run ./example. Implement the following methods to the matrix library. 

    ```c
    int matrix_equal ( Matrix * A, Matrix * B );      /* return 1 if A == B (element wise) and 0 otherwise */
    Matrix * matrix_identity ( int n );               /* return the nxn identity matrix */
    Matrix * matrix_scale ( Matrix * M, double s );   /* return s * M, multiplying each element of M by s */
    Matrix * matrix_transpose ( Matrix * M );         /* return the transpose of M */
    Matrix * matrix_mult ( Matrix * A, Matrix * B );  /* return A*B using matrix multiplication */
    Matrix * matrix_power ( Matrix * M, int n );      /* return M^n = M * M * ... * M (n times with n >=0) */
    ```

    Test your code using random matrices or example matrices that you read in. We have added a matrix input method that expects files that look something like the following:

    ```c
    3,3
    1.0,  2.3, -0.5
    1.0,  0.0,  0.0
    4.0, -1.5,  5.6
    ```

    The first two numbers are the dimensions (rows, columns) and the remaining entries are the elements of the matrix separated by commas or newlines. Whitespace is ignored.
   
    We will grade this problem by overwriting example.c with our own example.c code and recompiling. It will read matrices that we add to your data directory (see the current example.c) and transpose them, multiply them, raise them to various powers, and check the results.

    Although we will not try to break your code by using negative dimensions or other incorrect calls, your code should sanity check the arguments to each method.    

0. Implement the inverse of a matrix as an addition to problem 5.

    ```c
    Matrix * matrix_inverse ( Matrix * M );          /* returns the inverse of M */
    ```

    The easiest to understand method will be to use the "matrix of co-factors" method, described [here](https://en.wikipedia.org/wiki/Invertible_matrix#Analytic_solution). Make sure to check that the determinant is not zero and exit(-1) if it is zero.

    We will grade this problem the same way we grade the previous problem, within a custom example.c file that we compile with your code. It will define a few matrices, multiply by their inverses and see if the result is the identity matrix. Note: Sometimes these algorithms get stuck with very small values (e^(-16)) instead of zero. Our test script will be able to account for that as long as you don't change the underlying implementation of the Matrix class.
