# The Sorting Hat

A fan-made, single-page Hogwarts house personality quiz built with HTML, CSS, and JavaScript. It runs entirely in the browser and needs no account or server.

## New features

1. **Revise an answer:** The Back button removes the point from the previous answer, moves back one question, and lets the player choose again.
2. **Recent sorting history:** After each completed quiz, the winning house and date are saved in the browser's `localStorage`. The five most recent results appear on the results screen, and the player can clear them.

## How the code works

- `questions` stores each question and the house associated with every answer.
- `scores` stores the current points for the four houses.
- `answerHistory` remembers which house received each point. `goBack()` removes the last item and subtracts its point before redisplaying the earlier question.
- `saveResult()` writes completed results to `localStorage`; `renderHistory()` safely rebuilds the visible list using DOM elements and `textContent`.

## Run locally

Open `index.html` in a browser, or run a local server in this folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Create a public GitHub repository and push the contents of this folder to its default branch.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the default branch and the `/ (root)` folder, then save.
5. Wait for GitHub to show the public URL and test the quiz there.

This project is unofficial and is not affiliated with or endorsed by the creators or rights holders of Harry Potter.
