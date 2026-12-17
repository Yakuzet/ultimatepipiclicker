# Ultimate Pipi Clicker

it's a funny game about clicking Pipi.

**Play:** https://yakuzet.github.io/ultimatepipiclicker/

Every click raises the chance of exploding by 1%. If it explodes, your pipi goes back to 0. How far can you get?

- Single file: `index.html`, no build step, no images.
- Rule: with a score of `n`, the next click explodes with a chance of exactly `n`%. The roll is an integer 0–99 and it explodes when `roll < n`.
- Randomness: `(random.org atmospheric noise + crypto.getRandomValues) mod 100`. If either source is fair, the result is fair. If random.org can't be reached, crypto alone is used (rejection sampling, no bias).
- Chance of reaching a score `n`: `Π (1 - k/100)` for k = 0..n-1. The average score is about 12.2; scoring 42 is about 1 in 25,000.
- Run `upc.selfTest()` in the browser console for a chi-square test of the RNG.
