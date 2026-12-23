# Metacritic Video Game EDA — Analytical Report

Dataset: public `video_games_sales.csv` copy from the mlcourse.ai GitHub repository,
corresponding to Kaggle's `Video_Games_Sales_as_at_22_Dec_2016.csv` (VGChartz sales
rows joined to Metacritic scores). No new attachment arrived with this request, so the
same public dataset Wincent chose on 2026-12-21 was reused and is identified here
explicitly. SHA-256 of the analyzed file:
`4ad802a9e51792e7a96b84da4501e5f64c97484d937ede9441d2e1145c1d7b03`.

Conventions for this report (note the sign flip from the earlier EDA):
`user_score_100 = User_Score × 10` with `tbd`/blank/N/A as null;
**`score_gap = metascore − user_score_100`** (positive = critic-favored,
negative = player-favored); `abs_score_gap = |score_gap|`;
`review_volume_tier` is log-spaced on User_Count.

## 1. Executive Summary & Key Takeaways

- **16,719 title-platform rows × 16 columns**, 11,561 unique titles, release years
  1980–2020 (effectively 1980–2016; see audit). Only **7,017 rows (42.0%) have both
  scores**; 8,009 (47.9%) have neither. Every score conclusion below is a
  complete-case description of a matched subset, not of all games.
- Players score higher than critics at the median: median Metascore **71**,
  median User Score **75**, median score_gap **−2** (mean −1.57, IQR −9 to +5).
  Agreement is moderate: Pearson r = 0.581, Spearman ρ = 0.536.
- The gap **reverses with review volume**: median gap is −5 for rows with
  <20 user reviews but **+7** for rows with 500+, where 9.6% have |gap| ≥ 30.
  High-volume divergence looks like controversy/review-bombing, not noise.
- Coverage is the dominant confound: ~95% of pre-2000 rows are unscored;
  User Score missingness runs from 20.9% (PC) to 76.0% (DS), 86.5% (PS),
  100% (N64). Era/platform/genre comparisons partly compare *who got matched*.
- Publisher output is concentrated (top 10 publishers = 49.9% of rows among
  579 named publishers), but median-score leadership is not: Atlus (80, only
  26 scored rows) tops a ≥20-scored-rows ranking, while volume leaders
  Electronic Arts/Activision sit at 77/72.
- Sales and review counts are extremely right-skewed (Global_Sales skew 17.4,
  User_Count skew 9.0); means and Pearson correlations on raw values are
  dominated by blockbusters. Medians, IQRs and Spearman are the safer defaults.

## 2. Data Audit & Cleaning Log

### Schema and missingness

| column | unique | missing | pct | blank | tbd | na |
| --- | --- | --- | --- | --- | --- | --- |
| User_Score | 95 | 9,129 | 54.60 | 6,704 | 2,425 | 0 |
| User_Count | 888 | 9,129 | 54.60 | 9,129 | 0 | 0 |
| Critic_Score | 82 | 8,582 | 51.33 | 8,582 | 0 | 0 |
| Critic_Count | 106 | 8,582 | 51.33 | 8,582 | 0 | 0 |
| Rating | 8 | 6,769 | 40.49 | 6,769 | 0 | 0 |
| Developer | 1,696 | 6,623 | 39.61 | 6,623 | 0 | 0 |
| Year_of_Release | 39 | 269 | 1.61 | 0 | 0 | 269 |
| Publisher | 580 | 54 | 0.32 | 0 | 0 | 54 |
| Name | 11,562 | 2 | 0.01 | 2 | 0 | 0 |
| Genre | 12 | 2 | 0.01 | 2 | 0 | 0 |
| NA_Sales | 402 | 0 | 0.00 | 0 | 0 | 0 |
| Platform | 31 | 0 | 0.00 | 0 | 0 | 0 |
| JP_Sales | 244 | 0 | 0.00 | 0 | 0 | 0 |
| EU_Sales | 307 | 0 | 0.00 | 0 | 0 | 0 |
| Other_Sales | 155 | 0 | 0.00 | 0 | 0 | 0 |
| Global_Sales | 629 | 0 | 0.00 | 0 | 0 | 0 |

Inferred types: Name/Platform/Genre/Publisher/Developer/Rating are strings
(31 platforms, 12 genres, 579 named publishers); Year_of_Release is a year with
269 `N/A`; sales are floats in millions; Critic_Score is an integer 0–100
(Metascore); User_Score is a float 0–10 or the string `tbd` (2,425 rows) or
blank (6,704 rows) — all treated as explicit nulls, never zeros. Publisher is
`N/A` on 54 rows and `Unknown` on a further 201. Developer (39.6% missing) and
Rating (40.5%) are too incomplete for headline breakdowns.

### Duplicates, ports, casing

- Exact duplicate rows: **0**.
- Repeated title/platform keys: **4 groups, 8 rows** (Madden NFL 13 PS3;
  Need for Speed: Most Wanted PC and X360; Sonic the Hedgehog PS3). Inspection
  shows different release years carrying identical scores (NFS 2005 vs 2012),
  i.e. title-only join collisions across reboots/remasters rather than literal
  duplicates. SimCity (PC, 1988) likewise carries SimCity (2013)'s scores.
- **2,807 titles appear on multiple platforms** (ports), up to 10 platforms per
  title; the unit of analysis is a title-platform release. Title-level claims
  must aggregate or cluster by title.
- No casing-variant keys in Name/Platform/Genre/Publisher/Developer/Rating;
  29 titles and 2 publishers have leading/trailing whitespace (trimmed).
  2 rows have blank Name and Genre.
- Dates: no month/quarter exists in the source, so cohorts are year, decade
  and era only. Years run 1980–2020 but 2017 has 3 rows and 2020 has 1 in a
  Dec-2016 dataset — flagged as join leakage and excluded from era claims.

### Derived fields

`user_score_100`, `score_gap`, `abs_score_gap`, era cohorts
(≤1999, 2000–04, 2005–09, 2010–14, 2015+), and `review_volume_tier`
(<10, 10–19, 20–49, 50–99, 100–499, 500+ user reviews).

## 3. EDA Findings by Dimension

### Distributions and outliers

| measure | n | mean | median | sd | q1 | q3 | iqr | min | max | skew | outliers | outlier_pct |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Metascore | 8,137.00 | 68.97 | 71.00 | 13.94 | 60.00 | 79.00 | 19.00 | 13.00 | 98.00 | -0.61 | 83.00 | 1.02 |
| User Score (0–100) | 7,590.00 | 71.25 | 75.00 | 15.00 | 64.00 | 82.00 | 18.00 | 0.00 | 97.00 | -1.25 | 286.00 | 3.77 |
| score_gap (Meta−User) | 7,017.00 | -1.57 | -2.00 | 12.96 | -9.00 | 5.00 | 14.00 | -62.00 | 66.00 | 0.35 | 283.00 | 4.03 |
| abs_score_gap | 7,017.00 | 9.86 | 8.00 | 8.56 | 3.00 | 14.00 | 11.00 | 0.00 | 66.00 | 1.44 | 216.00 | 3.08 |
| Critic_Count | 8,137.00 | 26.36 | 21.00 | 18.98 | 12.00 | 36.00 | 24.00 | 3.00 | 113.00 | 1.16 | 251.00 | 3.08 |
| User_Count | 7,590.00 | 162.23 | 24.00 | 561.28 | 10.00 | 81.00 | 71.00 | 4.00 | 10,665.00 | 9.03 | 1,080.00 | 14.23 |
| Global_Sales (m) | 16,719.00 | 0.53 | 0.17 | 1.55 | 0.06 | 0.47 | 0.41 | 0.01 | 82.53 | 17.38 | 1,892.00 | 11.32 |
| NA_Sales (m) | 16,719.00 | 0.26 | 0.08 | 0.81 | 0.00 | 0.24 | 0.24 | 0.00 | 41.36 | 18.77 | 1,687.00 | 10.09 |
| EU_Sales (m) | 16,719.00 | 0.15 | 0.02 | 0.50 | 0.00 | 0.11 | 0.11 | 0.00 | 28.96 | 18.85 | 2,061.00 | 12.33 |
| JP_Sales (m) | 16,719.00 | 0.08 | 0.00 | 0.31 | 0.00 | 0.04 | 0.04 | 0.00 | 10.22 | 11.21 | 2,434.00 | 14.56 |
| Other_Sales (m) | 16,719.00 | 0.05 | 0.01 | 0.19 | 0.00 | 0.03 | 0.03 | 0.00 | 10.57 | 24.59 | 2,243.00 | 13.42 |
| Year | 16,450.00 | 2,006.49 | 2,007.00 | 5.88 | 2,003.00 | 2,010.00 | 7.00 | 1,980.00 | 2,020.00 | -0.97 | 305.00 | 1.85 |

Both score distributions are left-skewed (Metascore skew −0.61, User −1.25)
with modes in the 70–75 (Metascore) and 80–85 (User) bins and a long low tail;
there is no clear bimodality, just a low-score shoulder. IQR fences
(Metascore 31.5–107.5; User 37–109) flag only low-side outliers — 83 (1.0%)
and 286 (3.8%) — because the upper fences exceed the scale. These are poorly
received games, not errors to delete. Gap outliers: 283 rows (4.0%) outside
−30 to +26. Rounding heaping is weak: only 9.8% of Metascores are multiples
of 5 and 5.3% of raw User Scores are integers, below uniform-digit baselines;
modes are 70 (256 rows) and 7.8 (324 rows).

Thin samples vs consensus: median User_Count is 24 and 43.7% of user-scored
rows have <20 reviews. Of 304 rows with User Score ≥90, 98 rest on <20 user
reviews and only 38 on 500+. Any “best games” ranking without a review floor
mostly ranks small samples.

Most divergent rows (score_gap = Metascore − User):

| Name | Platform | year | Genre | Publisher | metascore | user100 | score_gap | User_Count_n | Critic_Count_n |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Thrillville: Off the Rails | PSP | 2,007 | Strategy | LucasArts | 72 | 6 | 66 | 24 | 7 |
| Shrek Swamp Kart Speedway | GBA | 2,002 | Racing | TDK Mediactive | 27 | 89 | -62 | 19 | 5 |
| Company of Heroes 2 | PC | 2,013 | Strategy | THQ | 80 | 21 | 59 | 6,157 | 82 |
| Call of Duty: Modern Warfare 3 | PS3 | 2,011 | Shooter | Activision | 88 | 32 | 56 | 5,234 | 39 |
| Call of Duty: Modern Warfare 3 | X360 | 2,011 | Shooter | Activision | 88 | 34 | 54 | 8,713 | 81 |
| Call of Duty: Modern Warfare 3 | PC | 2,011 | Shooter | Activision | 78 | 25 | 53 | 5,664 | 26 |
| Thrillville: Off the Rails | PS2 | 2,007 | Strategy | LucasArts | 70 | 17 | 53 | 30 | 11 |
| Antz Extreme Racing | XB | 2,002 | Racing | Empire Interactive | 35 | 87 | -52 | 10 | 4 |
| Call of Duty: Modern Warfare 3 | Wii | 2,011 | Shooter | Activision | 70 | 18 | 52 | 442 | 16 |
| Football Manager Live | PC | 2,009 | Sports | Sega | 82 | 31 | 51 | 45 | 23 |

### Temporal trends

| era | rows | meta_miss | user_miss | med_meta | med_user | med_gap | med_abs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ≤1999 | 1,976 | 95.1 | 95.3 | 84.0 | 86.0 | 0.0 | 4.5 |
| 2000–04 | 3,198 | 29.9 | 42.7 | 71.0 | 81.0 | -5.0 | 8.0 |
| 2005–09 | 5,995 | 44.4 | 49.3 | 69.0 | 74.0 | -3.0 | 7.0 |
| 2010–14 | 4,169 | 55.5 | 53.5 | 73.0 | 70.0 | 2.0 | 7.0 |
| 2015+ | 1,112 | 58.9 | 49.7 | 74.0 | 70.0 | 2.0 | 8.0 |

Release volume peaks in 2008–09 (1,427/1,426 rows) and falls after 2011 —
a sales-list/coverage regime change as much as an industry one. Median gap
moves from −5 (2000–04) to +2 (2010+): early matched rows are player-favored,
later rows mildly critic-favored, consistent with user-score inflation
cooling and/or controversy accumulating on high-profile releases. Pre-2000
medians (Metascore 84) rest on ~5% of rows and should not be read as a golden age.

### Genre and platform

| group | rows | share_pct | meta_n | med_meta | q1_meta | q3_meta | med_user | med_gap | med_abs | user_miss | user_vol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sports | 2,348 | 14.0 | 1,194 | 75.0 | 64.0 | 82.0 | 74.0 | 3.0 | 8.0 | 53.0 | 45,849.0 |
| Role-Playing | 1,500 | 9.0 | 737 | 74.0 | 65.0 | 82.0 | 78.0 | -3.0 | 7.0 | 50.5 | 238,315.0 |
| Strategy | 683 | 4.1 | 302 | 73.0 | 65.0 | 80.0 | 78.0 | -1.0 | 7.0 | 54.5 | 61,025.0 |
| Shooter | 1,323 | 7.9 | 944 | 73.0 | 61.0 | 81.0 | 74.0 | 0.0 | 7.0 | 30.2 | 346,110.0 |
| Fighting | 849 | 5.1 | 409 | 72.0 | 61.0 | 80.0 | 76.0 | -3.0 | 8.0 | 53.0 | 25,907.0 |
| Puzzle | 580 | 3.5 | 224 | 70.0 | 60.8 | 76.0 | 75.0 | -1.0 | 5.0 | 77.9 | 4,160.0 |
| Simulation | 874 | 5.2 | 352 | 70.0 | 62.0 | 77.0 | 75.0 | -3.0 | 8.0 | 60.6 | 28,434.0 |
| Misc | 1,750 | 10.5 | 523 | 69.0 | 58.5 | 77.0 | 71.0 | -1.0 | 7.0 | 74.9 | 13,659.0 |
| Racing | 1,249 | 7.5 | 742 | 69.0 | 59.0 | 79.0 | 74.0 | -1.0 | 8.0 | 48.7 | 44,468.0 |
| Platform | 888 | 5.3 | 497 | 69.0 | 59.0 | 77.0 | 77.0 | -4.0 | 7.0 | 51.8 | 46,707.0 |
| Action | 3,370 | 20.2 | 1,890 | 68.0 | 57.0 | 77.0 | 74.0 | -3.0 | 8.0 | 45.7 | 345,668.0 |
| Adventure | 1,303 | 7.8 | 323 | 66.0 | 57.0 | 76.0 | 76.0 | -6.0 | 8.0 | 77.0 | 31,023.0 |

Sports has the highest median Metascore (75) but a critic-favored +3 gap;
Adventure is lowest (66) with the most player-favored gap (−6) — while 77.0%
of Adventure rows lack a User Score, so its gap describes a small matched
subset. Shooter/Action dominate user-review volume (~346k each); Puzzle has
the least (4,160) and 77.9% user missingness.

Largest platforms:

| group | rows | share_pct | meta_n | med_meta | med_user | med_gap | user_miss | user_vol |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| PS2 | 2,161 | 12.9 | 1,298 | 70.0 | 80.0 | -7.0 | 42.6 | 54,186.0 |
| DS | 2,152 | 12.9 | 717 | 66.0 | 74.0 | -4.0 | 76.0 | 15,764.0 |
| PS3 | 1,331 | 8.0 | 820 | 73.0 | 71.0 | 3.0 | 34.1 | 180,567.0 |
| Wii | 1,320 | 7.9 | 585 | 65.0 | 71.5 | -5.0 | 57.6 | 29,749.0 |
| X360 | 1,262 | 7.5 | 916 | 71.0 | 70.0 | 1.0 | 23.5 | 180,793.0 |
| PSP | 1,209 | 7.2 | 462 | 68.0 | 75.0 | -4.0 | 65.2 | 12,808.0 |
| PS | 1,197 | 7.2 | 200 | 73.5 | 83.0 | -4.0 | 86.5 | 11,964.0 |
| PC | 974 | 5.8 | 715 | 78.0 | 75.0 | 3.0 | 20.9 | 473,781.0 |
| XB | 824 | 4.9 | 725 | 72.0 | 80.0 | -4.0 | 28.9 | 14,216.0 |
| GBA | 822 | 4.9 | 438 | 69.0 | 80.0 | -6.0 | 69.0 | 5,856.0 |
| GC | 556 | 3.3 | 448 | 70.0 | 79.5 | -6.0 | 34.2 | 13,084.0 |
| 3DS | 520 | 3.1 | 168 | 68.0 | 71.0 | -2.0 | 66.5 | 16,041.0 |
| PSV | 432 | 2.6 | 120 | 71.0 | 76.0 | -4.0 | 66.9 | 13,776.0 |
| PS4 | 393 | 2.4 | 252 | 73.0 | 70.0 | 3.0 | 34.6 | 133,166.0 |
| N64 | 319 | 1.9 | 0 | — | — | — | 100.0 | 0.0 |

Among platforms with ≥100 scored rows, PC has the highest median Metascore
(78) and low missingness (20.9%); DS/Wii sit at 66/65 with heavy missingness.
Dreamcast's 88 rests on 14 scored rows — exactly the rare-category distortion
the counts are there to prevent. N64 contributes 319 sales rows and zero scores.

### Publisher concentration

579 named publishers; top 5 = 30.7% of rows, top 10 = 49.9%, top 20 = 65.5%
(HHI ≈ 308 on row shares — unconcentrated by antitrust standards, but output
is still dominated by a familiar head). Median-score rankings require
≥20 Metascored rows; blank/N/A/Unknown excluded.

Top 10 by median Metascore:

| group | rows | meta_n | med_meta | med_user | med_gap | user_miss | user_vol |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Atlus | 67 | 26 | 80.0 | 84.0 | -3.0 | 62.7 | 3,110.0 |
| Microsoft Game Studios | 191 | 147 | 79.0 | 78.0 | 2.0 | 23.6 | 55,587.0 |
| PQube | 45 | 25 | 78.0 | 78.0 | -2.0 | 31.1 | 884.0 |
| Take-Two Interactive | 422 | 294 | 77.0 | 75.0 | 4.0 | 28.4 | 109,772.0 |
| Electronic Arts | 1,356 | 1,029 | 77.0 | 74.0 | 2.0 | 24.3 | 169,765.0 |
| Bethesda Softworks | 76 | 52 | 76.0 | 69.5 | 6.0 | 23.7 | 56,116.0 |
| Nintendo | 706 | 310 | 76.0 | 81.0 | -3.0 | 58.4 | 58,157.0 |
| Square Enix | 236 | 140 | 75.5 | 75.0 | 1.0 | 39.8 | 40,215.0 |
| Codemasters | 150 | 121 | 75.0 | 71.0 | 5.0 | 22.7 | 8,250.0 |
| Sony Computer Entertainment | 687 | 349 | 75.0 | 79.0 | -2.0 | 52.4 | 88,341.0 |

Bottom 10 by median Metascore:

| group | rows | meta_n | med_meta | med_user | med_gap | user_miss | user_vol |
| --- | --- | --- | --- | --- | --- | --- | --- |
| BAM! Entertainment | 35 | 20 | 54.5 | 68.0 | -9.5 | 68.6 | 78.0 |
| Zoo Digital Publishing | 104 | 47 | 55.0 | 76.0 | -13.5 | 70.2 | 381.0 |
| Majesco Entertainment | 92 | 44 | 55.5 | 66.5 | -3.0 | 71.7 | 331.0 |
| Global Star | 39 | 33 | 57.0 | 77.0 | -8.5 | 41.0 | 264.0 |
| TDK Mediactive | 36 | 27 | 57.0 | 71.0 | -10.0 | 38.9 | 219.0 |
| SouthPeak Games | 37 | 26 | 58.0 | 73.0 | -7.0 | 43.2 | 687.0 |
| Crave Entertainment | 71 | 20 | 60.0 | 70.0 | -6.0 | 81.7 | 294.0 |
| D3Publisher | 184 | 47 | 61.0 | 70.0 | -5.5 | 76.1 | 955.0 |
| Empire Interactive | 53 | 41 | 63.0 | 73.0 | -8.0 | 47.2 | 948.0 |
| Deep Silver | 121 | 84 | 64.0 | 63.0 | 0.0 | 33.9 | 16,760.0 |

Review-volume leaders are Electronic Arts (169,765 user reviews), Activision
(121,404), Take-Two Interactive (109,772), Sony Computer Entertainment
(88,341) and Ubisoft (85,994). Bethesda is the concentration outlier: 76 rows,
56,116 user reviews, median gap +6.

### Review-volume tiers

| tier | n | med_gap | med_abs | extreme30 | med_meta | med_user |
| --- | --- | --- | --- | --- | --- | --- |
| <10 | 1,512 | -5.0 | 10.0 | 3.4 | 64.0 | 70.0 |
| 10–19 | 1,361 | -5.0 | 9.0 | 3.2 | 69.0 | 75.0 |
| 20–49 | 1,653 | -4.0 | 7.0 | 2.0 | 72.0 | 76.0 |
| 50–99 | 852 | -1.0 | 7.0 | 1.8 | 75.5 | 76.5 |
| 100–499 | 1,102 | 2.0 | 5.0 | 2.9 | 80.0 | 77.0 |
| 500+ | 537 | 7.0 | 8.0 | 9.6 | 86.0 | 79.0 |

Median Metascore rises with tier (64 → 86) while median User Score rises less
(70 → 79), flipping the gap sign. |gap| is U-shaped: high at tiny samples
(noise/small-N), lowest at 100–499 (median 5), then extreme-gap share jumps
to 9.6% at 500+ (controversy). One filter cannot fix both ends.

### Correlations

Pearson (pairwise-complete):

| variable | Year | Metascore | User100 | Gap | |Gap| | CriticCt | UserCt | GlobalSales |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Year | 1.00 | 0.01 | -0.27 | 0.27 | 0.01 | 0.22 | 0.18 | -0.08 |
| Metascore | 0.01 | 1.00 | 0.58 | 0.43 | -0.27 | 0.43 | 0.26 | 0.25 |
| User100 | -0.27 | 0.58 | 1.00 | -0.49 | -0.24 | 0.19 | 0.03 | 0.09 |
| Gap | 0.27 | 0.43 | -0.49 | 1.00 | -0.02 | 0.20 | 0.26 | 0.16 |
| |Gap| | 0.01 | -0.27 | -0.24 | -0.02 | 1.00 | -0.17 | 0.09 | -0.01 |
| CriticCt | 0.22 | 0.43 | 0.19 | 0.20 | -0.17 | 1.00 | 0.36 | 0.30 |
| UserCt | 0.18 | 0.26 | 0.03 | 0.26 | 0.09 | 0.36 | 1.00 | 0.27 |
| GlobalSales | -0.08 | 0.25 | 0.09 | 0.16 | -0.01 | 0.30 | 0.27 | 1.00 |

Spearman:

| variable | Year | Metascore | User100 | Gap | |Gap| | CriticCt | UserCt | GlobalSales |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Year | 1.00 | 0.01 | -0.32 | 0.27 | -0.02 | 0.17 | 0.34 | -0.16 |
| Metascore | 0.01 | 1.00 | 0.54 | 0.48 | -0.28 | 0.44 | 0.48 | 0.39 |
| User100 | -0.32 | 0.54 | 1.00 | -0.41 | -0.13 | 0.20 | 0.18 | 0.15 |
| Gap | 0.27 | 0.48 | -0.41 | 1.00 | -0.18 | 0.20 | 0.32 | 0.22 |
| |Gap| | -0.02 | -0.28 | -0.13 | -0.18 | 1.00 | -0.18 | -0.13 | -0.07 |
| CriticCt | 0.17 | 0.44 | 0.20 | 0.20 | -0.18 | 1.00 | 0.58 | 0.41 |
| UserCt | 0.34 | 0.48 | 0.18 | 0.32 | -0.13 | 0.58 | 1.00 | 0.39 |
| GlobalSales | -0.16 | 0.39 | 0.15 | 0.22 | -0.07 | 0.41 | 0.39 | 1.00 |

Reading: Metascore–User agreement is moderate (0.58/0.54). Gap correlations
with its own components are mechanical. User_Count correlates more with
Metascore (Spearman 0.48) than with User Score (0.18) — attention follows
critic-favored, heavily marketed releases. Global_Sales correlates modestly
with Metascore (Spearman 0.39) and weakly with User Score (0.15); with era,
platform, marketing and coverage confounds, this supports no causal claim in
either direction. Year correlates −0.32 (Spearman) with User Score, largely
the coverage/era mix changing.

## 4. Limitations & Bias Memo

1. **Scraping/coverage gaps.** Rows enter via a VGChartz sales list and need a
   Metacritic title match; 47.9% end with neither score. Missingness is
   structured by era, platform and genre, so complete-case comparisons are
   comparisons of differently-selected subsets. Title-only matching also
   contaminates remakes/reboots (NFS, SimCity).
2. **Review bombing / brigading.** User scores are self-selected and
   manipulable; extreme critic-favored gaps concentrate on very-high-volume
   releases (Diablo III, CoD: Modern Warfare 3, Company of Heroes 2), the
   opposite of small-sample noise. Timing data would be needed to prove
   coordination; the pattern is consistent with it, not proof of it.
3. **Low-sample / small-N inflation.** Median 24 user reviews; top user scores
   are disproportionately thin-sample. Rankings need review floors and
   uncertainty intervals; the dashboard's minimum-review filter exists for this.
4. **Survivorship / delisting.** Poor sellers, digital-only titles, delisted
   games and releases without enough critic reviews are absent or unscored.
   The estimand is “listed, matched and scored title-platform releases circa
   Dec 2016.” Nothing here describes all games, current Metacritic, or causal
   effects of scores on sales (or sales on scores). All findings are descriptive.

## 5. Complete Package & Run Instructions

The package contains three deliverables plus the machine-readable summary:

| File | What it is |
|---|---|
| `eda_metacritic.py` | Reproducible pandas/numpy pipeline: cleaning, normalization, EDA, JSON/CSV export, optional HTML embedding |
| `index.html` | Single-file interactive gaming analytics portal (data embedded; Chart.js via CDN) |
| `metacritic_eda_report.md` | This structured analytical report |
| `summary.json` | Compact JSON summary exported by the pipeline |

### Python pipeline

```bash
pip install pandas numpy
python3 eda_metacritic.py path/to/metacritic.csv --outdir eda_output
# -> eda_output/summary.json, records.json, temporal/era/genre/platform/
#    publisher/tiers/divergent CSVs, corr_pearson.csv, corr_spearman.csv

# Regenerate the portal with fresh data embedded (no CORS, works on file://):
python3 eda_metacritic.py path/to/metacritic.csv --outdir eda_output \
    --template index_template.html --html-out index.html
```

The pipeline treats `TBD`/`tbd`/N/A/blank User Scores as `NaN`, standardizes
0–10 user scores to 0–100, derives `score_gap = metascore − user_score_100`,
`abs_score_gap`, era/decade cohorts and log-spaced `review_volume_tier`, flags
missing/out-of-range years (269 missing, 4 out of range in this dataset), and
audits exact duplicates (0), title/platform repeat keys (4 groups), ports
(2,807 multi-platform titles) and casing/whitespace inconsistencies.

### Interactive portal (`index.html`)

Open it directly in a browser (`file://`) — zero build step. Chart.js loads
from CDN, so charts need internet; KPIs, tables, explorer, compare, favorites
and news still render offline with a graceful chart-unavailable message.
Features:

- **Trilingual UI (EN / Bahasa Indonesia / 繁體中文)** — navbar toggle
  re-translates navigation, KPIs, filters, chart titles, table headers,
  methodology, bias callouts and news UI without reloading.
- **Overview KPI strip + sample tournament ticker** (placeholder, labelled).
- **EDA dashboard** — platform/genre/year/minimum-review/search filters driving
  Chart.js histogram, Metascore-vs-User scatter with parity line and rich
  tooltips, median-gap-by-genre/platform bars (IQR in tooltips), release-volume
  + median-score time series, and a Pearson/Spearman correlation matrix.
- **Game explorer** — sortable top/bottom/most-divergent table, CSV/JSON
  export of filtered rows, ★ bookmarks persisted in `localStorage`, and a
  **Compare 2 Games** head-to-head widget.
- **Esports & gaming news hub** — 8 curated/sample article cards (Esports,
  Tournaments, Patch Notes, Industry, Reviews) with category pills, search,
  reading-time badges and a modal reader, in all three languages. This is
  sample editorial content, clearly distinguished from the real CSV data.
- **Data quality & methodology** — schema table, missingness bars,
  duplicate/normalization log and bias callouts in-portal.
- Dark slate esports theme with neon accents, dark/light toggle, responsive
  layout, no external images.
- **Animations & micro-interactions (60fps, `prefers-reduced-motion` respected):**
  animated gradient-mesh + canvas particle hero, count-up KPI counters,
  staggered IntersectionObserver scroll-reveal, card lift/neon-glow hovers,
  news-thumbnail zoom, button press feedback, pause-on-hover ticker marquee,
  Chart.js entry animations on filter change, slide-in compare drawer with
  animated comparison bars, fade+scale article modal, animated missingness bars.
- **News cover art:** every card carries a 16:9 thematic cover (cyberpunk arena,
  tournament trophy, controller, telemetry HUD, review motifs) as embedded
  inline-SVG data-URI illustrations — zero broken images offline — with
  category badge overlay, date, reading time, and the same hero image in the
  article reader modal.

Swap datasets either with the in-portal CSV picker (same column names;
re-normalizes client-side) or by re-running the Python pipeline with
`--template/--html-out` as above.

### Verification performed

- Pipeline run on the analyzed CSV reproduces: 16,719 × 16, both-scores
  7,017, medians 71 / 75 / −2, 11,561 unique titles, year flags
  ok 16,446 / missing 269 / out-of-range 4.
- `index.html` was generated by that pipeline run (template injection), its
  JavaScript passes `node --check`, and a DOM-stub smoke test confirms
  4 Chart.js charts instantiate, KPIs read 16,719 / 11,561 / 42.0% / 71 / 75 / −2,
  8 news cards with SVG data-URI covers render, and EN→ID→ZH switching re-renders translated UI.
