# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a personal learning and career-prep repository — a collection of notes and study materials, not an executable application. There is no build system, test suite, or CI/CD pipeline.

## Structure

```
Python/        # Markdown notes from DataCamp courses (data science learning path)
SQL/           # LeetCode SQL PDF study materials + practice question samples
CAREER PATH/   # Business Analyst career notes (job functions, required skills, career ladder)
_config.yml    # Jekyll theme config for GitHub Pages (jekyll-theme-leap-day)
```

## Content Organization

### Python notes (sequential DataCamp curriculum)
Files are numbered to reflect learning order:
1. Intro to DS in Python — NumPy, Pandas, Matplotlib basics
2. Intermediate Python — DataFrames, control flow, hacker statistics
3. Python DS Toolbox Part 1 — Functions, scope, lambdas, error handling
4. Intro to SQL for DS — SELECT, aggregates, ORDER BY, GROUP BY
5. Inner Joins & Set Operations — JOINs, UNION/INTERSECT/EXCEPT, subqueries
6. Intro to Relational Databases — CREATE/ALTER TABLE, constraints, foreign keys
7–8. Importing Data in Python — file I/O, NumPy/Pandas readers, SQLAlchemy, web APIs, Twitter API
9. Clean Data — data cleaning (stub)

### SQL notes
- `SQL/LeetCode/` — Two PDFs covering 36 LeetCode SQL problems
- `SQL/Practice Example/` — Freeform SQL challenge questions

### Career notes
- `CAREER PATH/Business Analyst.txt` — BA role breakdown: four job functions (Data Engineering, Data Requests, Data Recommendation, Data Modeling), required hard/soft skills, and a five-step career ladder from Entry Level BA to CXO

## GitHub Pages

The repo is published via Jekyll. The only config is `_config.yml` with `theme: jekyll-theme-leap-day`. Markdown files in the root and subdirectories are rendered automatically by GitHub Pages — no build step is needed locally.

## Conventions for Adding Notes

- Python notes go in `Python/` as plain Markdown or `.txt` files, numbered to preserve sequence.
- SQL materials go in `SQL/` (PDFs under `SQL/LeetCode/`, text notes under `SQL/Practice Example/`).
- Career or general notes go in `CAREER PATH/`.
- Keep files human-readable plain text or Markdown; no code execution environment is assumed.
