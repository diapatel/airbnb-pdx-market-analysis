# Portland Airbnb Market Analysis

Excel and Power BI analysis of 4,161 Portland, Oregon Airbnb listings, written as a client project for a new host. The project includes a written report and an interactive three-page Power BI dashboard.

## The client brief

Maya is a new host about to list a property in Portland. She asked seven questions:

1. What does a typical listing look like?
2. What should I charge?
3. Does location matter?
4. Where does the money come from?
5. Is Superhost worth it?
6. What makes guests happy?
7. What should I be careful about?

## Deliverables

| File | What it is |
| --- | --- |
| Written report (PDF) | Answers to all seven questions, with tables, figures and three recommendations |
| Power BI dashboard (.pbix) | Interactive dashboard with slicers, tooltips and a price map |
| Dashboard screenshots | Images of each page, for viewing without Power BI Desktop |
| Excel workbook | PivotTables and calculations behind the report |

*(Rename the files above to match what is in this repository.)*

## Dashboard

*<img width="583" height="323" alt="image" src="https://github.com/user-attachments/assets/aa021083-03a0-4216-9f78-630f789af682" />
 `![Page 1]`.)*<Br>
 
*<img width="584" height="329" alt="image" src="https://github.com/user-attachments/assets/b7bc17d4-c5bb-4ff2-8834-b15d0a340e0d" />
 `![Page 2]`.)*<Br>
 
 *<img width="577" height="327" alt="image" src="https://github.com/user-attachments/assets/65f8a824-1dec-44d4-b544-a97c20b50f17" />
 `![Page 3]`.)*
 
- **Page 1, overview:** listing count and price range, a price histogram, an Azure Maps price map, and a stay-length slicer.
- **Page 2, where and how much:** top 10 neighborhoods by median price and by median revenue, price vs occupancy by neighborhood, and median price by bedroom count.
- **Page 3, Superhost and reviews:** Superhost vs non-Superhost revenue and occupancy, Superhost share by room type, and a radar chart of the six review sub-scores.

Note: the Azure Maps visual needs an internet connection and does not export to PDF, so the screenshots show the map.

## Data

- **Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/), Portland listings, scraped 14 September 2026.
- **Size:** 4,161 listings, 72 columns.
- Check Inside Airbnb's license and terms before redistributing the raw data. This repository should state clearly where the data came from.

## Method

**Cleaning (Excel Power Query)**
- Rebuilt the listing `id`, which had lost precision, from the listing URL and stored it as text (4,161 distinct IDs).
- Flagged 703 listings with no price and excluded them from price and revenue calculations (3,458 priced listings remain).
- Flagged prices above $1,000 as outliers.
- Added stay-type (short-term vs 30+ nights), occupancy percentage and amenity-count fields.

**Analysis (Excel)**
- PivotTables and the Data Model, with DAX medians, because prices are skewed (median $160.50, mean about $208).
- Neighborhood comparisons include only neighborhoods with 30 or more listings.
- Histograms, scatter plots and bin tables for distributions and relationships.

**Dashboard (Power BI)**
- Measures such as `Median Price`, `Total Listings` and `Superhost %`.
- A relationship between the main listings table and an unpivoted review-scores table, used for the radar chart.

## Key findings

- **Typical listing:** about 84% of listings are entire homes, and most have 0–2 bedrooms.
- **Price:** the median nightly price is $160.50. Median price rises with bedroom count, from about $137 for 1 bedroom to about $418 for 4 bedrooms (all stay types).
- **Location:** the neighborhoods with the highest median prices are not necessarily the busiest. Price and occupancy show no clear relationship across neighborhoods.
- **Superhost:** Superhost listings are associated with more reviews and higher estimated revenue (median $27,444 vs $3,566 a year). This is an association, not proof that the badge causes it.
- **Reviews:** value is the lowest-scoring review category (about 4.80 out of 5), and the amenity-count effect on ratings is small.

## Limitations

- Occupancy and revenue are **Inside Airbnb model estimates built from review counts**, not actual bookings. They are useful for comparing groups, not for predicting one listing's income.
- Revenue and review counts are not independent, because revenue is estimated from reviews.
- Neighborhoods with fewer than 30 listings are excluded from comparisons.
- This is a snapshot from one scrape date.

## Tools

Excel (Power Query, PivotTables, Data Model, DAX), Power BI Desktop, Azure Maps visual.

## Author

Diya Patel, Data Science major, Portland State University.
[LinkedIn](https://www.linkedin.com/in/diyaa-patel/)
