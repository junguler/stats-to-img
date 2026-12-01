# Traffic Explorer

GitHub only keeps 14 days of traffic stats and the built-in graphs are... fine. This is one HTML file that takes your Insights → Traffic page, turns it into charts you can actually play with, and spits out JPGs you can drop in a README.

No build step, no dependencies, no network calls. Open the file and go.

## How to use it

1. Open `index.html` in your browser.
2. Go to your repo → **Insights → Traffic**.
3. Open DevTools, click the `<body>` element, right click → **Copy → Copy outerHTML**.
4. Paste it into the box and hit **Parse HTML**.

Just want to poke around first? **Load sample data** fills everything with made-up numbers.

## What you get

- Totals for clones, unique cloners, views and unique visitors
- Daily charts you can flip between area, smooth area, line, columns, columns + trend, step, lollipop, bubbles, cumulative, daily change, vs average, by weekday, ranked days, day share donut, treemap of days, calendar heatmap, histogram and radial bars
- Referrers and popular content as bars, unique share, lollipop, dumbbell, butterfly, funnel, views vs unique, donut, rose, waffle or treemap. Every ranked chart uses the same label column width, so bars line up across panels
- Linear or log scale, a few background themes and color palettes
- A table view for every chart if you want the raw numbers
- JPG export, either GitHub-style (`stats_1.jpg`, `stats_2.jpg`, `stats_3.jpg`) or exactly as shown on screen, at 1x, 2x or 3x

## It remembers stuff

Everything lives in your browser's localStorage: the data you imported, chart types, theme, palette, scale and export size. Close the tab, come back later, it's all still there. Hit **Clear** to wipe the saved data. The pasted HTML itself isn't kept, only the parsed result, so you'll need to paste again if you want fresh numbers.

Nothing is uploaded anywhere.

## Hosting it

Put `index.html` in a repo, turn on GitHub Pages (Settings → Pages → deploy from `main`), done.
