_This class make the following operations on functions: addition, subtracting , multiplying, finding the maximum function between the functions, finding the minimum function between the functions, and the last oparation it's make a composition between functions. The minimum and the maximum is deppend on the value at giving x to the function. This class is based on the Monom and Polynom classes._

## Explanation of the Methods:
* The f(double x) method: is will calculate the f of the complex function at x that will gave to it in different oparation, depend on what oparation sented to it, or what oparation is in the function already.
* The function initFromString method: is working on the given string and splitting him to the contractors and build a complex function object recursively.
* The String toString method: create a String from the Complex function object recursively.
* The function copy method: is create a function object that is the copy of the complex function.
* The equals method: is this method is checking if two Complex Functions are equal or not only at range -2000 to 2000, the expla, the explaining why it's in this way is at the issues.
* The plus methos: is calculating the addition in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The mul method: is calculating the multiplication in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The div method: is calculating the division in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The max method: is calculating the maximum function in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The min method: is calculating the minimum function in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The comp method: is calculating the composition in the complex function, or complex function with other function of type monom or polynom, it works only when we operator the f(x) method.
* The ComplexFunction (String op,function left, function rigth) method: is a contractor for the complex function if there is right side and left side functions and operation given from a string, IF the operation is ERROR the constructor will not build the object and throw RunTimeExption.
* The ComplexFunction (Operation op,function left, function rigth) method: is a contractor for the complex function if there is right side and left side functions and operation given from a enum, IF the operation is ERROR the constructor will not build the object and throw RunTimeExption.
* The ComplexFunction (function left) method: is a contractor for the complex function if there is ONLY side and left side functions.
* The String whatOperationToDo method: is create a string of the oparation from given enum Oparation.
* The isFunction method: is checking if the string is can be at the future function if it's contains only digits, and only 'x' or:'^' ,or:'-' ,or:'.' .
* The countScoups method: is checking if the number of scopes at the string is correct, and if it's does so return the place of the last close scoop and if not returns -1.