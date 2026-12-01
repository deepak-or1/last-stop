# Last Stop

A daily New York City trivia game. Five prompts, 30 seconds each. Any correct answer counts, and the less obvious it is, the farther you ride: 1 stop for the answer everyone gives, up to 5 for one almost nobody would.

Play it at https://deepak-or1.github.io/last-stop/

## How it is built

Everything is in `index.html`: the answer lists, the matching, the art and the sound. There is no build step and no server. Open the file in a browser to run it.

- The day's five categories are drawn from the date, so everyone gets the same set.
- Stop values are an editorial call on how well known each answer is. They are not measured from players.
- Your result for the day and the sound setting are kept in the browser's local storage. Nothing is sent anywhere.
