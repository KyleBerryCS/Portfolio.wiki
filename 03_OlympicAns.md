This program prompts the user for sentences that are then converted into trees that are then converted into SQL queries via semantic processing. We also created our own grammar in order to process user input with the nltk library. I wrote all of the uploaded code, although the overall project was done along with Faisal Hasan Najar.

The program itself is small and fairly simple - most of the project's difficulty was in creating the grammar and learning how to best utilize the nltk library.  

The resulting program:
* Loops until until a sentence consisting solely of 'q' is inputted.
* Any valid questions (Such as "Who won gold in the 7500m biathlon?" or "Did a Chinese woman arrive first in super-combined?") are answered by querying an SQL database containing information on the 2014 Olympics.
* If given an invalid question the program returns 'No such contest and/or place'.