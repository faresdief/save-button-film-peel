# Save — Film Peel

A Save button concept where a protective film is peeled off the button before the click. The label then blurs from **Save** to **Saved**.

Live demo: https://faresdief.github.io/save-button-film-peel/

## The interaction

1. A frosted film sits over the button with a small pull tab on its right edge.
2. Grab the tab (or the film) and drag left. The film lifts from the right, folds back over the part still stuck down, and the fold rolls into a curl.
3. Release past halfway, or drag to the left edge, and the film comes off and drifts away. Below halfway it snaps back on.
4. Tap the button and the label blurs out and back in as "Saved". A Replay button puts the film back.

## How it is built

- **Button** — a CSS pill with layered gradients, inset highlights and a soft drop shadow.
- **Film** — one inline SVG. The flap path is rebuilt from the drag position on every frame, so the fold, curl and shadow follow the pointer exactly.
- **Input** — Pointer Events for mouse and touch. The tab is focusable: <kbd>Enter</kbd> or <kbd>Space</kbd> peels the film without a drag.
- **Label** — a crossfade between two stacked spans, animated with `opacity` and `filter: blur()`.
- No dependencies, no build step. `index.html` is the whole thing.

## Run it locally

Open `index.html` in a browser. That is all.

---

Interaction concept by [ozkan](https://x.com/ozkanhancioglu). This is an independent rebuild in HTML, CSS and SVG.
