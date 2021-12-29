# Memory

Shapes is [stack-based](https://esolangs.org/wiki/Stack). Some shapes could pop and push from and to the Global Stack.

The Global Stack is the stack that is used by most shapes. The term "Global Stack" is used to avoid confusion with Local Stacks (colloquially known as mini stacks). Local Stacks are extra stacks you could use with the STACK shape. 

All shapes have values but only some shapes could have values other than `None`.

# Data

There are only two data types in Shapes. Strings and numbers. Chars are strings with only one character. Booleans are represented with numbers either 0 or 1.

# Reference

Here are all the shapes and what they do. First is the first thing that is popped from the stack. I don't think I need to tell you what second means.

| NSN           | Name         | What                                                                                                                                                       |
|---------------|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 yes : 3 yes | START        | Instruction pointer starts here.                                                                                                                           |
| 7 np : no     | IN           | Pushes input that is collected with `<<<` and converts it to a number if possible.                                                                         |
| 6 yes : no    | OUT          | Pops and prints first.                                                                                                                                     |
| 6 yes : 1     | OUT_NO_LF    | Pops and prints first without a new line.                                                                                                                  |
| 7 no : 1 idk  | READ         | Pops and reads file at first. See [**Read**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#read).                                              |
| 5 no : no     | CONTAINER    | Temporarily stores data. See [**Container**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#container).                                         |
| 5 no : yes    | STACK        | For when you need more stacks. See [**Stack**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#stack).                                           |
| 4 yes : no    | JUNCTION     | Does nothing. Good for crossing paths.                                                                                                                     |
| 5 yes : idk   | NUMBER       | Pushes the amount of holes it has.                                                                                                                         |
| 6 no : no     | POP          | Pops first and does nothing with it. Basically deletes it.                                                                                                 |
| 3 yes : 3     | DUPE         | Pushes first without popping it thereby **dup**licating it.                                                                                                |
| 4 yes : 5 yes | NUMBER_CHECK | Pops first and pushes whether first is a number or not.                                                                                                    |
| 4 no : no     | TO_STRING    | Pops first and pushes first that has been converted into a string.                                                                                         |
| 4 no : 2      | TO_CHAR      | Pops first and pushes first that has been converted to char(s). See [**To Char**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#to-char).      |
| 4 no : 3      | CHR_TO_NUM   | Pops first and pushes the Unicode code point of first if first is a char.                                                                                  |
| 4 no : 1      | TO_NUMBER    | Pops first and pushes first that has been tried to convert into a number.                                                                                  |
| 6 no : yes    | OPER         | Does a different operation depending on how many holes it has. See [**Operations**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#operations). |
| 8 no : 1 idk  | OR           | Pops first and second. Pushes `first or second`.                                                                                                           |
| 8 no : 4 idk  | AND          | Pops first and second. Pushes `first and second`.                                                                                                          |
| 8 no : 3 idk  | NOT          | Pops first and pushes `not first`.                                                                                                                         |
| 8 no : 2      | EQUALS       | Pops first and second. Pushes `first == second`.                                                                                                           |
| 8 no : 3      | LARGER       | Pops first and second. Pushes `first > second`.                                                                                                            |
| 8 no : 4      | SMALLER      | Pops first and second. Pushes `first < second`.                                                                                                            |
| 2 no : no     | LENGTH       | Pushes the length of stack.                                                                                                                                |
| 3 yes : no    | CONTROL      | For controlling the flow. See [**Control**](https://github.com/photon-niko/shapes/wiki/What-shapes-do#control).                                            |
| 1 yes : 4 yes | END          | Ends program.                                                                                                                                              |

## Read

Reads file at first as text file. Pushes 0 if file is not found. Pushes 1 if it's not possible to read file as text file.

## Container

If value of container is None, pop first and set value to first. If value of container is not None, push value and set container value to None.

## Stack

This shape has a stack. The value of this shape is the top of its stack. 

If size of stack is more than one, pop first, pop second, and:

| If first is   | Then                                                                             |
|---------------|----------------------------------------------------------------------------------|
| 0             | Push second to global stack. Pop top of local stack and push it to global stack. |
| 1             | Push second to local stack.                                                      |
| 2             | Push second to global stack. Push size of local stack to global stack.           |
| anything else | Push second and push first to global stack.                                      |

## To Char

If first is a number, push the string representing a character whose Unicode code point is first that has been converted into an integer.

If first is a string, push each character of the string from the last character to the first character.

## Operations

The OPER shape does different things depending on how much holes it has.

| Number of holes | Do                                                             |
|-----------------|----------------------------------------------------------------|
| 1               | Push first+second.                                             |
| 2               | Push first-second.                                             |
| 3               | Push first*second.                                             |
| 4               | Push first/second.                                             |
| 5               | Push first%second.                                             |
| 6               | Convert first and second to strings and push first+second.     |
| >6              | Push first and push second, thereby swapping first and second. |

Operation shapes like OPER, the comparison shapes, and the logic shapes might push back first and second to the global stack if it's not possible to do the operation on them. 

For example, let's say the stack is ["1", 1] and the instruction pointer goes to an OPER shape that subtracts. Nothing happens here because it isn't possible to subtract "1" from 1.

## Control

Instead of moving the instruction pointer like usual, pop first and move the instruction pointer to the nearest shape with value of first. If there is none, move the instruction pointer to the nearest shape with no value

## Start

A convex circular shape with one three sided hole.

The program starts from here

There can be only one of this in a program. And it can only be connected to one thing.

## End 

1 yes : 4 yes

Ends the program.

## Junction

4 yes : no

Does nothing

## Number

5 yes : idk

value of this shape is the number of holes it has

pushes the number of holes the shape has to the global stack

## Basic stack discombabulating maybe idk

### Pop

6 no : no

pops top of stack and throws it away or eats it or something

### Dupe

3 yes : 3

copies top of stack and pushes it on to stack

### Length

2 no : no 

pushes length of gloabl stack on gloabl satac. *wow meta*

## Container

value of container is, well, value of container. value as in value that gets used by the control shape.

5 no : no

If container is empty, pop top of stack and put it in container. If contianer has something, push that on to stack and container is empty *sad contaainer noises*

## Control

3 yes : no

Instead of moving to other shape like normal, pop top of stak, and go to nearest shape with popped value. if there is none, just go to nearest shape with no value.

## Input Outptu

### Input

7 no : no

gets input with `<<<` and tries to convert it to int or float, if it isnt possible just dont convert it. and put it on stacc

7 no : 1 idk



### Output

6 yes : no

pops top of stack and prints it out. if stacc empty, just print line

6 yes : 1

same with 6 yes : no but doesn't print new line

## Data conversion

### Check

4 yes : 5 yes

pops top of stack and pushes whether it's a number or not

### To string

4 no : no

Convert to string

### To num

4 no : 1

Try to convert to number

### To char

4 no : 2

pops value, if is string, pushes each char of string. if numm, push `chr(int(value))`

### Char to num

4 no : 3

if popped value is one length string push `ord(value)`, else puch back value

## Basically arithmatic

6 no : yes

pop a, pop b. pushes value depending by the number of holes it has, push:

| number of holes | operation |
|-----------------|-----------|
| 1               | a+b       |
| 2               | a-b       |
| 3               | a*b       |
| 4               | a/b       |
| 5               | a%b       |
| 6               | concat    |
| >6              | swap      |

sometimes the operation fails because of the non-mathcing data-types so it returns a and b to global stack

concat converts a and b to string and adds them as if `6 no : 1`

swap swaps a and b

## logical opeerations maybe i thikn


kinda like [arithmatic](https://github.com/PhotonNikko/shapes/wiki#basically-arithmatic), might push back popped values if data types dont match.

### gates

8 no : idk idk

pop 2 values

| number of side | python equivalent |
|----------------|-------------------|
| 1              | or                |
| 3              | not               |
| 4              | and               |

### compaerereererer

8 no : yes

| number of holes | operation |
|-----------------|-----------|
| 2               | <         |
| 3               | ==        |
| 4               | >         |

## mini stack

5 no : yes

pop value from global stack. 

if popped value is 0, pop value from mini stack and push it to global stack
if popped value is 1, pop value from global stack again and push it to mini stack.
if popped value is 2, push length of mini stack to global stack
else, just do nothing 
