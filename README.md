# How Do NOAA's Bluesky Accounts Differ in What and When They Post?

**Author:** Luke Carrano

## Summary

NNOAA runs several verified accounts on Bluesky under its own .gov domain. This project asks how two of them, the National Weather Service (nws.noaa.gov) and NOAA Communications (noaacomms.noaa.gov), differ in how often they post, which days and hours they post, and how much they rely on images and video, and how those differences relate to how many reposts their posts get. I collect the public posts from the Bluesky API and compare the accounts. I also collected NOAA Climate (climate.noaa.gov), but it had no posts in 2026, so it is not in the analysis.

## Data

**Source:** Bluesky's public API (`https://public.api.bsky.app/xrpc/`), using `getProfiles` and `getAuthorFeed`. It needs no account or key. The three accounts are `nws.noaa.gov`, `climate.noaa.gov` and `noaacomms.noaa.gov`. NOAA's main account is left out because its `noaa.gov` handle did not resolve when I collected (Bluesky's API returned an error for it). Each handle is a .gov domain and each account is verified by Bluesky, which is how I know they belong to NOAA.

**When collected:** 2026-11-09 (UTC). The collection covers posts from 2026-01-01 up to that date.

**How many records:** 836 posts in the cleaned data (nws.noaa.gov 780, noaacomms.noaa.gov 56, climate.noaa.gov 0). Before cleaning there were 954 items in the raw feeds.

**What is in the repo:** the collection and cleaning code (`collect_data.py` and `clean_data.py`), a 20-row sample of the cleaned data (`data/sample_posts_clean.csv`), and a data dictionary (`data_dictionary.md`).

**What is left out and why:**
- `local_data/raw/` (the raw JSON from the API). It is large, it includes reposts of other people's posts which could be private people, and the API terms and the platform's data can change, so it is better to rerun the collection than to republish it.
- `local_data/clean/posts_clean.csv` (the full cleaned table). It is only public agency posts, but I kept it out so the repo stays small and everything can be rebuilt from the code. The sample shows the format.
- No private people's posts are in the cleaned data. Reposts and replies are filtered out.

**Politeness:** every request sends a User-Agent with my contact email and the script waits 1 second between requests.

## Methods

I collected original posts from the Bluesky public API for nws.noaa.gov and noaacomms.noaa.gov (climate.noaa.gov had no 2026 posts), keeping only posts from January 1, 2026 onward and excluding reposts. I converted post times to US Eastern time and counted posts per month, per weekday and per hour for each account. I also calculated the share of posts with an image or video, and the median likes and reposts per post. All steps are in analysis.ipynb, which runs top to bottom, and the figures are saved in the figures folder.

## Findings

Between January 1 and November 8, 2026, noaacomms.noaa.gov posted 56 times and nws.noaa.gov posted 780 times. climate.noaa.gov had no posts in this period, so the comparison is between the accounts above.

- **noaacomms.noaa.gov**: most posts on Thursdays, busiest hour 11:00 Eastern, 14% of posts have an image or video, median 2 reposts and 7 likes per post.
- **nws.noaa.gov**: most posts on Fridays, busiest hour 10:00 Eastern, 96% of posts have an image or video, median 20 reposts and 82 likes per post.

These results are descriptive and preliminary. The National Weather Service posts get more reposts at the median (20 compared with 2) and nearly all of them carry an image or video (96% compared with 14%), but the data cannot separate that from the size of each account's audience, so it does not show that images or video cause more reposts. Counts of likes and reposts are a snapshot from the collection date, and the data cannot show why one account posts differently from another.

![Posts per month](figures/posts_per_month.png)

*Figure 1. Number of posts per month for each NOAA account, from December 31, 2025 (Eastern time) through November 8, 2026. The December 2025 bar is one National Weather Service post made on December 31 Eastern time, which is already January 1 in UTC. November is a partial month.*

![Posts by hour](figures/posts_by_hour.png)

*Figure 2. Share of each account's posts made in each hour of the day, in US Eastern time.*

## Ethics

- **Terms and access:** I collected data from Bluesky's public API (public.api.bsky.app) using its documented read-only endpoints. I did not scrape the bsky.app website, so the website's robots.txt rules were not involved. No login or key was used.
- **Polite requests:** every request sends a User-Agent with the project name and my university email, and the script waits 1 second between requests.
- **Personal information:** I only collected posts from three public accounts that represent a federal agency (nws.noaa.gov, climate.noaa.gov and noaacomms.noaa.gov). Reposts and replies were filtered out so that no private person's posts are in the data. The data has no private individuals' handles or posts.
- **What I kept out of the repo:** the raw API responses (large, and they contain the filtered reposts) and the full cleaned table. The repo has a 20-row sample of public agency posts.

## How to reproduce

1. Install the packages: `pip install requests pandas matplotlib`
2. Open `collect_data.py` and change the email in `HEADERS` to your own.
3. Collect the raw data: `python collect_data.py`. This saves raw JSON to `local_data/raw/`.
4. Clean it: `python clean_data.py`. This writes the full table to `local_data/clean/posts_clean.csv` and a 20-row sample to `data/sample_posts_clean.csv`.
5. Open `analysis.ipynb` in Jupyter and run all cells. It reads `local_data/clean/posts_clean.csv`, prints the tables, and saves the two figures to `figures/`.

`local_data/` is not in the repo, so you have to run steps 3 and 4 first. Your counts will differ from mine because the accounts keep posting. My results use data collected on 2026-11-09.
