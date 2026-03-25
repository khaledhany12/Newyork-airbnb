New York City Airbnb Market Trends
Exploratory data analysis of the 2019 New York City Airbnb market, combining data from multiple file formats to uncover key pricing and listing insights.

Project Overview
This project analyzes Airbnb listing data for New York City by merging three datasets across different file types (.csv, .tsv, .xlsx). The goal is to extract meaningful insights about pricing, room types, and review activity across the city.
This project was completed as part of the DataCamp Associate Data Scientist in Python track.

Dataset
Three files covering 2019 NYC Airbnb listings:
FileFormatContentsairbnb_price.csvCSVListing prices and neighbourhood locationsairbnb_room_type.xlsxExcelListing descriptions and room typesairbnb_last_review.tsvTSVHost names and last review dates

Key Findings
MetricValueFirst review dateJanuary 1, 2019Latest review dateJuly 9, 2019Number of private rooms11,356Average nightly price$141.78

Analysis Steps

Loaded data from CSV, TSV, and Excel formats using pandas
Merged all three datasets on listing_id
Parsed and standardized review dates using pd.to_datetime()
Cleaned and normalized the room_type column (lowercase → title case → strip)
Cleaned the price column by removing the "dollars" string and converting to float
Computed summary statistics: date range, private room count, and average price


Tools & Libraries

Python
pandas — data loading, merging, cleaning, and analysis
numpy — numerical support
Jupyter Notebook — interactive development environment
