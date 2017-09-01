
We will begin with the basics of pair programming: 
Provide speadsheet where students will pair with one another. If you are experienced pair with someone who is not. This list will be rotational based on the assignemts presented. We will take 30 minute alternating intervals.[May need to review this based on the total number of in class assignments. ] 

By now we have seen several functions. To provide a brief go through from the previous class. This is how we define the function that we need. We can also define our own functions telling them what specifically we need them to do. This is abstraction where we group together lines of code to form a single instruction for the computer. 

Sections and Form

A section is a musical unit, consisting of several measures, that expresses an idea or feeling. Songs that contain multiple sections allow for variety and structure, often referred to as the composition’s form. Intros, Verses, Choruses, and Outros are examples of sections that contribute to form. For now we will focus on the most common type of form which is the A-B-A Form. The B section adds variety before returning to the A. So the first exercise part of this class is to create a sample.

#Exercise 1: For the driver in this case.

Write a 13 measure ABA form composition with totally different set of beats other than those by Richard Devine percussion clips. Once you are done update the spreadsheet with the url of the composition

Custom functions allow you to write your own functions, avoiding repetitive code. These functions can be named anything you like and executed anywhere in a script. Good practice is to have the first letter smallcase and the first letter of the second word to be capitalized. Remember to write comments for what each functions does. So let us take my example and look at the repetition [do this in class showing how to define functions and parse parameters]

#Exercise 2: For the other pair
Take the code from your pair and remove the repetition and make it into an an abstraction by using a function. Update the spreadsheet with the updated function code.

Using our own sounds: Take them through on how to upload a drum for instance and use it in your your functin that is holding the A section. Explain the process and memory.

#Making custom beats

makeBeat() allows us to compose music note by note instead of at the measure level, perfect for drum beats. This approach is often called step sequencing in music production.

Strings is a sequence of characters used to represent non numerical data. Variables can be strings and what is important is having the string ecapsulated using quotation marks. these marks could be single or double.
i.e var myString = "ByeBye";
    or even
    var myString = "5";

So makeBeat is a function that is used to define rhythmic patterns, which we call beat patterns. Beat pattern strings in EarSketch use characters to refer to sixteenth note sub-beats of a measure.

    0 starts playing a clip.

    - is a rest, meaning silence.

    + extends the audio clip into the next sixteenth note sub-beat. It always follows a 0 or +.

makeBeat() takes four arguments:
    - Clip Name
    - Track Number
    - Measure Number: makeBeat() only requires a starting measure; the string length         determines the end measure.
    - Beat String


Review of make beat also allows us to compose music note by note

#Exercise 3: 
Please define a string variable. And use that string variable to make abeat using one of the sound clips in te library. Share the script and update it on the word document

Looping
Repetition is an important element of music. Computers can execute statements over and over again using a loop. A simple loop is as follows. [link](https://earsketch.gatech.edu/earsketch2/#?sharing=ib1kYlgVeWJK_QASjwT1aw)

The components of the loop:

    Loop Body: The body of a loop contains statements that will execute repeatedly. It is surrounded by curly braces { }.

    Initialization: This creates a variable to be used as a loop counter before the first loop runs.

    Iteration statement: A statement that updates the loop counter. It counts up on each iteration.

    Loop Condition: This checks whether the loop should run again. If the statement is true, the loop body executes again. If the counter gets too high, the statement will be false, and we exit the loop. The computer then continues executing code after the loop

Say we want to use the beat we just created. how do we use it for more than one measure. Remember we are using a variable string to define how it fits within one measure. A loop is helpful here. How do we get it so span from 1 measure to the 7th measure?

#Exercise 4: 
Create a beat using two tracks of sound clips available and use a loop to creat a beat that spans from the 1st measure to the 10th measure. Update and share the url on the spreadsheet

INCREMENTING AND DECREMENTING
The following is a shorthand method for incrementing (or decrementing) a counter:

    measure++ : This adds 1 to the current value of measure. It has the exact same meaning as measure = measure + 1, but is faster to write.

    measure-- : This subtracts 1 from the current value of measure.

We can use += or -= as a shorthand to increment or decrement by a different number. For example:

    measure += 2

This adds two to the current value of measure. You can also increment by any other number.

    measure -= 2

This subtracts 2 from measure.

Loops with effects

Say we want to add a loop effect to all the tracks how would we go about it? 

[code](https://earsketch.gatech.edu/earsketch2/#?sharing=5hg-vvcCo6-UF-YC7-2t7A)

This gives us independent control of panning for each track. Staggering sounds with a for-loop is also an excellent way to vary a beat. Anyone want to take a stab at how much panAmount is on each iteration?

Other than the generic effects we could still apply the same to an envelope. this is more common with edm scripts [link](https://earsketch.gatech.edu/earsketch2/#?sharing=XMjBsQcseNwnfkxHNgZCYg)

#Exercise 5:
Add some effects to the previous script one being an envelope and the other being a generic effect. Parse these two setEffects through a loop. 

So let us go back to functions and look at functions that return values. Say we ask a function to execute some instrictions and give us back the result of the instructions in this case. a value. So let us go through some examples. [link](https://earsketch.gatech.edu/earsketch2/#?sharing=Amf4d8G_pFZTzJwTB7zdCg)


String Concatenation

Concatenation is a means to link strings together. In doing so, a new string is formed.[code](https://earsketch.gatech.edu/earsketch2/#?sharing=G9zhfCkE7ou8RS1XZAgfkg)

#Exercise 6:

From the previous example where you created you string variable for the makeBeats. Split the 16 character string into two, create a new variable and use concatenation to parse the two strings to your makebeat function


A substring is partial string, also known as a slice, that occurs inside of a larger string. This allows a beat to be sliced up, a very popular technique in electronic music and remixing.[code](https://earsketch.gatech.edu/earsketch2/#?sharing=CKv1kMLJyz2JBp2BNHJidw) and [link](https://earsketch.gatech.edu/earsketch2/#?sharing=gHnv-wZxY9xbhk2pgKHbDw)

Repetition in Music

Repetition refers to repeated sounds or sequences of music. It is a key feature that is shared by almost all kinds of music throughout the world. Humans enjoy repetition because of what psychologists call the mere exposure effect.
Custom functions and for-loops have a parallel element in music notation, the repeat sign
Contrast refers to differences in subsequent sections of music, providing an important balance with repetition. Contrast is used to enhance music, bringing new elements to the listener’s attention. Transitions play an important role in musical structure by linking contrasting sections.

Advanced Transition

we examined some popular strategies for creating musical transitions. Implementing repetition and contrast with code allows more advanced techniques to be examined. Take a look at the following advanced techniques.

    Snare Roll: A sequence of repeated snare hits, with increasing density, pitch, or amplitude. Prevalent in electronic music. Snare rolls can be easily implementing by using a clip like RD_FUTURE_DUBSTEP_FILL_1 or HOUSE_BREAK_FILL_003. However, the same effect can be manually achieved by using a for-loop or makeBeat() with a regular snare clip, giving more control over the details of the roll.

    Looping: Repeating a short segment of melody before a new section. Often used when DJing. In EarSketch, string concatenation or a series of for-loops is used to implement this technique.

    Crossfading: Decreasing the volume of one section while increasing the volume of a new section. Used to transition to a completely new song, especially when DJing. Two setEffect() envelopes can be used to do this: one decreases the volume of one track, while the other simultaneously increases the volume of a second track.

    Anacrusis: An anacrusis is a series of notes that lead into the first beat of a new section. This means that the melody of the new section effectively starts a couple beats early.

[link](https://earsketch.gatech.edu/earsketch2/#?sharing=G6fzm2YkkelwUGYX8WnCVQ)

To implement an anacrusis, we need to use a new EarSketch API function, insertMediaSection(). This function is similar to fitMedia(), but allows us to place partial segments of a sound clip. The five arguments for insertMediaSection() are listed below, in order:

Clip Name

Track Number

Measure Number: The starting measure of the clip. The next two arguments determine the clip’s total length.

Start Location: Starting location within the clip. Specifying "1" starts at the true beginning of the clip (like fitMedia()).

End Location: Ending location within the clip. The true ending of a clip depends on the overall clip length, 2 for a one measure clip, 3 for a two measure clip, and 5 for a four measure clip.

In the example below, we create an anacrusis by bringing in the main melody a measure early. However, using the first 4 beats of the clip would sound strange; we want to use the last 4 beats. RD_TRAP_ARPBLEEPLEAD_5 is a 4-measure clip, spanning measures 1 to 5 if placed at the beginning of a song. To specify the last 4 beats (or last measure) of the clip for insertMediaSection(), 4 and 5 are used for the start location and end location, respectively.[link](https://earsketch.gatech.edu/earsketch2/#?sharing=nsP1uosXNZ7kerQ9a-nZ2w)


Debugging to the console 
the println command is the most important here. 