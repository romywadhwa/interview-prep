# ML Interview Prep

Interactive study deck for machine-learning interviews. It's a plain HTML file: no build step, no dependencies, and it works offline.

| File | What it is |
|---|---|
| [`ml-fundamentals-deck.html`](ml-fundamentals-deck.html) | **ML interview deck (Part 1).** Supervised vs unsupervised learning, ensembles (bagging / boosting / stacking), evaluation (confusion matrix, precision / recall, ROC, AUC, PR curves), and 34 interview Q&As. Includes an interactive "algorithm map" tree. |

## Opening the deck

Double-click `ml-fundamentals-deck.html`, or open it in any modern browser (Chrome, Edge, Firefox, Safari).

| Action | How |
|---|---|
| Next / previous slide | `→` `Space` `PgDn` / `←` `PgUp`, or the ‹ › buttons |
| Jump to the **Index** | `I` or the ☰ button. Every entry on the index slide is a link. |
| Refresh (stays on the current slide) | `R` or ↻ |
| Dark / light mode | `D` |
| Change theme (presets: Light *(default)*, Auto, Dark, Sepia, Midnight; custom page / slide / accent colours) | `T` or the 🎨 Theme button. Saved in your browser; "Reset to default" goes back to Light. |
| Zoom a diagram | Scroll or pinch on it. Drag to pan, double-click to reset, ⤢ to expand to the full slide, `Esc` to close. |
| Expand / collapse a tree branch | Click a category node |
| Link to a slide | Use its id in the URL, e.g. `ml-fundamentals-deck.html#bagging` or `#roc-auc`. Numbers work too (`#7`). |

### Deck structure

| Section | Slides (id) |
|---|---|
| Intro | `title`, `index`, `map` |
| Supervised | `supervised`, `reg-vs-class`, `sup-algos` |
| Unsupervised | `unsupervised`, `unsup-algos`, `sup-vs-unsup` |
| Ensembles | `ensemble`, `bagging`, `boosting`, `bag-vs-boost` |
| Evaluation | `confusion-matrix`, `metrics`, `roc-auc`, `threshold-playground`, `roc-in-practice` |
| Recap | `full-map` |
| Interview Q&A | `qa-fundamentals`, `qa-ensembles`, `qa-evaluation` |

---

## Contributing

Everything for the deck lives in **one file**: `ml interview/ml-fundamentals-deck.html`. Styles are in the `<style>` block at the top, slides are `<section>` elements in the middle, and the scripts are at the bottom.

### Workflow

```bash
git pull
git checkout -b add-<topic>            # e.g. add-bias-variance
# edit, then open the file in a browser and click through your slides
git add "ml interview/ml-fundamentals-deck.html"
git commit -m "Add <topic> slides"
git push -u origin add-<topic>         # then open a pull request
```

Keep one topic per branch / PR. That keeps reviews quick and avoids merge conflicts in the single HTML file.

### 1. Add a slide

Copy an existing `<section>` and change it. Every slide needs three attributes:

```html
<section class="slide t-sup" data-id="bias-variance" data-section="Supervised" data-title="Bias–variance trade-off">
  <div class="kicker">Supervised · concepts</div>
  <h2>Bias–variance trade-off</h2>
  <div class="body wl">                  <!-- two columns: text on the left, tree / diagram on the right -->
    <div class="col">
      <div class="def">One-sentence definition.</div>
      <ul class="pts"><li>Point one</li><li>Point two</li></ul>
      <div class="tip"><b>Say it like this:</b> "…"</div>
    </div>
    <div class="tree" data-root="ml" data-open="ml,sup" data-focus="sup"></div>
  </div>
</section>
```

| Attribute | Purpose |
|---|---|
| `data-id` | Unique, kebab-case. Used for URL links (`#bias-variance`) and index links. **Don't rename existing ids**, because that breaks links. |
| `data-section` | The group the slide appears under on the index. Use an existing one (`Intro`, `Supervised`, `Unsupervised`, `Ensembles`, `Evaluation`, `Recap`, `Interview Q&A`) or a new name. A new section gets a new index card automatically. |
| `data-title` | Short title shown on the index and in the footer. |

The **index, slide numbers, counter, and progress bar all update automatically.** Never hard-code slide numbers anywhere; link with `href="#<data-id>"`.

To give a new section its own colour, add it to `SECTION_TONE` in the script.

### 2. Building blocks

| Class | Use |
|---|---|
| `t-sup` `t-unsup` `t-ens` `t-eval` | Colour theme on a `<section>` or `.card`. Blue, green, orange, amber. |
| `.body.two` / `.body.wl` / `.body.wr` | Two-column layouts: equal / wider left / wider right |
| `.col` (+ `.dense` for smaller text) | A column of stacked content |
| `.def` | Definition callout |
| `ul.pts` | Bullet list |
| `.tip` | "Say it like this" or interview-tip callout |
| `.card` inside `.grid2` | 2×2 cards |
| `table.t` + `.tag` | Comparison tables with small pill labels |
| `.qa` + `<details><summary>Q</summary><p>A</p></details>` | Click-to-reveal Q&A. Add `<button class="qa-all">Reveal all</button>` to the `<h2>`. |

To add a **theme preset**, copy the `:root[data-theme="sepia"]` CSS block, change the colours, and add a matching entry to `PRESETS` in the script.

Colours come from CSS variables (`--s1`…`--s4`, `--text-primary`, `--surface-1`, …), which handle both light and dark mode. **Use the variables, not hex codes.**

### 3. Add an algorithm to the tree

The algorithm map is defined once, in the `TREE` object in the script. Every slide that shows a tree reads from it.

```js
{ id: 'clustering', label: 'Clustering', children: [
    'K-Means', 'Hierarchical', 'DBSCAN', 'Gaussian Mixture (GMM)',
    'Spectral Clustering'                      // ← add a leaf: just a string
] },
```

- A **string** is an algorithm leaf. Its id is generated from the label, e.g. `spectral-clustering`.
- An **object** `{ id, label, children }` is a category. `tone: 'sup' | 'unsup' | 'ens' | 'later'` colours a branch and is inherited by its children.
- `later: true` draws the node dashed, meaning "covered in a future part".

### 4. Put a tree on a slide

```html
<div class="tree" data-root="ml" data-open="ml,sup,ens,boosting" data-focus="boosting"></div>
```

| Attribute | Meaning |
|---|---|
| `data-root` | Node id to start drawing from (default `ml`) |
| `data-open` | Comma-separated ids whose children are expanded, or `all` |
| `data-focus` | Node id to highlight. Its path and subtree stay bright and the rest is dimmed. |
| `data-left` | Root branches drawn to the left, giving a mind-map layout (slide 3 uses `data-left="sup"`) |

Trees are zoomable automatically.

### 5. Make any diagram zoomable

Add `data-zoom` to an `<svg>` or `<div>`:

```html
<svg class="chart" data-zoom viewBox="0 0 260 165">…</svg>
```

### 6. Check your change before pushing

- Click through every slide you touched, in **both** light and dark mode (`D`).
- Content must fit inside the 16:9 slide without overflowing. Trim text or use `.dense` if it doesn't.
- Make sure the index shows your slide in the right section.
- Optional: screenshot slides headlessly (Windows / Edge):

  ```bash
  "/c/Program Files (x86)/Microsoft/Edge/Application/msedge.exe" --headless=new --hide-scrollbars \
    --window-size=1320,760 --screenshot="$TEMP/slide.png" \
    "file:///C:/path/to/interview%20prep/ml%20interview/ml-fundamentals-deck.html#bagging"
  ```

### Content guidelines

- **Clarity over cleverness: the reader must never be confused.** In the tree, every level groups its children by **one** idea only. For example, Supervised is split by *how the model is built* (Single models vs Ensembles), and Single models is then split by *task* (Regression / Classification / Both). Never put two different groupings side by side. If something applies in several places (e.g. ensembles do both regression and classification), say so in the label or in the text.
- **Interview-first:** a definition, then why it matters, then where it's used, then a one-line "say it like this".
- Be precise. Wrong facts are worse than missing ones, so double-check formulas and numbers.
- Put new interview questions on the matching `qa-*` slide, or add a new Q&A slide in the `Interview Q&A` section.

## Roadmap (ideas for next parts)

- [ ] Bias–variance & overfitting, regularization, cross-validation
- [ ] Regression metrics deep-dive (RMSE vs MAE, R², residual plots)
- [ ] Decision trees in depth (Gini vs entropy, pruning)
- [ ] Feature engineering & handling imbalanced data
- [ ] Semi-supervised & reinforcement learning (the dashed nodes on the map)
- [ ] Neural networks & deep learning basics
