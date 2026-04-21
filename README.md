# Advanced Data Engineering & Analytics -- Assignment Week 3

**Made by Serdest Onat**

------------------------------------------------------------------------

## Selected Books

The two books chosen from Project Gutenberg:

-   *Frankenstein; or, The Modern Prometheus (1818)* by Mary
    Wollstonecraft Shelley\
-   *The Picture of Dorian Gray (1890)* by Oscar Wilde

------------------------------------------------------------------------

## Preparation

-   Stored metadata and URLs of the books in text format\
-   Removed content before the start marker and after the end marker\
-   Converted text to lowercase\
-   Removed whitespaces, punctuation, and numbers

------------------------------------------------------------------------

## Top 100 Most Common Words

-   Displayed the 100 most used words side by side for both books\
-   Created graphs for top 30 most used words for each book

------------------------------------------------------------------------

## Zipf's Law Curves

Zipf's law states:

> frequency ∝ 1 / rank

-   Both corpora follow Zipf's law closely on a log-log scale\
-   Fitted slopes (Zipf exponents) for top 1000 ranks:
    -   Frankenstein: -0.9881\
    -   The Picture of Dorian Gray: -1.1072
-   Both show excellent fit with R² \> 0.99

------------------------------------------------------------------------

## Type-to-Token Ratio (TTR)

TTR measures lexical diversity:

> TTR = unique words / total words (within a window)

-   Used non-overlapping windows of 1000 tokens

### Observations

-   Frankenstein has higher mean TTR → greater lexical diversity\
-   Dorian Gray has higher variability (std. dev. 0.0329 vs 0.0227)\
-   Both texts show stable lexical usage across narrative

------------------------------------------------------------------------

## Word Frequency vs. Word Length

-   Inverse relationship observed\
-   Shorter words are used more frequently

### Pearson Correlation

  Book                         Correlation (r)   p-value
  ---------------------------- ----------------- ----------
  Frankenstein                 -0.2288           2.42e-13
  The Picture of Dorian Gray   -0.2629           2.82e-17

-   Negative and statistically significant (p \< 0.001)

### Implications

-   Zipf's law of abbreviation\
-   Information-theoretic efficiency

### Boxplot Insight

-   Words with 4--6 characters show widest frequency range\
-   Words \>12 characters mostly appear in low-frequency tail

------------------------------------------------------------------------

## Summary Statistics

  Metric                            Frankenstein   The Picture of Dorian Gray
  --------------------------------- -------------- ----------------------------
  Total Tokens (with stopwords)     74,602         78,029
  Unique Types                      6,887          6,523
  Mean TTR (1k windows)             0.4403         0.4141
  Herdan's C                        0.7877         0.7797
  Mean Word Length (top 1k words)   6.25           5.76

**Herdan's C:**

> log(types) / log(tokens)

A scale-independent measure of lexical richness.

------------------------------------------------------------------------

## Conclusions

-   Zipf's law strongly holds for both novels\
-   Frankenstein shows higher lexical diversity\
-   Themes differ:
    -   Shelley → family, nature, morality\
    -   Wilde → social titles, characters, interior spaces
-   Word length and frequency show a strong negative relationship in
    both texts
