# Festive Frenzy

A live, Kahoot-style Christmas quiz on films, TV shows, anime and video games.

## How to run a game

1. Open the GitHub Pages address for this repository on the projector.
2. Choose the categories, number of questions and time per question, then select **Open the lobby**.
3. Students scan the QR code (or go to the address and enter the 6-digit code), choose a nickname and an avatar, and join.
4. Select **Start the quiz**. Faster correct answers score more, with a bonus for answer streaks.
5. At the end you can download the results as a CSV, play again with the same players, or start a new game.

Click a player's name in the lobby to remove them.

## Notes

- Everything is in `index.html`. Questions are in the `BANK` array near the top of the script, and the first answer in each list is the correct one (answers are shuffled when a game starts).
- Phones connect to the host screen through the free PeerJS service. It won't connect inside preview windows (such as the Claude app's preview), so always open it in a normal browser. If a network blocks it, a phone hotspot usually works.
