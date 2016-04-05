import sys

guess = sys.argv[1]

answer = 1226

intGuess = int(guess)

if(intGuess == answer):

print("You won!")
if(intGuess != answer):

print("LOSER!!!!!")