# IE6400 Project 3: Keyword Co-occurrence Network Analysis

**Author:** Huixin Hou

## Project Overview

This project uses keywords from 49 academic articles to explore how research topics are connected. Keywords appearing in the same article are linked, and their connection weight shows how often they appear together.

## Methods

- Created a symmetric weighted adjacency matrix.
- Built a keyword network using NetworkX.
- Calculated degree and strength for each keyword.
- Identified the top 10 keywords and keyword pairs.
- Plotted degree against strength with a trend line.

## Key Findings

- The network contains 248 keywords and 2,141 connections.
- *Organizational behavior* has the highest degree (166) and strength (265).
- The strongest keyword pair is *organizational behavior* and *organizational effectiveness*, appearing together in 11 articles.
- Strength increases almost linearly with degree, and a few keywords have much higher degree and strength than others.

## Repository Contents

- `Huixin Hou_Project_3.ipynb` — Notebook with code, results, and explanations.
- `data/keywords_data.csv` — Dataset used for the analysis.
- `report.md` — One-page report explaining the results.
- `README.md` — Project overview.

## How to Run

1. Clone this repository.
2. Install the required packages: `pip install pandas numpy networkx matplotlib jupyter`
3. Open `Huixin Hou_Project_3.ipynb` from the repository folder and run all cells.

## AI Usage Disclosure

ChatGPT was used as a learning and coding assistant for this project. Keyword co-occurrence analysis and the calculation of degree and strength were based on Module 11 course materials. ChatGPT assisted with constructing the symmetric weighted adjacency matrix, verifying network metrics, ranking the top 10 keywords and keyword pairs, organizing the results into clearer tables, and adding a linear trend line to the scatter plot.
