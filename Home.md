Welcome to the QuartLang(ISHLENG) wiki!
***


THE COMMAND LINE INTERFACE consists of a few commands:

run : asks for a source file to lex, parse and execute.

exit : exits the program.

cls : clears the screen.


***

***



THE LANGUAGE consists of a few very important keywords*

A LOT of not important non-keywords**

AND ANYTHING else, which is to mean, your own user-created tags and data.

THE LANGUAGE DOES NOT employ any non-alphabetical symbols for absolutely anything, so they can be used in any fashion and order within variable, function or binding tags.

***
THE KEYWORDS

are in english and are self-axplanatory, they can be written in any case, upper or lower, and they can have this case vary across the letters of their name.


Key: an operand is a literal, tag(for a variable, function or binding), IT/it or RESULT/result. A binding is a litera binded to a tag using BIND/bind; they can not be changed once binded, however they can be rebinded; they behave differently from variables in this and many other aspects.

RESULT/result : the result of the last operation, leaks through scopes/blocks;

IT/it : the last defined function or variable tag(with one of REFER/refer or DECLARE/declare);

DECLARE/declare : takes either FUNCTION/function or VARIABLE/variable and then a tag that denotes the declared function or tag.

SET/set : sets a variable to an operand.

ADD/add : adds two operands together.

SUBTRACT/subtract : subtracts the first operand by the second.

DIVIDE/divide : divides the first operand by the second.

MULTIPLY/multiply : multiplies two operands by each other.

CALL/call : calls a function with argument pairs, the first of which is an operand and the second a tag which indicates the name of the argument

LAUNCH/launch : calls a function with on a separate thread created for this purpose.

FINISH/finish : finishes a multithreaded call.

EVALUATE/evaluate: takes an operand then a numerical comparison or a boolean comparison or two numerical comparisons then all followed by a second 
operand; evaluates the truth of the predicate.

IF/if : takes an operand and starts a block; the block is only executed if the operand is true

FINALLY/finally : takes firstly one of END/end, REPEAT/repeat or GIVE/give: END/end just terminates the block without any action, REPEAT/repeat repeats the execution of the block given an operand treated as a condition and GIVE/give takes an operand that is to be given as a result to the caller of the function. Not recommended to use in functions.

FLIP/flip: flips the operand passed to it. if it is a boolean it makes it false, if it is a numerical value is makes it negative.

APPEND/append : takes first an operand, what to append;then takes second either an operand telling it where to append, or BACK/back, FRONT/front telling it to append in the back or front; then it takes a tag, telling it what variable to append to.


REFER/refer : takes an operand that makes exact where to find a value in a variable, then the variable tag where the value is located and then a tag which stores a reference to this value(meaning the value in the original value gets modified if the value in the tag gets modified).

BIND/bind : binds a literal to a tag.

OPEN/open : takes first a binded value or string literal with a file name and opens its contents and binds them to the a tag.

INCLUDE/include : copy/pastes the the binded value or literal contents into the source code, effectively compiling them together with the rest of the code, in the position where the include is put.

IMPORT/import : loads all the functions in the code inside the binded value or string literal passed to it. Making them usable.

COMMENT/comment : allows you to specify that the next tag or string literal is not meant to be used for anything other than to make reading the code easier. However, random literals and tags, and even some keywords, dont get used in the source code if they are out of order and are not part of an operand anyways.This keyword is used to make it explicit and allow clarity.

 










***
THE NON-KEYWORDS

are all other english(upper or lower case, or any combination used to write them) words that are not keywords*.


***

all the rest is, well, the things that are neither keywords nor not keywords, including data literals(numbers, strings, booleans[true,false]) and tags for anything like functions, variables and bindings.
