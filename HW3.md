DRAFT!!

1. Make a class for fractions with ints for numerators and denominators. Make sure to implement at least the following methods:
    1. A constructor so you can write, for example, fraction x(3,4) to get 3/4. 
    1. A copy constructor.
    1. Overload the '=' operation so you can write, fraction x = 5, for whole numbers.
    1. Reduce a fraction to lowest terms (should return a *new* fraction).
    1. Addition, subtraction, multiplication, and division, with overloaded operators. All operations should return the result in lowest terms, and should leave their operands untouched (using const and call by reference).
    1. Overload '-', the unary minus operator to negate a fraction.
    1. All relations: ==, !=, <, >, <=, >=.
    1. Raising a fraction to a power. 
    1. Overload the << operator for ostreams and show you can print fractions nicely.

    For each of the above parts, write a unit test that tests it (e.g. for 7, one unit test thats all relations). It is fine to test with example fractions. Document your unit tests with comments at the top of the test the describe how your test works.

2. Make a class for complex numbers with doubles for the real and imaginary parts. Make sure to implement at least the following methods:
    1. A constructor so you can write, for example, complex x(3,4), to get 3 + 4i.
    1. A copy constructor.
    1. Overload the '=' operation so you can write, fraction x = 5.23, for real numbers.
    1. The conjugate (should return a new complex number).
    1. Addition, subtraction multiplication, and division. 
    1. Unary negation.
    1. Magnitude and angle methods.
    1. Raising a complex number to a power.
    1. Raising e to the power of a given complex number (e.g. e^{pi*i) should be -1).
    1. Overload the << operator so you can print complex numbers nicely.

    For each of the above parts, write a unit test that tests it (e.g. for 7, one unit test thats all relations). It is fine to test with example fractions. Document your unit tests with comments at the top of the test the describe how your test works.

3. We have put the matrix class in lec3a and started the matrix template in lec3b. Finish porting the matrix class to the template version. Make a unit test that tests all methods for matrix<double>. Repeat for matrix<int>, matrix<bool>, matrix<fraction>, and matrix<complex>;

4. algorithms