# Book Market

A Python program that scrapes 1,000 books from [books.toscrape.com](https://books.toscrape.com), a practice site for web scraping, and checks whether higher-rated books cost more.

![Bar chart of average book price by star rating](avg_price_by_rating.png)

## What it found

Star rating made little difference to price. The averages all fell between £34.56 (1 star) and £36.09 (4 stars).

| Rating | Books | Average price |
|---|---|---|
| 1 star | 226 | £34.56 |
| 2 stars | 196 | £34.81 |
| 3 stars | 203 | £34.69 |
| 4 stars | 179 | £36.09 |
| 5 stars | 195 | £35.39 |

The database holds 999 books because two share a title and titles must be unique.

## How it works

1. **Scrape:** goes through every catalogue page and collects each book's title, price, and rating. It waits a second between pages and retries if a request fails.
2. **Store:** saves the books to a SQLite database with Peewee and skips any it already has.
3. **Analyze:** loads the database into pandas and averages price by rating.
4. **Chart:** saves a bar chart with Matplotlib.

## Run it

```bash
pip install -r requirements.txt
python book_market.py
```

Built by Carter Barlow for IS 303 at BYU.
