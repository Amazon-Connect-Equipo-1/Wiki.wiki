## Coding Standard for HTML and CSS

***

### Nomenclature
All files generated in React and CSS stylesheets must have meaningful and corresponding names, i.e., if we have the file Home.js its stylesheet must be HomeStyle.css. Class names in CSS must be meaningful, understandable, written in English and related to the component they belong to. For example, for the HomeStyle.css file its classes should be:

![image](https://user-images.githubusercontent.com/58440701/166167727-512526b4-e63c-49cf-8478-a75a45d1f099.png)

***

### Segmentation
Components and style sheets must be well segmented, that is, in the CSS there must be a line break for each class (see example in nomenclature) and in React codes there must be a break for each constant defined and for each block of HTML elements defined.

![image](https://user-images.githubusercontent.com/58440701/166167787-2f2e9a5b-40df-4107-9cb1-eb94aa4b77ca.png)

***

### Comments
The HTML elements or blocks must be commented explaining briefly what each element contains (see example in the segmentation section) as well as placing a header at the beginning of the .js file:
* Name of the program.
* Author or authors.
* Creation date.
* Date of last modification.
* Brief description of how the program works.

The header must have the following format:

![image](https://user-images.githubusercontent.com/58440701/166167830-84733cc9-3420-4b2b-83dd-6617c33674fc.png)

***

## Coding Standard for Javascript

***

### Nomenclature
#### General view
The nomenclature of the code elements must respect the rules established below. Each name must be descriptive to avoid confusion. It is recommended to avoid the use of numbers in the names to facilitate their reading. 
If necessary, the data type of the variable and whether it is an input or output variable should be specified (see the section on functions).
It should be noted that the code to be generated as well as its comments must be written in English.
All the names of the generated programs must be written with the first letter capitalized and all the words together.

![image](https://user-images.githubusercontent.com/58440701/166169225-03fb1cb7-acb9-419a-a173-ad007188f941.png)

#### Variables
The name of the local variables must be descriptive, understandable and meaningful so that whoever reads it can understand its function and purpose. They must be written in lower case and if the name consists of more than one word, camel case must be used.
If necessary, the data structure and/or the type of data stored in the variable must be specified.

![image](https://user-images.githubusercontent.com/58440701/166169253-f7f0bad8-c426-4431-aff6-2e83c12ce336.png)

Global variables must be written with their first capital letter preceded by the prefix Global, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166169275-7caa79b1-fce7-41b0-9fce-b60e029c11c5.png)

Constants must be written in uppercase and separated by an underscore, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166169299-4895cc1e-3106-4cd9-a8df-1c4bb37b6ca8.png)

#### Functions
Functions, as well as variables, must have meaningful, descriptive and understandable names, making the purpose of the function understandable when reading it.
They must be written in lower case and if more than one word makes up the name, camel case must be used.
Function parameters must contain the prefix in and, likewise, be meaningful and clear.

![image](https://user-images.githubusercontent.com/58440701/166169327-b71abf51-8ad0-42cd-b7d4-2d8d0636eac9.png)

***

##3 Structure
All generated codes must have the following structure:

#### Headers
A block comment to place program information, it must contain the following data:
* Name of the program.
* Author or authors.
* Date of creation.
* Date of last modification.
* Brief description of how the program works.

The header must have the following format:

![image](https://user-images.githubusercontent.com/58440701/166169374-4a9aa7ce-f797-453e-adb7-01ec55c61357.png)

#### Importing libraries
After the header, the imported libraries must be placed in the following order:
* Imported complete libraries.
* Individual modules imported from libraries.
* Individual modules imported from other codes.

It is recommended to sort the libraries by importance or in alphabetical order.

![image](https://user-images.githubusercontent.com/58440701/166169411-1d6518dd-e079-4172-8846-741fda21c00c.png)

#### Code structure
All generated codes must follow this structure:
* Headers. 
* Import of libraries.
* Declaration of global variables.
* Methods sorted by importance, sequence or alphabetically.
* Export of the created methods or functions.

![image](https://user-images.githubusercontent.com/58440701/166169442-94a4ddd8-ac24-4f0d-b8df-46251dbde243.png)

#### Comments
The code should have brief and concise comments:
Before the declaration of each method by putting its description, parameters and return values (see example in the code structure section).
In lines of code that require a brief explanation of what is happening (see example in the code structure section).

***

### Other conventions

#### Use of global variables
It is recommended not to use global variables unless it is absolutely necessary.

#### Indentation
The code must have a correct indentation for the classes and functions it contains.

#### Error handling
Error handling should be foreseen, either through the use of try-catch or through returns of 0 or 1 in the functions in case of errors to facilitate debugging.

#### Code segmentation
As shown in the previous examples, the code must be segmented, that is, it must be separated with a line break at the end of each specified section, between functions, between classes and between very long pieces of code to improve its readability. 

#### Use of variables
Avoid using the same variable to store different versions of the same variable, this makes the code more difficult to understand and to review.

#### Function length
It is recommended to keep functions short with atomic functions to make the code easier to understand. 

***

## Coding Standard for Python 3.9

***

### Nomenclature
#### General view
The nomenclature of the code elements must respect the rules established below. Each name must be descriptive to avoid confusion. It is recommended to avoid the use of numbers in the names to facilitate their reading. 
If necessary, the data type of the variable and whether it is an input or output variable should be specified (see the section on functions).
It should be noted that the code to be generated as well as its comments must be written in English.
All the names of the generated programs must be written with the first letter capitalized and all the words together.

![image](https://user-images.githubusercontent.com/58440701/166167925-2e6f5e6d-055a-4da6-b538-05d3780d82d1.png)

#### Variables
The name of the local variables must be descriptive, understandable and meaningful so that whoever reads it can understand its function and purpose. They must be written in lower case and if the name consists of more than one word they must be separated by an underscore.
If necessary, the data structure and/or the type of data stored in the variable must be specified.

![image](https://user-images.githubusercontent.com/58440701/166167970-f582b7b0-f601-4799-baac-64e07cb0afa2.png)

Global variables must be written with their first capital letter preceded by the prefix Global, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168008-ff9899f8-6d32-4d19-a451-785483e18090.png)

Constants must be written in upper case, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168031-a3c2c3d6-e1fb-4fe6-9fde-a7457d299db7.png)

#### Functions
Functions, as well as variables, must have meaningful, descriptive and understandable names, making the purpose of the function understandable when reading it.
They must be written in lowercase and if more than one word makes up the name they must be separated by underscores.
Function parameters must contain the prefix in and, likewise, be meaningful and clear.

![image](https://user-images.githubusercontent.com/58440701/166168061-b25366f4-e0aa-43cd-8f3c-a17de32a8617.png)

***

### Structure
All generated codes must have the following structure:

#### Headers
A block comment to place program information, it must contain the following data:
* Name of the program.
* Author or authors.
* Date of creation.
* Date of last modification.
* Brief description of how the program works.

The header must have the following format:

![image](https://user-images.githubusercontent.com/58440701/166168105-519b0633-e4fe-47d2-a0d7-63d783bbdd26.png)

#### Importing libraries
After the header, the imported libraries must be placed in the following order:
* Imported complete libraries.
* Individual modules imported from libraries.
* Individual modules imported from other codes.

It is recommended to sort the libraries by importance or in alphabetical order and always put an alias to the imported libraries (only if the name is not very descriptive or the complete library was imported).

![image](https://user-images.githubusercontent.com/58440701/166168143-f87110b8-8235-444a-89cd-e091edef4807.png)

#### Structure of a class
The classes generated in Python must have the following structure:
* Class definition (name with capitalized initials all together).
* Comment block briefly describing the class and its functionalities.
* Class init function (if required) listing all the attributes of the class.
* Setters and getters (if required).
* Overwrite methods (if required) in alphabetical order.
* Class methods.

![image](https://user-images.githubusercontent.com/58440701/166168342-e1246f52-4e26-4fcd-abf2-6ab79faffe2b.png)

#### Code structure
All generated codes must follow this structure:
* Headers. 
* Import of libraries.
* Declaration of global variables.
* Classes with the given structure.
* Methods ordered by importance, sequence or alphabetically.
* A main() method should always be placed at the end to execute the main methods and functionality of the program.

![image](https://user-images.githubusercontent.com/58440701/166168415-88321915-b7cd-4236-a7c4-d35267f7a2be.png)

#### Comments
The code should have brief and concise comments:
* After each method declaration putting its description, parameters and return values (see example in the classes section).
* After each class explaining its main functionality (see example in the classes section).
* In lines of code that require a brief explanation of what is happening (see example in the code structure section).

***

### Other conventions
#### Use of global variables
It is recommended not to use global variables unless it is absolutely necessary.

#### Indentation
The code must have a correct indentation for the classes and functions it contains.

#### Error handling
Error handling should be foreseen either by using try-except or by returning 0 or 1 in the functions in case of errors to facilitate debugging.

#### Code segmentation
As shown in the previous examples, the code must be segmented, that is, it must be separated with a line break at the end of each specified section, between functions, between classes and between very long pieces of code to improve its readability. 

#### Use of variables
Avoid using the same variable to store different versions of the same variable, this makes the code more difficult to understand and to review.

#### Function length
It is recommended to keep functions short with atomic functions to make the code easier to understand. 

***

## Coding Standard for Typescript

***

### Nomenclature
#### General view
The nomenclature of the code elements must respect the rules established below. Each name must be descriptive to avoid confusion. It is recommended to avoid the use of numbers in the names to facilitate their reading. 
If necessary, the data type of the variable and whether it is an input or output variable should be specified (see the section on functions).
It should be noted that the code to be generated as well as its comments must be written in English.
All the names of the generated programs must be written with the first letter capitalized and all the words together.

![image](https://user-images.githubusercontent.com/58440701/166168610-15e77796-8b72-4ecc-b242-d67eb625472c.png)

#### Variables
The name of the local variables must be descriptive, understandable and meaningful so that whoever reads it can understand its function and purpose. They must be written in lower case and if the name consists of more than one word, they must use camel case.
If necessary, the data structure and/or the type of data stored in the variable must be specified.

![image](https://user-images.githubusercontent.com/58440701/166168653-2b78fa46-40cc-453f-85f7-e6e019ce72c5.png)

Global variables must be written with their first capital letter preceded by the prefix Global, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168665-eb00c78c-f7c6-4255-9f7e-b00801342ba1.png)

Constants must be written in uppercase and separated by an underscore to simplify their reading, the rules apply in the same way as local variables.

![image](https://user-images.githubusercontent.com/58440701/166168690-685a5635-8746-4eb1-a509-cae01b55f6df.png)

#### Functions
Functions, as well as variables, must have meaningful, descriptive and understandable names, making the purpose of the function understandable when reading it.
They must be written all in lower case and if more than one word makes up the name they must use camel case.
Function parameters must contain the prefix in and, likewise, be meaningful and clear.

![image](https://user-images.githubusercontent.com/58440701/166168719-7f8dafb5-56a4-465b-91f4-0d96de945945.png)

***

### Structure
All generated codes must have the following structure:
#### Headers
A block comment to place program information, it must contain the following data:
* Name of the program.
* Author or authors.
* Date of creation.
* Date of last modification.
* Brief description of how the program works.

The header must have the following format:

![image](https://user-images.githubusercontent.com/58440701/166168752-a5cd87ae-31d2-466f-a675-729c3cdbe5e5.png)

#### Importing libraries
After the header, the imported libraries must be placed in the following order:
* Imported complete libraries.
* Individual modules imported from libraries.
* Individual modules imported from other codes.
It is recommended to sort the libraries by importance or in alphabetical order.

![image](https://user-images.githubusercontent.com/58440701/166168807-ef9b4002-6b32-483a-9621-2918f4db7637.png)

#### Structure of a class
The classes generated in Typescript must have the following structure:
* Class definition (name with capitalized initials all together).
* Comment block briefly describing the class and its functionalities.
* Class attributes.
* Setters and getters (if required).
* Class constructor.
* Methods of the class.

![image](https://user-images.githubusercontent.com/58440701/166168970-db4a99e0-4ac1-456e-8e7d-b34ce3c3b241.png)

![image](https://user-images.githubusercontent.com/58440701/166168977-99614254-ae7d-4f5e-b969-eaf699cc6137.png)

#### Code structure
All generated codes must follow this structure:
* Headers. 
* Import of libraries.
* Declaration of global variables.
* Classes with the given structure.
* Methods sorted by importance, sequence or alphabetically.
* Export of created methods, functions or classes.

![image](https://user-images.githubusercontent.com/58440701/166169054-4d69e059-ae09-494a-8350-c1e0acf18fb1.png)

#### Comments
The code should have brief and concise comments:
* After each method declaration putting its description, parameters and return values (see example in the classes section).
* After each class explaining its main functionality (see example in the classes section).
* In lines of code that require a brief explanation of what is happening (see example in the code structure section).

***

### Other conventions
#### Use of global variables
It is recommended not to use global variables unless it is absolutely necessary.

#### Indentation
The code must have a correct indentation for the classes and functions it contains.

#### Error handling
Error handling should be foreseen, either through the use of try-catch or through returns of 0 or 1 in the functions in case of errors to facilitate debugging.

#### Code segmentation
As shown in the previous examples, the code must be segmented, that is, it must be separated with a line break at the end of each specified section, between functions, between classes and between very long pieces of code to improve its readability. 

#### Use of variables
Avoid using the same variable to store different versions of the same variable, this makes the code more difficult to understand and to review.

#### Function length
It is recommended to keep the functions short with atomic functions to facilitate the understanding of the code.  It is also recommended to make functions private unless it is necessary to make them public.