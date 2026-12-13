# Logic Lab

A free web app of logic and critical-thinking puzzles for all ages. Every puzzle is generated fresh, so there is always a new one, and each game has three levels: Easy (ages 6+), Medium (ages 10+) and Hard (ages 14+ and adults).

## The games

| Game | What you do | Skill it trains |
| --- | --- | --- |
| 🔢 Next in Line | Find the rule in a row of numbers or pictures and pick what comes next | Pattern finding |
| 🏝️ Truth Island | Some animals always tell the truth, some always lie. Work out who is who | Deduction |
| 🔲 Number Square | Fill a 4×4, 6×6 or 9×9 grid so no number repeats in a row, column or box | Elimination |
| 🔐 Code Cracker | Guess a secret fruit code using clues from each try | Hypothesis testing |
| ⚖️ Balance Logic | Read balanced scales to find the weight of a mystery fruit | Step-by-step reasoning |
| 💡 Switchboard | Each tap flips a lamp and its neighbours. Light every lamp | Planning ahead |

Progress (puzzles solved and streaks) is saved in the browser with `localStorage`.

## Run it

There is no build step and no dependencies. Open `index.html` in a browser, or serve the folder with any static server, for example:

```
npx serve .
# or
python3 -m http.server
```

## Put it online with GitHub Pages

1. Copy this folder's contents into the root of your repository and push.
2. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, pick your main branch and the `/ (root)` folder, then save.
3. After a minute the site is live at `https://<your-user>.github.io/<repo>/`.

## Project layout

```
index.html            page shell, loads the scripts
css/styles.css        all styles
js/core.js            shared helpers and the game registry (window.LG)
js/app.js             home screen, game screen, levels, progress
js/games/*.js         one file per game
```

## Add a new game

Create `js/games/mygame.js`, add a `<script>` tag for it in `index.html` before `js/app.js`, and register it:

```js
LG.register({
  id: 'mygame',            // used in the URL: #mygame
  name: 'My Game',
  icon: '🧩',
  color: '#00b894',
  tagline: 'One line shown on the home card.',
  skill: 'Skill name',
  howTo: ['Paragraph one.', 'Paragraph two.'],
  start(ctx) {
    // ctx.board       element to draw the puzzle into
    // ctx.difficulty  'easy' | 'medium' | 'hard'
    // ctx.setStatus(text)
    // ctx.win({ message }) / ctx.lose({ message })
    // ctx.finished    true once won or lost
    // Optionally return a cleanup function (e.g. to remove key listeners).
  }
});
```
