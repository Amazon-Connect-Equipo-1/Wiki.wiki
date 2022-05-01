
***
## Nomenclature
### General view
The nomenclature of the code elements must respect the rules established below. Each name must be descriptive to avoid confusion. It is recommended to avoid the use of numbers in the names to facilitate their reading. 
If necessary, the data type of the variable and whether it is an input or output variable should be specified (see the section on functions).
It should be noted that the code to be generated as well as its comments must be written in English.
All the names of the generated programs must be written with the first letter capitalized and all the words together.

![image](https://user-images.githubusercontent.com/58440701/166167925-2e6f5e6d-055a-4da6-b538-05d3780d82d1.png)

### Variables
The name of the local variables must be descriptive, understandable and meaningful so that whoever reads it can understand its function and purpose. They must be written in lower case and if the name consists of more than one word they must be separated by an underscore.
If necessary, the data structure and/or the type of data stored in the variable must be specified.

![image](https://user-images.githubusercontent.com/58440701/166167970-f582b7b0-f601-4799-baac-64e07cb0afa2.png)

Global variables must be written with their first capital letter preceded by the prefix Global, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168008-ff9899f8-6d32-4d19-a451-785483e18090.png)

Constants must be written in upper case, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168031-a3c2c3d6-e1fb-4fe6-9fde-a7457d299db7.png)

### Functions
Functions, as well as variables, must have meaningful, descriptive and understandable names, making the purpose of the function understandable when reading it.
They must be written in lowercase and if more than one word makes up the name they must be separated by underscores.
Function parameters must contain the prefix in and, likewise, be meaningful and clear.

![image](https://user-images.githubusercontent.com/58440701/166168061-b25366f4-e0aa-43cd-8f3c-a17de32a8617.png)

***

## Structure
All generated codes must have the following structure:

### Headers
A block comment to place program information, it must contain the following data:
* Name of the program.
* Author or authors.
* Date of creation.
* Date of last modification.
* Brief description of how the program works.

The header must have the following format:

![image](https://user-images.githubusercontent.com/58440701/166168105-519b0633-e4fe-47d2-a0d7-63d783bbdd26.png)

### Importing libraries
After the header, the imported libraries must be placed in the following order:
* Imported complete libraries.
* Individual modules imported from libraries.
* Individual modules imported from other codes.

It is recommended to sort the libraries by importance or in alphabetical order and always put an alias to the imported libraries (only if the name is not very descriptive or the complete library was imported).

![image](https://user-images.githubusercontent.com/58440701/166168143-f87110b8-8235-444a-89cd-e091edef4807.png)

### Structure of a class
The classes generated in Python must have the following structure:
* Class definition (name with capitalized initials all together).
* Comment block briefly describing the class and its functionalities.
* Class init function (if required) listing all the attributes of the class.
* Setters and getters (if required).
* Overwrite methods (if required) in alphabetical order.
* Class methods.

![image](https://user-images.githubusercontent.com/58440701/166168342-e1246f52-4e26-4fcd-abf2-6ab79faffe2b.png)

### Code structure
All generated codes must follow this structure:
* Headers. 
* Import of libraries.
* Declaration of global variables.
* Classes with the given structure.
* Methods ordered by importance, sequence or alphabetically.
* A main() method should always be placed at the end to execute the main methods and functionality of the program.

![image](https://user-images.githubusercontent.com/58440701/166168415-88321915-b7cd-4236-a7c4-d35267f7a2be.png)

### Comments
The code should have brief and concise comments:
* After each method declaration putting its description, parameters and return values (see example in the classes section).
* After each class explaining its main functionality (see example in the classes section).
* In lines of code that require a brief explanation of what is happening (see example in the code structure section).

***

## Other conventions
### Use of global variables
It is recommended not to use global variables unless it is absolutely necessary.

### Indentation
The code must have a correct indentation for the classes and functions it contains.

### Error handling
Error handling should be foreseen either by using try-except or by returning 0 or 1 in the functions in case of errors to facilitate debugging.

### Code segmentation
As shown in the previous examples, the code must be segmented, that is, it must be separated with a line break at the end of each specified section, between functions, between classes and between very long pieces of code to improve its readability. 

### Use of variables
Avoid using the same variable to store different versions of the same variable, this makes the code more difficult to understand and to review.

### Function length
It is recommended to keep functions short with atomic functions to make the code easier to understand. 


