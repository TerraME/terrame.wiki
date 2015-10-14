# TerraME C++ Style Guide
TerraME C++ code uses [Google C++ Style Guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html) with some clearance, not all rules are mandatory and some are cutomized. The TerraME is build in OO paradigm, so another style that help is [Code Conventions for the Java Programming Language](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-139411.html#16711), although other programming language the rules are almost the same.

## Why should use Style and Conventions
According with our references:
* As every C++ programmer knows, the language has many powerful features, but this power brings with it complexity, which in turn can make code more bug-prone and harder to read and maintain.
* One way in which we keep the code base manageable is by enforcing consistency. It is very important that any programmer be able to look at another's code and quickly understand it.
* 80% of the lifetime cost of a piece of software goes to maintenance.
* Hardly any software is maintained for its whole life by the original author.
* Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.

## Lets go to The Rules
Only customized and mandatory rules will be described here. The others, feel free to use them.
## Google C++ Style Guide
### Header Files
#### Self-contained Headers
Mandatory, Equal.
#### The #define Guard 
Mandatory, Customized.

The format of the symbol name should be CLASSNAME_H, composite name CLASS_NAME_H.

#### Inline Functions
Mandatory, Equal.

#### Function Parameter Ordering
Mandatory, Equal.

#### Names and Order of Includes
Mandatory, Equal.

### Scoping
#### Namespace
Mandatory, Equal.

#### Nested Classes
Mandatory, Equal.

#### Nonmember, Static Member, and Global Functions
Mandatory, Equal.

#### Local Variable
Mandatory, Equal.

