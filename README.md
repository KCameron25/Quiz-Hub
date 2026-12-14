# Quiz Hub

Live, Kahoot-style classroom quizzes. The host picks a quiz on the projector; students join on their phones with a nickname and avatar.

## Files

- `index.html`: the Quiz Hub home page. The host chooses a quiz here, and students can also type a game code here to join.
- `play.html`: the quiz engine (lobby, QR code, questions, leaderboard, podium). Open it as `play.html?quiz=<quiz-id>`.
- `quizzes/index.json`: the list of quizzes shown on the home page.
- `quizzes/<quiz-id>.json`: the questions for one quiz.

## How to run a game

1. Open the site on the projector and choose a quiz.
2. Pick the categories, number of questions and time per question, then select **Open the lobby**.
3. Students scan the QR code (or open the site and enter the 6-digit code), choose a nickname and an avatar, and join.
4. Select **Start the quiz**. Faster correct answers score more, with a bonus for streaks. After each question the leaderboard appears with highlights (On fire, Fastest finger, Biggest climber, Snowed under).
5. Use the buttons or the arrow keys to move on or go back. At the end you can see the full leaderboard, download results as a CSV, play again, or start a new game.

Click a player's name in the lobby to remove them.

### Choosing questions

The setup panel has two tabs. **Game settings** has the categories, number of questions, timer and auto-leaderboard. **Questions** lists every question with its correct answer: untick any you want to leave out (or use Include all / Exclude all). Ticking or unticking a category on the settings tab does the same for all its questions. Your choices are remembered in that browser for each quiz. The Questions tab shows answers, so set it up before the projector is on.

To use a random selection, type a number next to **Randomly pick** and select **Pick**: it ticks that many questions at random, spread evenly across the categories, and unticks the rest. Pick again for a different mix. On the settings tab, **Question order** can be *Shuffled* or *In list order* (the order shown on the Questions tab).

## Adding a quiz

1. Copy `quizzes/geek-festive-frenzy.json` to a new file, for example `quizzes/cyber-basics.json`. Use lower-case letters, numbers and hyphens in the name.
2. Edit the `title`, `description`, `categories` and `questions`. Each question has a category key `c`, the question `q` and exactly four answers in `a`. **The first answer is always the correct one** (answers are shuffled when the game starts).
3. Add an entry to `quizzes/index.json` with the same `id` (the file name without `.json`), a title, an emoji, a short description, the number of questions and the category names.

### Adding your own questions

On the **Questions** tab, select **+ Add a question**. Choose a category (or *Your questions* for a new one), type the question, the correct answer and three wrong answers, then **Save question**. Your questions show a *Yours* badge and can be edited or deleted.

#### Saving straight to GitHub

Select **Connect GitHub** on the Questions tab and paste a GitHub fine-grained personal access token. Once connected, every question you add, edit or delete is saved straight to the quiz file in this repository (and the hub's question count is updated), so it appears on every computer within a few minutes. Questions already saved in that browser are uploaded when you connect. While connected, every question has an **Edit** button, including the built-in ones.

To create the token: GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token. Under *Repository access* choose **Only select repositories** and pick this repository. Under *Permissions → Repository permissions* set **Contents** to **Read and write**. Give it an expiry date.

The token is kept for that browser tab only unless you tick **Remember on this computer**. Only tick that on your own computer, and use **Disconnect** to remove it. Because the token can only change this repository, the worst case if it leaks is changes to the quiz site, which can be undone from the repository's history on GitHub.

#### Without GitHub

If you're not connected, questions are saved in that browser only. To make them permanent on every computer, select **Download quiz file**. It downloads the whole quiz with your questions included, named the same as the quiz (for example `merry-ethicmas.json`). Upload it to the `quizzes` folder on GitHub to replace the old file, and update the question count in `quizzes/index.json`.

### Quiz themes

Each quiz's look is set by the `theme` in its entry in `quizzes/index.json`: `bg` (background), `glow1` and `glow2` (the two background glows), `card` (panels and buttons), `ink` (text), `mute` (secondary text), `accent` (titles and main buttons), `onAccent` (text on accent buttons), `lead` (the leader's row on the leaderboard) and `snow` (true or false). Colours are hex codes such as `#0b3527`. The Quiz Hub itself uses the School of Computing look and isn't affected by quiz themes.

## Notes

- Phones connect to the host screen through the free PeerJS service. It won't connect inside preview windows (such as the Claude app's preview), so always open the site in a normal browser. If a network blocks it, a phone hotspot usually works.
- The home page is for choosing which quiz to host, but it isn't password-protected. Students are normally sent straight to the game by the QR code.
