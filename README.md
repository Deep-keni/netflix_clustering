# Netflix Movies and TV Shows Clustering

## Project Overview

This is an **unsupervised machine learning project** that analyzes and clusters Netflix content to extract meaningful insights about content distribution, trends, and similarities. The project demonstrates how clustering algorithms can uncover hidden patterns in large entertainment datasets.

## What Does This Project Do?

The project performs a comprehensive analysis of Netflix's content library through multiple stages:

1. **Exploratory Data Analysis (EDA)** - Understanding content distribution, trends across years/countries, and identifying patterns
2. **Feature Engineering** - Converting raw data into meaningful numerical features for clustering
3. **Data Preprocessing** - Cleaning, encoding, scaling, and vectorizing data
4. **Dimensionality Reduction** - Using PCA to reduce feature space while retaining key information
5. **Clustering** - Applying K-Means algorithm to group similar content
6. **Insights Generation** - Deriving business-relevant conclusions from clusters

## How Is It Built?

### Data Source
The project uses the **Netflix Movies and TV Shows Clustering dataset** containing ~7,787 titles with 12 attributes:
- **show_id** - Unique identifier
- **type** - Content type (Movie or TV Show)
- **title** - Content name
- **director** - Director(s) name
- **cast** - Actor list
- **country** - Production country
- **date_added** - When added to Netflix
- **release_year** - Original release year
- **rating** - Content rating (TV-MA, PG-13, etc.)
- **duration** - Length (minutes for movies, seasons for shows)
- **listed_in** - Genres and categories
- **description** - Content synopsis

### Processing Pipeline

#### 1. Data Wrangling
- Handled missing values intelligently:
  - Filled director/cast nulls with "Unknown"
  - Filled country with mode value
  - Dropped rows with missing date_added/rating
- Extracted numeric duration values
- Converted dates to DateTime and extracted months

#### 2. Feature Engineering
- **Categorical Encoding:**
  - One-Hot Encoding for content type (Movie vs TV Show)
  - Ordinal encoding for ratings (preserving maturity order)
  - Binary features for top 5 genres
  - Numeric count of countries per title
  
- **Textual Processing:**
  - Expanded contractions (e.g., "don't" → "do not")
  - Converted to lowercase
  - Removed punctuation and extra whitespace
  - Applied TF-IDF vectorization to descriptions (500 features)

- **Feature Scaling:**
  - Standardized duration separately by content type
  - Applied StandardScaler to all features

#### 3. Dimensionality Reduction
- **PCA (Principal Component Analysis):**
  - Retained 95% variance for clustering
  - Reduced to 2 components for visualization
  - Improves algorithm efficiency and interpretability

#### 4. Clustering Model
- **Algorithm:** K-Means Clustering
- **Optimal Clusters:** Determined using:
  - **Elbow Method** - Finds the "knee" point where WCSS plateaus
  - **Silhouette Score** - Measures cluster compactness (range: -1 to 1)
- **Output:** 7 distinct content clusters

### Key Insights from Analysis

The 15+ visualizations reveal:
- Netflix has more movies than TV shows
- Seasonal release patterns (peak months for content launch)
- USA dominates content production
- Drama and International content are most prevalent
- TV-MA and TV-14 are most common ratings
- Movie durations typically range 40-120 minutes
- TV shows average 1-2 seasons
- Strong directors repeatedly contribute to Netflix

## Clustering Results

The K-Means algorithm identified meaningful content groupings:
- **Cluster distinctions based on:**
  - Content type (movies vs TV shows)
  - Duration patterns (short/long duration)
  - Content ratings (family-friendly vs mature)
  - Genre combinations
  - Textual description similarities

Each cluster represents a distinct Netflix content segment useful for:
- Content categorization
- Recommendation systems
- Inventory management
- Strategic content acquisition

## Technologies Used

- **Python 3.x**
- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Machine Learning:** scikit-learn
  - KMeans (clustering)
  - PCA (dimensionality reduction)
  - StandardScaler (feature scaling)
  - TfidfVectorizer (text processing)
- **Statistical Analysis:** scipy.stats

## Statistical Validation

Three hypothesis tests validated project findings:
1. **Movie vs TV Show Duration:** Significant difference confirmed
2. **Release Year vs Duration:** No significant relationship found
3. **Old vs New Content Duration:** Significant temporal differences

## Business Impact

This clustering analysis enables:
- **Content Categorization** - Automatic grouping of similar titles
- **Personalized Recommendations** - Better suggestion systems
- **Market Strategy** - Identify underserved content segments
- **Inventory Optimization** - Understand content portfolio composition
- **Regional Strategy** - Target content by geography and cultural preferences
- **Creator Partnerships** - Identify prolific, valuable directors

## Project Structure

```
netflix_clustering/
├── Netflix_Clustering.ipynb       # Main Jupyter notebook with full analysis
├── netflix_clustering.py          # Python script version of analysis
├── NETFLIX MOVIES AND TV SHOWS... # Dataset CSV
└── Netflix.pptm                   # Presentation slides
```

## Key Methodologies

1. **Unsupervised Learning** - No labeled target variable; clusters emerge from data patterns
2. **Exploratory Analysis** - Univariate, Bivariate, and Multivariate visualizations
3. **Production-Grade Code** - Well-commented, structured, deployment-ready
4. **Statistical Rigor** - Hypothesis testing validates major claims
5. **Business Alignment** - All insights tied to actionable business outcomes

## Conclusion

This project demonstrates how unsupervised machine learning transforms raw entertainment data into strategic business intelligence. By combining EDA, feature engineering, and clustering, the analysis reveals Netflix's content structure and provides a foundation for recommendation systems, content strategy, and market segmentation.

The resulting clusters offer Netflix stakeholders deep insights into content distribution patterns, helping inform decisions about future acquisitions, production focus areas, and personalized content delivery strategies.

---

**Author:** Deep Keni  
**Project Type:** Unsupervised Machine Learning  
**Date:** 2026
