1. Improve the **number** function in the Tokenizer class to accept numbers with exponents, such as 3.4e5 or 1.2e-3. Capital or lowercase e is okay. Write a test for this behavior.

1. Extend the tokenizer to accept '+', '-', '*', '/', '%', '(', and ')' as punctuation. Test this behavior with JSON that includes operations in numerical expressions. 

1. Extend the JSON parser to include numerical expressions instead of just constant numbers. Use the operators +, -, *, /, and % as well as parenthesized expressions. For example, you should be able to read this JSON:
    ```
    {
      "first": 1.5 - 1 * ( 2 + 3 ) / 2.0,
      "second": -5 % 2,
      "third": 2 * 10e3,
      "fourth": [ "normal", "json", "still", "works" ]
    }
    ```

    If a numerical expression would produce an error in C++, throw that same error (e.g. division by zero). You should catch such exceptions and re-throw them with the ParserException class. 

    **Option 1 (Harder)**: Make sure that % is only applied to ints and returns an int. Make sure that whenever / is applied to two ints it also returns an it. Otherwise, upgrade the result to a double. You could do this by extending the Token class to have INTEGER and DOUBLE instead of just NUMBER. In addition, you might have the Number object store either a double or an int, and have an is_int() method for Number to keep track of ints. However, any way you solve this problem is fine as long as the tests work.

    **Option 2 (Easier)**: Just treat all numbers as doubles.

    Return an error if operations are applied to non-numerical values. Write tests that check all operators, integer operations, and error conditions.

1. Write a test that takes the name of a file on the command line, evaluates all numerical expressions, and prints out the resulting true JSON. For example, if the above JSON is in the file data.json, then your code would print something like the following.

    ```json
    { "first": -1.0, "second": 1, "third": 20e3, "fourth": [ "normal", "json", "still", "works" ] }
    ```

    We will use your code on JSON files with expressions in them to test your code.