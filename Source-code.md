# TerraME Style Guide

## Why should use Style and Conventions
According with our references:

* One way in which we keep the code base manageable is by enforcing consistency. It is very important that any programmer be able to look at another's code and quickly understand it.
* 80% of the lifetime cost of a piece of software goes to maintenance.
* Hardly any software is maintained for its whole life by the original author.
* Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
* As every C++ programmer knows, the language has many powerful features, but this power brings with it complexity, which in turn can make code more bug-prone and harder to read and maintain.

##Lua

## C++
TerraME C++ code uses [Google C++ Style Guide](https://google-styleguide.googlecode.com/svn/trunk/cppguide.html) with some clearance. Not all rules are mandatory and some are cutomized. The TerraME is build in OO paradigm, so another style that help is [Code Conventions for the Java Programming Language](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-139411.html), although other programming language the rules are almost the same.  

### Let's go to The Rules
Only customized and not mandatory rules will be described here. The rest is mandatory. Remember all code must be written in English, don't forget this.

### Java Code Coventions
Why we start with Java?

Although Google Style is our main reference, the Naming rules aren't cool, we prefer Java, just remember that Java has its peculiarities, so you will not to need them. 

Java has others cool things that you can use in C++, read up all stuff and free your mind!

### Google C++ Style Guide

| Section     | Rule    |
| --------|---------|
| **Header Files**| **The #define Guard** (_The format of the symbol name should be CLASSNAME_H, composite name CLASS_NAME_H._)|
|**Classes** | **Explicit Constructors** (_Not mandatory_) **Interfaces** (_Use Interf suffix instead Interface. Note that the suffix not is mandatory_)|
|**Google-Specific Magic**| **Ownership and Smart Pointers** (_Not mandatory_)
|**Other C++ Features**| **Exceptions** (_Not mandatory_) **Preincrement and Predecremen** (_Not mandatory_) **Use of constexpr** (_Not mandatory_)|
|**Naming** |_Use [Java Code Conventions](http://www.oracle.com/technetwork/java/javase/documentation/codeconventions-139411.html) instead_|
|**Comments** | _Use the comments rules but together the syntax rules of the tool of documentation generator [to be defined]_|
|**Formatting** |_Feel free to use Google or Java, both are cool._ **Line Length** (_Use 80 columns but with tolerance 90 at worst 100_) **Spaces vs. Tabs** (_Use tabs for indentation. Beware with fonts non-monospaced in IDE_) **Function Calls** (_Adjust with tabs and space not use only space_) **Conditionals** (_You must use also brace "{" in line below if_). **Loops and Switch Statements** (_Same as before also to for, while, switch, etc._) **Class Format** (_Do not use space before the keywords. You can use the same rule of brace "{" here too_) **Constructor Initializer Lists** (_Use tab and space not only spaces._) **Namespace Formatting** (_You can use the same rule of brace "{" here too_)|