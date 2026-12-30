![Python](https://img.shields.io/badge/python-3.11+-blue)

# Google News Scraper with HasData API

[![HasData\_banner](media/banner.png)](https://hasdata.com/?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme)

This Streamlit app lets you scrape **Google News** directly using the **HasData Google News API**. 
You can search by keyword or pick a topic, publication or story, filter by country and language, and fetch structured news data. The results can be previewed in the app and downloaded as JSON or CSV.

It’s useful for researchers, analysts, developers, or anyone who needs organized news data without coding.

The app reads `newsResults` from the [HasData Google News API](https://hasdata.com/apis/google-news-api?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme-link), so you need a HasData API key to run it.

[Get an API key](https://app.hasdata.com/sign-up?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme-link) · [API documentation](https://docs.hasdata.com/apis/google-serp/news?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme-link)

## 🚀 What This App Does

You provide your HasData API key, then either type a keyword or choose a topic (or a custom TopicToken), a publication or a story token, and set the country and language. The API takes one of these four per search; a section token goes with a topic or a publication, and the sort order with a story.
[![Preview](media/news.png)](https://news-scraper-hasdata.streamlit.app/)
The app sends your query to HasData’s API, fetches the results, and shows them in a clean table with all relevant fields like title, link, source, authors, thumbnails, and stories JSON.

You can download the results as **JSON** or **CSV** for further analysis or integration into workflows.

## 🛠️ Installation

Requires Python 3.11+.

```bash
pip install streamlit pandas requests
```

## ▶️ Run the App

```bash
streamlit run app.py
```

Replace `app.py` with your filename if different.

## How It Works

Enter your API key and choose your query parameters: a keyword, one of the predefined topics, a custom TopicToken, a publication or a story token (one of them per search). You can also filter by country and language. Press **Scrape News** to fetch the results; if the API refuses a combination, the app shows its reason.

Each news item includes:

* Position in feed
* Title and link
* Source name and authors
* Publication date
* Thumbnail images
* Stories JSON

The results appear in a table and can be downloaded directly.

## Output

The exported files include all displayed fields, making it easy to feed the data into dashboards, analysis scripts, or reporting pipelines.

## Disclaimer

These examples are for **educational purposes** only. Learn more about [the legality of web scraping](https://hasdata.com/blog/is-web-scraping-legal?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme).

## 📎 More Resources

* [How to Build a Google News Scraper in Python](https://hasdata.com/blog/web-scraping-google-news?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme)
* [HasData Google News API](https://hasdata.com/apis/google-news-api?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme)
* [Join the community on Discord](https://hasdata.com/join-discord?utm_source=github&utm_medium=syndication&utm_campaign=web-scraping-google-news&utm_content=google-news-scraper-app-readme)

* [Star this repo if helpful ⭐](#)

