# 🎬 SQL Analysis: Sakila Database (Video Rental Store)

## Overview
Data analysis project on the **Sakila** database, which models the operations of a film rental store. The goal is to extract, analyze and relate information through SQL queries of increasing complexity.

## Tech stack
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

## Repository structure
```
videoclub-sakila-SQL/
│
├── README.md
├── sakila_queries.sql   # Project SQL queries
└── img/
    ├── diagrama_sakila.png    # Database diagram
    └── ejemplo_query.png      # Sample query and result
```

## About the database
Sakila holds structured data about a video rental store, with tables such as:
- `film`: titles, length, release year
- `actor`: actor data
- `customer`: customer information
- `rental`: rental records

![Sakila diagram](img/diagrama_sakila.png)

## Queries included
`sakila_queries.sql` covers:
- Filtering and selection with `WHERE` and `DISTINCT`
- Multi-table joins
- Subqueries
- Aggregate functions (`COUNT`, `AVG`, `SUM`)
- Sorting and grouping (`ORDER BY`, `GROUP BY`)
- Date functions (`DATEDIFF`)

![Sample query](img/ejemplo_query.png)

## Author
**Elena Pavón Fernández**
Assessment project, Module 2 · Adalab Data Analytics Bootcamp
