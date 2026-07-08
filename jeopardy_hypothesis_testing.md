Winning Jeopardy: Hypothesis Testing in R
================
Prayas Sur Antu

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.1.4     ✔ readr     2.1.6
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.2     ✔ tibble    3.3.0
    ## ✔ lubridate 1.9.4     ✔ tidyr     1.3.1
    ## ✔ purrr     1.2.0     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

# Data Import

``` r
jeopardy = read_csv("C:/Users/USER/Downloads/jeopardy.csv")
```

    ## Rows: 19999 Columns: 7
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr  (5): Round, Category, Value, Question, Answer
    ## dbl  (1): Show Number
    ## date (1): Air Date
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
head(jeopardy)
```

    ## # A tibble: 6 × 7
    ##   `Show Number` `Air Date` Round     Category              Value Question Answer
    ##           <dbl> <date>     <chr>     <chr>                 <chr> <chr>    <chr> 
    ## 1          4680 2004-12-31 Jeopardy! HISTORY               $200  "For th… Coper…
    ## 2          4680 2004-12-31 Jeopardy! ESPN's TOP 10 ALL-TI… $200  "No. 2:… Jim T…
    ## 3          4680 2004-12-31 Jeopardy! EVERYBODY TALKS ABOU… $200  "The ci… Arizo…
    ## 4          4680 2004-12-31 Jeopardy! THE COMPANY LINE      $200  "In 196… McDon…
    ## 5          4680 2004-12-31 Jeopardy! EPITAPHS & TRIBUTES   $200  "Signer… John …
    ## 6          4680 2004-12-31 Jeopardy! 3-LETTER WORDS        $200  "In the… the a…

``` r
colnames(jeopardy)
```

    ## [1] "Show Number" "Air Date"    "Round"       "Category"    "Value"      
    ## [6] "Question"    "Answer"

``` r
# the clean_names() function from the janitor package would have been great here too
colnames(jeopardy) = c("show_number", "air_date", "round", "category", "value", "question", "answer")
```

``` r
sapply(jeopardy, typeof)
```

    ## show_number    air_date       round    category       value    question 
    ##    "double"    "double" "character" "character" "character" "character" 
    ##      answer 
    ## "character"

# Fixing Data Types

``` r
unique(jeopardy$value)
```

    ##  [1] "$200"    "$400"    "$600"    "$800"    "$2,000"  "$1000"   "$1200"  
    ##  [8] "$1600"   "$2000"   "$3,200"  "None"    "$5,000"  "$100"    "$300"   
    ## [15] "$500"    "$1,000"  "$1,500"  "$1,200"  "$4,800"  "$1,800"  "$1,100" 
    ## [22] "$2,200"  "$3,400"  "$3,000"  "$4,000"  "$1,600"  "$6,800"  "$1,900" 
    ## [29] "$3,100"  "$700"    "$1,400"  "$2,800"  "$8,000"  "$6,000"  "$2,400" 
    ## [36] "$12,000" "$3,800"  "$2,500"  "$6,200"  "$10,000" "$7,000"  "$1,492" 
    ## [43] "$7,400"  "$1,300"  "$7,200"  "$2,600"  "$3,300"  "$5,400"  "$4,500" 
    ## [50] "$2,100"  "$900"    "$3,600"  "$2,127"  "$367"    "$4,400"  "$3,500" 
    ## [57] "$2,900"  "$3,900"  "$4,100"  "$4,600"  "$10,800" "$2,300"  "$5,600" 
    ## [64] "$1,111"  "$8,200"  "$5,800"  "$750"    "$7,500"  "$1,700"  "$9,000" 
    ## [71] "$6,100"  "$1,020"  "$4,700"  "$2,021"  "$5,200"  "$3,389"

``` r
# Removing Nones, cleaning the text, and converting everything into numeric
jeopardy = jeopardy %>% 
  filter(value != "None") %>% 
  mutate(
    value = str_replace_all(value, "[$,]", ""),
    value = as.numeric(value)
  )
```

``` r
unique(jeopardy$value)
```

    ##  [1]   200   400   600   800  2000  1000  1200  1600  3200  5000   100   300
    ## [13]   500  1500  4800  1800  1100  2200  3400  3000  4000  6800  1900  3100
    ## [25]   700  1400  2800  8000  6000  2400 12000  3800  2500  6200 10000  7000
    ## [37]  1492  7400  1300  7200  2600  3300  5400  4500  2100   900  3600  2127
    ## [49]   367  4400  3500  2900  3900  4100  4600 10800  2300  5600  1111  8200
    ## [61]  5800   750  7500  1700  9000  6100  1020  4700  2021  5200  3389

# Normalizing Text

``` r
# The stringr library is automatically brought in when tidyverse is brought in

# Notice how there is a space in the regular expression
jeopardy = jeopardy %>% 
  mutate(
    question = tolower(question),
    question = str_replace_all(question, "[^A-Za-z0-9 ]", ""),
    answer = tolower(answer),
    answer = str_replace_all(answer, "[^A-Za-z0-9 ]", ""),
    category = tolower(category),
    category = str_replace_all(category, "[^A-Za-z0-9 ]", "")
  )
```

``` r
head(jeopardy)
```

    ## # A tibble: 6 × 7
    ##   show_number air_date   round     category                value question answer
    ##         <dbl> <date>     <chr>     <chr>                   <dbl> <chr>    <chr> 
    ## 1        4680 2004-12-31 Jeopardy! history                   200 for the… coper…
    ## 2        4680 2004-12-31 Jeopardy! espns top 10 alltime a…   200 no 2 19… jim t…
    ## 3        4680 2004-12-31 Jeopardy! everybody talks about …   200 the cit… arizo…
    ## 4        4680 2004-12-31 Jeopardy! the company line          200 in 1963… mcdon…
    ## 5        4680 2004-12-31 Jeopardy! epitaphs  tributes        200 signer … john …
    ## 6        4680 2004-12-31 Jeopardy! 3letter words             200 in the … the a…

# Making Dates More Accessible

``` r
jeopardy = jeopardy %>% 
  separate(., air_date, into = c("year", "month", "day"), sep = "-") %>% 
  mutate(
    year = as.numeric(year),
    month = as.numeric(month),
    day = as.numeric(day)
  )
```

# Focusing On Particular Subject Areas

``` r
n_questions = nrow(jeopardy)
p_category_expected = 1/3369 
p_not_category_expected = 3368/3369 
```

``` r
categories = pull(jeopardy, category)
n_science_categories = 0

# Count how many times the word science appears in the categories
for (c in categories) {
  if ("science" %in% c) {
    n_science_categories = n_science_categories + 1
  }
}

science_obs = c(n_science_categories, n_questions - n_science_categories)
p_expected = c(1/3369, 3368/3369)
chisq.test(science_obs, p = p_expected)
```

    ## 
    ##  Chi-squared test for given probabilities
    ## 
    ## data:  science_obs
    ## X-squared = 145.77, df = 1, p-value < 2.2e-16

``` r
n_history_categories = 0

# Count how many times the word science appears in the categories
for (c in categories) {
  if ("history" %in% c) {
    n_history_categories = n_history_categories + 1
  }
}

history_obs = c(n_history_categories, n_questions - n_history_categories)
p_expected = c(1/3369, 3368/3369)
chisq.test(history_obs, p = p_expected)
```

    ## 
    ##  Chi-squared test for given probabilities
    ## 
    ## data:  history_obs
    ## X-squared = 200.04, df = 1, p-value < 2.2e-16

``` r
n_shakespeare_categories = 0

# Count how many times the word science appears in the categories
for (c in categories) {
  if ("shakespeare" %in% c) {
    n_shakespeare_categories = n_shakespeare_categories + 1
  }
}

shakespeare_obs = c(n_shakespeare_categories, n_questions - n_shakespeare_categories)
p_expected = c(1/3369, 3368/3369)
chisq.test(shakespeare_obs, p = p_expected)
```

    ## 
    ##  Chi-squared test for given probabilities
    ## 
    ## data:  shakespeare_obs
    ## X-squared = 34.381, df = 1, p-value = 4.53e-09

I see p-values less than 0.05 for each of the hypothesis tests. From
this, I would conclude that I should reject the null hypothesis that
science doesn’t have a higher prevalence than other topics in the
Jeopardy data. I would conclude the same with history and Shakespeare.

# Unique Terms in Questions

``` r
# Pull just the questions from the jeopardy data
questions = pull(jeopardy, question)
terms_used = character(0)

for (q in questions) {
  # Split the sentence into distinct words
  split_sentence = str_split(q, " ")[[1]]
  
  # Check if each word is longer than 6 and if it's currently in terms_used
  for (term in split_sentence) {
    if (!term %in% terms_used & nchar(term) >= 6) {
      terms_used = c(terms_used, term)
    }
  }
}
```

# Terms In Low and High Value Questions

``` r
# Going only through the first 20 terms for shortness
# But you can remove the indexing to perform this code on all the terms
values = pull(jeopardy, value)
value_count_data = NULL

for (term in terms_used[1:20]) {
  n_high_value = 0
  n_low_value = 0
  
  for (i in 1:length(questions)) {
    # Split the sentence into a new vector
    split_sentence = str_split(questions[i], " ")[[1]]
    
    # Detect if the term is in the question and its value status
    if (term %in% split_sentence & values[i] >= 800) {
      n_high_value = n_high_value + 1
    } else if (term %in% split_sentence & values[i] < 800) { 
      n_low_value = n_low_value + 1
    }
  }
  
  # Testing if the counts for high and low value questions deviates from what we expect
  test = chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5))
  new_row = c(term, n_high_value, n_low_value, test$p.value)
  
  # Append this new row to our
  value_count_data = rbind(value_count_data, new_row)
  
}
```

    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect
    ## Warning in chisq.test(c(n_high_value, n_low_value), p = c(2/5, 3/5)):
    ## Chi-squared approximation may be incorrect

``` r
# Take the value count data and put it in a better format
tidy_value_count_data = as_tibble(value_count_data)
```

    ## Warning: The `x` argument of `as_tibble.matrix()` must have unique column names if
    ## `.name_repair` is omitted as of tibble 2.0.0.
    ## ℹ Using compatibility `.name_repair`.
    ## This warning is displayed once every 8 hours.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

``` r
colnames(tidy_value_count_data) = c("term", "n_high", "n_low", "p_value")

head(tidy_value_count_data)
```

    ## # A tibble: 6 × 4
    ##   term      n_high n_low p_value          
    ##   <chr>     <chr>  <chr> <chr>            
    ## 1 galileo   1      4     0.361310428526179
    ## 2 arrest    3      2     0.361310428526179
    ## 3 espousing 0      1     0.414216178242525
    ## 4 theory    12     13    0.414216178242525
    ## 5 olympian  0      2     0.248213078989924
    ## 6 football  19     27    0.856698213439322

I can see from the output that some of the values are less than 5.
Recall that the chi-squared test is prone to errors when the counts in
each of the cells are less than 5. I may need to discard these terms and
only look at terms where both counts are greater than 5.

From the 20 terms that I looked at, it seems that the term “indian” is
more associated with high value questions. Interesting!
