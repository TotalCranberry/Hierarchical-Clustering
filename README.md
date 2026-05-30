# Hierarchical Clustering - Movie Genre Analysis

## Overview
This project performs hierarchical clustering on movie data to group films by genre similarity. The analysis uses the Jaccard distance metric and multiple linkage methods to identify natural clusters of movies based on their genre composition.

## Dataset
- **Source**: `movies.dat` (3,883 movies)
- **Format**: Pipe-delimited (::) with Latin-1 encoding
- **Features**: MovieID, Title, Genres, Year
- **Genre Categories**: 18 unique genres

### Data Cleaning
- Removed rows with missing values (0 rows)
- Removed movies with no genre information (0 rows)
- Extracted release year from title
- Created binary (multi-hot) genre encoding

## Genre Distribution
Top genres in dataset:
- Drama: 1,603 movies
- Comedy: 1,200 movies
- Action: 503 movies
- Thriller: 492 movies
- Romance: 471 movies

## Clustering Methods

### Distance Metric
**Jaccard Distance**: Ideal for binary, set-based genre data
- Formula: d_J = 1 - (|A ∩ B| / |A ∪ B|)
- Range: 0 (identical) to 1 (completely different)
- Mean distance across dataset: 0.8256

### Linkage Methods Evaluated
1. **Ward Linkage** (Primary)
   - Minimizes within-cluster variance
   - Produces compact, balanced clusters

2. **Single Linkage**
   - Uses minimum distance between clusters
   - More sensitive to outliers

3. **Average Linkage**
   - Uses average distance between clusters
   - Balanced approach

4. **Complete Linkage**
   - Uses maximum distance between clusters
   - Robust to outliers

## Results

### Optimal Number of Clusters: 7
Determined using:
- Dendrogram visual inspection
- Largest gap heuristic in merge distances

### Cluster Characteristics
| Cluster | N | Dominant Genres | Purity |
|---------|---|---|---|
| C1 | 116 | Documentary | 100% |
| C2 | 46 | Western, Drama | 71.7% |
| C3 | 377 | Thriller | 26.8% |
| C4 | 1,613 | Drama | 67.1% |
| C5 | 974 | Comedy | 76.3% |
| C6 | 288 | Horror | 79.5% |
| C7 | 469 | Action | 66.3% |

### Quantitative Metrics
- **Mean Cluster Purity**: 0.697 (well above random baseline of 0.056)
- **Intra-cluster vs Inter-cluster Distance Ratio**: 1.721
  - Movies within clusters are 1.72× more similar than across clusters
- **Entropy Reduction**: 1.617 bits
  - Baseline dataset entropy: 3.489 bits
  - Mean cluster entropy: 1.872 bits

## Visualizations Generated
1. `dendrograms.png` - Hierarchical dendrograms for Single and Average linkage
2. `genre_distribution.png` - Bar charts of genre distribution per cluster
3. `genre_heatmap.png` - Heatmap showing genre prevalence in each cluster

## Key Findings
1. **Meaningful Clustering**: The hierarchical clustering successfully captures genre structure
2. **Genre Overlap**: Drama appears across clusters due to its ubiquity
3. **Cohesive Genres**: Horror/Sci-Fi and Documentary form the most pure clusters
4. **Practical Application**: Results align well with intuitive film genre groupings

## Limitations
- Drama co-occurs with almost every other genre, reducing purity
- Rare genres (Film-Noir, Western, Musical) absorbed into larger clusters
- Binary encoding loses information about narrative tone and themes

## Files
- `movies.dat` - Source dataset
- Generated: `dendrograms.png`, `genre_distribution.png`, `genre_heatmap.png`

## Dependencies
- pandas, numpy
- scipy (linkage, dendrogram, pdist)
- matplotlib
- scikit-learn (MultiLabelBinarizer)

## Methods Comparison
- Ward linkage: Best for compact clusters, minimizes variance
- Average linkage: Balanced approach, good general performance
- Single linkage: Prone to chaining effects
- Complete linkage: Conservative, robust to outliers
