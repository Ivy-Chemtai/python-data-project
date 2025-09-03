#  Introduction
This project focuses on analyzing the job market for Data roles in Australia. With the growing demand for data-driven decision-making, the role of Data Analysts has become critical across industries. Using job posting data, this analysis explores the following key areas:

    Skills in Demand 

    Salary Insights 

    Job Market Trends

    Optimal Skill 

The purpose of this analysis is to provide insights that can help:

Job seekers understand which skills to prioritize.

Educators & trainers align programs with market demand.

Employers & recruiters benchmark salaries and skill requirements.


# Background

 The demand for Data driven roles has grown significantly in recent years as organizations increasingly rely on data to guide strategic and operational decisions. In Australia, this demand is fueled by the expansion of digital transformation across industries such as finance, healthcare, retail, and technology.

According to industry reports, roles related to data and analytics are consistently ranked among the fastest-growing occupations in Australia. Employers are seeking professionals who not only possess strong analytical capabilities but also proficiency in tools and technologies such as SQL, Python, R, Excel, Tableau, and Power BI.

At the same time, the job market is highly competitive. Candidates are often evaluated on both technical expertise and business acumen, with salary levels varying depending on skillset, industry, and location. This makes it essential to understand:

Which skills are most valued in the Australian market.

How salaries compare across different roles and competencies.

The overall trends shaping the Data Analyst profession.
For scripts [project_folder](/Project/)


# Tools Used
This analysis was carried out using a combination of Python libraries and data visualization tools to process, analyze, and present insights from job posting data.

    Python 
    Pandas 
    NumPy 
    Matplotlib & Seaborn 
    AdjustText 
    Jupyter Notebook 

Additionally, the dataset was pre-processed to handle issues such as:
Parsing and cleaning job postings.
Extracting skills and salary information.
Aggregating job counts by role and location

# Analysis
The focus of this analysis is to understand the demand, skills, and salary trends for Data Analyst roles in Australia.
### Optimal Skill
To identify the most valuable skills for Data Analysts in Australia, the dataset was filtered to include only Data Analyst roles within Australia. The job skills were exploded so that each skill appears in its own row, allowing for more accurate frequency and salary analysis.

Key steps included:

    *Filtering*: Selected only Data Analyst positions in Australia.

    *Data cleaning*: Removed job postings without salary data and standardized skills.

    *Skill demand measurement*: Counted how often each skill appeared in job postings, then calculated the percentage share relative to total postings.

    *Salary association*: Computed the median annual salary linked with each skill.

    *Visualization*: Created a scatter plot comparing job demand (frequency of skills) against median salary, with labels adjusted for clarity.
![alt text](image.png)
### Salary Analysis
In this section of the analysis, I focused on understanding how salaries vary across different data-related roles in Australia. I filtered the dataset to include only jobs in Australia with valid salary information. From there, I identified the top six most common job titles for comparison.

Here’s what I did:

    Filtered the data to include only Australian roles with valid salary values.

    Identified the six most frequently occurring job titles.

    Visualized the results using a boxplot to show salary distributions across these roles.

    Formatted the salary axis for readability and capped values at 250,000 AUD to reduce the effect of extreme outliers.

This visualization allowed me to see not only the median salaries but also the spread and variability for each job title. By doing so, I could better compare which roles generally offer higher pay and which ones show tighter or wider salary ranges.

![alt text](image-1.png)
### skill demanded
In this part of my analysis, I wanted to find out which skills are most in demand for data-related roles in Australia. To do this, I first expanded the dataset so that each skill appeared on its own row. Then, I calculated how often each skill was mentioned for different job titles.

Here’s what I did:

    Exploded the skills column so each job-skill pair could be analyzed separately.

    Grouped and counted the number of times each skill appeared per job title.

    Sorted the results to highlight the most frequently requested skills.

    Selected the top 3 job titles in Australia and, for each of them, plotted the top 5 most in-demand skills using horizontal bar charts.

The resulting visualization gave me a clear picture of which skills employers value the most for the leading roles in the Australian data job market. This helped me identify not only general trends but also the specific skill sets that candidates should prioritize for different job titles.
 ![alt text](image-2.png)
 ### skill trends
 To understand not just which skills are important, but also how their demand has changed over time, I focused specifically on Data Analyst roles in Australia.

Here’s what I did:

    Extracted only Data Analyst job postings in Australia.

    Converted posting dates into months to track changes over time.

    Calculated the percentage of job postings that required each skill per month.

    Selected the top 5 most frequently requested skills.

    Used a line plot to show how demand for these skills evolved between 2020 and 2023.

The resulting chart highlights how employer demand shifts across months and years. This helps identify whether some skills (like SQL or Python) remain consistently in demand, while others rise or fall depending on trends, tools, or industry shifts.
![alt text](image-3.png)
# What I learned
Through this analysis, I deepened my understanding of how job market data can be used to identify trends in demand, salaries, and skill requirements for data professionals in Australia. I learnt how to preprocess job postings data, extract and transform relevant information (such as skills and salaries), and visualize results to make insights clearer. I also gained practical experience in using Python libraries such as pandas, matplotlib, and seaborn for exploratory data analysis.

# Insights 
### Skill Demand Trends

SQL remains the most dominant skill for Data Analysts in Australia, consistently appearing in over 40% of job postings.

Excel, Power BI, Python, and Tableau also remain highly relevant, with Power BI showing increasing demand in certain months.

### Salary vs Skill Demand

Some high-demand skills like SQL and Excel offer solid salaries (~AUD 100k+), but more specialized skills like Tableau, Python, and R command higher salaries despite lower job counts.

Niche technologies (e.g., Snowflake, Go) show strong salary potential even with smaller representation in job postings.

### Role-Based Salary Distribution

Senior roles (e.g., Senior Data Scientist, Senior Data Engineer) naturally attract higher salaries, often exceeding AUD 150k.

Data Engineers and Machine Learning Engineers enjoy higher average salaries compared to entry-level Data Scientists or Analysts, reflecting demand for engineering and deployment skills.

### Top Skills by Job Title

Data Engineers: SQL, Python, Azure, AWS, and GCP dominate, showing strong emphasis on cloud and database skills.

Data Scientists: Python and SQL are most critical, with R, Azure, and AWS also common.

Machine Learning Engineers: Python is central, alongside Java, Go, and deep learning-related skills like Numpy.
# Conclusion
The Australian data job market shows a clear reliance on foundational skills like SQL and Python, complemented by visualization tools (Excel, Power BI, Tableau) and cloud technologies (AWS, Azure, GCP). While job demand is highest for core skills, specialized skills provide opportunities for higher salaries.

For aspiring data professionals, focusing on a strong base in SQL and Python while strategically adding cloud, BI, or ML-related tools will open up both broad and high-paying opportunities. Employers value adaptability—professionals who combine traditional data skills with newer technologies are best positioned to succeed.