# Smartbox-style-guide

### Markdown syntax [Guide](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)

Markdown is a way to style text on the web. You control the display of the document formatting words as
bold or italic, adding images, and creating lists are just a few of the things we can do with Markdown.


### IDE

The main tools we use are:
* [Visual Studio Code (VS Code)](https://code.visualstudio.com/download)
* Angular CLI

Required VS Code extensions:
Angular Language Service
TSLint (from Microsoft)

Recommended VS Code extensions (optional):
vscode-icons
DotENV


2. Tab size
The number of spaces a tab is equal to:
recommended - 2 
tolerant - 4

Follow the existing tab size style in a file an author was chosen, do not use both (2 and 4 sizes) styles in one file.


3. In most cases follow Angular Style Guide https://angular.io/guide/styleguide


4. Follow tslint rules applied to a project


5. Make the code cleaner than it was before you

try to understand dependent parts of the code before making changes
don’t make a mess, make changes carefully
try to predict the system behavior after changes
cleanup dead code if you found it 





6. Class style rules

6.1 Follow the member sequence rule https://angular.io/guide/styleguide#style-05-14:


See an example:


public static field
private static field

public field
protected field
private field

constructor


public method
protected method
private method

6.2 Place class members in alphabetical order, place angular lifecycle hooks before public methods.

6.3 Write public, protected, private modificators before class members. 
Omitting public modificator is not recommended but tolerant.


7. Type annotation

7.1 Try not to use “any” type or omitting annotation, add types diligently to each code entity during the implementation. If a function does not return a value annotate it with “void” type.

7.2 Try to use “as” keyword instead of <> to make code more readable.
Avoid: <SomeType>object
Do: object as SomeType

7.3 Make sure, you familiar with these TS entities and practices
Interface
Type alias
Enum
Tuple
Generics
Type guard
Functions and overloading https://www.typescriptlang.org/docs/handbook/functions.html
7.4 For object annotation use interface instead of type alias. Consider using class or abstract class as type annotation instead of an interface, if it has the implementation or class is required by Angular dependency injection. In other cases use interface.

7.5 A specific (narrow) interface is often better than a wide interface (Interface Segregation principle)


8. Good practices for writing functions

8.1 Design a function with a name that reflects its purpose

8.2 Keep Single responsibility principle

8.3 Avoid multi level “if else” logic. Use “return” practice, “switch case” or split function into smaller sub functions.
### 