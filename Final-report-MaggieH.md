Apple pruning
================
Maggie Humenansky
2025-11-25

- [ABSTRACT](#abstract)
- [BACKGROUND](#background)
- [INTRODUCTION](#introduction)
- [STUDY QUESTION & HYPOTHESIS](#study-question--hypothesis)
  - [Question](#question)
  - [Hypothesis](#hypothesis)
  - [Prediction](#prediction)
- [METHODS](#methods)
  - [First Analysis](#first-analysis)
  - [Second Analysis](#second-analysis)
  - [Third Analysis](#third-analysis)
- [DISCUSSION](#discussion)
  - [Interpretation -](#interpretation--)
  - [CONCLUSION](#conclusion)
- [REFERENCES](#references)

# ABSTRACT

Apples have a significant economic value for fruit consumption in
2021(kantor and blazejczyk, 2023). The forecast for apple production in
the Unites States alone for 2025-2026 season is 11.7 billion pounds or
278.5 million bushels (USApple, 2025). With that forecast comes a great
economic stress for farmers, who have the pressure of productions and
quality of those apples. to reduce that pressure we are researching the
best ways to prune a tree to increase harvest yield.

Farmers have been using techniques to heighten their yield of fruit for
centuries. Farmers worldwide compete with weather, bugs, disease, and
more to get the best fruit they can. One technique called pruning, where
the tree branches are cut at nodes can help to increase fruit yield by
relocating nutrients and freeing space. With more space to access
sunlight and nutrients fruit can be more successful or larger.

# BACKGROUND

We know that trees use photosynthesis to resperate. The resources needed
for this are sunlight, water, and carbon dioxide. by pruning trees this
increases in space that leaves have to reach sunlight by getting rid of
others. The tree can then reallocate those resources for fewer growing
fruits increasing their fitness. Many factors can account for yield
including but not limited to species of tree, time of pruning, shape of
pruned, and environment (Chaploutskyi et al. 2023). It has been shown
that more pruning relative to the tree size has increased yield (Saritha
et al. 2021).

# INTRODUCTION

Apple production depends on environmental conditions and orchard
management, with pruning being one of the most important practices for
maintaining productivity. Like non-fruiting trees, apple trees naturally
invest heavily in vegetative growth, often creating dense canopies that
limit internal light. Reduced light penetration can inhibit bud
formation, restrict fruit development, and lower overall harvest
quality¹. Pruning opens the canopy, improves light distribution, and
promotes fruiting wood, making it essential for consistent production.

Pruning also improves airflow, reduces disease pressure, and supports
tree structure. Removing crowded or shaded branches helps maintain vigor
and supports more uniform fruit development across seasons. As a result,
pruned trees often achieve more reliable yields than unpruned trees,
particularly in regions where environmental variability increases stress
on fruit growth².

Commercial orchards often use categorical harvest ratings when direct
fruit counts are unavailable. These categories allow for practical
comparisons of overall yield trends. Understanding whether pruning
increases the likelihood of receiving a higher harvest classification is
especially relevant in Northern Utah, where fluctuations in temperature,
precipitation, and pollinator activity can impact yield.

This study tests whether pruned apple trees achieve higher categorical
harvest ratings than unpruned trees.

# STUDY QUESTION & HYPOTHESIS

## Question

Will pruning apple trees affect yield or size of fruit?

## Hypothesis

pruning will affect the size of fruit or overall yield.

## Prediction

If pruning does effect the size or overall yield, we predict that there
will be a larger proportion of fruit for pruned trees.

# METHODS

We have been provided a data set from the Wasatch Back Fruit Tree
Project, a citizen led research project through Utah State University
Extension. Their goal is to assemble data on the fruit tree varieties
that can reliably produce on the Wasatch Front (About the Wasatch,
n.d.).

The data set contains individual apple trees, their pruning status, and
a categorical fruit‐yield score. Each tree was labeled with a unique ID,
a pruning treatment (“Yes” or “No”), and a yield score ranging from 1 to
3, where 1 indicated minimal yield, 2 indicated normal yield, and 3
indicated adequate or high yield. The data set was imported into R and
cleaned to remove missing or incorrectly formatted entries. Pruning
status was converted into a factor, and yield scores were converted to
numeric values for analysis.

To visualize the relationship between pruning and fruit yield, we
created a box-plot with raw data points, allowing both group-level
comparisons and inspection of within-group variability. This
visualization provided an initial assessment of whether pruned trees
tended to produce higher yield scores.

For statistical testing, one analysis was conducted. We used a one-way
Analysis of Variance (ANOVA) to quantify how much of the variation in
fruit yield could be explained by pruning status. The ANOVA model used
fruit yield score as the response variable and pruning status as the
predictor. All analyses were completed in R.

## First Analysis

``` r
## one-sample t-test 
```

## Second Analysis

``` r
## Creating a linear model to try and determine whether pruning impacts apple harvest abundance
apple_lm <- lm(sizeofharvest ~ pruningstatus, data = apples)
resids <- apple_lm$residuals
qqnorm(resids)
```

<img src="Final-report-MaggieH_files/figure-gfm/second-analysis-1.png" style="display: block; margin: auto auto auto 0;" />

## Third Analysis

``` r
counts <- table(apples$sizeofharvest, apples$pruningstatus)

barplot(counts, main = "Distribution of Harvest Quantity by Tree Pruning", 
        cex.sub = 0.75, sub = "Total Number of Observations = 242",xlab = "Was the Tree Pruned?", 
        ylab = "Counts", ylim = c(0,100),col = c("#117733", "#44AA99", "#88CCEE"))
```

![](Final-report-MaggieH_files/figure-gfm/third-analysis-1.png)<!-- -->

# DISCUSSION

### Interpretation -

Of the 61 apple trees that were not pruned, five gave a big yield, 34
had an average yield, and 22 had minimal yield. Of the 82 apple trees
that were pruned, four had a large yield, 38 had an average yield, and
40 had a below average yield. The three categories of large, average and
below average are indicated in the box plot as numerical 3, 2, and 1
respectively. Unfortunately none of our data was significant as the
almost identical data set and box plot exhibit.

Additionally, we ran an ANOVA to test if pruning had an effect on fruit
yield. which resulted in a p-value of 0.115 and is therefore
insignificant. Our ANOVA also gave us a sum squared value of 0.85
highlighting the

### CONCLUSION

The ANOVA test showed a insignificant difference in harvest size between
pruned and unpruned trees (p = 0.115). Contrary to our prediction,
pruned trees did not have a larger harvest than unpruned. These results
suggest that pruning, in this data set, had no difference in the yield
for apple trees.

To further this study we can look at apple trees yield from year to year
after pruning to see an increase or decrease over time. This type of
study could also compare what type of pruning was used shown to have a
difference in (Chaploutskyi, 2023)

# REFERENCES

1.  About the Wasatch Back Fruit Tree Project. Utah State University.
    (n.d.)

2.  Chaploutskyi, A., Yakovenko, R., Butsyk, R., Polunina, A., &
    Zabolotnyi, O. (2023). Parameters of apple tree crowns depending on
    the crown shape and pruning time.

3.  ChatGPT. OpenAI, version Jan 2025. Used as a reference for functions
    such as plot() and to correct syntax errors. Accessed 2025-11-25.

4.  Saritha, B., Suresh Kumar, T., Kiran Kumar, A., Raja Goud, C. H., &
    Joshi, V. (2021). Effect of different levels of pruning and plant
    nutrients on vegetative growth and yield of apple Ber (Zizyphus
    mauritiana). *Journal of Pharma Innovation*, *10*(11), 01-8.

5.  Gomasta, J., Sarker, B., Haque, M., Anwari, A., Mondal, S., &
    Uddin, S. (2024). Pruning techniques affect flowering, fruiting,
    yield and fruit biochemical traits in guava under transitory
    sub-tropical conditions.

6.  Renquist, S. (2018, July 3). Fruit thinning. OSU Extension Service.

7.  Utah State University. (2024). About the Wasatch Back Fruit Tree
    Project.
