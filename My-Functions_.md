# 1. Monom class
This class represents a simple "Monom" of shape a * x^b, a is a real number and b is an integer (summed a none negative). The class implements the interface function and support simple operations as: construction, value at x, derivative, add and multiply.

##  Explanation of the Methods:
- The derivative method:calculating the derivative  of the monom as it have to be with laws of the math.
- The f(double x) method:calculating the f(x) of the monom at the givin x.
- The isZero method: cheking it the monom is a ZERO monom.
- The function initFromString metod: create a function object from the monom with a giving string.
- The function copy method: create  a function object that is the copy of monom.
- The Monom(String s) method: it's a contractor that make a monom with with a giving string.
- The add method: make a addition between two monoms if and only if the exponents(powers) of them are equal
- The multipy methos: multiplying two monoms by the law of the math: A. multiplying the coefficients and make addition between the powers.
- The String toString method: create a String from the monom object.
- The is_proper_Monom method: is checking if at the string is contains nothing then digits, and : 'x', '+', '-' ,'.' ,'^' and if not returns false, this string have to be correct to create a monom from it.
- The equals method: is checking if the monoms are equal, it is will br true if and only if the powers of them are equal and the coefficents are equal with a maximum thifferns of EPSILON.
- The double coefficient (String s) method: make a parse to double from giving string and returns the coefficient.
- The int power (String s) method: make a parse to int from giving string and returns the power.
- The Minuc_x_Case method: sets the monom power to 1 and the coefficient to -1.
- The Plus_x_Case method: sets the monom power to 1 and the coefficient to 1.

### 2. The Polynom Class:
This class represents a Polynom with add, multiply functionality, it also support the following:
1. Riemann's Integral.
2. Finding a numerical value between two values (currently support root only f(x)=0).
3. Derivative This class is based on the Monom class.

##  Explanation of the Methods:
