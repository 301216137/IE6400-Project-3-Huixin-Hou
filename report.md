# IE6400 Project 3: Keyword Co-occurrence Network Analysis

**Author:** Huixin Hou

## 1. Introduction

This project uses keywords from 49 academic articles to study how different research topics are connected. I did basic keyword cleaning by converting words to lowercase, removing extra spaces, skipping rows without keywords, and removing duplicate keywords within each article. Keywords that appear in the same article are linked together, and the connection weight shows how often they appear together. Besides, degree is the number of different keywords a keyword connects to, and strength is the total weight of its connections.

## 2. Network Overview

The network has 248 keywords and 2,141 connections. Each keyword is a node, and two keywords are connected if they appear in the same article. The network is undirected, so each keyword pair is counted as one connection. This shows how different research topics are linked in the dataset.

## 3. Most Important Keywords

Organizational behavior ranks first in both degree and strength, with a degree of 166 and a strength of 265, which means it connects to 166 different keywords. Organizational effectiveness ranks second, with a degree of 104 and a strength of 144.

The top five keywords are the same in both rankings. However, some positions are different. For example, strategic planning ranks eighth by degree but tenth by strength. This means that having more connections does not always mean having a higher total connection weight.

## 4. Strongest Keyword Pairs

The strongest pair is organizational behavior and organizational effectiveness, and they appear together in 11 articles. The next two pairs are organizational behavior with organizational structure (9 articles) and personnel management (8 articles).

Nine of the top 10 pairs include organizational behavior, which shows that it is connected to many important topics in these articles.

## 5. Degree vs. Strength

The scatter plot shows a positive relationship between degree and strength. Keywords with more connections usually have higher strength.

Most points are in the lower-left part of the plot, while a few have much higher degree and strength. This means that some keywords are more connected than others.

## 6. Limitations

This project only uses 49 articles, so the results may change if more articles are included. Also, two keywords appearing in the same article does not always mean they are closely related.
