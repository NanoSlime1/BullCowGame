# Bull Cow Game

![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-4.26-black?logo=unrealengine)
![C++](https://img.shields.io/badge/C%2B%2B-blue?logo=cplusplus)

A small word guessing game made in Unreal Engine 4 with C++.
You type your guesses on an in-game terminal and try to find the hidden word.
My first C++ project in Unreal Engine (2022).

## How to play
- Guess the hidden English word (4–8 letters, no repeating letters)
- You have twice as many lives as there are letters in the word
- **Bull** — right letter in the right place
- **Cow** — right letter in the wrong place
- Press Enter after the game ends to play again

## Example
```
Welcome to Bull Cows!
Guess the 4 letter word!
You have 8 lives.
> word
Lost a life!
You have 1 Bulls and 1 Cows
Guess again, you have 7 lives left
```

## What I wrote
- Game loop: start, guess processing, win and lose conditions
- Counting bulls and cows
- Checking for isograms (words without repeating letters)
- Filtering a list of ~1000 words to valid ones

## How to run
1. Install Unreal Engine 4.26 and Visual Studio with C++ game development tools.
2. Open `BullCowGame.uproject` and press Play.
3. Click on the terminal and start typing.
