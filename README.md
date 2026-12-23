# Netflix Dashboard (Power BI)

I built this dashboard in Power BI to get a clear picture of what is in the Netflix catalogue: how many movies and TV shows there are, when they were released, who they are rated for and which countries they come from.

![Dashboard](images/dashboard.jpg)

## About the data

The file, netflix_titles.csv, has 8,804 titles and 12 columns, including type, title, director, cast, country, date added, release year, rating, duration and genre. Release years run from 1925 to 2021.

It is not perfectly clean. Director is missing for 2,634 titles, country for 831 and cast for 823. Three rows have a duration (66, 74 and 84 min) sitting in the rating column.


## What is on the dashboard

- Cards for total titles, movies and TV shows
- Slicers for type, release year and country
- Donut charts showing the split between movies and TV shows
- An area chart of titles by release year
- A column chart of titles by rating
- A filled map of titles by country

## What I found

- Movies lead clearly: 6,128 movies (69.6%) against 2,676 TV shows (30.4%).
- Most titles are recent. Releases climb sharply after 2000 and peak in 2018 with 1,147 titles.
- TV-MA (3,207) and TV-14 (2,158) are the most common ratings, so much of the catalogue is aimed at teens and adults.
- The United States appears on 3,687 titles, followed by India (1,046) and the United Kingdom (805). A title made in several countries is counted once for each.
- International Movies, Dramas and Comedies are the most common genres. Genre is from the data and is not yet on the dashboard.

## Things to keep in mind

The lower release counts for the latest years may reflect when the data was collected, so I would not read them as a real fall in production.

The dashboard's total card reads 8,805, while the file has 8,804 titles. A blank row is the likely reason.


## What I would improve next

- Remove the blank row and fix the three misplaced ratings in Power Query.
- Split the country column so each country is counted properly on the map.
- Give each chart its own title and add a genre chart.

## Files

- `data/netflix_titles.csv`: the dataset
- `images/dashboard.jpg`: dashboard screenshot
- `Netflix_Project_Report.pdf`: project report
