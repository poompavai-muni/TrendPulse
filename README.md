# 📊 TrendPulse — Hacker News Trend Analysis

**TrendPulse** is a Python-based data analytics project that collects top stories from the **Hacker News API**, categorizes them by topic, cleans and analyzes story data, and creates visualizations to identify content trends and audience engagement patterns.

The project evolved through two development stages:

- **September — Initial Version:** Established the core workflow for API data collection, data cleaning, engagement analysis, and basic visualizations.
- **December — Enhanced Version:** Improved data collection flexibility, refined data preparation and engagement analysis, expanded exploratory data analysis, and introduced multiple analytical dashboards.

The project demonstrates an end-to-end data analytics workflow:

**Collect → Clean → Analyze → Visualize → Generate Insights**

---

## 🚀 Project Overview

Hacker News is a platform featuring technology, science, business, and other news-related stories. Each story receives a score and can attract comments from the community.

TrendPulse analyzes these stories to understand:

- Which topics attract audience attention.
- How story scores and comments are related.
- Which stories receive the highest engagement.
- How engagement varies across categories.
- Whether story volume alone indicates audience interest.

Stories are classified into five categories:

| Category | Description |
|---|---|
| 💻 Technology | Software, programming, AI, cloud, and related topics |
| 🌍 World News | Global events and current affairs |
| 🏅 Sports | Sports-related stories |
| 🔬 Science | Scientific research and discoveries |
| 🎬 Entertainment | Entertainment and community-interest topics |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Requests | Hacker News API data collection |
| Pandas | Data cleaning, transformation, and analysis |
| NumPy | Numerical and statistical operations |
| Matplotlib | Data visualization and dashboards |
| JSON | API response and raw data storage |
| CSV | Cleaned and analyzed data storage |
| Google Colab / Jupyter Notebook | Development and execution |
| Git & GitHub | Version control and project publishing |

---

# 📅 Project Development

## Version 1 — September 2026: Initial TrendPulse

The September version established the basic data analytics workflow.

### 1. Data Collection

The project uses the Hacker News Firebase API to retrieve:

1. Top story IDs.
2. Individual story details.

The collected fields include:

- Post ID
- Story title
- Score
- Number of comments
- Author
- Category

Stories are categorized using predefined keywords in their titles.

For example, titles containing keywords such as `AI`, `software`, `code`, `cloud`, `GPU`, and `LLM` can be classified under Technology.

The collected data was stored in JSON format.

Example file:

`data/trends_20260926.json`

### 2. Data Cleaning

The raw JSON data was loaded into a Pandas DataFrame.

The cleaning process included:

- Removing duplicate posts.
- Removing rows with missing `post_id`, `title`, or `score`.
- Removing leading and trailing spaces from titles.
- Converting `score` and `num_comments` into integer data types.
- Removing stories with scores below 5.

Additional analysis columns were created:

- `engagement`
- `engagement_rate`
- `score_category`

The cleaned dataset was saved as a CSV file.

Example:

`data/trends_clean.csv`

### 3. Data Analysis

The September version explored:

- Average story score.
- Average number of comments.
- Mean and median scores.
- Standard deviation.
- Highest and lowest scores.
- Number of stories per category.
- Most-commented story.

It also introduced two engagement-related calculations.

**Engagement ratio**

The initial version used:

`engagement = num_comments / (score + 1)`

The addition of 1 prevents division by zero.

**Popularity classification**

`is_popular = score > average_score`

A story was classified as popular when its score exceeded the dataset's average score.

The analyzed dataset was saved as:

`data/trends_analysed.csv`

### 4. Data Visualization

The initial version produced three basic charts:

1. **Top 10 Stories by Score:** A horizontal bar chart showing the ten highest-scoring stories.
2. **Stories per Category:** A bar chart showing the distribution of stories across categories.
3. **Score vs Comments:** A scatter plot comparing story scores and comment counts, with stories separated into popular and non-popular groups.

### 5. Initial Dashboard

The three visualizations were combined into a single dashboard.

The dashboard provided an overview of:

- Highest-scoring stories.
- Category distribution.
- Relationship between story scores and comments.

---

## Version 2 — December 2026: Enhanced TrendPulse

The December version expanded the original project with more flexible data collection, improved data preparation, deeper exploratory analysis, and consolidated dashboards.

### 1. Improved Data Collection

The updated notebook supports two data collection options.

**Option 1 — Use an Existing JSON Dataset**

- Load an existing Hacker News JSON file.
- Preserve existing category assignments.
- Convert the collected records into a DataFrame.
- Continue with the same downstream analysis workflow.

**Option 2 — Collect New Stories from the Hacker News API**

- Retrieve top story IDs from the Hacker News API.
- Fetch individual story details.
- Categorize stories during collection.
- Store the collected records for further analysis.

Both options populate the same downstream dataset variable, allowing the cleaning and analysis stages to follow a consistent workflow.

### 2. Improved Data Cleaning

The December version performs systematic data validation and preparation.

The cleaning activities include:

1. Convert collected records into a Pandas DataFrame.
2. Inspect dataset structure and data types.
3. Identify duplicate story IDs.
4. Check for missing values.
5. Validate numerical columns.
6. Remove invalid or incomplete records where necessary.
7. Convert collection timestamps into datetime format.
8. Calculate story engagement metrics.
9. Save the cleaned dataset as a CSV file.

The existing category assignments are retained during cleaning.

**Engagement metric**

The updated version calculates engagement as:

`engagement = score + num_comments`

This represents a simple combined measure of story scores and comments.

The updated calculation is different from the engagement ratio used in the September version.

### 3. Exploratory Data Analysis (EDA)

The December version expands the analysis to understand category performance, audience response, and story-level engagement.

**Category-wise analysis**

The project calculates:

- Number of stories per category.
- Average score.
- Average comments.
- Average engagement.
- Total engagement.

**Descriptive analysis**

The numerical data is examined using descriptive statistics, including:

- Mean.
- Median.
- Standard deviation.
- Minimum and maximum values.
- Quartiles.

**Correlation analysis**

Pearson and Spearman correlation coefficients are used to examine the relationship between story scores and comments.

The analysis also compares the correlation after removing the highest-scoring story to understand the influence of an extreme observation.

Correlation indicates association, not causation.

**High-performing story analysis**

The project identifies:

- Top 10 stories by engagement.
- Highest-performing story in each category.
- Category distribution among the top-performing stories.

**Engagement distribution**

The analysis examines:

- Overall engagement distribution.
- Category-wise engagement distribution.
- High-engagement outliers.
- Differences in engagement across categories.

**Story volume versus average engagement**

The project compares the number of stories in each category with its average engagement to explore whether higher story volume corresponds to stronger audience response.

### 4. Expanded Visualizations

The December version introduces additional charts and analytical dashboards.

| Visualization | Purpose |
|---|---|
| Average Category Performance | Compares average scores, comments, and engagement across categories |
| Category Performance Dashboard | Combines story count, average engagement, and total engagement |
| Top 10 Engagement Dashboard | Highlights the ten highest-engagement stories |
| Engagement Distribution by Category | Compares engagement spread across categories |
| Engagement Distribution Dashboard | Combines overall engagement histogram and boxplot |
| Score vs Comments Dashboard | Displays the relationship between story scores and comments |
| Correlation Comparison | Compares Pearson and Spearman correlation |
| Story Volume vs Average Engagement | Compares category story volume with average engagement |
| Top Story per Category | Identifies the highest-engagement story in each category |
| TrendPulse KPI Dashboard | Summarizes key project metrics |

### 5. Final Consolidated Dashboard

The December version also includes a consolidated four-chart dashboard.

**`trendpulse_final_insights_dashboard.png`**

It combines:

1. Average Engagement by Category.
2. Top 5 Stories by Engagement.
3. Story Engagement Distribution.
4. Story Scores vs Comments.

The dashboard provides a concise overview of category performance, high-performing stories, engagement patterns, and audience response.

---

# 📌 Key Findings and Business Insights

The December analysis highlights the following findings:

1. **Category Performance:** Science stories achieved the highest average engagement despite having fewer collected stories than several other categories.
2. **Audience Engagement:** A small number of high-performing stories contributed substantially to overall engagement.
3. **Engagement Distribution:** Most stories received comparatively lower engagement, while a few stories showed exceptionally high values.
4. **Audience Response:** Story scores and comment counts demonstrated a strong positive relationship.
5. **Category Strategy:** Story volume alone does not determine average engagement.
6. **Content Strategy:** Studying high-performing stories and category-level patterns can help identify topics that encourage audience participation.

### Business Applications

These findings can help content teams:

- Identify categories that attract stronger audience engagement.
- Study high-performing stories to understand content patterns.
- Evaluate both scores and comments when measuring audience response.
- Avoid relying only on story volume or average values.
- Make more informed, data-driven content decisions.

---

## 📁 Project Structure

The repository contains the project notebooks, datasets, and visualization outputs.

```text
TrendPulse/
│
├── Data/
│   │
│   ├── September/
│   │   ├── trends_20260926.json
│   │   ├── trends_clean.csv
│   │   └── trends_analysed.csv
│   │
│   └── December/
│       ├── trends_20261216.json
│       └── trends_clean_20261217.csv
│
├── Outputs/
│      ├── chart1_top_stories.png
│      ├── chart2_categories.png
│      ├── chart3_scatter.png
│      └── dashboard.png
│
├── outputs/
│   ├── average_category_performance.png
│   ├── category_performance_dashboard.png
│   ├── correlation_comparison.png
│   ├── engagement_distribution_by_category.png
│   ├── engagement_distribution_dashboard.png
│   ├── score_vs_comments_dashboard.png
│   ├── story_volume_vs_average_engagement.png
│   ├── top_10_engagement_dashboard.png
│   ├── top_story_per_category.png
│   ├── trendpulse_dashboard.png
│   └── trendpulse_final_insights_dashboard.png
│ 
├── Description
├── README.md
├── TrendPulse.ipynb
└── Trendpulse_December.ipynb
```

*Note: The directory and notebook names above describe the intended organization. Adjust them to match the exact filenames in the repository.*

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/poompavai-muni/TrendPulse.git
```

### 2. Install the required libraries

```bash
pip install requests pandas numpy matplotlib
```

### 3. Open the notebook

Open the December notebook using Google Colab or Jupyter Notebook.

### 4. Choose a data collection option

- Use an existing JSON dataset, or
- Fetch new stories from the Hacker News API.

### 5. Execute the notebook

Run the cells in sequence, from data collection through business insights and visualization.

---

## 💡 Key Skills Demonstrated

- Python programming.
- REST API data collection.
- JSON handling.
- Pandas DataFrames.
- Data cleaning and preprocessing.
- Missing-value and duplicate handling.
- Data type conversion.
- Data filtering, grouping, and aggregation.
- Feature engineering.
- Topic-based categorization.
- Descriptive statistical analysis.
- Pearson and Spearman correlation.
- Exploratory Data Analysis (EDA).
- Matplotlib data visualization.
- Dashboard development.
- Analytical interpretation.
- Business insight generation.
- Google Colab and Jupyter Notebook.
- Git and GitHub.

---

## 🔮 Future Improvements

Potential enhancements include:

- Collecting Hacker News data continuously over multiple days.
- Comparing category performance across different dates.
- Introducing more topic categories.
- Using Natural Language Processing (NLP) for improved topic classification.
- Developing interactive visualizations using Plotly.
- Building an interactive dashboard using Streamlit or Power BI.
- Applying machine learning to predict story engagement.

---

## 👩‍💻 Author

**Poompavai V**

This project was developed as part of my learning journey in **Python, Data Analytics, and Artificial Intelligence/Machine Learning**.

**GitHub:** [poompavai-muni](https://github.com/poompavai-muni)

**LinkedIn:** [poompavai-v](https://linkedin.com/in/poompavai-v)

---

*TrendPulse demonstrates the progression from a basic API-driven data analysis project to a more comprehensive analytics workflow with expanded EDA, visualizations, dashboards, and business insights.*
