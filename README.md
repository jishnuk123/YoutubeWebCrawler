# YoutubeWebCrawler
# YouTube Discourse Analysis: City and University-Related Content Across Regions

## 1. Research Topic and Search Parameters

This project analyzes how YouTube users discuss universities and higher education across different geographic and institutional contexts. The goal of this project is to examine how online discourse varies when searching for universities associated with different regions.

For this project I decided to use three separate search groups were used:

* **Seattle**
    * Search term: `"seattle"`
* **Washington Universities**
    * Search terms: `"uw"`, `"university of washington"`, `"washington university"`
* **Indiana Universities**
    * Search terms: `"indiana"`, `"indiana university"`, `"purdue"`

Each search group was crawled separately using a Selenium-based YouTube crawler. Video metadata such as titles, view counts, and short descriptions were collected and saved as separate CSV files for comparison.

---

## 2. Motivation for Comparison

This comparison was conducted to understand how geographic location and institutional identity influence the way universities are discussed on YouTube. While Seattle and Washington-based searches are closely tied to a major metropolitan area and a well-known public university, Indiana-based searches represent a different regional and institutional context. I also choose these locations because there is currently a lot of discourse about all these areas because right now Seattle is being searched a lot due to the Seahawks and lots of news regarding elections and ICE while the university results showed a lot of older videos related to the university itself. Finally for Indiana, I used to attend Purdue University and right now Indiana just won the national championship in College so lots of discourse is related to the football aspect.

---

## 3. Comparison of Word Clouds

### Seattle Search Word Cloud

![Seattle Word Cloud](img/search-result-1.png)

The Seattle word cloud emphasizes urban life, technology, and location-based terms, reflecting the city-focused nature of the search query as well as a lot of current world events like the Seahawks recent success and the ICE news incorporated on top of the classic popularities of Seattle.

---

### Washington Universities Word Cloud

![Washington Universities Word Cloud](img/search-result-2.png)

This word cloud highlights academic-related terms, campus life, and institutional references, suggesting that searches tied to specific university names surface more education-focused content.

---

### Indiana Universities Word Cloud

![Indiana Universities Word Cloud](img/search-result-3.png)

The Indiana universities word cloud includes terms related to sports, campus traditions, and school identity, indicating a very strong association between universities and athletics or regional culture due to their national championship win this past weekend so most of the results are skewed to those current events.

---

## 4. Possible Reasons for Observed Patterns

The observed patterns likely result from differences in audience focus and content creation. City-based searches such as “Seattle” tend to surface broader lifestyle and location-based videos, while university-specific searches emphasize academics, campus experiences, and school identity. Additionally, universities like Purdue and Indiana University have strong athletic cultures, which may explain the prominence of sports-related terms in the Indiana dataset.

---

## 5. Future Improvements

This research could be improved by:
- Increasing the number of scrolls to collect a larger dataset and adding more related search terms for each region could extend past just the most recent events which could not give you the best understanding in the word cloud. Also being able to automate word cloud generation directly in Python for reproducibility. If there also a way to include time analysis that would be very useful to make the differentiation between peak discussion of terms.

---

## 6. Unexpected Findings

One unexpected finding was the strong presence of sports-related language in the Indiana university searches, which stood out more than anticipated compared to the Washington-based searches. Before conducting this analysis, it was expected that academic-related terms would dominate all university searches more evenly but clearly not considering the most recent youtube searches about those topics were not considered that much for Indiana but for University of Washington it was much more prevalent.

---

## 7. Data Access

The collected datasets can be downloaded using the links below:

* [Seattle search results CSV](assets/seattle.csv)
* [Washington universities search results CSV](assets/washington.csv)
* [Indiana universities search results CSV](assets/indiana.csv)
