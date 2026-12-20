# Winning Jeopardy: Hypothesis Testing in R

A statistics project in R that uses chi-squared tests to look for patterns in Jeopardy questions: which subject areas appear more often than chance would predict, and whether particular terms are associated with high-value questions. This started as a Dataquest guided project, which I worked through to practise hypothesis testing and text processing in R.

## What it does

- Imports and cleans the Jeopardy dataset: renames columns, strips currency formatting so question values are numeric, and normalises text (lowercasing and removing punctuation from questions, answers and categories).
- Splits the air date into year, month and day.
- Runs chi-squared goodness-of-fit tests to check whether specific topics (science, history and Shakespeare) appear as categories more often than a uniform baseline would predict.
- Extracts distinct longer terms (six or more characters) from the questions.
- Runs chi-squared tests of association to see whether those terms are linked to high-value or low-value questions.

## Key result

For science, history and Shakespeare, the tests all returned p-values below 0.05, so in each case I reject the null hypothesis that the topic appears no more often than chance. These subjects are over-represented as Jeopardy categories compared with a uniform baseline.

The term-versus-value analysis needs more care. Many terms produce expected cell counts below 5, where the chi-squared test becomes unreliable, so those terms should be dropped and only terms with larger counts trusted.

## How to run

Open `jeopardy_hypothesis_testing.Rmd` in RStudio with `jeopardy.csv` in the same folder and knit it. The rendered report is in `jeopardy_hypothesis_testing.md`.

## Tech stack

R, tidyverse (`dplyr`, `stringr`, `tidyr`, `readr`), base R `chisq.test`. Written in R Markdown.
