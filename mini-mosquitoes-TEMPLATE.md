Mini-mosquitoes
================
Maggie Humenansky
2025-11-25

- [ABSTRACT](#abstract)
- [INTRODUCTION](#introduction)
- [STUDY QUESTION and HYPOTHESIS](#study-question-and-hypothesis)
  - [Questions](#questions)
  - [Hypothesis](#hypothesis)
  - [Prediction](#prediction)
- [METHODS](#methods)
  - [Analysis 1: Host composition by WNV
    presence](#analysis-1-host-composition-by-wnv-presence)
  - [Analysis 2: Relationship between house finch blood meals and WNV
    positivity
    rate](#analysis-2-relationship-between-house-finch-blood-meals-and-wnv-positivity-rate)
- [DISCUSSION](#discussion)
- [CONCLUSION](#conclusion)
- [REFERENCES](#references)

# ABSTRACT

West Nile virus (WNV) circulates in bird–mosquito cycles with occasional
human spillover. We asked whether house finch blood meals at
surveillance sites predict the rate of WNV-positive mosquito pools in
Salt Lake City. We summarized host composition by WNV presence with bar
plots and tested whether house finch counts predict WNV positivity rate
using a simple generalized linear model. Results are interpreted with
key limitations and next steps for targeted surveillance.

# INTRODUCTION

West Nile virus (WNV) is an arbovirus transmitted primarily by Culex
mosquitoes, maintained through a bird–mosquito transmission cycle, and
occasionally infecting humans and other mammals as incidental hosts.
Understanding which bird species mosquitoes feed on helps identify
potential amplifying hosts—those that develop sufficient viremia to
transmit the virus back to mosquitoes (Troupin, 2016).

Mosquito blood-meal analysis provides a direct link between vector and
host. After mosquitoes are collected in the field, the abdomen is
dissected and DNA is extracted from the blood meal. Host identity is
determined by PCR amplification of a mitochondrial marker (cytochrome
oxidase I) followed by MinION nanopore sequencing and comparison to a
reference database such as GenBank using BLASTN. These methods allow us
to connect mosquito host choice with virus prevalence in local mosquito
pools. Previous studies (Komar et al. 2003) demonstrated that some bird
species, including house finches and American robins, maintain viremia
long enough to infect mosquitoes efficiently. Therefore, we hypothesize
that sites where mosquitoes have fed more frequently on these species
will also show higher rates of WNV-positive mosquito pools. Figure 1
illustrates the variation in viremia duration among North American birds
from Komar et al. (2003).

# STUDY QUESTION and HYPOTHESIS

## Questions

Which bird species acts as an amplifying host of WNV in Salt Lake City?
Do house finch blood meals predict site-level WNV positivity?

## Hypothesis

House finches are acting as important amplifying hosts of WNV in Salt
Lake City.

## Prediction

Sites with more house finch blood meals have higher WNV positivity
rates. Therefore, I predict that house finch blood-meal counts will be
positively associated with WNV-positive pool rate.

# METHODS

We have been provided a data set from Norah Sarrman, a professor of the
Computational Biology class at Utah State University. The goal of this
data set is to get more comfortable with R and coding by using this
practice dataset. This dataset contains many categories, including
location, year, month, latitude, longitude, habitat, host common, host
method, mosquito species, and trap type. With this given dataset, we
choose to focus on the species of host, host location, and mosquito
location. We first cleaned up this data to remove missing or incorrectly
formatted entries. We then imported this dataset into R to start the
analysis. To visualize this analysis, we started with a Box plot that
shows the host composition by the West Nile Virus presence. Host DNA was
then determined using the extraction and a database. We then plugged
this data into multiple plots to show different variations, such as how
prominent the association of host species and WNV locationally is. These
graphs also showed the species most likely to be carrying this disease
the longest.


    #first analysis

    counts_matrix \<- read.csv(minidata)

    host_cols \<- grep("\^host\_", names(counts_matrix), value = TRUE)

    if (length(host_cols) == 0) { stop("No columns matching '\^host\_' were found in counts_matrix.") } counts_matrix$loc_positives <- factor(counts_matrix$loc_positives, levels = c(0, 1))

    agg \<- stats::aggregate( counts_matrix[, host_cols, drop = FALSE], by = list(loc_positives = counts_matrix$loc_positives),
      FUN = function(x) sum(as.numeric(x), na.rm = TRUE)
    )
    need_levels <- setdiff(levels(counts_matrix$loc_positives), as.character(agg$loc_positives))
    if (length(need_levels)) {
      zero_row <- as.list(rep(0, length(host_cols)))
      names(zero_row) <- host_cols
      for (lv in need_levels) {
        agg <- rbind(agg, c(lv, zero_row))
      }
      ## restore proper type
      agg$loc_positives \<- factor(agg$loc_positives, levels = c("0","1"))
      ## coerce numeric host cols (they may have become character after rbind)
      for (hc in host_cols) agg[[hc]] <- as.numeric(agg[[hc]])
      agg <- agg[order(agg$loc_positives), , drop = FALSE] }

    overall \<- colSums(agg[, host_cols, drop = FALSE], na.rm = TRUE) host_order \<- names(sort(overall, decreasing = TRUE)) species_labels \<- rev(sub("\^host\_", "", host_order)) \# nicer labels

    counts0 \<- rev(as.numeric(agg[agg$loc_positives == 0, host_order, drop = TRUE]))
    counts1 <- rev(as.numeric(agg[agg$loc_positives == 1, host_order, drop = TRUE]))

    if (exists("cols") && length(cols) \>= length(host_order)) { species_colors \<- setNames(cols[seq_along(host_order)], species_labels) } else { species_colors \<- setNames(rainbow(length(host_order) + 10)[seq_along(host_order)], species_labels) }

    xmax \<- max(c(counts0, counts1), na.rm = TRUE) xmax \<- if (is.finite(xmax)) xmax else 1 xlim_use \<- c(0, xmax \* 1.08)

    op \<- par(mfrow = c(1, 2), mar = c(4, 12, 3, 2), \# big left margin for species names xaxs = "i") \# a bit tighter axis padding

    barplot(height = counts0, names.arg = species_labels, cex.names = .5, cex.axis = .5, col = rev(unname(species_colors[species_labels])), horiz = TRUE, las = 1, xlab = "Bloodmeal counts", main = "-WNV Sites", xlim = xlim_use)

    barplot(height = counts1, names.arg = species_labels, cex.names = .5, cex.axis = .5, col = rev(unname(species_colors[species_labels])), horiz = TRUE, las = 1, xlab = "Bloodmeal counts", main = "+WNV Sites", xlim = xlim_use) par(op)

    host_species_colors \<- species_colors

    To formally test whether mosquito feeding on house finches was associated with local WNV transmission, we fit a simple linear model with the proportion of WNV-positive pools per site (loc_rate) as the response variable and the number of house finch blood meals (host_House_finch) as the predictor. This model quantifies the strength and direction of the association observed in the descriptive plots. Model assumptions (normality and homoscedasticity of residuals) were assessed visually. We report the estimated regression coefficient (β) and associated p-value as indicators of statistical support.

    library(tidyr) library(ggplot2)

    hm \<- counts_matrix %\>% filter(!is.na(long), !is.na(lat)) %\>% transmute( long, lat, `WNV-positive pools (rate)` = loc_rate, `House finch blood meals` = host_House_finch ) %\>% pivot_longer(-c(long, lat), names_to = "metric", values_to = "value") %\>% mutate(value = ifelse(is.na(value), 0, value))

    xpad \<- diff(range(hm$long))*0.05
    ypad <- diff(range(hm$lat))\*0.05 xlim \<- range(hm$long) + c(-xpad, xpad)
    ylim <- range(hm$lat) + c(-ypad, ypad)

    ggplot(hm, aes(long, lat)) + borders("state", regions = "utah", colour = "grey75", fill = NA) + \# KDE hotspot, weighted by value stat_density_2d_filled( aes(weight = value, fill = after_stat(level)), contour_var = "ndensity", geom = "polygon", bins = 12, alpha = 0.9, adjust = 0.8 ) + \# optional faint contours stat_density_2d( aes(weight = value, color = after_stat(level)), contour_var = "ndensity", bins = 12, linewidth = 0.15, show.legend = FALSE ) + \# show sites lightly on top geom_point(aes(size = pmax(value, 0.0001)), alpha = 0.5, shape = 21, stroke = 0.2, fill = NA, color = "grey30", show.legend = FALSE) + coord_quickmap(xlim = xlim, ylim = ylim) + facet_wrap(\~ metric, nrow = 1) + scale_fill_viridis_d(option = "C", direction = -1, name = "Hotspot") + guides(color = "none") + theme_minimal() + labs(x = NULL, y = NULL)

`#second analysis`

Results from this analysis supports the hypothesis that mosquito feeding
on house finches is positively associated with WNV detection in Salt
Lake City. While these relationships are correlative, they highlight how
integrating molecular host identification with infection data can reveal
ecological drivers of virus amplification. Further work incorporating
multiple year sampling and environmental covariates (e.g., mosquito
abundance, habitat type) would strengthen inference and guide targeted
vector control.

## Analysis 1: Host composition by WNV presence

Host identity was determined using DNA extraction and sequencing of the
vertebrate cytochrome oxidase I gene, followed by BLAST comparison to
the GenBank reference database. We aggregated counts by site-level WNV
status (loc_positives: 0 or 1) and visualized the results as paired
horizontal bar plots. This visualization highlights which hosts are most
frequently represented at WNV-positive sites and serves as a qualitative
indicator of potential amplifying species.

## Analysis 2: Relationship between house finch blood meals and WNV positivity rate

This analysis and the plot show that the regression coefficient for
house finch blood meals was positive (β ≈ 0.03 ± 0.006, p = 4.54e-05),
indicating a highly statistically significant increase in WNV positivity
rate with higher house finch representation. This supports the
hypothesis that feeding on house finches contributes to local virus
amplification.To formally test whether mosquito feeding on house finches
was associated with local WNV transmission, we fit a simple linear model
with the proportion of WNV-positive pools per site (loc_rate) as the
response variable and the number of house finch blood meals
(host_House_finch) as the predictor. This model quantifies the strength
and direction of the association observed in the descriptive plots.
Model assumptions (normality and homoscedasticity of residuals) were
assessed visually. We report the estimated regression coefficient (β)
and associated p-value as indicators of statistical support.” \#Analysis
3 “Spatial kernel-density maps revealed that hot spots of house finch
blood meals and WNV-positive pools overlap in the central Salt Lake
Valley. This geographic correspondence indicates that mosquito feeding
activity on finches coincides with regions of elevated viral detection.
The overlap supports the hypothesis that spatial clustering of competent
hosts and vector contact helps sustain WNV transmission locally.

    Manually transcribe duration (mean, lo, hi) from the last table column

    duration \<- data.frame( Bird = c("Canada Goose","Mallard", "American Kestrel","Northern Bobwhite", "Japanese Quail","Ring-necked Pheasant", "American Coot","Killdeer", "Ring-billed Gull","Mourning Dove", "Rock Dove","Monk Parakeet", "Budgerigar","Great Horned Owl", "Northern Flicker","Blue Jay", "Black-billed Magpie","American Crow", "Fish Crow","American Robin", "European Starling","Red-winged Blackbird", "Common Grackle","House Finch","House Sparrow"), mean = c(4.0,4.0,4.5,4.0,1.3,3.7,4.0,4.5,5.5,3.7,3.2,2.7,1.7,6.0,4.0, 4.0,5.0,3.8,5.0,4.5,3.2,3.0,3.3,6.0,4.5), lo = c(3,4,4,3,0,3,4,4,4,3,3,1,0,6,3, 3,5,3,4,4,3,3,3,5,2), hi = c(5,4,5,5,4,4,4,5,7,4,4,4,4,6,5, 5,5,5,7,5,4,3,4,7,6) )

    cols \<- c(rainbow(30)[c(10:29,1:5)]) \# rainbow colors

    par(mar=c(5,12,2,2)) \# wider left margin for names bp \<- barplot(duration$mean, horiz=TRUE, names.arg=duration$Bird, las=1, col=cols, xlab="Days of detectable viremia", xlim=c(0,7))

    arrows(duration$lo, bp, duration$hi, bp, angle=90, code=3, length=0.05, col="black", xpd=TRUE)

# DISCUSSION

Results from this analysis supports the hypothesis that mosquito feeding
on house finches is positively associated with WNV detection in Salt
Lake City. While these relationships are correlative, they highlight how
integrating molecular host identification with infection data can reveal
ecological drivers of virus amplification. Further work incorporating
multi-year sampling and environmental covariates (e.g., mosquito
abundance, habitat type) would strengthen inference and guide targeted
vector control.

# CONCLUSION

Based on all analyses, sites with more mosquito blood meals from house
finches showed higher rates of WNV–positive mosquito pools, and spatial
hot spots of finch feeding overlapped with areas of elevated viral
activity. Together, these findings support the hypothesis that mosquito
feeding on house finches contributes to local WNV amplification in Salt
Lake City. This suggests that variation in host use—particularly the
presence of competent avian hosts—plays an important role in shaping
patterns of WNV transmission across the region.

# REFERENCES

1.  ChatGPT. OpenAI, version Jan 2025. Used as a reference for functions
    such as plot() and to correct syntax errors. Accessed 2025-11-25.

2.  Komar N. West Nile virus: epidemiology and ecology in North America.
    Adv Virus Res. 2003;61:185-234. doi: 10.1016/s0065-3527(03)61005-5.
    PMID: 14714433.

3.  Troupin A, Colpitts TM. Overview of West Nile Virus Transmission and
    Epidemiology. Methods Mol Biol. 2016;1435:15-8. doi:
    10.1007/978-1-4939-3670-0_2. PMID: 27188546.
