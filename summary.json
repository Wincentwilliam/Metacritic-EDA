#!/usr/bin/env python3
"""
eda_metacritic.py — reproducible Metacritic video-game EDA pipeline.

Usage
-----
    python3 eda_metacritic.py path/to/metacritic.csv [--outdir output]
    python3 eda_metacritic.py data.csv --template index_template.html --html-out index.html

What it does
------------
1. Ingests a Metacritic-style CSV (expected columns: Name, Platform,
   Year_of_Release, Genre, Publisher, NA/EU/JP/Other/Global_Sales,
   Critic_Score, Critic_Count, User_Score, User_Count, Developer, Rating).
2. Cleans/normalizes:
   - trims whitespace in string columns (raw values preserved in the audit);
   - User Score "TBD"/"tbd"/N/A/blank -> NaN (explicit nulls, never zeros),
     then standardizes 0-10 user scores to 0-100 (`user_score_100`);
   - parses release year, flags invalid/out-of-range years, and derives
     decade + era cohorts (the source has no month, so no quarter cohort);
   - derived fields: `score_gap = metascore - user_score_100`
     (positive = critic-favored, negative = player-favored),
     `abs_score_gap`, and log-spaced `review_volume_tier` from User_Count.
3. Computes EDA: dimensions, exact missingness, duplicate/port audit,
   descriptive statistics (count/mean/median/IQR/min/max/skewness/IQR
   outliers), temporal/genre/platform/publisher breakdowns, publisher
   concentration, Pearson + Spearman correlations, review-volume tiers,
   and most-divergent titles.
4. Exports compact JSON (`summary.json`, `records.json`) plus aggregate CSVs.
   With --template/--html-out it also embeds the JSON into an HTML template
   (placeholders __RECORDS__ and __SUMMARY__) so the dashboard works from
   file:// with no CORS issues.

Dependencies: pandas, numpy. No network access.
"""
from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path

import numpy as np
import pandas as pd

NULL_TOKENS = {"", "tbd", "n/a", "na", "null", "none", "-", "--"}
EXPECTED_COLUMNS = [
    "Name", "Platform", "Year_of_Release", "Genre", "Publisher",
    "NA_Sales", "EU_Sales", "JP_Sales", "Other_Sales", "Global_Sales",
    "Critic_Score", "Critic_Count", "User_Score", "User_Count",
    "Developer", "Rating",
]


def to_numeric(series: pd.Series) -> pd.Series:
    """Coerce to float, treating TBD/N/A/blank tokens as NaN."""
    cleaned = series.astype("string").str.strip()
    cleaned = cleaned.mask(cleaned.str.lower().isin(NULL_TOKENS))
    return pd.to_numeric(cleaned, errors="coerce")


def describe(s: pd.Series) -> dict:
    """Count/mean/median/IQR/min/max/skewness + IQR-fence outlier count."""
    s = s.dropna()
    if s.empty:
        return {k: None for k in ("n", "mean", "median", "sd", "q1", "q3", "iqr",
                                  "min", "max", "skew", "outliers", "outlier_pct", "lo", "hi")}
    q1, med, q3 = s.quantile([0.25, 0.5, 0.75])
    iqr = q3 - q1
    lo, hi = q1 - 1.5 * iqr, q3 + 1.5 * iqr
    out = int(((s < lo) | (s > hi)).sum())
    return {
        "n": int(len(s)), "mean": float(s.mean()), "median": float(med),
        "sd": float(s.std()), "q1": float(q1), "q3": float(q3), "iqr": float(iqr),
        "min": float(s.min()), "max": float(s.max()), "skew": float(s.skew()),
        "outliers": out, "outlier_pct": float(100 * out / len(s)),
        "lo": float(lo), "hi": float(hi),
    }


def clean(raw: pd.DataFrame) -> pd.DataFrame:
    df = raw.copy()
    for c in df.columns:
        df[c] = df[c].astype("string").str.strip()
    df["year"] = to_numeric(df["Year_of_Release"])
    df["metascore"] = to_numeric(df["Critic_Score"])
    df["user_raw"] = to_numeric(df["User_Score"])
    # Standardize to 0-100: if observed max <= 10 the scale is 0-10.
    scale = 10.0 if df["user_raw"].max(skipna=True) <= 10 else 1.0
    df["user_score_100"] = df["user_raw"] * scale
    df["score_gap"] = df["metascore"] - df["user_score_100"]
    df["abs_score_gap"] = df["score_gap"].abs()
    for c in ["NA_Sales", "EU_Sales", "JP_Sales", "Other_Sales", "Global_Sales",
              "Critic_Count", "User_Count"]:
        df[c + "_n"] = to_numeric(df[c])
    df["decade"] = (df["year"] // 10 * 10)
    df["era"] = pd.cut(df["year"], [-np.inf, 1999, 2004, 2009, 2014, np.inf],
                       labels=["≤1999", "2000–04", "2005–09", "2010–14", "2015+"])
    df["review_volume_tier"] = pd.cut(
        df["User_Count_n"], [-1, 9, 19, 49, 99, 499, np.inf],
        labels=["<10", "10–19", "20–49", "50–99", "100–499", "500+"])
    out_of_range = ((df["year"] < 1970) | (df["year"] > 2016)).fillna(False)
    df["year_flag"] = np.where(df["year"].isna(), "missing",
                        np.where(out_of_range, "out_of_range", "ok"))
    return df


def group_summary(df: pd.DataFrame, key: str, min_scored: int = 0) -> pd.DataFrame:
    g = df.groupby(key, dropna=True)
    out = pd.DataFrame({
        "rows": g.size(),
        "meta_n": g["metascore"].count(),
        "user_n": g["user_score_100"].count(),
        "gap_n": g["score_gap"].count(),
        "med_meta": g["metascore"].median(),
        "q1_meta": g["metascore"].quantile(0.25),
        "q3_meta": g["metascore"].quantile(0.75),
        "med_user": g["user_score_100"].median(),
        "med_gap": g["score_gap"].median(),
        "med_abs": g["abs_score_gap"].median(),
        "user_miss": g["user_score_100"].apply(lambda s: 100 * s.isna().mean()),
        "critic_vol": g["Critic_Count_n"].sum(),
        "user_vol": g["User_Count_n"].sum(),
        "sales": g["Global_Sales_n"].sum(),
    }).reset_index().rename(columns={key: "group"})
    out["share_pct"] = 100 * out["rows"] / len(df)
    return out[out["meta_n"] >= min_scored].sort_values("med_meta", ascending=False)


def json_clean(obj):
    if isinstance(obj, dict):
        return {str(k): json_clean(v) for k, v in obj.items()}
    if isinstance(obj, list):
        return [json_clean(v) for v in obj]
    if isinstance(obj, (np.integer,)):
        return int(obj)
    if isinstance(obj, (np.floating, float)):
        return None if np.isnan(obj) else float(obj)
    return obj


def main() -> int:
    ap = argparse.ArgumentParser(description=__doc__.splitlines()[2])
    ap.add_argument("csv", type=Path, help="Input Metacritic CSV")
    ap.add_argument("--outdir", type=Path, default=Path("eda_output"))
    ap.add_argument("--template", type=Path, default=None,
                    help="HTML template containing __RECORDS__/__SUMMARY__")
    ap.add_argument("--html-out", type=Path, default=None,
                    help="Where to write the embedded-data HTML (needs --template)")
    args = ap.parse_args()
    if not args.csv.exists():
        print(f"File not found: {args.csv}", file=sys.stderr)
        return 2

    raw = pd.read_csv(args.csv, dtype=str, keep_default_na=False)
    missing_cols = [c for c in EXPECTED_COLUMNS if c not in raw.columns]
    if missing_cols:
        print(f"Missing expected columns: {missing_cols}\nPresent: {list(raw.columns)}",
              file=sys.stderr)
        return 2
    df = clean(raw)
    args.outdir.mkdir(parents=True, exist_ok=True)

    # --- Audit: missingness, duplicates, ports, casing ---------------------
    missing = []
    for c in raw.columns:
        v = raw[c].astype("string").str.strip()
        m = v.str.lower().isin(NULL_TOKENS)
        missing.append({"column": c, "missing": int(m.sum()),
                        "pct": float(100 * m.mean()), "blank": int((v == "").sum()),
                        "tbd": int((v.str.lower() == "tbd").sum()),
                        "na": int((v.str.lower() == "n/a").sum()),
                        "unique": int(v[~m].nunique())})
    title_key = df["Name"].str.lower().str.replace(r"\s+", " ", regex=True)
    valid = title_key.notna() & (title_key != "")
    ports = (df[valid].groupby(title_key[valid])
             .agg(rows=("Name", "size"), platforms=("Platform", "nunique")))
    dup_keys = df[valid].groupby([title_key[valid], df.loc[valid, "Platform"].str.lower()]).size()
    case = {}
    for c in ["Name", "Platform", "Genre", "Publisher", "Developer", "Rating"]:
        s = raw[c].astype("string")
        stripped = s.str.strip()
        case[c] = {
            "leading_trailing": int((s != stripped).sum()),
            "case_variant_keys": int((stripped.groupby(stripped.str.lower()).nunique() > 1).sum()),
        }
    duplicates = {
        "exact": int(raw.duplicated(keep="first").sum()),
        "title_platform_groups": int((dup_keys > 1).sum()),
        "title_platform_rows": int(dup_keys[dup_keys > 1].sum()),
        "unique_titles": int(title_key[valid].nunique()),
        "multi_row_titles": int((ports["rows"] > 1).sum()),
        "multi_platform_titles": int((ports["platforms"] > 1).sum()),
        "max_platforms": int(ports["platforms"].max()),
        "blank_name": int((df["Name"] == "").sum()),
        "case": case,
        "year_flags": df["year_flag"].value_counts().to_dict(),
    }

    # --- Statistics ---------------------------------------------------------
    stat_cols = {
        "Metascore": "metascore", "User Score (0–100)": "user_score_100",
        "score_gap (Meta−User)": "score_gap", "abs_score_gap": "abs_score_gap",
        "Critic_Count": "Critic_Count_n", "User_Count": "User_Count_n",
        "Global_Sales (m)": "Global_Sales_n", "NA_Sales (m)": "NA_Sales_n",
        "EU_Sales (m)": "EU_Sales_n", "JP_Sales (m)": "JP_Sales_n",
        "Other_Sales (m)": "Other_Sales_n", "Year": "year",
    }
    stats = {k: describe(df[v]) for k, v in stat_cols.items()}

    # --- Breakdowns ---------------------------------------------------------
    temporal = (df.groupby("year")
                .agg(rows=("Name", "size"), meta_n=("metascore", "count"),
                     user_n=("user_score_100", "count"), med_meta=("metascore", "median"),
                     med_user=("user_score_100", "median"), med_gap=("score_gap", "median"))
                .reset_index())
    era = (df.groupby("era", observed=True)
           .agg(rows=("Name", "size"),
                meta_miss=("metascore", lambda s: 100 * s.isna().mean()),
                user_miss=("user_score_100", lambda s: 100 * s.isna().mean()),
                med_meta=("metascore", "median"), med_user=("user_score_100", "median"),
                med_gap=("score_gap", "median"), med_abs=("abs_score_gap", "median"))
           .reset_index())
    genre = group_summary(df[df["Genre"] != ""], "Genre")
    platform = group_summary(df, "Platform")
    pub_df = df[~df["Publisher"].str.lower().isin(NULL_TOKENS | {"unknown"})]
    publisher = group_summary(pub_df, "Publisher", min_scored=20)
    publisher_all = group_summary(pub_df, "Publisher")
    pub_shares = pub_df["Publisher"].value_counts(normalize=True)
    concentration = {
        "publishers": int(pub_df["Publisher"].nunique()),
        "top5_share": float(100 * pub_shares.head(5).sum()),
        "top10_share": float(100 * pub_shares.head(10).sum()),
        "top20_share": float(100 * pub_shares.head(20).sum()),
        "hhi": float((pub_shares ** 2).sum() * 10000),
    }
    tiers = (df.groupby("review_volume_tier", observed=True)
             .agg(n=("score_gap", "count"), med_gap=("score_gap", "median"),
                  med_abs=("abs_score_gap", "median"),
                  extreme30=("abs_score_gap", lambda s: 100 * (s >= 30).mean()),
                  med_meta=("metascore", "median"), med_user=("user_score_100", "median"))
             .reset_index().rename(columns={"review_volume_tier": "tier"}))
    num_cols = ["year", "metascore", "user_score_100", "score_gap", "abs_score_gap",
                "Critic_Count_n", "User_Count_n", "Global_Sales_n",
                "NA_Sales_n", "EU_Sales_n", "JP_Sales_n", "Other_Sales_n"]
    labels = {"year": "Year", "metascore": "Metascore", "user_score_100": "User100",
              "score_gap": "Gap", "abs_score_gap": "|Gap|", "Critic_Count_n": "CriticCt",
              "User_Count_n": "UserCt", "Global_Sales_n": "GlobalSales",
              "NA_Sales_n": "NA", "EU_Sales_n": "EU", "JP_Sales_n": "JP",
              "Other_Sales_n": "Other"}
    pearson = df[num_cols].corr().rename(index=labels, columns=labels)
    spearman = df[num_cols].corr(method="spearman").rename(index=labels, columns=labels)
    divergent = (df.reindex(df["abs_score_gap"].sort_values(ascending=False).index)
                 .head(15)[["Name", "Platform", "year", "Genre", "Publisher", "metascore",
                            "user_score_100", "score_gap", "User_Count_n", "Critic_Count_n"]])
    hist_meta, _ = np.histogram(df["metascore"].dropna(), bins=np.arange(0, 105, 5))
    hist_user, _ = np.histogram(df["user_score_100"].dropna(), bins=np.arange(0, 105, 5))
    high_user = df[df["user_score_100"] >= 90]
    summary = {
        "rows": int(len(df)), "cols": int(len(raw.columns)),
        "columns": list(raw.columns), "stats": stats, "missing": missing,
        "duplicates": duplicates, "concentration": concentration,
        "spikes": {
            "meta_mode": int(df["metascore"].mode().iloc[0]),
            "meta_multiple5_share": float(100 * (df["metascore"] % 5 == 0).mean()),
            "user_integer_share": float(100 * (df["user_raw"] % 1 == 0).mean()),
            "user_mode": float(df["user_raw"].mode().iloc[0]),
        },
        "hist_meta": hist_meta.tolist(), "hist_user": hist_user.tolist(),
        "score_availability": {
            "both": int((df["metascore"].notna() & df["user_score_100"].notna()).sum()),
            "meta_only": int((df["metascore"].notna() & df["user_score_100"].isna()).sum()),
            "user_only": int((df["metascore"].isna() & df["user_score_100"].notna()).sum()),
            "neither": int((df["metascore"].isna() & df["user_score_100"].isna()).sum()),
        },
        "high_user": {
            "n": int(len(high_user)),
            "low_volume_lt20": int((high_user["User_Count_n"] < 20).sum()),
            "high_volume_500": int((high_user["User_Count_n"] >= 500).sum()),
        },
        "audit_note": (
            "Raw User_Score preserved in source CSV; tbd/blank/N/A -> NaN before "
            "x10 normalization. score_gap = metascore - user_score_100."
        ),
    }

    # --- Compact records for the dashboard ----------------------------------
    # [Name, Platform, Year, Genre, Publisher, Metascore, User100, Gap,
    #  CriticCount, UserCount, GlobalSales, Rating, Developer]
    sel = df[["Name", "Platform", "year", "Genre", "Publisher", "metascore",
              "user_score_100", "score_gap", "Critic_Count_n", "User_Count_n",
              "Global_Sales_n", "Rating", "Developer"]]
    records = []
    for r in sel.itertuples(index=False):
        records.append([
            r.Name, r.Platform, None if pd.isna(r.year) else int(r.year),
            r.Genre, r.Publisher,
            None if pd.isna(r.metascore) else float(r.metascore),
            None if pd.isna(r.user_score_100) else float(r.user_score_100),
            None if pd.isna(r.score_gap) else float(r.score_gap),
            None if pd.isna(r.Critic_Count_n) else int(r.Critic_Count_n),
            None if pd.isna(r.User_Count_n) else int(r.User_Count_n),
            float(r.Global_Sales_n), r.Rating, r.Developer,
        ])

    (args.outdir / "summary.json").write_text(json.dumps(json_clean(summary), indent=2))
    (args.outdir / "records.json").write_text(json.dumps(records, separators=(",", ":")))
    for name, frame in [("temporal", temporal), ("era", era), ("genre", genre),
                        ("platform", platform), ("publisher", publisher),
                        ("publisher_all", publisher_all), ("tiers", tiers),
                        ("divergent", divergent)]:
        frame.to_csv(args.outdir / f"{name}.csv", index=False)
    pearson.to_csv(args.outdir / "corr_pearson.csv")
    spearman.to_csv(args.outdir / "corr_spearman.csv")

    if args.template and args.html_out:
        html = (args.template.read_text()
                .replace("__RECORDS__", json.dumps(records, separators=(",", ":")))
                .replace("__SUMMARY__", json.dumps(json_clean(summary))))
        args.html_out.write_text(html)
        print(f"Wrote embedded dashboard: {args.html_out} ({len(html):,} bytes)")

    print(f"Rows {len(df):,} x Cols {len(raw.columns)} | both scores "
          f"{summary['score_availability']['both']:,} | median Metascore "
          f"{stats['Metascore']['median']:.0f} | median User "
          f"{stats['User Score (0–100)']['median']:.0f} | median gap "
          f"{stats['score_gap (Meta−User)']['median']:.0f}")
    print(f"Wrote summary.json, records.json and aggregate CSVs to {args.outdir}/")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
