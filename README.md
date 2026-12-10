# roll_the_dice.py

The program randomly generates a number between 1 and 6, representing a dice roll. The user enters their guess, and Python checks whether the guess matches the computer's roll.

Python concepts demonstrated:
- import random – importing Python's random module.
- random.randint(1, 6) – generating a random integer.
- input() – collecting user input.
- int() – converting input into an integer.
- if and else – conditional logic.
- == – comparing two values.
- str() – converting an integer into a string for concatenation.

Below is a breakdown of the code and what i learned whilst creating this mini project:

1.Import the random module
import random
- import tells python that we want to use additional functionality
- Random is a built in python module

2.Generate a random number
roll = random.randint(1, 6)
- roll is a variable that stores a value
- random.randint() generates a random whole number

3.Asking the user to guess
guess = int(input("guess the dice roll:\n"))

- input: displays the message and allows the user to enter something
- guess the dice roll: is the messaged shown to the user
- \n: creates a new line after the message
- int(): converts the user's input into a whole number
- guess: stores the number entered by the user

4.Compare the guess with the dice roll
if guess == roll:
- if: tells python to check whether a condition is true
- guess: is the number entered by the user
- ==: checks whether two values are equal
- roll: is the random number generated earlier

If the guess matches the dice roll, the condition is true and Python executes the code underneath it.

5.Showing the correct guess message 
    print("you guessed correctly!")
- print() shows the information in the terminal
- This message is displayed when the user's guess matches the random number.
- The indentation tells Python that this statement belongs to the if condition.

What happens if the guess is wrong?
else:
    print("wrong! the computer rolled a " + str(roll))
- else: tells python what to do if the IF condition is false.
- print() displays the message to the user
- str(roll) converts the random number into a string (text)
- + : jois the text and the converted numuber together.

