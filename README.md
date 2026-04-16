# Keyword Network & Frequency Analysis

## Overview
This project performs keyword frequency and network analysis on a dataset of textual keywords. The goal is to identify the most common terms and uncover relationships between keywords using co-occurrence patterns.

This type of analysis is commonly used in:
- Text mining
- Topic discovery
- SEO and content analysis
- Market research

---

## Objectives
- Perform word frequency analysis
- Build a keyword co-occurrence matrix
- Construct a keyword network graph
- Analyze keyword importance using degree and strength
- Identify top keyword pairs by co-occurrence
- Visualize relationships between keywords

---

## Dataset
- File: `keywords_data.csv`
- Contains keyword lists used for analysis
- Each row represents a group of keywords that co-occur

---

## Methods

### 1. Data Preprocessing
- Lowercasing text
- Removing duplicates within entries
- Tokenizing keyword lists

### 2. Word Frequency Analysis
- Count occurrences of individual keywords
- Identify the most frequent terms

### 3. Co-occurrence Matrix
- Construct a matrix capturing how often keyword pairs appear together
- Use permutations to count pairwise relationships

### 4. Network Analysis
- Convert the co-occurrence matrix into a graph using NetworkX
- Nodes represent keywords
- Edges represent co-occurrence relationships

### 5. Network Metrics
- **Degree**: Number of unique connections per keyword  
- **Strength**: Sum of co-occurrence weights  

### 6. Ranking & Insights
- Top 10 keywords by degree
- Top 10 keywords by strength
- Top keyword pairs by co-occurrence weight

### 7. Visualization
- Scatter plot of degree vs. strength
- Network graph of keyword relationships

---

## Key Insights
- High-degree keywords act as hubs connecting multiple topics  
- High-strength keywords represent frequently co-occurring terms  
- Strong keyword pairs reveal tightly related concepts  
- The network structure highlights dominant themes within the dataset  

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- NetworkX
- Jupyter Notebook

---

## How to Run

1. Clone this repository:
```bash
git clone https://github.com/yourusername/keyword-network-analysis.git
cd keyword-network-analysis