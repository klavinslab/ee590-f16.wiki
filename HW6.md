0. Build a tokenizer and parser in JavaScript/Node.js that parses simple numerical expressions using +, -, *, /, %, integers, and floating point numbers. The lec6/parse directory has skeleton code for you to use. You should end up with a new version of the test_parse.js file in that directory that you can call with, for example:

    ```javascript
    > node test_parse.js "0.5*(-1+2/3.0)"
    ```

1. Make the Tokenizer or Parser throw new exception objects that have a name property, and a position property that is the character position of the tokenizer when the error is thrown. Determining the position will be the challenge. One way to do that is to include whitespace tokens that are skipped over by next() and current() but still kept in the array of tokens. That way, you can count the string length of all tokens preceding the current token to get its position.

Hints:
* Don't worry about making token objects (unless you really want to). Just have your tokenizer return strings and possibly include int_val or float_val methods that return the value of the current token as a number, or NaN if it isn't a number. You can do this, with, for example, parseFloat('1.2') which gives 1.2, while parseFloat('+') gives NaN.