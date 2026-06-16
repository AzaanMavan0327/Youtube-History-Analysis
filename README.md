# YouTube Watch History Analysis

A data analysis of 7 years of personal YouTube watching habits — May 2019 to April 2026, 10,054 watched videos across 2,170 channels.

Built with pandas, seaborn, matplotlib, and the YouTube Data API.

## Headline findings

- **62.5% of my watching is Gaming.** Five categories cover 95% of my views.
- **My peak watching hour is 7am on weekdays.** Most YouTube users peak in the evening — I don't.
- **All my top 15 channels were discovered in the first 6 weeks** of my YouTube history. Habits locked in fast and persisted for years.
- **Only ~10% of my watches are clearly algorithm-driven** by same-channel autoplay. I'm a high-variety channel-hopper.
- **25% of my sessions are binges (10+ videos).** My longest single session: 83 videos.

## Selected visualizations

### When I watch (hour x day-of-week)

![Hour x day heatmap](images/hour_day_heatmap.png)

A strong morning-on-weekdays pattern. Wednesday 7am is my single most active hour (186 watches over 7 years). Almost no overnight viewing.

### Top channels

![Top 10 channels](images/top_10_channels.png)

Heavily gaming-focused: 7 of my top 10 are gaming creators (Stampylonghead, Ali-A, Lachlan, LazarBeam, etc.). Despite that, my top channel is only 3.2% of total views — overall watching is much more spread out than the top 10 alone suggests.

### Category mix

![Categories](images/categories.png)

Gaming dominates at 62.5%. Entertainment and Film & Animation together add another 24%. The remaining ~13% spreads across all other categories.

## The 5 questions this notebook answers

1. **When do I watch?** Hour-of-day and day-of-week patterns
2. **Which channels dominate my time?** Top 10 overall, top 5 per year, and a discovery timeline
3. **Algorithm vs. deliberate watching:** how much of my viewing is autoplay-driven?
4. **What categories?** Using the YouTube Data API to enrich my data with category information
5. **What triggers binges?** When I watch 10+ videos in a session, what kicks them off?

## How it works

### Data source

YouTube exports watch history as JSON via [Google Takeout](https://takeout.google.com). The export contains the title, URL, channel info, and timestamp for every video watched. It does **not** include video category, duration, or view count — those required a separate API call.

### Pipeline

1. **Load and explore** — load the raw JSON into a pandas DataFrame
2. **Clean** — parse timestamps (handling mixed ISO 8601 formats), extract channel names and video IDs from nested fields, drop ads and removed videos (~20% of raw entries)
3. **Enrich** — fetch metadata for 8,176 unique videos from the YouTube Data API v3 (category, duration, view counts)
4. **Analyze** — answer the 5 driving questions with aggregations and visualizations
5. **Visualize** — heatmaps, bar charts, stacked bars, scatter plots

### Notable design decisions

- **Caching API responses to disk** so repeated runs don't re-fetch (saves API quota and time)
- **Defining "sessions" by 30-min inactivity gaps** — industry-standard cutoff that survives short interruptions but separates genuinely distinct viewing sessions
- **Using "lift" (binge-starter % minus overall %) to find binge triggers** rather than raw counts, since raw counts would just surface the most-watched categories regardless of triggering
- **Being honest about what the algorithm analysis can and can't measure** — same-channel autoplay is only one form of algorithmic influence; cross-channel homepage recommendations are also algorithmic but indistinguishable from deliberate choices in this data

## Reproducing this analysis on your own data

1. Request your YouTube data from [Google Takeout](https://takeout.google.com) (select "YouTube and YouTube Music" → "history" → JSON format)
2. Extract `watch-history.json` and place it in `data/raw/`
3. Get a YouTube Data API key from [Google Cloud Console](https://console.cloud.google.com/) (free, 10,000 daily quota units)
4. Copy `.env.example` to `.env` and add your API key
5. Create a virtual environment and install dependencies:
   - python -m venv venv
   - venv\Scripts\activate
   - pip install -r requirements.txt
6. Open `notebooks/analysis.ipynb` and run all cells

**Note:** the `data/` folder is gitignored. Watch history is personally revealing — recommendations algorithms, late-night habits, embarrassing rabbit holes. Keep your own data local.

## Tech stack

Python 3.14, pandas, numpy, matplotlib, seaborn, Jupyter, Google YouTube Data API v3, python-dotenv.