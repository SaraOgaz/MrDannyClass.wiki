Welcome to the MrDannyClass wiki!

# Assignment two:
Write a C program that reads in a text file (such as a book from project Gutenberg),
and generates and outputs a histogram for each word found in the text. The histogram should be
sorted by occurence frequency, in other words, the most commonly found word should 
be output first. Something like
* the: 4398 
* a: 3920
* and: 3401

etc, for every word found in the file. Case shouldn't matter, so "The" and "the" should both
count as "the".

By "histogram" I just mean a count for every unique word.

The name of the file to open will be passed in as the first argument to the program.
So you run the program like this: 

./histogram hamlet.txt

**HINTS:** Look up strtok(), tolower(), strcmp()
