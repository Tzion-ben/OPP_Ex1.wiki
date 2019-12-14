# 1. Monom class
This class represents a simple "Monom" of shape a * x^b, a is a real number and b is an integer (summed a none negative). The class implements the interface function and support simple operations as: construction, value at x, derivative, add and multiply.

- The derivative method:calculating the derivative  of the monom as it have to be with laws of the math.
- The f(double x) method:calculating the f(x) of the monom at the givin x.
- The isZero method: cheking it the monom is a ZERO monom.
- The function initFromString metod: create a function object from the monom with a giving string.
- The function copy method: create  a function object that is the copy of monom.
- The Monom(String s) method: it's a contractor that make a monom with with a giving string.
- The add method: make a addition between two monoms if and only if the exponents(powers) of them are equal
- The multipy methos: multiplying two monoms by the law of the math: A. multiplying the coefficients and make addition between the powers 
  