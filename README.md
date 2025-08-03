# LinkedIn Job Posting Data Analysis (PDAS)

## Project Overview

This project analyzes LinkedIn job posting data to identify factors that affect job views and application rates, with a special focus on technology-related positions. The analysis aims to uncover patterns that can help recruiters and job seekers understand what makes job postings more attractive and effective.

## Dataset Information

### Data Source
- **Platform**: LinkedIn job postings
- **Collection Period**: July 23-24, 2023
- **Total Records**: ~120,000 job postings
- **Format**: Multiple CSV files (postings1-4.csv) and one Excel file (postings5.xlsx)

### Key Features
- **job_id**: Unique LinkedIn job identifier
- **company_id**: Company identifier
- **title**: Job title
- **description**: Job description
- **salary information**: Min, max, and median salary with currency and pay period
- **location**: Job location
- **applies**: Number of applications submitted
- **views**: Number of times the job posting was viewed
- **work_type**: Full-time, Part-time, Contract, etc.
- **experience_level**: Entry, Associate, Executive, etc.
- **remote_allowed**: Whether remote work is permitted
- **application_type**: How applications are processed

## Data Processing & Feature Engineering

### Data Cleaning
1. **Merged multiple datasets** using inner joins on job_id
2. **Removed duplicate entries** and inconsistent data
3. **Handled missing values** by:
   - Filling null values in 'views' and 'applies' with 0
   - Filling null values in 'remote_allowed' with 0 (false)
4. **Dropped irrelevant columns** with insufficient data

### New Features Created
1. **Country & US State**: Extracted from location data
2. **Post Duration**: Time difference between listing and expiry dates
3. **Application-to-View Ratio**: Key metric for job attractiveness
4. **Adjusted Salary**: Converted all salaries to USD using exchange rates
5. **Adjusted Yearly Salary**: Normalized all salaries to yearly amounts
6. **Salary Range**: Categorized salaries into quartiles
7. **Tech Skill Count**: Number of technology-related keywords in job descriptions
8. **Tech Expertise Area**: Primary technology domain classification

### Technology Classification
Jobs were categorized into 8 tech expertise areas based on keyword analysis:
- Software Development
- Data Science & Analytics
- Cybersecurity
- Cloud Computing
- DevOps & Systems Engineering
- Artificial Intelligence & Machine Learning
- Product Management & UX/UI
- Networking & Telecommunications

## Key Findings

### 1. Application-to-View Ratios by Tech Area
- **Product Management & UX/UI**: Highest application rate (0.117)
- **Software Development**: Second highest (0.113)
- **Non-tech positions**: Lowest application rates

### 2. Geographic Insights
- **North Dakota**: Highest application-to-view ratio (0.21)
- **Delaware, Kentucky, Arkansas**: Strong performance (~0.13)
- Most job postings concentrated in major tech hubs

### 3. Salary Distribution
- **Tech positions**: Generally higher salaries than non-tech
- **Distribution**: Positively skewed, most salaries around $50,000-$200,000
- **Experience correlation**: Clear salary progression with experience level

### 4. Posting Duration Impact
- **30+ days**: Views start accumulating significantly
- **90+ days**: Steady increase in views
- **3+ months**: Major spike in visibility and applications

### 5. Work Type Analysis
- **Full-time positions**: Dominate view counts
- **Contract work**: Second highest in popularity
- **Hourly and yearly pay periods**: Most common

## Visualizations

The analysis includes comprehensive visualizations:

1. **Scatter plots**: Views vs Applications correlation
2. **Bar charts**: Application ratios by various factors
3. **Box plots**: Salary distributions by experience and work type
4. **Line graphs**: Cumulative views over posting duration
5. **Pie charts**: Work type and pay period distributions
6. **Histograms**: Salary distribution patterns
7. **Heatmaps**: Geographic performance analysis

## Technologies Used

- **Python**: Primary programming language
- **Pandas**: Data manipulation and analysis
- **Matplotlib**: Data visualization
- **NumPy**: Numerical operations
- **pycountry**: Country/location processing

## Installation & Usage

```bash
# Clone the repository
git clone [repository-url]

# Install required packages
pip install pandas matplotlib numpy pycountry openpyxl

# Run the analysis
jupyter notebook "Data Analysis.ipynb"
```

## File Structure

```
├── Data Analysis.ipynb    # Main analysis notebook
├── README.md             # Project documentation
├── postings1.csv         # Dataset 1
├── postings2.csv         # Dataset 2
├── postings3.csv         # Dataset 3
├── postings4.csv         # Dataset 4
├── postings5.xlsx        # Dataset 5
└── Slides.pdf           # Presentation slides
```

## Key Insights for Stakeholders

### For Recruiters:
1. **Location matters**: Consider posting in states like North Dakota for higher application rates
2. **Tech roles perform better**: Technology positions generate more engagement
3. **Posting duration**: Keep listings active for 90+ days for optimal visibility
4. **Salary transparency**: Clear salary information correlates with better application rates

### For Job Seekers:
1. **Tech skills valuable**: Technology expertise significantly improves job prospects
2. **Geographic flexibility**: Consider opportunities in high-ratio states
3. **Application timing**: Apply to jobs that have been posted for several weeks
4. **Full-time preference**: Most opportunities are in full-time positions

## Future Enhancements

1. **Machine Learning Models**: Predict application success rates
2. **Sentiment Analysis**: Analyze job description language impact
3. **Time Series Analysis**: Seasonal trends in job postings
4. **Industry Comparison**: Cross-industry analysis beyond tech
5. **Real-time Dashboard**: Live monitoring of job market trends

## Author

**Kaung Myat San (P2408655)**  
Class: DAAA/FT/1B/03  
Singapore Polytechnic  
Date: November 27, 2024

## License

This project is for educational purposes as part of the Data Analytics course at Singapore Polytechnic.