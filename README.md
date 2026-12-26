Project Documentation — Bali Airbnb Listings
1. Project Overview
This project cleans and analyses Airbnb listing data from Bali using Python to find how nightly price differs by neighbourhood, room type, property size, host status and reviews. It aims to help guests compare stays and hosts price their listings sensibly.

2. Tools Used
Python (Jupyter Notebook)
pandas
Matplotlib, Seaborn and Plotly
3. Dataset
Source: bali_airbnb_ratings.csv (from Kaggle, with missing ratings filled)

Size: 700 rows and 25 columns

Data contains: Listing name, Neighbourhood, Room type, Property type, Price, Bedrooms, Bathrooms, Guest capacity, Superhost status, Reviews count, Star rating, Location, etc.

4. Steps Followed
Loaded the data and checked its structure and summary statistics
Checked for duplicates (none found) and dropped 4 unneeded columns
Filled missing values in bathrooms and host_languages
Removed 1 zero-price listing and 37 price outliers (above 678) using the IQR rule
Created new columns: price per person, has reviews, weekly and monthly discount
Saved the cleaned data (662 rows, 25 columns)
Performed univariate, bivariate and multivariate analysis with 14 visuals
5. Key Insights
Entire homes make up about 68% of listings, with a median price of 195 against 48 for private rooms.
Seminyak has the most listings (127) and the highest median price (229) among the major areas.
Price rises with bedrooms, bathrooms and guest capacity (correlation about 0.6).
Superhosts do not charge noticeably more, but average about 34 reviews against 14 for other hosts.
Over 93% of genuine ratings are 4.5 or 5, and rating has only a weak link with price.
The currency of the prices is not stated in the dataset.

7. Files Included
Bali_Airbnb_Analysis_NEW.ipynb — Analysis notebook
bali_airbnb_ratings_filled.csv — Input data
bali_airbnb_cleaned.csv — Cleaned data
README.md — Project description
8. How to Use
Install the libraries: pip install pandas matplotlib seaborn plotly notebook
Keep the input CSV in the same folder as the notebook.
Open Bali_Airbnb_Analysis_NEW.ipynb in Jupyter Notebook and run all cells.
Install the libraries: pip install pandas matplotlib seaborn plotly notebook
Keep the input CSV in the same folder as the notebook.
Open Bali_Airbnb_Analysis_NEW.ipynb in Jupyter Notebook and run all cells.
