# Last Stop

A daily New York City trivia game. Five prompts, 30 seconds each. Any correct answer counts, and the less obvious it is, the farther you ride: 1 stop for the answer everyone gives, up to 5 for one almost nobody would.

Play it at https://deepak-or1.github.io/last-stop/

## How it is built

Everything is in `index.html`: the answer lists, the matching, the art and the sound. There is no build step and no server. Open the file in a browser to run it.

- The day's five categories are drawn from the date, so everyone gets the same set.
- Stop values are an editorial call on how well known each answer is. They are not measured from players.
- Your result for the day and the sound setting are kept in the browser's local storage. Nothing is sent anywhere.

## Contributing

Anyone can suggest a change. The `main` branch is protected, so nothing lands without a pull request that the owner approves.

1. Fork this repo (the Fork button at the top of the GitHub page).
2. Edit `index.html` in your fork. To try it, open the file in a browser.
3. Open a pull request back to `main` and say what you changed and why.

The easiest thing to add is answers. The lists are near the top of the script in `index.html`, under `const CATS`. Each answer is one row:

```js
[3, "Tompkins Square Park", "tompkins|tompkins sq"]
```

The number is how many stops the answer is worth (1 for the answer everyone gives, 5 for one almost nobody would). The name is what the game shows. The last part is other spellings to accept, separated by `|`. Please include a source for anything that is not common knowledge.

Found a correct answer the game rejects, or a wrong one it accepts? Open an issue if you would rather not edit the file.
