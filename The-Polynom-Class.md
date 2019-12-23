_This class represents a Polynom with add, multiply functionality, it also support the following:_

_1. Riemann's Integral._

_2. Finding a numerical value between two values (currently support root only f(x)=0)._

_3. Derivative This class is based on the Monom class._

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