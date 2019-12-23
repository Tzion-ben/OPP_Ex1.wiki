## _ This project is about drawing a functions at the GUI._
_This project includes the classes below:_

1. A class of monom that represents a Monomial of shape a * x^b, a is a real number and b is an integer (summed a none negative) for more information :[Monom class](https://github.com/Tzion-ben/OPP_Ex1/wiki/Monom-class)


A class of polynom that based on the monom, a class of complex functions that based on the polynom and represents a, and a class og GUI the draw all the functions


# [2. The Polynom Class](https://github.com/Tzion-ben/OPP_Ex1/wiki/2.-The-Polynom-Class)
This class represents a Polynom with add, multiply functionality, it also support the following:
1. Riemann's Integral.
2. Finding a numerical value between two values (currently support root only f(x)=0).
3. Derivative This class is based on the Monom class.

# [3. The Complex Function Class](https://github.com/Tzion-ben/OPP_Ex1/wiki/The-Complex-Function-Class)
This class make the following operations on functions: addition, subtracting , multiplying, finding the maximum function between the functions, finding the minimum function between the functions, and the last oparation it's make a composition between functions. The minimum and the maximum is deppend on the value at giving x to the function. This class is based on the Monom and Polynom classes.

# [4. The Functions GUI class:](https://github.com/Tzion-ben/OPP_Ex1/wiki/4.-The-Functions-GUI-class:)
This class drawing a Coordinate System of a giving functions , it also support a 3 other operations and they: read functions from a file to functions collection and draw them, save functions to file from the functions collection, and drawing the functions with a parameters for the GUI from JSON file.