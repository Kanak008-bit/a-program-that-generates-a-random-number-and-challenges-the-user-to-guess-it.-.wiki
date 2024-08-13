Welcome to the a-program-that-generates-a-random-number-and-challenges-the-user-to-guess-it.- wiki!
def number_guessing_game():
    # Generate a random number between 40 and 50
    number_to_guess = random.randint(40, 50)
    attempts = 0
    guess = None
    
    print("Welcome to the Number Guessing Game!")
    print("I have picked a number between 40 and 50.")
    
    # Loop until the user guesses the correct number
    while guess != number_to_guess:
        try:
            # Prompt the user to enter their guess
            guess = int(input("Enter your guess: "))
            attempts += 1
            
            # Compare the guess to the number to guess
            if guess < number_to_guess:
                print("Too low! Try again.")
            elif guess > number_to_guess:
                print("Too high! Try again.")
            else:
                print(f"Congratulations! You guessed the number {number_to_guess} correctly.")
                print(f"It took you {attempts} attempts.")
                
        except ValueError:
            # Handle the case where the user does not enter a valid integer
            print("Please enter a valid integer.")

# Run the game
number_guessing_game()
