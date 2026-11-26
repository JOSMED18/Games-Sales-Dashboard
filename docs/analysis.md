# Video Game Sales: Exploratory Analysis

## Objective
This is an exploratory analysis of a public dataset of video game sales (16,598 platform-level records, 1980–2016, sales in millions of units). It looks at which genres, platforms, publishers and regions drive sales, and what a publisher or retailer could take from that.

## Data and method
- **Scope.** Sales are units (millions), not revenue. Totals use `Global_Sales` directly (8,920.4M units), not the sum of the regions. 2015 is treated as the last full year. 2016 (344 records, 70.9M units, about 27% of 2015) is partial and excluded from trends and YoY. 271 records have no year ("Unknown year", 100.1M units) and are left out of trend charts only.
- **Games and publishers.** Games are ranked by `Name`, summing all platforms. Publisher variants are merged: Sony Computer Entertainment (+ Europe/America), Activision (+ Activision Blizzard, Activision Value), and Square / SquareSoft / Square EA / Square Enix into "Square Enix". Enix Corporation stays separate. Null and "Unknown" publishers (261 records, 49.5M units) are excluded from publisher rankings.
- **Regions.** North America (NA), Europe (EU) and Japan (JP) are analysed in detail; "Other" (8.9% of global) is mentioned as text only. Genre is the category field used throughout. YoY is the change in total units by release year, and "average YoY" is the simple mean of yearly YoY values for 2011–2015.

## Key findings
1. Global sales peaked in 2008 at 678.9M units and fell to 264.4M in 2015, which is 61% below the peak and −21.5% YoY in the last full year.
2. Nintendo leads all publishers with 1,786.6M units (20.0% of global); the top 10 publishers together account for 70.5%.
3. Action is the largest genre at 19.6% of global units (Sports 14.9%, Shooter 11.6%, Role-Playing 10.4%).
4. Wii Sports is the best-selling game with 82.7M units, ahead of Grand Theft Auto V (55.9M) and Super Mario Bros. (45.3M); the top 10 games make up only 4.6% of global sales.
5. The sales distribution is very skewed: 87.5% of records sold under 1M units (median 0.17M), while 96 games reached 10M or more.
6. PS2 (1,255.6M), X360 (980.0M), PS3 (957.8M), Wii (926.7M), DS (822.5M) and PS (730.7M) hold 63.6% of global units; in 2015 PS4 and Xbox One together made up 65.4% of that year's units.
7. North America is 49.2% of global units, Europe 27.3%, Japan 14.5% and Other 8.9%.
8. Shooter was the only top-5 genre not to decline in 2015 (+0.2% YoY), and by 2015 Action (26.7%) and Shooter (25.0%) made up over half of that year's units.

## What drives sales
**Genre.** Action, Sports and Shooter lead in NA and EU. Per title, Platform games average the most (0.94M units per record), followed by Shooter (0.79M) and Role-Playing (0.62M); Action averages 0.53M but has the most titles (3,316), so its lead comes from volume. Adventure (0.19M) and Strategy (0.26M) average the least.

| Genre (2015 = last full year) | 2015 units (M) | YoY 2015 | Avg YoY 2011–15 |
|---|---|---|---|
| Action | 70.7 | −28.6% | −8.6% |
| Shooter | 66.2 | +0.2% | −1.4% |
| Sports | 41.5 | −11.0% | −9.7% |
| Role-Playing | 36.4 | −20.5% | −11.8% |
| Platform | 6.0 | −31.9% | −21.4% |

**Platform.** Sales follow console generations: PS peaked in 1998 (169.6M), PS2 in 2004 (211.8M), Wii in 2009 (210.4M), X360 in 2010 (171.0M) and PS3 in 2011 (159.4M). Each generation rises quickly and fades within about 6–8 years (chart 5).

**Publisher.** Nintendo's lead comes from quality per title, not volume: 2.54M units per record versus 0.82M for Electronic Arts (which has almost twice as many records, 1,351 vs 703). After Nintendo come Electronic Arts (1,110.3M), Activision (734.9M), Sony Computer Entertainment (632.6M) and Ubisoft (474.7M).

**Region and time.** Every region shrank after 2008. Average YoY 2011–15 was −18.7% in NA, −10.2% in EU, −10.6% in JP and −11.8% in Other. 2015 YoY was −22.1% NA, −22.2% EU, −14.5% JP and −25.0% Other. NA's share of global fell from 50.7% (2010) to 38.9% (2015) while Europe rose from 29.4% to 37.0% (chart 6).

| YoY by release year | 2012 | 2013 | 2014 | 2015 |
|---|---|---|---|---|
| NA | −35.7% | −0.1% | −14.7% | −22.1% |
| EU | −29.1% | +5.9% | −0.1% | −22.2% |
| JP | −2.5% | −8.0% | −17.1% | −14.5% |
| Global | −29.5% | +1.3% | −8.4% | −21.5% |

## Regional differences
| | North America | Europe | Japan |
|---|---|---|---|
| Share of global | 49.2% | 27.3% | 14.5% |
| Leading genre (share of region) | Action (20.0%) | Action (21.6%) | Role-Playing (27.3%) |
| Top platforms (M units) | X360 601.0, PS2 583.8, Wii 507.7 | PS3 343.7, PS2 339.3, X360 280.6 | DS 175.6, PS 139.8, PS2 139.2 |
| Top games (M units) | Wii Sports 41.5, Super Mario Bros. 32.5, Duck Hunt 26.9 | Wii Sports 29.0, GTA V 23.0, Mario Kart Wii 12.9 | Pokemon Red/Blue 10.2, Pokemon Gold/Silver 7.2, Super Mario Bros. 7.0 |
| Top publishers (share of region) | Nintendo 18.6%, EA 13.5%, Activision 9.9% | Nintendo 17.2%, EA 15.3%, Activision 8.9% | Nintendo 35.3%, Namco Bandai 9.8%, Square Enix 7.2% |

NA and EU are similar: Action, Sports and Shooter lead. Japan is different: Role-Playing is 27.3% of Japanese units against 7.5% in NA, Shooter is only about 3%, and handhelds and domestic publishers matter more. Other markets (8.9% of global) are led by Action and by PS2.

## Recommendations
1. **Plan for short platform cycles.** Each console generation peaked and faded within roughly 6–8 years, so release and inventory plans should be tied to the platform life stage, with PS4 and Xbox One carrying 65.4% of 2015 units.
2. **Localise the genre mix by region.** Weight Action, Sports and Shooter in NA and EU, and Role-Playing in Japan, where it is 27.3% of units against 7.5% in NA.
3. **Back few, proven titles.** With 87.5% of records under 1M units and a few franchises (Wii Sports, GTA, Mario, Call of Duty) selling 30M+, stocking and marketing budgets should concentrate on proven franchises instead of spreading across the long tail.
4. **Watch Europe's growing share.** Europe rose from 29.4% to 37.0% of yearly units between 2010 and 2015 while NA fell to 38.9%, so Europe deserves a larger share of launch and promotion effort.

## Limitations
- The data ends in 2016 (partial year); recent platforms, digital sales, mobile and free-to-play are not represented.
- Values are units sold, not revenue, so price differences between games and platforms are not captured.
- 271 records (1.6%) have no year and 58 have no publisher (plus 203 labelled "Unknown"); one record has year 2020 and three have 2017 (including a DS game dated 2020), which looks like bad data.
- The same game appears once per platform. Games are summed by `Name` for rankings, but `Name` is not a unique key (2,775 names have 2+ records), and platform totals double count multi-platform titles across platforms (not within the global total).
- Sales volumes fall sharply after 2011 and record counts drop after 2009 (1,431 in 2009 vs 657 in 2012), so part of the post-2011 decline may reflect source coverage rather than the market.
- Publisher merging is a business-rule decision; the "Unknown" group (49.5M units) is excluded from publisher rankings.

## Charts
![01_global_sales_by_year.png](../images/analysis/01_global_sales_by_year.png), ![02_top_publishers.png](../images/analysis/02_top_publishers.png), ![03_genre_share_by_region.png](../images/analysis/03_genre_share_by_region.png), ![04_top_games.png](../images/analysis/04_top_games.png), ![05_platforms_over_time.png](../images/analysis/05_platforms_over_time.png), ![06_regional_share_by_year.png](../images/analysis/06_regional_share_by_year.png)
