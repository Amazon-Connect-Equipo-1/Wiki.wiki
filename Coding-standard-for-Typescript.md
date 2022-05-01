
***

## Nomenclature
### General view
The nomenclature of the code elements must respect the rules established below. Each name must be descriptive to avoid confusion. It is recommended to avoid the use of numbers in the names to facilitate their reading. 
If necessary, the data type of the variable and whether it is an input or output variable should be specified (see the section on functions).
It should be noted that the code to be generated as well as its comments must be written in English.
All the names of the generated programs must be written with the first letter capitalized and all the words together.

![image](https://user-images.githubusercontent.com/58440701/166168610-15e77796-8b72-4ecc-b242-d67eb625472c.png)

### Variables
The name of the local variables must be descriptive, understandable and meaningful so that whoever reads it can understand its function and purpose. They must be written in lower case and if the name consists of more than one word, they must use camel case.
If necessary, the data structure and/or the type of data stored in the variable must be specified.

![image](https://user-images.githubusercontent.com/58440701/166168653-2b78fa46-40cc-453f-85f7-e6e019ce72c5.png)

Global variables must be written with their first capital letter preceded by the prefix Global, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168665-eb00c78c-f7c6-4255-9f7e-b00801342ba1.png)

Constants must be written in uppercase and separated by an underscore to simplify their reading, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168690-685a5635-8746-4eb1-a509-cae01b55f6df.png)

### Functions
Functions, as well as variables, must have meaningful, descriptive and understandable names, making the purpose of the function understandable when reading it.
They must be written all in lower case and if more than one word makes up the name they must use camel case.
Function parameters must contain the prefix in and, likewise, be meaningful and clear.

![image](https://user-images.githubusercontent.com/58440701/166168719-7f8dafb5-56a4-465b-91f4-0d96de945945.png)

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

![image](https://user-images.githubusercontent.com/58440701/166168752-a5cd87ae-31d2-466f-a675-729c3cdbe5e5.png)

### Importing libraries
After the header, the imported libraries must be placed in the following order:
* Imported complete libraries.
* Individual modules imported from libraries.
* Individual modules imported from other codes.
It is recommended to sort the libraries by importance or in alphabetical order.

![image](https://user-images.githubusercontent.com/58440701/166168807-ef9b4002-6b32-483a-9621-2918f4db7637.png)

### Structure of a class
The classes generated in Typescript must have the following structure:
* Class definition (name with capitalized initials all together).
* Comment block briefly describing the class and its functionalities.
* Class attributes.
* Setters and getters (if required).
* Class constructor.
* Methods of the class.

![image](https://user-images.githubusercontent.com/58440701/166168970-db4a99e0-4ac1-456e-8e7d-b34ce3c3b241.png)

![image](https://user-images.githubusercontent.com/58440701/166168977-99614254-ae7d-4f5e-b969-eaf699cc6137.png)

### Code structure
All generated codes must follow this structure:
* Headers. 
* Import of libraries.
* Declaration of global variables.
* Classes with the given structure.
* Methods sorted by importance, sequence or alphabetically.
* Export of created methods, functions or classes.

![image](https://user-images.githubusercontent.com/58440701/166169054-4d69e059-ae09-494a-8350-c1e0acf18fb1.png)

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
Error handling should be foreseen, either through the use of try-catch or through returns of 0 or 1 in the functions in case of errors to facilitate debugging.

### Code segmentation
As shown in the previous examples, the code must be segmented, that is, it must be separated with a line break at the end of each specified section, between functions, between classes and between very long pieces of code to improve its readability. 

### Use of variables
Avoid using the same variable to store different versions of the same variable, this makes the code more difficult to understand and to review.

### Function length
It is recommended to keep the functions short with atomic functions to facilitate the understanding of the code.  It is also recommended to make functions private unless it is necessary to make them public.