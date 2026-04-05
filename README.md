# assignment-03-bitsom_ba_2511507_part-1
# Student Grade tracker

## It is basically a command line program that starts with all this raw student data that is kind of messy and turns it into useful stuff like clean profiles for each kid, reports on grades, summaries for the whole class, and even some analysis on strings. I think it covers the basics of Python pretty well, like control flow and simple loops.

## The first part deals with parsing the data and cleaning up profiles. The names come in all weird, like mixed case or whatever, and roll numbers are just strings, plus marks are stuck together in one long comma thing. So I had to strip extra spaces, make names title case, change types to numbers where needed, and check that names are only letters, no numbers or junk. Then it prints out a nice card for each student. That part felt straightforward once I got the validation going.

## For the marks analysis, it focuses on one student at a time across five subjects. I used loops and if statements to give grades like A plus or B or fail, calculate total and average, find the high and low subjects. There is also a while loop that acts like entering marks, and it handles if you put in bad input without the program crashing, using try except. It seems like that simulates real entry pretty okay.

## Then there is the class summary. It goes through all five students, figures averages, says pass or fail, and makes a report that lines up nicely with formatting. After that, it tells who passed, who did not, the top scorer, and the class average overall. I might have made the alignment a bit off in spots, but it works.

## I also added this utility for strings, like taking a messy essay and cleaning it up step by step. Strip whitespace first, title case it, count how many times words show up, replace some words, split into sentences, and number them with punctuation added. That was fun, using split and replace and count.

## Some concepts I used include strip, title, split, replace, count, endswith. Type stuff like int and str. Lists with comprehensions sometimes, but mostly plain for loops. Zip to pair lists together. While loops with break and continue. F strings for formatting, like left or right align. Input validation with try except. And counters I did manually, no enumerate.

## To run it, just have Python set up, then in terminal type python student_grade_tracker.py. Or in VS Code, open the file, right click, run in terminal. Easy.

## Everything is in one file since the assignment said keep it simple for submission. Comments explain the logic in each section. No outside libraries, just pure Python. I think that covers it, though the string part gets a bit messy toward the end.
