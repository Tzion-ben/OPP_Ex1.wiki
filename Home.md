# 1. [1. Monom class](https://github.com/Tzion-ben/OPP_Ex1/wiki/Monom-class)
This class represents a simple "Monom" of shape a * x^b, a is a real number and b is an integer (summed a none negative). The class implements the interface function and support simple operations as: construction, value at x, derivative, add and multiply.

##  Explanation of the Methods:
- The derivative method:calculating the derivative  of the monom as it have to be with laws of the math.
- The f(double x) method:calculating the f(x) of the monom at the given x.
- The isZero method: cheking it the monom is a ZERO monom.
- The function initFromString metod: create a function object from the monom with a giving string.
- The function copy method: create  a function object that is the copy of the monom.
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

# 2. The Polynom Class
This class represents a Polynom with add, multiply functionality, it also support the following:
1. Riemann's Integral.
2. Finding a numerical value between two values (currently support root only f(x)=0).
3. Derivative This class is based on the Monom class.

##  Explanation of the Methods:
- The Polynom contractor: is creating a ZERE polynom
- The Polynom(String s) contractor: is creating a polynom from a giving String.
- The f(double x) method: is separate the polynom by monoms with iterator and it calculating the f(x) of the polynom, with the method f(x) of the Monom class , by calculating every f(x) of every monom
- The add(Polynom_able p1) method: is make addition of polynom to polynom with the method add of the Monom class, it's separate the polynom with iterator and check if at the two polynoms have a coefficients with the same power and marge them with add method of monom.
If some monom no have another monom with the same power the method add this monom to the polynom like as is.
- The add(Monom m1) method:is make addition of monom to polynom with the method add of the Monom class , if the monom have another monom at the polynom with the same power it merge them and if not , add him to the polynom as is.
If it the ZERO monom,is not make anything.
- The substract(Polynom_able p1) method: is make subtracting of polynom from polynom, if the polynoms are equal it's returns the ZERO polynom, in other case it will separate the polynoms to monoms with iterator and if there have to monoms with the same power it will subtruct one from another.
- The multiply(Polynom_able p1) method: is making multiplying polynom with polynom with the multipy method of the Monom class.
- The equals method: is checking if the polynoms are equal with the equal method of the Monom class.
- The isZero method: is checking if the polynom is the zero polynom.
- The root method : is an approximated value (root) for this function.
- The function copy method: is create  a function object that is the copy of the polynom.
- The derivative method: is calculating the derivative  of the polynom as it have to be with laws of the math, and with the derivative methos of the Monom class.
- The area method: is calculating the riemann integral.
- The Iterator method:is returns the iterator of the polynom by monoms.
- The multiply(Monom m1) method: is making multiplying polynom with monom with the multipy method of the Monom class.
- The String toString method: create a String from the polynom object.
- The function initFromString method: is create a function object from the polynom with a giving string.
- The courect_polynom method: is checking if at the polynom there is nothing except digits and : 'x' ,'+', '-', '.' , '^'.
- The peruk_to_monoms method: is take a string and split it to monoms and then send them to the monom class to check if they current and add them to the polynom.
- The differentPowers method: is cheking if the polynom have the same powers with different coefficients then merge them and return's true, and if there is no monom with the same power at this polynom is's return's false.
-The rmSpace method: is removing all the spaces from the polynom between the monomers.

# 3. 3. The Complex Function Class
This class make the following operations on functions: addition, subtracting , multiplying, finding the maximum function between the functions, finding the minimum function between the functions, and the last oparation it's make a composition between functions. The minimum and the maximum is deppend on the value at giving x to the function. This class is based on the Monom and Polynom classes.

##  Explanation of the Methods:
- The f(double x) method: is will calculate the f of the complex function at x that will gave to it in different oparation, depend on what oparation sented to it, or what oparation is in the function already.
- The function initFromString method: is working on the given string and splitting him to the contractors and build a complex function object recursively.
- The String toString method: create a String from the Complex function object recursively.
- The function copy method: is create  a function object that is the copy of the complex function.
- The equals method: is this method is checking if two Complex Functions are equal or not only at range -2000 to 2000, the expla, **the explaining why it's in this way is at the issues.**
- The plus methos: is calculating the addition in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The mul method: is calculating the multiplication in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The div method: is calculating the division in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The max method: is calculating the maximum function in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The min method: is calculating the minimum function in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The comp method: is calculating the composition in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
- The ComplexFunction (String op,function left, function rigth) method: is a contractor for the complex function if there is right side and left side functions and operation given from a string, **IF the operation is ERROR the constructor will not build the object and throw RunTimeExption.**
- The ComplexFunction (Operation op,function left, function rigth) method: is a contractor for the complex function if there is right side and left side functions and operation given from a enum, **IF the operation is ERROR the constructor will not build the object and throw RunTimeExption.**
- The ComplexFunction (function left) method: is a contractor for the complex function if there is ONLY side and left side functions.
- The String whatOperationToDo method: is create a string of the oparation from given enum Oparation.
- The isFunction method: is checking if the string is can be at the future function if it's contains only digits, and only 'x' or:'^' ,or:'-' ,or:'.' .
- The countScoups method: is checking if the number of scopes at the string is correct, and if it's does so return the place of the last close scoop and if not returns -1.

# 4. The Functions GUI class:
This class drawing a Coordinate System of a giving functions , it also support a 3 other operations and they: read functions from a file to functions collection and draw them, save functions to file from the functions collection, and drawing the functions with a parameters for the GUI from JSON file.

##  Explanation of the Methods:
- The initFromFile method: is reading the functions from a text file to the functionList that is Array List and work on them, **The method checking the number of the scoops at every line, and if it's incorrect the line won't get into the Array List.**
- The saveToFile method: is create a txt file and saving file the all functions from the functionList.
-The drawFunctions method: is drawing the functions from the arrayList in the GUI by parameters that it's gut for the canvas size, resolution and the range of x axis and y axis.
- The  drawFunctions(String json_file) method: is  is create a txt file and saving file the all functions from the functionList.
-The drawFunctions method: is drawing the functions from the arrayList in the GUI by parameters that it's gut from JSOM file, and if the file was worng or not exist it will drawing with some default parameters.
- The countoingParenthesis method: is counting if the numbers of parenthesis(scoops) at the string is correct or not.