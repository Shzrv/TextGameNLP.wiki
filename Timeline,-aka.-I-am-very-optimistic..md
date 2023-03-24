
I have become extremely interested in natural language processing. There is no better way to learn than to do. This project, along with my "Beginner Problems and Solutions" repo is to document my progress. :)

Here is my very optimistic plan for this particular project:

TIMELINE - Begin 3.22


Week 1:
* Python virtual environments
* File I/O to read files containing world descriptions and potentially save the game.
* Familiarize yourself with Python and the NLTK library
* Complete introductory tutorials on tokenization, part-of-speech tagging, and syntactic parsing
* Look at regular expressions
* Implement a simple script that uses NLTK to tokenize and tag a given text input
* Set up the project directory and initialize a version control system
* 	Push repo to GitHub.

Week 2:
* Begin designing the text adventure game, including the game world, characters, and narrative
* Define the commands that the game will recognize (such as "go north," "examine object," etc.)
* > Don't forget HELP command
* > Exceptions - command not recognized, what if several matching objects?
* Start building the game world using object-oriented programming principles
* Write the game and player classes, including their methods and attributes
* Implement the input/output functionality for the game in the console interface

Week 3:
* Implement the NLTK processing techniques for identifying commands entered by the player
* > Restrict user input to simplify the problem. Accept only imperative sentences like here: https://dev.to/integerman/building-text-based-games-with-compromise-nlp-jnm
* > Also look at how this person did string replacement
* > GOOGLE Perspective API used to analyze if something is an insult
* Build a prototype that only recognizes and responds to a single command, such as "go north"
* Implement user input as a function. Possibly a method in class Game
* Test the prototype to ensure it's functioning as expected
* Add more commands to the game, using the NLTK processing techniques to identify them

Week 4:
* Develop responses for each command and implement them in the game
* Test the expanded game to ensure everything is working as expected


Week 5:
* Implement the "map" and "help" commands
* Add more sub-commands to the "talk to" command

Week 6:
* Test that the game logic and natural language processing are working correctly
* > Let wife play game
* Refine the game and its features based on feedback from testing
* Celebrate
