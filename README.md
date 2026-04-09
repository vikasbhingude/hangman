import random
 
def hangman():
   words = ["python", "developer", "hangman", "programming", "computer"]
   word = random.choice(words)
   guessed_letters = []
   attempts = 6
   display_word = ["_"] * len(word)
 
   print("🎮 Welcome to Hangman!")
 
   while attempts > 0 and "_" in display_word:
       print("\nWord:", " ".join(display_word))
       print("Attempts left:", attempts)
 
       guess = input("Guess a letter: ").lower()
 
       if guess in guessed_letters:
           print("⚠️ You already guessed that letter!")
           continue
 
       guessed_letters.append(guess)
 
       if guess in word:
           print("✅ Correct guess!")
           for i in range(len(word)):
               if word[i] == guess:
                   display_word[i] = guess
       else:
           print("❌ Wrong guess!")
           attempts -= 1
 
   if "_" not in display_word:
       print("\n🎉 Congratulations! You guessed the word:", word)
   else:
       print("\n💀 Game Over! The word was:", word)
 
if __name__ == "__main__":
   hangman()# hangman
