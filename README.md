# Winning Jeopardy — Hypothesis Testing in R

A statistics project in R that uses chi-squared hypothesis tests to look for patterns in Jeopardy questions — which subject areas appear more often than chance would predict, and whether particular terms are associated with high-value questions. This started as a Dataquest guided project; I worked through it to practise hypothesis testing and text processing in R.

## What it does

- Imports and cleans the Jeopardy dataset: renames columns, strips currency formatting to make question values numeric, and normalises text (lowercasing and removing punctuation from questions, answers, and categories).
- Splits the air date into year, month, and day for easier analysis.
- Runs chi-squared goodness-of-fit tests to check whether specific topics (science, history, Shakespeare) appear as categories more often than a uniform baseline would predict.
- Extracts distinct longer terms (six or more characters) from the questions.
- For those terms, runs chi-squared tests of association to see whether a term is linked to high-value versus low-value questions.

## Key result

For science, history, and Shakespeare, the chi-squared tests all returned p-values below 0.05, so in each case I reject the null hypothesis that the topic appears no more often than chance — these subjects are over-represented as Jeopardy categories relative to a uniform baseline.

The term-versus-value analysis is more cautious: many terms produce cell counts below 5, where the chi-squared test becomes unreliable. The honest conclusion is that those terms should be dropped and only terms with larger counts trusted — a reminder that a test returning a p-value doesn't mean its assumptions were met.

## Tech stack

R, tidyverse (`dplyr`, `stringr`, `tidyr`, `readr`), base R `chisq.test`. Written in R Markdown.

## Notes

- The chi-squared test assumes expected cell counts of at least 5; several of the term-level tests fall below that, so their p-values shouldn't be over-interpreted. This limitation is called out directly in the analysis rather than ignored.
