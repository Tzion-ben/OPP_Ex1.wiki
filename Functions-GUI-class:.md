_This class drawing a Coordinate System of a giving functions , it also support a 3 other operations and they: read functions from a file to functions collection and draw them, save functions to file from the functions collection, and drawing the functions with a parameters for the GUI from JSON file._

##  Explanation of the Methods:
- The initFromFile method: is reading the functions from a text file to the functionList that is Array List and work on them, **The method checking the number of the scoops at every line, and if it's incorrect the line won't get into the Array List.**
- The saveToFile method: is create a txt file and saving file the all functions from the functionList.
-The drawFunctions method: is drawing the functions from the arrayList in the GUI by parameters that it's gut for the canvas size, resolution and the range of x axis and y axis.
- The  drawFunctions(String json_file) method: is  is create a txt file and saving file the all functions from the functionList.
-The drawFunctions method: is drawing the functions from the arrayList in the GUI by parameters that it's gut from JSOM file, and if the file was worng or not exist it will drawing with some default parameters.
- The countoingParenthesis method: is counting if the numbers of parenthesis (scoops) at the string is correct or not.