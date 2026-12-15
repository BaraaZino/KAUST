# Jarir AI Shopping Assistant

**KAUST Academy · AI Summer Program 2025**

[Open the showcase](https://baraazino.github.io/KAUST/) · [Read the report](KAUST_AI_Project_Status_Final_Report.pdf) · [View the poster](KAUST_AI_Poster_page-0001%20%281%29.jpg) · [Explore the source code](https://github.com/A1maan/jarir-nlp)

Our team built a browser extension to help people choose electronics on Jarir Bookstore’s website. Shoppers describe what they need in plain language. The assistant searches the catalog, compares products and explains its recommendations.

## How it works

| Component | Role |
| --- | --- |
| Browser extension | Adds a React conversation panel to the shopping page |
| FastAPI service | Connects the extension to the conversational agent |
| Product search | Retrieves and ranks catalog entries to ground the answers |

This repository hosts the presentation site, team profiles, poster and report. The [team repository](https://github.com/A1maan/jarir-nlp) contains the extension, service and product data.

## Preview the showcase

From the repository root, start a local server with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local page](http://127.0.0.1:8000/). The site loads Tailwind CSS and Google Fonts from the web.

## Team

Almaan Khan, Baraa Zino, Muhammad Ammar Sohail and Mohammed Rashad, supervised by Dr. Salman Ahmad Khan.
