🎬 Netflix Content Analytics Dashboard

An Interactive Power BI Dashboard for Exploring Netflix's Global Content Library
This project is a fully interactive Power BI dashboard built to analyze Netflix's content catalog. It enables users to explore thousands of movies and TV shows through interactive visualizations, KPIs, bookmarks, and slicers. The dashboard provides insights into content distribution, ratings, genres, countries, release trends, and duration, helping users understand Netflix's global content strategy.
________________________________________
📌 Project Overview

The Netflix Content Analytics Dashboard transforms raw Netflix data into meaningful business insights through an intuitive and visually appealing interface.
The report consists of two interactive dashboard pages (bookmarks):
•	📊 Overview – High-level KPIs and content distribution. 
•	🎥 Content Insights – Deeper analysis of ratings, duration, and content trends. 
The dashboard is fully interactive using slicers and bookmarks, allowing users to explore the data from different perspectives.
________________________________________
🎯 Project Purpose

Streaming platforms continuously expand their content libraries, making it difficult to identify trends using raw datasets.
This dashboard was created to:
•	Analyze Netflix's global content catalog. 
•	Identify the most common genres and content ratings. 
•	Discover top-producing countries. 
•	Compare Movies vs TV Shows. 
•	Analyze content additions over time. 
•	Study movie duration distribution. 
•	Build a professional Power BI portfolio project using best visualization practices. 
________________________________________
🛠 Tech Stack

The dashboard was built using the following tools and technologies:
•	📊 Power BI Desktop – Dashboard development and interactive visualizations 
•	🔄 Power Query – Data cleaning, transformation, and preprocessing 
•	🧠 DAX (Data Analysis Expressions) – Measures, calculated columns, KPIs, and business logic 
•	📈 Data Modeling – Optimized data model for efficient reporting 
•	🎨 Power BI Bookmarks & Buttons – Interactive page navigation (Overview & Content Insights) 
•	🎯 Custom Formatting – Netflix-inspired UI with custom theme, icons, and gradient background 
•	📁 File Formats 
o	.pbix 
o	.png 
o	.xlsx 
________________________________________
📂 Data Source

Dataset: Netflix Movies & TV Shows
The original dataset contains information about Netflix titles, including:
•	Show ID 
•	Content Type 
•	Title 
•	Director 
•	Cast 
•	Country 
•	Date Added 
•	Release Year 
•	Rating 
•	Duration 
•	Genre 
•	Description 
The dataset was imported into Power BI and extensively transformed using Power Query before visualization.
________________________________________
🔄 Data Cleaning & Transformation (Power Query)

The original dataset was cleaned and transformed to improve data quality and support better analysis.
Transformations Performed
•	Removed duplicate records 
•	Replaced blank values with meaningful placeholders (e.g., Unknown Director, Unknown Country) 
•	Corrected data types for dates and numeric fields 
•	Converted Date Added into proper Date format 
•	Created Year Added from the Date Added column 
•	Split multi-value columns (Genres, Countries) into separate rows for accurate analysis 
•	Extracted numeric values from the Duration column 
•	Created Duration Group (e.g., ≤60 mins, 61–90 mins, 91–120 mins, etc.) 
•	Removed unnecessary columns 
•	Standardized text values for consistency 
•	Optimized the dataset for faster reporting and DAX calculations 
________________________________________
📊 Dashboard Features

📑 Bookmark 1 — Overview

The Overview page provides a high-level summary of Netflix's content library.
Key KPIs
•	🎬 Total Titles 
•	⭐ Total Ratings 
•	🌍 Total Countries 
•	🎥 Total Directors 
•	🏆 Top Content Rating 
Visuals
•	Movies vs TV Shows (Donut Chart) 
•	Top 10 Countries by Movies & TV Shows (Treemap) 
•	Top 5 Content Genres (Bar Chart) 
•	Top 5 Content Ratings (Bar Chart) 
Interactive Slicers
•	Added Year 
•	Genre 
•	Rating 
________________________________________

📑 Bookmark 2 — Content Insights

The Content Insights page provides a deeper exploration of Netflix's catalog.
Key KPIs
•	🎬 Total Movies 
•	📺 Total TV Shows 
•	📅 Latest Release Year 
•	🌍 Top Country by Titles 
•	🏆 Top Rating 
Visuals
•	Movies vs TV Shows 
•	Content Added Over Time (Area/Line Chart) 
•	Movie Duration Distribution 
•	Top 5 Ratings by Content Type (Stacked Bar Chart) 
Interactive Slicers
•	Added Year 
•	Genre 
•	Rating 
________________________________________

📈 Business Problem

Netflix hosts thousands of movies and TV shows from different countries, genres, and release years.
Without an interactive reporting solution, it is difficult to answer questions such as:
•	Which countries produce the most Netflix content? 
•	Which genres dominate the catalog? 
•	What are the most common content ratings? 
•	How has Netflix's content library grown over time? 
•	What is the distribution of movie durations? 
•	What percentage of Netflix's catalog consists of Movies versus TV Shows? 
________________________________________
🎯 Goal of the Dashboard

The objective of this dashboard is to:
•	Provide a comprehensive overview of Netflix's content library. 
•	Enable users to explore the dataset interactively. 
•	Identify trends in genres, ratings, countries, and release years. 
•	Analyze content growth over time. 
•	Compare Movies and TV Shows. 
•	Support data-driven storytelling through intuitive visualizations. 
________________________________________

📌 Walkthrough of Key Visuals

🎬 KPI Cards

Provide instant insights into the size and composition of Netflix's catalog.
Examples include:
•	Total Titles 
•	Total Movies 
•	Total TV Shows 
•	Total Directors 
•	Total Countries 
•	Total Ratings 
•	Latest Release Year 
•	Top Rating 
________________________________________
🍩 Movies vs TV Shows
Shows the percentage distribution between Movies and TV Shows.
________________________________________
🌍 Top Countries by Titles
Treemap highlighting the countries contributing the highest number of Netflix titles.
________________________________________
🎭 Top Content Genres
Ranks the most common genres available on Netflix.
________________________________________
⭐ Top Content Ratings
Displays the most frequently assigned content ratings.
________________________________________
📈 Content Added Over Time
Analyzes Netflix's content growth by year, helping identify expansion trends.
________________________________________
🎬 Movie Duration Distribution
Categorizes movies into duration ranges to show the most common runtime groups.
________________________________________
📺 Top Ratings by Content Type
Compares Movies and TV Shows across the most common content ratings.
________________________________________
📌 Interactive Features
•	Bookmark Navigation (Overview & Content Insights) 
•	Interactive Slicers 
•	Cross-filtering between visuals 
•	Dynamic KPI Cards 
•	Responsive visual interactions 
•	Custom Netflix-inspired dashboard theme 
________________________________________
💡 Key Insights
•	Movies make up the majority of Netflix's catalog. 
•	TV-MA is the most common content rating. 
•	The United States contributes the highest number of titles. 
•	Drama and International Movies are among the most popular genres. 
•	Netflix experienced significant content growth during the late 2010s. 
•	Most movies fall within the 91–120 minute duration range. 
________________________________________
📷 Dashboard Preview


📊 Overview Dashboard
<img width="1305" height="732" alt="image" src="https://github.com/user-attachments/assets/222eb985-ab84-43dd-96b8-c12d04d5ac7b" />

🎥 Content Insights Dashboard
<img width="1312" height="727" alt="image" src="https://github.com/user-attachments/assets/537e2c4b-6f49-4f37-b9be-d77e5b49b608" />


