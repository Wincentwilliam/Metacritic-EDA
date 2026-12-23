# Metacritic EDA — Critics vs Players

資料科學期末報告：Metacritic 電子遊戲評分探索性資料分析 (EDA)。
Interactive trilingual (EN / Bahasa Indonesia / 繁體中文) gaming analytics portal
comparing Metascore vs User Score across 16,719 title-platform releases.

## Live demo
Open `index.html` in a browser (or enable GitHub Pages on this repo).
Chart.js loads via CDN; data and real photo covers are embedded, so the page
works from `file://` with no build step.

## Key findings
- Median Metascore 71, median User Score 75 (0–100), median score_gap −2
  (`score_gap = Metascore − User Score`; positive = critic-favored).
- Only 42.0% of rows have both scores; coverage bias dominates comparisons.
- The gap reverses with review volume: −5 below 20 user reviews, +7 at 500+,
  where 9.6% of rows have |gap| ≥ 30 (controversy / review-bombing pattern).

## Reproduce
```bash
pip install pandas numpy
python3 eda_metacritic.py data/video_games_sales.csv --outdir eda_output
```

## Data source
Public `video_games_sales.csv` (VGChartz sales rows joined to Metacritic
scores, circa Dec 2016), via mlcourse.ai / Kaggle
`Video_Games_Sales_as_at_22_Dec_2016.csv`. Included in `data/`.

## Files
- `index.html` — interactive portal (dashboard, explorer, compare, news hub)
- `eda_metacritic.py` — reproducible cleaning + EDA pipeline
- `metacritic_eda_report.md` — structured analytical report
- `summary.json` — compact JSON summary

## News photo credits
Sample editorial news cards use real photos embedded as 800×450 JPEGs:
- cover_0: https://static3.tildacdn.com/tild3533-3263-4233-b230-373936353362/1469731394_13661761_.jpg (source page: http://xn---56-6cdafs6aakjd6b.xn--p1ai/cyberschool)
- cover_1: https://ascent-esport.com/assets/ambitions-2jQ7xWSX.webp (source page: https://ascent-esport.com/en/history)
- cover_2: https://img-va.myshopline.com/image/store/2000139749/1625474628696/e7954733d8eb41d7bcef2062b8c9493a_1800x.jpeg?w=1800&h=1200 (source page: https://echtpower.com/custom/5042696554382082124?preview=1&themeId=6122fb20cb56de14e8443a93)
- cover_3: https://d1qfwzw6aggd4h.cloudfront.net/background-images/_1200x630_crop_center-center_82_none/esports_1200x800.png?mtime=1621586585 (source page: https://www.nomuraconnects.com/focused-thinking-posts/the-rise-of-esports-an-already-growing-ecosystem-now-accelerated-by-current-events/)
- cover_4: https://pioneer-av.imgix.net/general/Pioneer-Gaming-920x585.jpg?crop=focalpoint&domain=pioneer-av.imgix.net&fit=crop&fm=webp&fp-x=0.5&fp-y=0.5&h=488&ixlib=php-3.3.1&q=82&w=768 (source page: https://au.pioneer-av.com/pioneer-lx)
- cover_5: https://static3.tildacdn.com/tild6436-3362-4266-b166-333139303662/Site_10.jpg (source page: https://witek.ru/news)
- cover_6: https://assets.jumpseller.com/store/load-game-chile/themes/854296/settings/db5034748d3bda5247fd/78c8155a-4fdc-49f6-b7ec-386816080639.png?1775280882 (source page: https://www.loadgamechile.cl/)
- cover_7: https://research.com/resized/uploads/13e5c24d61ade31d760ab3cd3cf6e1f8_2b3ad46ae1.webp?format=large (source page: https://research.com/advice/shortest-online-esports-business-bachelors-degree-programs-that-pay-well-cost-salary-outlook)
