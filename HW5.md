DRAFT

1. Improve the **number** function in the Tokenizer class to accept negative numbers and exponents, such as -12.3 or 3.4e5 or 1.2e-3. Capital or lowercase e is okay. Write a test for this behavior.

1. Extend the JSON tokenizer and parser to include numerical expressions instead of just constant numbers. Use the operators +, -, *, /, and % as well as parenthesized expressions. For example, you should be able to read this JSON:
    ```
    {
      "first": 1.5 - 1 * ( 2 + 3 ) / 2.0,
      "second": -5 % 2,
      "third": 2 * 10e3,
      "fourth": [ "normal", "json", "still", "works" ]
    }
    ```

    It is okay to store numbers as doubles. However, you should add an is_int() method to your Number class that returns true if and only if (value - (int) value) == 0. Then check that % is only applied to ints and return an int whenever / is applied to two ints. Otherwise, upgrade the result to a double. Return an error upon division by 0 and if an expression is applied to non-numerical values. Write tests that check all operators, integer operations, and error conditions.

1. Write a test that takes the name of a file on the command line, evaluates all numerical expressions, and prints out the resulting true JSON. For example, if the above JSON is in the file data.json, then your code would print something like the following.

    ```json
    { "first": -1.0, "second": 1, "third": 20e3, "fourth": [ "normal", "json", "still", "works" ] }
    ```

    We will use your code on JSON files with expressions in them to test your code.