Review of the last class:
What concepts do the students remember?

functions
looping

Reiterate the idea of return of functions. that they can return a value. Show the example that I had provided and show an example of the return

see example below [link](https://earsketch.gatech.edu/earsketch2/#?sharing=eSJ7efN_FljDbmJqUX1Pfg)

String concatenation
We might have gone through this but I will just go through it again. Say we have two strings in two diffeent variable how do we add them up to form ne word?

We are or have been adding strings for instance when we want to get console output. Lets take the example [linnk](https://earsketch.gatech.edu/earsketch2/#?sharing=G9zhfCkE7ou8RS1XZAgfkg
)

A substring is partial string, also known as a slice, that occurs inside of a larger string. 
Now lets us take the example of substring [link](https://earsketch.gatech.edu/earsketch2/#?sharing=CKv1kMLJyz2JBp2BNHJidw
)

I hope you all remember to print to the console? [source](https://earsketch.gatech.edu/earsketch2/#?sharing=RjIebLQJvqOT-tBUPEzQog)
#Exercise One:
Set up a new javasccript file that uses your two makeBeat functions with different string variables each of 8 characters. Write a function that takes these two variables concatenates them and adds them to the DAW. Then write another function that get the substring from the 4/16 measure to the 12/16 measure and prints it to the console.


The Debugging Process

Printing, commenting, and the console can all be used to debug your code. Try following these steps if you run into an error.

    1.Reproduce the error: In EarSketch, you should get the same error every time you run the same code.
    2.Read the console for clues: The console will often tell you which line of code caused the error and what type of error it is.

    3. Locate the error in your code: If the console provided a line number, take a look at that line and the previous line in your code. If you cannot find where the error is, use the "comment out" method detailed in Chapter 3. Print debugging can also be used to locate an error. Read through the problem section of your code and try to follow the logic. Insert println() calls where you are unsure of the logic, getting the value of variables and checking program state. This helps you check your understanding of the program against what is actually happening. If all else fails, go through your code line by line, just like the computer reads it.

    4.Squash the bug: Check for syntax errors, like unclosed parentheses, quotations, or brackets. Other common errors include incorrect spelling or capitalization of function or variable names, adding media to the wrong measure number, and counting to the wrong number in a loop index. Edit the offending code, and run it to verify its correctness.

    5. Ask for help: If you find you have spent too much time on a bug, then ask someone for help! A fresh pair of eyes can do wonders for spotting mistakes. You can ask your teacher or a student in your class, or you can post a question to the EarSketch Q & A site (click the link at the top of the EarSketch page).

Common Errors

The following list expands on some common errors covered previously and details some additional common errors.

    1.Misspelling: Spelling mistakes are the most prevalent error across programming languages. When using variables, make sure to use the same name you gave at assignment. Likewise, check the spelling of your functions, arguments, and sound constants.

    2.Case sensitivity: Most constructs used in programming are case sensitive, meaning you must pay attention to lowercase and uppercase letters used in variable names, functions, arguments, and sound constants.

    3.Parentheses: Forgetting an opening or closing parentheses where needed will cause a syntax error. Make sure your arguments are enclosed by parentheses on both ends when defining and calling functions.

    4.Initializing variables: A variable must be initialized before it can be used in a script. This means you should assign values to your variables at the top of your script.

    5. Initializing without var: Forgetting to initialize a variable with var in JavaScript can cause some confusing errors. Remember, the correct way to initialize a variable looks like this: var measure = 1.

    6. Script setup: Although EarSketch adds setup functions to a new script automatically, sometimes init(), setTempo(), or finish() can be deleted by accident. Make sure that these functions appear in every script.

    7.Comments: Improper commenting will cause a syntax error. Remember that JavaScript comments must start with //.

    8.Semicolons: Including semicolons after every statement is highly recommended in JavaScript. JavaScript may interpret your code differently in their absence, leading to confusing logic errors. The EarSketch Code Editor will alert you if you are missing a semicolon.

    9.Assignment and equality: The assignment operator (=), the equality operator (==), and the strict equality operator (===) perform very different tasks. They cannot be used interchangeably, so ensure you are using the correct operator. We will learn more about the equality operators in Chapter 17.

    10.Quotations: Forgetting an opening or closing quatation mark can also cause a syntax error. Make sure you enclose strings by quotation marks on both ends.

    11.Curly braces: Code bodies beneath function definitions, for-loops and conditional statements must be enclosed by curly braces. This can be tricky to catch, so make of habit of using curly braces when programming in JavaScript.

    12.Function definitions vs. calls: A custom function must be defined before it is called. Check that your function definitions precede any function calls.

    13.Parameter vs. argument: Parameters are used in function definitions. Arguments are the information that is passed to the function, taking the place of the parameters. In other words, the argument is the actual value that is passed into the function.

    14.Indices: Providing incorrect indices can lead to confusing logic errors. Likewise, providing indices that are out of range can lead to index errors and value errors. Remember that all string indices (and later, data structure indices) start at 0.

    15.Arguments: Mistakes with function arguments can lead to all kinds of errors. You must provide the correct number and type of arguments to a function call. Make sure the arguments you pass are spelled correctly as well.

    16.Punctuation: Extra or lacking punctuation can lead to syntax errors. Check the console and Code Editor for help.

 Evaluating correctness:
A series of questions we could look at to evaluate if our code is doing what it should

Consciseness:
    Can parts of my code be written more efficiently?

    Did I copy/paste function calls several times in a row? (If so, simplify with a loop!)

    Am I reusing any blocks of code? (If so, put them in a function!)

    Are there sound constants or mathematical expressions that I use repeatedly throughout my code? (If so, assign them to variables!)

Clarity:
Clarity relates to how well code communicates its function and the programmer’s intent.

    How long did it take me to fully understand this code?
    Would someone else be able to understand what my code does?
    Are the names of my variables and functions descriptive?
    Have I used comments to explain each block of code and any potentially confusing lines of code?
    Have I used computational structures like custom functions and loops to help organize my code?
    Does the structure of my script mirror the structure of my song?
Script Headers

Helpful to explain hwat a specific file does or executes. 


The compositions we have made are mainly static. How do we make them dynamic and interactive? Our experience with media mainly involves us making certain decisions on what that medium should do. When we refresh a page, or when we load our facebook profile, there is a change that happens. i.e it is dynamic.

So for this we will do a recap of what we did in class
Console Input(Does anyone have any questions regarding handling inputs? )[link](https://earsketch.gatech.edu/earsketch2/#?sharing=XcaT-rudYAKbyDBLvSfaoA
)

Anyone need a recap on booleans? And the table?


== is identical to
!=is not identical to
> greater than
>=greater than or equal
< less than
<=  less than or equal

Boolean logic allows a program to make a decision based on a condition.

&&: only true when both inputs are true

||: true when at least one input is true

!: returns the opposite boolean value

if [condition]{
    [statement to execute if condition evaluates to true]
}

#Exercise Two
Say you have been given the task of writing a program that tells if you have passed an exam or failed. Write a simple program that takes a user input between(0-100) of someone's score and plays them some music if they have passed and playes them another sad music if they failed. For this class pass is greater than 50. You are encouraged to make beats with any of the clap sounds.

introduce else if.
#Exercise Three
Now say we want rather than give a simple pass of fail. Give a grade and based on the grade play different clap sound.

80 - A
60 - B
40 - C
20 - D

#Data Structures.
This chapter focuses on arrays, also called lists in some programming languages. Arrays are a structure for efficiently storing data in EarSketch, especially audio clips.  
An array is a collection of values combined into a single entity. These items, referred to as array elements, can be any data type. Manually created arrays are made using brackets ([]). Elements in an array are assigned indexes for easily being accessed and always start at 0. Hence there are operations such ar array.length to return the lenght of an array. 

[link](https://earsketch.gatech.edu/earsketch2/#?sharing=2JesEZV9yHoDhiD_bzpf0A)

So say i have an array of fruits how do i i access each element of in my basket of fruits? [link](https://earsketch.gatech.edu/earsketch2/#?sharing=yMDd2SM3pU0Ha4B2QjbvUw)


Exercise 4
Take the example of 10 results of 10 students in a class. Provide grades for all those ten students

#Exercise 4.1
Create a new earsketch file with an array variable of audio clips. the add them to the DAW



Another example in practice when say adding an array containing audio clips link(https://earsketch.gatech.edu/earsketch2/#?sharing=qaea230dgVWvefghEiLO4A)

So let us no make use of more advanced makebeat().

So the makebeat parameter as i told you lasttime stakes a string. So not only does it take a string but it also takes a clip. What if you want to use several clips? 

[link](https://earsketch.gatech.edu/earsketch2/#?sharing=wbs2sKsuq35EpgPua-WsIg)

Now let us look at array operations. Let us start with our example of our array of apples. there are two main operations sliceing and concatenation. similar to what we did with strings. Show example where we have an array then loop through an array slice the last element and bring it forward. 

another musical example. Who can tell me what is happening here? (link)[https://earsketch.gatech.edu/earsketch2/#?sharing=5cdGgTwAD78nnvwSOL5szA
]

The modulo operator is used to obtain the remainder after dividing one number by another, rather than the quotient.

Randomness
Introducing randomness in music creates a sense of novelty, leading to a more improvisational feel. In this chapter, we turn some control over to the computer, allowing it to introduce elements of randomness into our music.
A random number is a generated value that is impossible to predict. A random number can be generated in JavaScript with the random() method. Its syntax is Math.random(), as it is part of a collection of utilities called Math.

Math.random produces a floating point number between 0 and 1. If we want something greater than one then we introduce a multupluer. i.e var = Math.random() * 6;
if we need the number in integer form we basically use another inbuild javascript function math.floor(). so this coule be Math.floor(Math.random() * multiplier)

So for an example here ..

[link](https://earsketch.gatech.edu/earsketch2/#?sharing=dqJUOn3lghovDh7sGRXkww)

How we use it in earsketch [link](https://earsketch.gatech.edu/earsketch2/#?sharing=J0qMQnTEdhi9eFf0cfJlsQ)

#Exercise Five
Make a random beat using makeBeat that uses a list/array of audio clips. and is the length of on full measure.  

Peer feedback tips

Here are some tips for offering constructive feedback to a peer:

Be specific - Refer to specific blocks and lines of code and to specific measures and tracks of music that could be improved.

Be descriptive - Describe your reasoning and the process you would take to improve a script.

Be sensitive to your peer’s musical vision/goals - Your own musical tastes should not factor in to an evaluation of your peer’s music.

Be positive - Do not focus entirely on what needs improvement; point out code blocks and musical passages that are well done too.

Don’t compare - Treat your peer’s code as their own, not as a competition with your own or other peers' code.
