# GooglePlayStoreDataAnalysis
**(Python | Data Cleaning | Conditional Visualizations | NullClass Internship Project)**

This repository presents a complete end-to-end data analytics project built using Python and Jupyter Notebook, based on the Google Play Store Apps dataset. The project focuses on applying real-world business constraints, advanced filtering logic, category translations, and time-restricted dashboard rendering across six complex analytical visualizations.
This project was completed as part of my NullClass Data Analytics Internship, where the objective was not just visualization, but applying strict analytical conditions.

**Key Project Highlights**

Cleaned and transformed raw Google Play Store data
Built custom data cleaning functions:
- Size conversion (KB → MB)
- Installs numeric conversion
- Android version extraction
- Price & Revenue normalization
Implemented strict business filters
Implemented time-based visualization access using IST
Built 6 fully functional analytical dashboards
Applied multi-language category translations
Used both static (Matplotlib) and interactive (Plotly) visualizations
Handled null values, invalid strings, and inconsistent formats
Applied month-based conditions & rolling growth logic

**Tech Stack Used**

Python 3
Jupyter Notebook
pandas
numpy
matplotlib
plotly
datetime
pytz
re (regex)

**Data Cleaning & Feature Engineering** 
The following transformations were implemented:

**Installs cleaning**
Converted "500,000+", "1,000+" → numeric integers

**Size conversion**
"19M" → 19.0
"512k" → 0.5
"Varies with device" → NaN

**Android Version Extraction**
"4.4 and up" → 4.4
"Varies with device" → excluded

**Price cleaning**
Removed $ sign and converted to float

**Revenue calculation**
Revenue = Installs_clean × Price_clean

**Date Handling**
Extracted Month Number
Extracted Month Name

**Final Cleaning Rules**
Dropped missing values from:
- Rating, Reviews, Size_MB, Installs_num, Last_Updated
Restricted ratings to 1.0 – 5.0 only

**TASK-WISE DASHBOARD IMPLEMENTATION**
**TASK 1: Grouped Bar Chart – Top 10 Categories
Objective**
Compare:
- Average Rating
- Total Review Count
For Top 10 App Categories by Total Installs

**Filters Applied**
Average Rating ≥ 4.0
App Size ≥ 10 MB
Last Updated Month = January

**Time-Based Display Logic**
Chart is visible ONLY between 3 PM – 5 PM IST

**Output**
Grouped bar chart comparing:
- Avg Rating
- Total Reviews (converted to Millions)

**TASK 2: Dual Axis Chart – Free vs Paid Apps
Objective**
Compare:
- Average Installs (Bar)
- Average Revenue (Line)
For Free vs Paid Apps in Top 3 Categories by Installs

**Filters Applied**
Installs ≥ 10,000
Revenue ≥ 10,000
Android Version > 4.0
Size > 15 MB
Content Rating = Everyone
App Name length ≤ 30 characters

**Time-Based Display Logic**
Chart active ONLY between 1 PM – 2 PM IST

**TASK 3: Interactive Choropleth Map (Plotly)
Objective**
Visualize Global Installs by Category

**Filters Applied**
Top 5 Categories by Installs
Category must NOT start with:
A, C, G, S
Highlight categories where Installs > 1 Million

**Time-Based Display Logic**
Visible ONLY between 6 PM – 8 PM IST

**TASK 4: Stacked Area Chart – Cumulative Installs Over Time**
Filters Applied
Rating ≥ 4.2
App name must NOT contain digits
Category must start with:
T or P
Reviews > 1,000
App Size 20 MB – 80 MB

**Category Translations**

| Original       | Translated |
| -------------- | ---------- |
| Travel & Local | French     |
| Productivity   | Spanish    |
| Photography    | Japanese   |

**Special Growth Highlight**
Months where any category had > 25% MoM growth
Highlighted via higher color intensity

**Time-Based Display Logic**
Visible ONLY between 4 PM – 6 PM IST

**TASK 5: Bubble Chart – Size vs Rating vs Installs**
Filters Applied
Rating > 3.5
Reviews > 500
Installs > 50,000
App Name cannot contain letter "S"
Sentiment Subjectivity > 0.5

**Allowed Categories**
Game, Beauty, Business, Comics, Communication, Dating, Entertainment, Social, Events

**Translations Applied**
| Original | Translated |
| -------- | ---------- |
| Beauty   | Hindi      |
| Business | Tamil      |
| Dating   | German     |

**Styling Rule**
Game category highlighted in PINK

**Time-Based Display Logic**
Visible ONLY between 5 PM – 7 PM IST

**TASK 6: Time Series Line Chart – Installs Trend by Category**
**Filters Applied**
App name must NOT start with:
X, Y, Z
App name must NOT contain:
S
Category must start with:
E, C, B
Reviews > 500

**Translations Applied**
| Original | Translated |
| -------- | ---------- |
| Beauty   | Hindi      |
| Business | Tamil      |
| Dating   | German     |

**Growth Highlight Logic**
Shaded regions where Install growth > 20% MoM

**Time-Based Display Logic**
Visible ONLY between 6 PM – 9 PM IST
