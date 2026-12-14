# Building the dashboard in Power BI Desktop

## Load the model
1. Run `scripts/01_prepare_data.py` (see README).
2. Get data > Text/CSV, and load the five files in `data_model/` except `load_log.csv` (that is four files).
3. In Power Query check the types: ids are whole numbers, `date` and `host_since` are dates, rates and scores are decimals. Set the file origin to UTF-8.
4. View > Themes > Browse, choose `theme.json`.
5. Create the DimDate table, columns and measures from `measures.dax` (one definition at a time). Format rates and shares as percentages.
6. Sort `Review Band` by `Review Band Order`.

## Relationships (all many-to-one, single direction)
| From | To |
|---|---|
| fact_listings[city] | dim_city[city] |
| fact_listings[host_id] | dim_host[host_id] |
| fact_reviews[listing_id] | fact_listings[listing_id] |
| fact_reviews[date] | DimDate[Date] |

## Slicers (sync across all pages)
City (dim_city[city]), Room type, Property type, Superhost.

## Page 1: Market Overview
- Cards: Total Listings, Cities
- Bar: city by Total Listings, sorted descending
- Donut or bar: room_type by Total Listings
- Bar: property_type by Total Listings, filtered to Top 10
- Table: city, neighbourhood, Total Listings, Listing Share %

## Page 2: Pricing and Property
- Set the City slicer on this page to single select. Card: Currency
- Table: city, currency, P25 Price, Median Price, P75 Price
- Bar: room_type by Median Price
- Column: accommodates by Median Price (filter out accommodates = 0)
- Column: bedrooms by Median Price
- Text box: "Prices are advertised prices in local currency. They are not revenue."

## Page 3: Host Performance
- Cards: Hosts, Listings per Host, Superhost %
- Bar: city by Avg Response Rate, with Response Coverage % in the tooltip
- Bar: city by Avg Acceptance Rate, with Acceptance Coverage % in the tooltip
- Bar: city by Multi-listing Share %
- Table: host_id, Total Listings (Top 10). Do not show host names or locations.

## Page 4: Reviews and Scores
- Cards: Total Reviews, Listings with Reviews, Avg Rating, Unrated %
- Line: DimDate[MonthStart] by Total Reviews (note that 2021 is a part year)
- Table: listing_id, city, Review Count, review_scores_rating (Top 20 by Review Count)
- Matrix: property_type by city, Avg Rating, filtered to Rated Listings >= 30
- Column: Review Band by Avg Rating

Publish this page only after loading the full reviews file.

## Before you submit
Fill in the last column of `validation/dashboard_checks.md`, then take one screenshot per page into `screenshots/`.
