# The Attention Party

**[▶ Launch the app](https://shanem73.github.io/attention/)**

An interactive 3D teaching app that explains the **attention mechanism** in Transformers as a speed-dating party in a ballroom.

Eight guests (a software engineer, a chef, a startup founder, a travel photographer, a museum curator, a biologist, an investor and a novelist) each have three traits described in plain language:

| Transformer | At the party | Example (Maya, software engineer) |
|---|---|---|
| **Query** | What they are looking for | Wants to learn how to tell stories and present her ideas |
| **Key** | How they come across | Comes across as the techie who loves gadgets |
| **Value** | What they actually share | Tips on coding and automating boring tasks |

Behind each description is a vector of six topic scores: tech, art, food, travel, business and science.

## How the party maps to attention

- **Dates = query–key matching.** On each date, a guest scores their partner with `query · key / √d`. A softmax over everyone, themselves included, turns those scores into attention weights that add up to 100%.
- **Everyone meets everyone.** Four tables and seven rounds give 28 dates, so every pair meets exactly once. The rotation uses the round-robin *circle method*: one guest stays at table 1 (you choose who) and the other seven move one seat after each date.
- **End of the evening = the update.** Each guest keeps half of who they were (the **residual**) and takes the other half from everyone's Values, weighted by attention.
- **Evenings = layers.** The next evening starts from the updated guests, like stacked Transformer layers.
- **Focus slider = softmax temperature.** Turn it down and guests fixate on one person. Turn it up and they spread their attention evenly.

## Two modes

- **Classic:** what guests know and how they come across change. What they are looking for (the Query) stays fixed.
- **Realistic:** each guest has a single embedding. Three fixed "lenses" (matrices, fitted once by ridge regression) turn it into Q, K and V, so all three change every evening, as in a real Transformer layer.

## Three views

Switch between them at any time, even in the middle of an evening:

- **Party:** the 3D ballroom. Guests walk to candlelit tables, sit down and talk. Name tags show who each guest is paying attention to and how much, and gold threads link the selected guest to everyone they have met so far.
- **Embedding space:** PCA compresses the six topic scores into three axes, fitted on the starting positions and then kept fixed. Each guest is a dot, and gold lines link the couples who are on a date right now.
- **Side by side** (the default): both at once, moving together.

The dots move after every date, not only at the end of the evening. Each dot shows who that guest would be if the evening ended now: guests they have met count with what they actually share, and guests they haven't met yet don't change them yet. After the last date this is exactly the end-of-evening update, and a trail records where each guest has been. In Realistic mode the cliques pull together until everyone collapses into one spot. That's **oversmoothing**, a real problem in deep attention models, and the residual is what slows it down.

## Things to try with students

1. Click a guest and step through one evening with **Next date**. Watch their scorecard fill in.
2. Compare the two numbers at one table, such as Maya → Ben and Ben → Maya. Attention is not symmetric, because Query and Key are different.
3. Switch to **Realistic** mode with the **Side by side** view, then press **Play evening** a few times. Watch each guest's dot drift as they sit down with someone, and the "How alike the guests are" meter climb.
4. Drag the Focus slider and see how the attention weights sharpen or flatten.

## Simplifications

- In a real model all the "dates" happen at the same instant. The rotation only makes them visible one at a time.
- There is a single attention head, and no feed-forward layer or normalization.
- The guests' starting vectors are written by hand, not learned.

## Running it

The whole app is one file, `index.html`. It uses [three.js](https://threejs.org/) 0.160 from a CDN and has no build step. Open it in a browser, or serve the folder with any static server.

## License

MIT, see [LICENSE](LICENSE).
