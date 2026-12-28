# Save — Film Peel

A Save button concept where a protective film is peeled off the button before the click. The label then blurs from **Save** to **Saved**.

Live demo: https://faresdief.github.io/save-button-film-peel/

## The interaction

1. A frosted film sits over the button with a small pull tab on its right edge.
2. Grab the tab (or the film itself) and drag either way. Pull left and the film lifts from the right, folds back over the part still stuck down, and the fold rolls into a curl. Pull right and the film lifts from the same right edge and stretches out to your hand, the fold line rolling left as it comes off, so the grip stays under the pointer in both directions.
3. Release past halfway, or throw it quickly, and the film comes off in the direction you pulled and drifts away. Below halfway it snaps back on.
4. Tap the button and the label blurs out and back in as "Saved". A Replay button puts the film back.

## How it is built

- **Button** — a CSS pill with layered gradients, inset highlights and a soft drop shadow.
- **Film** — one inline SVG. The flap path is rebuilt from the drag position on every frame, so the fold, curl and shadow follow the pointer exactly. A right pull is the same fold mirrored about the fold line, with the loose film extended out to the hand so the grip never leaves the side it was grabbed from.
- **Input** — Pointer Events for mouse and touch. The peel is signed and measured from where you grabbed, so backing up inside one drag lays the film back down and reversing past the start peels it from the other edge. The tab is focusable: <kbd>Enter</kbd> or <kbd>Space</kbd> peels left, <kbd>←</kbd> and <kbd>→</kbd> peel in that direction, without a drag.
- **Label** — a crossfade between two stacked spans, animated with `opacity` and `filter: blur()`.
- No dependencies, no build step. `index.html` is the whole thing.

## Run it locally

Open `index.html` in a browser. That is all.

---

Interaction concept by [ozkan](https://x.com/ozkanhancioglu). This is an independent rebuild in HTML, CSS and SVG.

## Notes

This is a concept demo, not a published component. The interaction lives entirely in `index.html`.

It also works offline once the file is saved: nothing is fetched from the network.

## Files

- `index.html` — the whole demo: markup, styles and script.
- `README.md` — this page.
