import random

print("================================")
print("     ROCK PAPER SCISSORS GAME")
print("================================")

choices = ["rock", "paper", "scissors"]

user_score = 0
computer_score = 0

while True:

    user = input("\nEnter rock, paper, scissors or quit: ").lower()

    if user == "quit":
        break

    if user not in choices:
        print("Invalid choice! Try again.")
        continue

    computer = random.choice(choices)

    print("Your choice:", user)
    print("Computer choice:", computer)

    if user == computer:
        print("It's a Tie!")

    elif (user == "rock" and computer == "scissors") or \
         (user == "paper" and computer == "rock") or \
         (user == "scissors" and computer == "paper"):

        print("You Win!")
        user_score += 1

    else:
        print("Computer Wins!")
        computer_score += 1

    print("\nYour Score:", user_score)
    print("Computer Score:", computer_score)

print("\n========== FINAL SCORE ==========")
print("Your Score:", user_score)
print("Computer Score:", computer_score)
print("Thanks for Playing!")
