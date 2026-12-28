# Did 9/11 affect film review sentiment? Romcoms vs Spies

Research Question: Did 9/11 affect people's general sentiment toward comedy, crime, horror movies, etc. as reflected through IMDb reviews?

Findings: Following 9/11, there was no significant change detected in review sentiment. However, reviews for horror and crime movies (anxiety, espionage, etc.) showed significant declining trends in comparison to romcom movies.

Data: Reviews are scraped off Internet Movie Database (IMDb) using Selenium. Since April 2026, IMDb has imposed restrictions to prevent bot-scraping, so the scraping code is outdated, and a different data collection approach might be warranted.

Research Method: In R, I conduct a monthly time-series analysis.
Through genre interaction determined are the various effects across types of movies, namely Romantic Comedy, Fantasy or Sci-Fi, Horror, Crime Thriller, and War.
Each genre is embodied with 30 films that are more or less popular, representative, and heterogeneous.

<img width="1024" height="286" alt="Screenshot 2026-12-28 at 01 43 30" src="https://github.com/user-attachments/assets/87b91005-7d70-4096-9d07-da371a6cf4b0" />


