# How Do NOAA's Bluesky Accounts Differ in What and When They Post?

Luke Carrano
INFO 4617 Web Data Science, Fall 2026
Repository: https://github.com/lukecarrano-eng/noaa-bluesky-posting

## 1. Introduction

Federal agencies use social media to get information to the public quickly. For a weather agency this matters most on the days when something dangerous is coming, but the same accounts also post routine forecasts, news releases and notices for reporters. The National Oceanic and Atmospheric Administration (NOAA) is a useful case because it does not have a single voice online. Different parts of the agency run their own accounts on Bluesky, and each one uses a .gov domain as its handle. That means a reader can compare how two parts of the same agency use the same platform and see whether they treat it differently.

My question is: how do NOAA's .gov accounts on Bluesky differ in how often they post, when they post, and how much they use images and video, and how do those choices relate to how often their posts get reposted?

I wrote this for two kinds of readers. The first is people who work in government communication and are deciding how to use a platform like Bluesky. The second is people who study how public institutions behave online. 
The short version of what I found is that the National Weather Service account (nws.noaa.gov) and the NOAA Communications account (noaacomms.noaa.gov) use Bluesky in very different ways. The National Weather Service posted 780 times between January 1 and November 8, 2026, and almost every post carried an image or video. NOAA Communications posted 56 times, only on weekdays and mostly around midday, and only about one post in seven carried an image or video. The National Weather Service posts also got roughly ten times as many reposts at the median. When I compared that to how many followers each account has, though, the gap mostly disappeared, so the numbers do not show that one account's style works better than the other's.

## 2. Data

### 2.1 Source and accounts

All of the data comes from Bluesky's public API at public.api.bsky.app. It does not require an account or a key. I used two parts of it: the profile lookup (`getProfiles`) and the author feed (`getAuthorFeed`), which returns an account's posts from newest to oldest.

I started with three accounts: nws.noaa.gov (the National Weather Service), climate.noaa.gov (NOAA Climate.gov) and noaacomms.noaa.gov (NOAA Communications). I picked these because each handle is a domain that NOAA controls. On Bluesky, an account can only use a domain as its handle if it proves it controls that domain, so nobody else can post as nws.noaa.gov. Bluesky also marks each of these accounts as verified, which is a second, separate check. Accounts that only look official, like parody or fan accounts, have neither, and I did not collect from any of them.

NOAA's main account, noaa.gov, was not collected. When my script requested its posts, the API returned a 400 Bad Request error, so I dropped it instead of guessing at a workaround. This is a real gap, because the main account is the one most people would think of first.

The Climate.gov account was collected, but none of its posts were dated 2026, so it has no rows in the final dataset. My original proposal named three accounts, and the analysis ended up with two.

### 2.2 Collection

The script `collect_data.py` requests each account's feed 100 posts at a time and follows the cursor the API returns to get the next page. It stops when a page contains posts older than January 1, 2026. Two things make the requests polite. Every request sends a User-Agent header with the project name and my university email, so the people running the API can see who is asking, and the script waits one second between requests. The National Weather Service feed took eight pages and the other two accounts each took one. I used the filter `posts_no_replies`, which leaves out an account's replies to other people. Everything was collected on November 9, 2026 (UTC), and the raw responses were saved to disk before any cleaning.

### 2.3 Cleaning

The script `clean_data.py` turns the raw responses into one table with one row per post. The steps and counts, as printed when I ran it, were:

- 954 original posts loaded. The feed also contained 46 items that were reposts or pinned posts, and I skipped those. A repost is another person's post that the agency shared, and that person could be a private individual, so I did not want it in the data.
- 954 after dropping duplicates and 954 after dropping rows whose timestamp could not be read, so neither step removed anything.
- 836 after keeping only posts created on or after January 1, 2026. This removed 118 posts, which included everything from the Climate.noaa.gov feed.

The 836 remaining posts are 780 from the National Weather Service and 56 from NOAA Communications.

I also added a few fields. The timestamps are in UTC, so I converted them to US Eastern time and derived the month, weekday and hour from that. I recorded the type of attachment (image, video, link card, quoted post or nothing) and made a true/false field for whether a post has an image or video. Two of the 836 posts have no text, which is normal for a post that is only a picture. The data dictionary in the repository describes every field.

One detail affects the month counts. The date filter works in UTC but the month field uses Eastern time. One National Weather Service post was made at 8:25 p.m. Eastern on December 31, 2025, which is already January 1 in UTC. It passed the filter, so it is in the data and shows up as a December 2025 bar in the monthly chart. I left it in and mention it so the totals add up.

### 2.4 What is not in the repository

I did not put the raw API responses or the full cleaned table in the repository. The raw files are large, they contain the reposts I filtered out, and the platform's data changes, so rerunning the collection is better than republishing a stale copy. The repository includes the code, a 20-row sample of the cleaned table and the data dictionary, which is enough to see the format and rebuild everything.

## 3. Methods

The analysis is descriptive. For each account I counted posts per month, per weekday and per hour of the day. For the hourly comparison I used each hour's share of the account's own posts instead of raw counts, because one account has fourteen times as many posts as the other and raw counts would make NOAA Communications look flat. I calculated the share of posts with an image or video, and the median number of likes and reposts per post. I used medians instead of averages because engagement counts are usually skewed, with a few posts getting far more than the rest, and an average would be pulled up by those.

I used Eastern time for everything so the two accounts could be compared on one clock. I do not know that either account actually schedules posts on Eastern time, so the hourly patterns should be read as "when posts appeared on the East Coast clock."

All of the work was done in Python with pandas and matplotlib. The notebook `analysis.ipynb` runs from top to bottom and shows every table and figure. I did not run significance tests. With only two accounts, and one of them having 56 posts, a test would not add much to the counts.

## 4. Findings

### 4.1 How much each account posts

The National Weather Service posted 780 times in the period, which works out to about 2.5 posts a day, or around 17 to 18 a week. NOAA Communications posted 56 times, about 1 or 2 a week. The National Weather Service posted nearly fourteen times as often.

The monthly counts show how steady each account is.

| Month | NOAA Communications | National Weather Service |
|---|---|---|
| Dec 2025 | 0 | 1 |
| Jan 2026 | 2 | 81 |
| Feb | 4 | 47 |
| Mar | 12 | 98 |
| Apr | 3 | 68 |
| May | 5 | 80 |
| Jun | 9 | 81 |
| Jul | 3 | 71 |
| Aug | 6 | 50 |
| Sep | 6 | 88 |
| Oct | 4 | 102 |
| Nov (through Nov 8) | 2 | 13 |

![Posts per month](figures/posts_per_month.png)

*Figure 1. Number of posts per month for each NOAA account, from the one post on December 31, 2025 (Eastern time) through November 8, 2026. November is a partial month.*

The National Weather Service never dropped below 47 posts in a full month. Its lowest month was February at 47 and its highest was October at 102. NOAA Communications ranged from 2 to 12 posts a month, and its busiest month was March, with 12. The data does not say why those months were busy, but March was also a busy month for the National Weather Service, with 98 posts.

### 4.2 When they post

The two accounts both post mostly on weekdays, but the National Weather Service does post on weekends and NOAA Communications does not.

| Weekday | NOAA Communications | National Weather Service |
|---|---|---|
| Monday | 7 | 140 |
| Tuesday | 8 | 124 |
| Wednesday | 14 | 116 |
| Thursday | 20 | 133 |
| Friday | 7 | 180 |
| Saturday | 0 | 28 |
| Sunday | 0 | 59 |

All 56 NOAA Communications posts were made Monday through Friday, and Thursday was its most common day with 20 posts, or about 36 percent. The National Weather Service made 693 of its 780 posts (about 89 percent) on weekdays and 87 on weekends. Friday was its busiest day with 180 posts, about 23 percent. Sunday, with 59, was its busiest weekend day. The weather does not stop on weekends, but even the National Weather Service posts far less on Saturdays than on any weekday.

The time of day shows a bigger difference.

![Posts by hour](figures/posts_by_hour.png)

*Figure 2. Share of each account's posts made in each hour of the day, in US Eastern time.*

NOAA Communications is concentrated in a narrow window. Of its 56 posts, 54 were made between 9:00 a.m. and 3:59 p.m. Eastern. The single busiest hour was 11:00 a.m., with 20 posts, which is about 36 percent of everything the account posted. That fits an account that publishes news releases and notices for reporters during a normal working day. Of the ten NOAA Communications posts in the repository's sample, all ten are link cards pointing to news releases or media advisories, which supports that reading, though it is only a sample.

The National Weather Service spreads its posts across a much longer day. Its busiest hour is 10:00 a.m. at about 12 percent of its posts, but it also posts early in the morning (around 6 percent at 7:00 a.m.) and into the evening, with a small bump around 8:00 p.m. No single hour takes more than about an eighth of its posts.

### 4.3 Images and video

This is the largest difference between the accounts.

| | Posts | Share with image or video | Median likes | Median reposts |
|---|---|---|---|---|
| NOAA Communications | 56 | 14.3% | 7 | 2 |
| National Weather Service | 780 | 95.8% | 81.5 | 20 |

About 96 percent of National Weather Service posts (747 of 780) carry an image or video. That makes sense for an account whose main product is maps and forecast graphics. Only 33 of its posts have no image or video. NOAA Communications is the opposite, with 8 of 56 posts carrying an image or video and the rest relying on text and links.

### 4.4 Likes and reposts

The National Weather Service posts get far more engagement at the median. A typical National Weather Service post had 81.5 likes and 20 reposts, while a typical NOAA Communications post had 7 likes and 2 reposts. That is more than ten times the likes and ten times the reposts.

It would be easy to read this as "posts with images and video get more reposts." My data does not support that conclusion. The two accounts differ in almost everything at once: how often they post, what they post about, who follows them, and whether they use images. Nearly every National Weather Service post has an image or video, so inside that account there is almost no comparison group, and across the two accounts the media difference is mixed up with all of the other differences.

### 4.5 A check on audience size

The most obvious other explanation is that the National Weather Service simply has more followers. My collection saved profile information, but I did not analyze follower counts. To do a rough check, I used the counts reported in the course text for November 2, 2026 (Keegan, *Web Data Science*, Chapter 12): 63,022 followers for the National Weather Service and 5,620 for NOAA Communications.

Dividing the median engagement by those follower counts gives about 0.13 percent for likes at the National Weather Service (81.5 out of 63,022) and about 0.12 percent for NOAA Communications (7 out of 5,620). For reposts it is about 0.032 percent against 0.036 percent. By that rough measure the two accounts are nearly the same. The size of the gap in raw engagement is close to the size of the gap in followers.

This is a sanity check, not a result. The follower counts are from one date and come from the course text, not my own collection, and the posts were made across ten months while followers accumulated over time. What it suggests is that the large difference in likes and reposts is mostly about audience size, and that a comparison of style would need to account for that first.

## 5. Limitations

There are several limits on what this study can say.

First, it covers two accounts on one platform. The accounts I could use are the ones that chose to use a .gov handle on Bluesky, and most federal agencies are not on Bluesky that way. I cannot say how NOAA, or the government as a whole, uses social media. NOAA's main account was also missing from the data because the API returned an error for it, and Climate.noaa.gov had no posts in 2026.

Second, the data is a snapshot. Likes and reposts are the counts on November 9, 2026. A post from January has had ten months to collect likes and a post from last week has had days, so recent posts are undercounted. I did not adjust for this.

Third, the study cannot say why. It shows what the accounts did, not what caused a post to spread. A post's reach depends heavily on the weather it is about, and a post warning about a major storm will probably be reposted more than a routine forecast regardless of how it looks. I do not have a measure of the topic or severity of each post.

Fourth, the API does not tell me who saw a post. Bluesky's public data has likes, reposts, replies and quotes, but not impressions. To say anything about reach I would need data from the agencies themselves, such as their own analytics dashboards.

Fifth, the time-of-day results rest on Eastern time, which I chose for convenience, and on the time each author's software records, which can differ slightly from when Bluesky received the post. NOAA Communications also has only 56 posts, so I would not read much into differences of one or two posts between hours.

## 6. Conclusion

NOAA's National Weather Service and NOAA Communications accounts use Bluesky in very different ways. The National Weather Service posts about 2.5 times a day, all week, across most of the day, and nearly always with an image or video. NOAA Communications posts a little over once a week, only on weekdays, mostly around late morning, and mostly with text and links. The National Weather Service gets about ten times the likes and reposts of NOAA Communications at the median, but a rough comparison with follower counts suggests that this mostly reflects how many people follow each account and not that its posts are better liked.

For a communications office, the practical point is that "how the agency uses Bluesky" depends on which account you look at. Treating NOAA as one poster would blur together a high-volume, graphics-driven forecast account and a low-volume, link-driven news account.

Next steps would be to collect follower counts over time, to compare posts within the National Weather Service account (with media against without, and by topic), and to add other agencies' accounts. Explaining why the accounts behave this way would need information from the agencies themselves, such as their social media policies and their own analytics, which a public API cannot provide.

## 7. Ethics and reproducibility

I only collected posts from public accounts that represent a federal agency and are meant to be read by the public. I filtered out reposts so that no private person's posts are in the data, and I did not collect replies. The cleaned data has no private individuals. I used Bluesky's documented public API instead of scraping the bsky.app website, which means the website's robots.txt rules were not in play, and I kept the request rate low with a one-second pause and an identifying User-Agent that includes my email. I did not need to log in or use any key.

The README has the full steps for reproducing the results. Anyone who reruns the collection will get different counts because the accounts keep posting.

## Sources

- Keegan, B. *Web Data Science*, Chapter 12: Social and Media Platform APIs. University of Colorado Boulder. https://cuinfoscience.github.io/Web-Data-Science-Book/ch-12-social.html
- Bluesky API documentation. https://docs.bsky.app/
