# Style

# Document Style

We use the standard phpDoc tags ([Cheat Sheet](http://2tbsp.com/system/files/phpdoc_cheatsheet.pdf)), using these small extra conventions.

## FQDN (Fully Qualified Domain Name)
When a property holds an instance of a class, we use the FQDN of the class in the documentation.

## Punctuation
* Method and class descriptions should be punctuated
* Property and parameter description should not be punctuated

## Classes
Each class should have the following documentation block.

    /**
     * [Class Description]
     *
     * @author Pieter Maene <pieter.maene@litus.cc>
     * @author Kristof Mariën <kristof.marien@litus.cc>
     */

# Coding Style

## Classes
* Names are CamelCased, starting with an uppercase letter
* The opening and closing curly braces are on their own line
* The docblock of the first property starts on the line immediately after the opening curly brace

## Methods
* Names are camelCased, starting with a lowercase letter
* The opening and closing curly braces are on their own line

## Properties
* Names are camelCased, starting with a lowercase letter
* Private and protected variables should be prepended with a _
* In the property definition, the standard value should be specified:
** null for objects
** '' or a default value for strings
** 0 or a default value for integers

## Conditional and Loop Statements
* There is a space after the keyword
* The opening curly brace is on the same line as the keyword
** The 'else' keyword is on the same line as the closing curly brace of the previous conditional statement

_Example_

    if ([condition]) {
        [condition body]
    } else {
        [condition body]
    }

## Tabs as Spaces
To make sure the indentation is the same on every operating system, make sure tabs are set as spaces. Each tab should correspond to 4 spaces!
