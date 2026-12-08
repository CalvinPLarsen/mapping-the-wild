# Mapping the Wild

A data story on what makes a National Park trail worth five stars. It uses an ANCOVA model (`lm()` + `emmeans`) on 3,000+ trails to look at how route type, views, waterfalls, wildlife, and trail difficulty shape hiker ratings, and to rank parks after adjusting for the kinds of trails they have.

**Read the post:** the rendered page is `index.html` (served with GitHub Pages).

## Files

| File | What it is |
|---|---|
| `index.qmd` | Quarto source: all code and narrative |
| `index.html` | Rendered, self-contained post |
| `styles.scss` | Page styling |
| `all_trails.json` | Trail dataset |

## Reproduce

Requires R and Quarto, plus the packages `tidyverse`, `jsonlite`, `units`, `emmeans`, `car`, `patchwork`, `ggrepel`, and `knitr`.

```
quarto render index.qmd
```
