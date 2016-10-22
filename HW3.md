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

    For each of the above parts, write a unit test that tests it (e.g. for vii, one unit test thats all relations). It is fine to test with example fractions. Document your unit tests with comments at the top of the test the describe how your test works.

2. Make a class for complex numbers with doubles for the real and imaginary parts. Make sure to implement at least the following methods:
    1. A constructor so you can write, for example, complex x(3,4), to get 3 + 4i.
    1. A copy constructor.
    1. Overload the '=' operation so you can write, complex x = 5.23, for real numbers.
    1. The conjugate (should return a new complex number).
    1. Addition, subtraction multiplication, and division. 
    1. Unary negation.
    1. Magnitude and angle methods. Angle should be in radians.
    1. Raising a complex number to a power.
    1. Raising e to the power of a given complex number (e.g. e^{pi*i) should be -1).
    1. Overload the << operator so you can print complex numbers nicely.

    For each of the above parts, write a unit test that tests it (e.g. for vii, one unit test thats all relations). It is fine to test with example complex numbers. Document your unit tests with comments at the top of the test the describe how your test works.

3. We have put the matrix class in lec3a and started the matrix template in lec3b. Finish porting the matrix class to the template version. Make a unit test that tests all methods for matrix of type double. Repeat for matrices of types int, bool, fraction, and complex. The difficult part of this question will be making sure that the mathematical operations that the matrix class does on fractions or complex numbers are supported nicely by your class.

4. Make a DFT class with the following methods.
    1. A constructor that takes an integer n, the number of points in a sequence to be transformed. 
    1. A method that returns the nxn DFT matrix<complex> for the transform (see [here](https://en.wikipedia.org/wiki/DFT_matrix) for the definition. The class should cache this matrix. That is, if it isn't computed the first time you call the method, it should compute it, otherwise it should return the existing saved copy.
    1. A method that returns the nxn unitary transform (the DFT matrix scaled by sqrt(n)). This should also be cached.
    1. A method that returns the inverse of the transform. This should also be cached. Note that due to how slow our determinant method is (and therefore our inverse method), you should not compute it by inverting the DFT matrix, but by defining it directly (see "Expressing the inverse DFT in terms of the DFT" [here](https://en.wikipedia.org/wiki/Discrete_Fourier_transform).
    1. A method that computes the DFT of a given input sequence. The input sequence should be represented as an nx1 matrix.
    1. A method that competes the inverse DFT of a given input sequence, also an nx1 matrix.

    Write unit tests for all of the above methods. 

    Also write unit tests that

      * check that if you apply a dft to random sequence x to get a sequence y, and then and inverse DFT to y to get z, that z *approximately* equals x. That is, check that x-epsilon < z < x + epsilon, where epsilon is a nx1 of small numbers, like 0.001. 

      * check that if you raise the unitary matrix to the fourth power you get (approximately) the identity matrix.

GRADING
===
We will grade this homework without a script by running your tests directly, using lec3a as a model. For example, to grade problem 1, we will do the following from your ee590 repo:

    > cd hw3/p1
    > make
    > cd test
    > ./test.sh

If you name your directories something slightly different that is fine. All the tests should pass. We will spot check the test files (test/1.cc, test/2.cc, ...) to make sure that they (a) have comments describing what they are testing and (b) that the test code properly tests whatever it is supposed to test.

NOTE: The way to do problem four is to use your complex number class with your matrix template. Thus, you can put problems three and four into the same directory (hw3/p3) if you want. 

NOTE: If you want to put a README.txt file in your hw3 directory that explains anything you think is non-obvious, that would be a good idea too (totally optional though).
