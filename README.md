# Last Stop

A daily New York City trivia game with two modes: a trivia ride where rarer answers score more, and a map mode where closer places score more.

Play it at https://deepak-or1.github.io/last-stop/

## Two modes

- **Today's ride.** Five prompts, 30 seconds each. The first three are things everyone knows (movies, music, food) with a New York condition, the fourth takes some New York knowledge, and the fifth is hard. Any correct answer counts, and the less obvious it is, the farther you ride.
- **Pin drop.** A pin lands on a street corner and asks for one kind of place near it, such as a subway station or a park. The closest ones to the pin earn the most stops.

## How it is built

Everything is in `index.html`: the answer lists, the matching, the art, the sound and the coordinates. There is no build step and no server. Open the file in a browser to run it.

- The day's set is drawn from the date, so everyone gets the same one.
- Stop values in Today's ride are an editorial call on how well known each answer is. They are not measured from players.
- Your results for the day and the sound setting are kept in the browser's local storage. Nothing is sent anywhere.
- Pin drop shows street map pictures from OpenStreetMap's public tile server. Map data © OpenStreetMap contributors, available under the Open Database License. Station locations come from the MTA's open Subway Stations dataset.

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
