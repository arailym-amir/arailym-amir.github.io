---
layout: post
title: "Food Insecurity & Diabetes – U.S. County Analysis for TruBridge"
image: "trubridge-thumb.png"
tags: [Python, Statistics, Healthcare Analytics, Correlation, Data Visualization, SDOH]
---

For the TruBridge Healthcare Data Analytics Externship, I analyzed whether food insecurity lines up with adult diabetes across 3,144 U.S. counties. In the most food-insecure counties, about 14 in 100 adults have diabetes, compared with about 9 in 100 in the least food-insecure: a strong, steady pattern, though not proof of cause.

🔗 [Practitioner brief](https://arailym-food-diabetes-brief.netlify.app) · [Slide deck](https://gamma.app/docs/Counties-where-more-people-struggle-to-afford-enough-food-have-hi-bky8xswngcg7nsx) · [Video presentation](https://www.loom.com/share/9bde81c758d4400eba5ec5ba149541ac) · [GitHub repository (Python, notebooks, data)](https://github.com/arailym-amir/trubridge-food-insecurity-diabetes)

### 🎥 Watch my 4-minute presentation

<div style="position: relative; padding-bottom: 56.25%; height: 0; margin-bottom: 1.5em;"><iframe src="https://www.loom.com/embed/9bde81c758d4400eba5ec5ba149541ac?hide_owner=true&hide_share=true&hide_title=true" frameborder="0" allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border-radius: 8px;"></iframe></div>

![Diabetes rises step by step as county food insecurity rises](/img/trubridge-groups.png)

---

## Table of contents

1. [Executive summary](#executive-summary)
2. [Project context](#project-context)
3. [Why this question matters](#why-this-question-matters)
4. [Project 1: Finding and evaluating the data](#project-1-finding-and-evaluating-the-data)
5. [Project 2: Exploring and preparing the data](#project-2-exploring-and-preparing-the-data)
6. [Project 3: Testing the relationship](#project-3-testing-the-relationship)
7. [Project 4: Stress-testing the finding](#project-4-stress-testing-the-finding)
8. [Project 5: Communicating to practitioners](#project-5-communicating-to-practitioners)
9. [What this means for care teams](#what-this-means-for-care-teams)
10. [Limitations](#limitations)
11. [Next steps](#next-steps)
12. [What I learned](#what-i-learned)
13. [Tools and skills](#tools-and-skills)
14. [How to reproduce this analysis](#how-to-reproduce-this-analysis)
15. [Data sources and references](#data-sources-and-references)
16. [Appendix A: Data dictionary](#appendix-a-data-dictionary)
17. [Appendix B: Plain-English glossary](#appendix-b-plain-english-glossary)
18. [Appendix C: Key code](#appendix-c-key-code)

---

## 1. Executive summary

**The question.** Do U.S. counties where more people struggle to afford enough food also have more adults living with diabetes?

**The data.** County Health Rankings & Roadmaps (CHR&R) 2025 national data file from the University of Wisconsin Population Health Institute. It holds one row per county, with both measures from 2022: the share of residents who are food insecure (Feeding America's Map the Meal Gap) and the share of adults diagnosed with diabetes (CDC BRFSS-based, age-adjusted). After cleaning, **3,144 counties** were analyzed.

**The method.** A Pearson correlation to measure how closely the two percentages go together across counties, a Spearman correlation as a robustness check, and a four-group comparison to describe the size of the difference in plain language.

**The result.**

| Measure | Value | Plain meaning |
|---|---|---|
| Pearson correlation (r) | **0.737** | Strong positive relationship |
| 95% confidence interval | **[0.720, 0.752]** | A precise estimate; even the low end is strong |
| p-value | **< 0.001** | Very unlikely to be chance |
| r² | **≈ 0.54** | Food insecurity lines up with about half of the county-to-county differences in diabetes |
| Spearman correlation (rho) | **0.740** | Same result when using ranks, so a few extreme counties aren't driving it |
| Diabetes, least vs. most food-insecure quarter | **9.2% vs. 13.6%** | About 9 vs. 14 in 100 adults, roughly 1.5 times as many |

**What it can't tell us.** It doesn't show that food insecurity causes diabetes: household income likely shapes both and is also an ingredient in how both numbers are estimated. It describes counties, not individual patients. And food insecurity is only part of the picture, since counties with similar food insecurity still differ a lot in diabetes rates.

**What care teams might consider.** County food-insecurity levels may be useful as **one signal** for where to focus diabetes prevention and food-assistance programs, especially for rural and community hospitals. The finding is for planning places and programs, not for judging any individual patient's risk.

---

## 2. Project context

### The externship

This project was completed during the **TruBridge Healthcare Data Analytics Externship**, run through Extern. TruBridge is a healthcare technology company that works with rural and community hospitals. The externship asked each participant to take a real public health dataset through the full analytics workflow, from finding data to presenting findings to a practitioner audience, with an advisor reviewing each stage.

The work was organized into five projects:

| Project | Focus | Main deliverable |
|---|---|---|
| 1 | Find and evaluate a dataset | Dataset fitness checklist + research question |
| 2 | Explore and prepare the data in Python | Analysis-ready dataset + exploratory analysis |
| 3 | Choose and run a statistical method | Results + AI-reviewed interpretation |
| 4 | Stress-test the finding | 9-item stress-test checklist + revised interpretation |
| 5 | Communicate to practitioners | Chart, published brief, slide deck, video |

### My role

I did every step myself: choosing the path and dataset, cleaning and analyzing the data in Python (Google Colab), writing the interpretations, running AI reviews as a second reader, and building the final brief, deck, and presentation. Along the way I presented my progress to my externship advisor and met with a TruBridge mentor team.

### Timeline

| When | Milestone |
|---|---|
| Nov 2026 | Chose Path A, explored data sources, committed to the CHR&R national file |
| Dec 7, 2026 | Finished Project 2 (cleaning + exploratory analysis) |
| Dec 8, 2026 | Presented Projects 1–2 to my advisor |
| Dec 14–15, 2026 | Ran the analysis and AI review (Project 3) |
| Dec 17, 2026 | Mentor meeting with the TruBridge team |
| Dec 29, 2026 | Stress test (Project 4), chart, brief, and deck (Project 5) |
| Jan 11, 2027 | Externship end date |

---

## 3. Why this question matters

**Diabetes** is one of the most common and costly chronic conditions in the United States, and managing it is a daily concern for rural and community hospitals that serve patients with limited resources.

**Food insecurity** means not having reliable access to enough affordable, nutritious food. It's one of the **social determinants of health (SDOH)**: the conditions where people live, work, and eat that shape their health outside the clinic. Unlike many SDOH factors, food insecurity is something care teams can actually ask about, and they can connect patients to help (food banks, SNAP enrollment, medically tailored meals).

That makes the connection between the two worth checking. If counties with more food insecurity also carry more diabetes, that overlap could help healthcare organizations decide **where** prevention and support efforts may be most needed.

My expectation going in was a **positive** relationship. The reasoning: when money for food is tight, people often rely on cheaper, more processed, high-sugar foods, skip meals, and live with more stress, all of which are linked to diabetes risk. I also expected the link to be real but **modest**, because diabetes has many causes. That expectation turned out to be wrong in an interesting way (see [Section 6.5](#plain-language-size-four-equal-groups)).

---

## 4. Project 1: Finding and evaluating the data

### 4.1 Choosing a path

The externship offered two ways to start:

| | Path A: Source-first | Path B: Topic-first |
|---|---|---|
| Start with | A pre-bundled dataset | A specific question |
| Data work | Usually one file, no join | Often two or more files joined together |
| Best for | Exploring what's possible | A question you already care about |

I chose **Path A**. I didn't have a fixed topic in mind, and a single trusted source meant I could spend my time on analysis and interpretation instead of wrestling with joins. In hindsight this also paid off in Project 4: with no join, a whole category of risk (join-weighting errors) didn't apply.

### 4.2 Exploring sources

- **Washington State CHR&R file (39 counties).** My first look. It had the right structure, but 39 counties is a small sample, and a state-only finding would be hard to generalize.
- **CDC PLACES on Data.gov.** Considered as a second source. It's in long format (one row per county *per measure*), and its social-needs measures only covered 39 states plus DC at the time, so national coverage would have had gaps.
- **CHR&R 2025 national file.** My final choice: every U.S. county, hundreds of measures, one row per county, and clear documentation.

### 4.3 The dataset

**County Health Rankings & Roadmaps** is a program of the University of Wisconsin Population Health Institute. Each year it publishes county-level health outcomes and health factors for nearly every U.S. county, compiled from federal and national sources, along with detailed technical documentation and a data dictionary.

I used the **2025 national data file** (`2025 County Health Rankings Data - v4.xlsx`), specifically its **Additional Measure Data** tab.

### 4.4 The two variables

| | Predictor | Outcome |
|---|---|---|
| Column name | `% Food Insecure` (column ES) | `% Adults with Diabetes` (column DB) |
| Renamed to | `food_insecure_pct` | `diabetes_pct` |
| What it measures | Share of the county population without reliable access to enough food | Share of adults (18+) who have been diagnosed with diabetes |
| Source | Feeding America, Map the Meal Gap | CDC Behavioral Risk Factor Surveillance System (BRFSS) |
| Data year | 2022 | 2022 |
| Data dictionary code | v139 | v060 |
| Notes | A **modeled estimate** built from county factors like poverty, unemployment, and income | Self-reported diagnosis; **age-adjusted** so counties with older populations can be compared fairly |
| Type | Continuous (percent) | Continuous (percent) |

A detail that mattered later: **both measures come from 2022**, even though the file is the "2025" release. The years match, which I confirmed in the CHR&R Technical Documentation.

### 4.5 Dataset fitness checklist

Before committing, I evaluated the dataset against six fitness dimensions:

| Dimension | Question | My answer | Pass? |
|---|---|---|---|
| Structure | Is it tidy and analysis-friendly? | One row per county, one column per measure, single file | ✅ |
| Unit of analysis | Is it clear and consistent? | One U.S. county, identified by a 5-digit FIPS code | ✅ |
| Variable types | Do they suit a statistical test? | Both continuous percentages | ✅ |
| Sample size | Is there enough data? | ~3,150 counties | ✅ |
| Missingness | Is missing data manageable? | Under 0.5% of counties missing either measure | ✅ |
| Pairing plausibility | Is there a sensible reason to expect a link? | Well-documented connections between diet, cost of food, stress, and diabetes | ✅ |

### 4.6 The research question

- **Plain language:** Do U.S. counties where more people struggle to afford enough food also have more adults with diabetes?
- **Variable version:** Is `food_insecure_pct` (continuous) associated with `diabetes_pct` (continuous) across U.S. counties?

This is a **relationship** question, not a cause question. From the start, the goal was to describe how the two move together, not to claim one causes the other.

---

## 5. Project 2: Exploring and preparing the data

### 5.1 Mapping the file

Before writing any code, I built a reference sheet of exactly what was in the file:

| Item | Count | Explanation |
|---|---|---|
| Excel rows | 3,212 | 2 header rows + 3,210 data rows |
| Data rows | 3,210 | 3,159 counties + 51 state rows (50 states + DC) |
| Columns | 396 | Hundreds of health measures plus their confidence intervals |
| Unit identifier | FIPS | 5 digits: 2 for the state + 3 for the county (e.g., `01001` = Autauga County, Alabama) |

Washington, DC appears twice: once as a "state" summary row (FIPS 11000) and once as its own county-equivalent (FIPS 11001).

### 5.2 Loading the data, and the first bug

My first `pd.read_excel()` returned a shape of **(241, 3)**, nowhere near 3,000 rows. The workbook opens on an *Introduction* tab by default. The fix took three arguments:

```python
df = pd.read_excel('2025 County Health Rankings Data - v4.xlsx',
                   sheet_name='Additional Measure Data',  # the right tab
                   header=1,                               # real column names are on row 2
                   dtype={'FIPS': str})                    # keep leading zeros
```

Reading FIPS as text matters: as a number, `01001` becomes `1001`, which breaks joins and lookups. The corrected shape was **(3,211, 396)**: 3,159 counties, 51 state rows, and one empty formatted row at the bottom of the sheet that pandas reads as data.

### 5.3 Classifying the variables

| Variable | Type | pandas dtype | Unique values |
|---|---|---|---|
| FIPS | Nominal (identifier) | object | 3,210 |
| State | Nominal | object | 51 |
| County | Nominal | object | 1,866 (many county names repeat across states) |
| food_insecure_pct | Continuous | float64 | 194 |
| diabetes_pct | Continuous | float64 | 138 |

### 5.4 Describing each variable

After cleaning (3,144 counties):

| Statistic | Food insecurity (%) | Adult diabetes (%) |
|---|---|---|
| Mean | 14.41 | 11.13 |
| Median | 14.20 | 10.80 |
| Standard deviation | 3.47 | 2.31 |
| Minimum | 5.8 | 6.0 |
| 25th percentile | 11.9 | 9.4 |
| 75th percentile | 16.7 | 12.5 |
| Maximum | 28.8 | 21.5 |

**How I read this:**
- In a typical county, about **14 in 100 residents** are food insecure and about **11 in 100 adults** have diabetes.
- For both variables the **mean is a little above the median**, so both are **slightly right-skewed**: most counties sit in the middle, with a tail of counties with much higher rates.
- Using the mean ± one standard deviation, about two-thirds of counties fall between roughly **11% and 18%** food insecurity and **9% and 13%** diabetes.

![Distributions of food insecurity and diabetes across counties](/img/trubridge-distributions.png)

### 5.5 Missing values

Both variables had **15 missing counties**, and they were the **same 15 counties**:

| State | Missing counties | Why |
|---|---|---|
| Connecticut | Fairfield, Hartford, Litchfield, Middlesex, New Haven, New London, Tolland, Windham (8) | Connecticut replaced its counties with 9 planning regions. The regions *are* in the file with data, so the state is still covered. |
| Alaska | Prince of Wales-Outer Ketchikan, Skagway-Hoonah-Angoon, Valdez-Cordova, Wade Hampton, Wrangell-Petersburg (5) | Older borough and census-area boundaries and names |
| South Dakota | Shannon County | Renamed Oglala Lakota County |
| Virginia | Bedford City | Merged into Bedford County |

To decide what to do, I used the three standard types of missingness:

- **MCAR** (missing completely at random): unrelated to anything.
- **MAR** (missing at random): related to other measured variables.
- **MNAR** (missing not at random): related to the missing value itself, the dangerous kind.

These gaps exist **by design**: they're outdated geographies, not counties with unusual health or food insecurity. At **0.47%** of counties, and with no link to the values themselves, **dropping them** was the right call. It wouldn't bias the result.

### 5.6 Cleaning steps

| Step | Action | Rows after |
|---|---|---|
| 1 | Load the correct sheet | 3,211 |
| 2 | Rename the two research variables | 3,211 |
| 3 | Check duplicates (none found) | 3,211 |
| 4 | Remove 51 state summary rows + 1 empty row (blank `County`) | 3,159 |
| 5 | Drop 15 counties missing both measures | **3,144** |
| 6 | Save `analysis_ready_dataset.csv` | 3,144 |

![Cleaning funnel from raw file to analysis-ready counties](/img/trubridge-cleaning.png)

Removing the state rows mattered: leaving them in would have mixed two units of analysis (states and counties) and counted every state's population twice.

### 5.7 Looking at the relationship

The scatter plot showed a **clear upward band with considerable spread**. As food insecurity rises, diabetes tends to rise too, but counties with similar food insecurity still vary quite a bit in their diabetes rates. The pattern looked roughly straight (linear), with no obvious curve, which pointed toward Pearson correlation for Project 3.

![Scatter plot: U.S. counties with higher food insecurity have higher diabetes rates](/img/trubridge-scatter.png)

### 5.8 Thinking ahead about limits

Even at this stage, I named two issues to carry forward:

- **A confounder: median household income.** Lower-income counties may have both more food insecurity and more diabetes, so income could explain part of any link.
- **The ecological fallacy.** The data is county-level, so any finding describes counties, not the people living in them.

### 5.9 First presentation and feedback

I presented Projects 1–2 to my advisor on December 8. The feedback was that the presentation was clear, organized, and thorough. My advisor especially noted that I read FIPS as text to keep the leading zeros, checked that the 15 missing counties were only 0.47% before dropping them, read the skew from mean vs. median, and named the income confounder and ecological fallacy before being asked.

The two things to improve, which shaped everything I built afterward:

1. **Lead with the finding.** State the headline (does food insecurity line up with diabetes, and how strongly?) early, not after the process.
2. **Less process, more trust.** Spend less time on variable types and renaming, and more on what affects trust in the result: missing data, matching years, and confounders.

---

## 6. Project 3: Testing the relationship

### 6.1 Choosing the method

I compared the five methods covered in the program:

| Method | Use when | Fit for my data? |
|---|---|---|
| **Pearson correlation** | Two continuous variables, roughly linear relationship | ✅ **Chosen.** Both variables are continuous percentages and the scatter is roughly linear. |
| Spearman correlation | Ordinal data, or a monotonic but curved relationship, or heavy outliers | Closest alternative. Ranks throw away the actual values, so I used it as a **robustness check** instead. |
| Chi-square / Phi (Cramér's V) | Two categorical variables | ❌ Would mean chopping continuous percentages into categories and losing information |
| Linear regression | Predicting one continuous outcome from one or more predictors | Possible, but my question was about the strength of association, not prediction |
| Logistic regression | A binary (yes/no) outcome | ❌ My outcome isn't binary |

### 6.2 Checking the independence assumption

Every method above assumes each row is **independent**, like separate coin flips. Two patterns break this:

- **Repeated measurements** (the same county in many rows, e.g., across years): **No.** I confirmed 3,144 unique FIPS codes for 3,144 rows, all from one year.
- **Nested structure** (rows grouped inside bigger groups): **Mildly, yes.** Counties sit inside states, and counties in the same state share policies and conditions. I noted this as a limitation (more in [Section 7](#project-4-stress-testing-the-finding)).

### 6.3 Results

| Statistic | Value |
|---|---|
| Pearson r | **0.737** |
| 95% confidence interval | **[0.720, 0.752]** |
| p-value | **< 0.001** |
| n | 3,144 counties |
| r² | ≈ 0.54 |
| Spearman rho (robustness) | **0.740** |

### 6.4 What each number means

- **r = 0.737** measures how tightly the counties follow a straight line, from −1 to +1. In health and social data, anything above about 0.7 is considered **strong**, because so many factors affect health.
- **The confidence interval [0.720, 0.752]** is the range where the true correlation probably sits. It's **narrow** because 3,144 counties is a lot of data, and even the low end is strong. (It's likely a little too narrow; see Item 9 of the stress test.)
- **p < 0.001** means a pattern this strong would be very unlikely if there were no real relationship. But with 3,144 counties, even a tiny correlation would be "significant," so **r, not p, carries the finding**.
- **r² ≈ 0.54** means food insecurity lines up with about **half** of the county-to-county differences in diabetes. The other half comes from other factors.
- **Spearman rho = 0.740**, almost identical to Pearson, means the relationship holds when counties are ranked instead of measured. A few extreme counties are **not** what's making it strong.

**Strong but thick.** On the scatter plot, the cloud clearly tilts upward (that's the strength), but it's also thick: at 10% food insecurity, county diabetes rates range from about 6% to 14%. Both things are true at once. The relationship is strong, and food insecurity is not the whole story.

### 6.5 Plain-language size: four equal groups

A correlation coefficient doesn't tell a nurse or an administrator *how big* the difference is. So I split the 3,144 counties into four equal groups by food insecurity and compared average diabetes rates:

| Food insecurity group | Food insecurity range | Counties | Avg. adult diabetes | Plain language |
|---|---|---|---|---|
| Least food-insecure | 5.8–11.9% | 793 | 9.2% | about 9 in 100 |
| Low-mid | 12.0–14.2% | 797 | 10.3% | about 10 in 100 |
| High-mid | 14.3–16.7% | 801 | 11.5% | about 12 in 100 |
| Most food-insecure | 16.8–28.8% | 753 | 13.6% | about 14 in 100 |

Diabetes rises **step by step** across all four groups, and the most food-insecure counties have about **1.5 times** the diabetes rate of the least food-insecure. (The group sizes differ slightly because many counties share the same food insecurity value at the group boundaries.)

**The surprise:** I expected a modest link, because diabetes has so many causes. Instead the two lined up much more tightly than I predicted.

### 6.6 My first interpretation

Before asking AI anything, I wrote my own three-sentence interpretation:

> 1. U.S. counties that have higher food insecurity tend to have substantially higher diabetes rates.
> 2. The relationship is strong and consistent across counties (r = 0.737, p < 0.001, n = 3,144).
> 3. This finding describes counties, not individuals, so it doesn't show that food-insecure people are more likely to have diabetes, and median household income could be driving both food insecurity and diabetes.

### 6.7 Using AI as a second reader

The externship taught an **interpret-first rule**: write your own interpretation, *then* ask AI to challenge it, never the other way around. AI reviews statistics fluently, and that fluency makes its errors easy to trust. The four failure patterns to watch for: sliding into causal language, suggesting a method you've already ruled out, inventing limitations that don't apply, and missing assumption checks unless you name them.

I built a four-part prompt: my **actual numbers**, my **variables and their types**, my **own interpretation** word for word, and a **specific pushback request** ("Where am I overclaiming? Underclaiming? What limitation haven't I named?"), plus an instruction to critique, not rewrite. I ran it in a fresh chat with no prior context.

I then sorted every point the AI raised into three categories:

| AI's point | Category | My reasoning |
|---|---|---|
| "Substantially" is a claim about size; r doesn't show size | **Valid gap** | True. r shows how tightly counties follow the line, not how steep it is. |
| "Consistent across counties" hasn't been tested | **Valid gap** | One r is an average; I didn't test by region or state. |
| Placing p < 0.001 next to "strong" suggests p supports strength | **Valid gap** | p shows the result isn't chance; r shows strength. |
| "Slightly more certain" downplays the independence issue | Already addressed | I had already named state nesting. |
| Only one confounder named; reverse causation not mentioned | **Valid gap** | Diabetes can cause food insecurity through medical costs and lost work. |
| Didn't explain what Spearman matching Pearson shows | Already addressed | My notebook already said outliers aren't driving it. |
| Reported the confidence interval but didn't use it | **Valid gap** | The narrow interval shows a precise estimate. |
| r² ≈ 0.54 not mentioned | **Valid gap** | A clear way to show "about half." |
| County-level findings are still useful | **Valid gap** | Supports the practical value of the finding. |
| Both measures may be modeled from overlapping inputs | **Valid gap** | The most important point (developed in Project 4). |
| Counties aren't weighted by population | **Valid gap** | Minor; a small county counts as much as Los Angeles County. |
| Spatial autocorrelation (neighboring counties are similar) | Already addressed | An extension of my state-nesting limitation. |
| Check whether the diabetes measure is age-adjusted | **❌ Doesn't fit** | **A hallucinated limitation.** The CHR&R Technical Documentation lists Diabetes Prevalence as age-adjusted. |
| Are the 15 dropped counties random? | **Valid gap** | Fair; I checked and documented the pattern (Section 5.5). |

**Two bonus findings from checking the documentation myself:** the diabetes measure is already age-adjusted (so the AI's concern didn't apply), and both measures come from **2022**, which settled my advisor's "matching years" question.

### 6.8 Finalized interpretation (after AI review)

> 1. U.S. counties with higher food insecurity tend to have higher adult diabetes rates.
> 2. The relationship is strong and precise (Pearson r = 0.737, 95% CI [0.720, 0.752], n = 3,144): food insecurity accounts for about half of the county-to-county variation in diabetes (r² ≈ 0.54), and a Spearman check (rho = 0.740) shows a few extreme counties aren't driving it.
> 3. This finding describes counties, not individuals, and it doesn't show cause: median household income, rurality, or healthcare access could drive both, diabetes could also worsen food insecurity through medical costs, and both measures are modeled estimates that may share some inputs.
> 4. Even so, the county-level pattern is useful for identifying where food insecurity and diabetes burden overlap, which is where support for rural and community hospitals could matter most.

**What changed:** I removed "substantially" (r doesn't measure size), replaced "consistent across counties" with "precise" plus the confidence interval, stopped using the p-value as evidence of strength, added r², and added reverse causation and overlapping model inputs as limitations.

---

## 7. Project 4: Stress-testing the finding

### 7.1 Why stress-test

A finding with **known limits** and a finding with **hidden limits** look identical, until someone pushes. The externship used a real cautionary example: a widely reported study published in *Nature* found that athletes wearing red in combat sports at the 2004 Athens Olympics won more often than those wearing blue. The analysis was real and statistically significant, but when others tried to replicate it across more Olympic Games, the effect disappeared. The analysts didn't cheat; they just didn't push hard enough on what could go wrong.

The goal of a stress test isn't to kill the finding. Most findings survive; they just come out more qualified, and a qualified finding is a defensible one.

### 7.2 The nine-item checklist at a glance

| # | Item | Applies? | Dominant limit? |
|---|---|---|---|
| 1 | Correlation ≠ causation | Yes | **Yes** |
| 2 | Confounding | Yes | **Yes** (combined with shared modeled inputs) |
| 3 | Selection bias | Partly | No |
| 4 | Ecological fallacy | Yes | **Yes** |
| 5 | Multiple comparisons | No | No |
| 6 | Self-report / measurement bias | Yes | Second-tier, linked to #2 |
| 7 | Join-weighting concern | No | No |
| 8 | Temporal-misreading concern | No | No |
| 9 | Independence assumption | Partly | No |

### 7.3 Each item in detail

#### Item 1: Correlation ≠ causation
**Applies? Yes.**
r = 0.737 shows that food insecurity and diabetes rise together across 3,144 counties, but not why. At least three explanations fit the same number: food insecurity could raise diabetes risk (cheaper processed food, skipped meals, stress); diabetes could deepen food insecurity (medical costs, lost work hours); or a third factor such as poverty could drive both.
**Limit:** I can't claim that reducing food insecurity would lower diabetes rates. The finding is a county-level pattern, not an intervention recommendation.

#### Item 2: Confounding
**Applies? Yes, multiple plausible confounders.**
- **Median household income:** lower-income counties have more residents who can't afford enough food, and more diabetes risk through less healthcare access, more stress, and cheaper processed diets.
- **Rurality:** rural counties often have fewer grocery stores and fewer doctors or screening options.
- **Obesity and physical inactivity:** major diabetes risk factors that are also tied to poverty and the local food environment. Obesity may partly sit *on the path* (food insecurity → obesity → diabetes), so controlling for it could hide part of a real link.
- **Race and ethnicity:** these feed into the food insecurity model itself.

Median income and adult obesity are both in the CHR&R file, so they could be measured in a future analysis.
**Limit:** Part of r = 0.737 may belong to these factors rather than food insecurity itself. Because confounding and measurement problems can push the true relationship either up or down, 0.737 is not a precise measure of food insecurity's own link to diabetes.

#### Item 3: Selection bias
**Applies? Partly.**
The file covers nearly every U.S. county: 3,144 of 3,159 had both measures, so this is close to the full population, not a sample. The 15 dropped counties were outdated geographies, and Connecticut is still represented by its 9 planning regions, so no state is missing. The subtler issue: the diabetes numbers come from a telephone survey, which can under-reach people without stable phone access or who don't speak English or Spanish.
**Limit:** There's little county-level selection bias, but the survey behind the diabetes estimates may under-represent hard-to-reach residents, and the smallest counties' values rely more heavily on modeling.

#### Item 4: Ecological fallacy
**Applies? Yes.**
The unit of analysis is the county. r = 0.737 says counties with more food insecurity tend to have more diabetes; it says nothing about whether the *specific people* who are food insecure are the ones who have diabetes. A food-secure resident of a high food-insecurity county and a food-insecure resident of a low food-insecurity county are both folded into county averages.
**Limit:** I won't use this finding to describe individual patients (e.g., "a food-insecure patient is more likely to have diabetes"). It is stated at the level it was measured: counties, not people.

#### Item 5: Multiple comparisons
**Applies? No.**
I chose one pairing in Project 1, before running any tests, and didn't search the file's 396 columns for the strongest relationship. I ran one main test (Pearson). The Spearman check on the same pair rules out outliers or a curved pattern driving the result, not chance.
**Limit:** None for this analysis. Testing several outcomes or predictors later would call for a stricter significance threshold, such as an FDR (false discovery rate) correction.

#### Item 6: Self-report / measurement bias
**Applies? Yes, for both variables.**
`diabetes_pct` comes from the CDC's BRFSS survey, where people report whether a doctor has told them they have diabetes, so it counts only **diagnosed, self-reported** cases. Undiagnosed diabetes is likely more common in counties with less healthcare access, which may also be the more food-insecure counties. `food_insecure_pct` isn't measured directly either: Map the Meal Gap **estimates** it from county factors including poverty, unemployment, median income, homeownership, disability, and race/ethnicity, and county diabetes values are also model-based. If both models lean on similar county characteristics, part of the correlation could be built into the estimates.
**Limit:** Two biases push in opposite directions. Undercounted diabetes in high food-insecurity counties could make r too **low**; shared modeling inputs could make it too **high**. I can't tell which is larger, so this is linked to my dominant confounding limit: the number itself may be partly built into how the estimates are made.

#### Item 7: Join-weighting concern
**Applies? No.**
I used Path A: a single pre-bundled source where both variables sit on the same tab for the same counties. No second file was joined, so each county appears exactly once.
**Limit:** None from joining. *Note added after AI review:* each county counts equally, so a county of a few hundred people counts as much as Los Angeles County. The finding describes the **typical county**, not the typical resident.

#### Item 8: Temporal-misreading concern
**Applies? No.**
The data is a single snapshot: both measures come from 2022 data in the 2025 release, and no county appears more than once. I'm not comparing periods or describing change over time.
**Limit:** A single snapshot can't show which came first, and diabetes develops over many years while food insecurity is measured for 2022. This supports the reverse-direction possibility in Item 1.

#### Item 9: Independence assumption
**Applies? Partly.**
Each county appears once (3,144 unique FIPS codes), so there are no repeated measurements. But counties are nested within states, and neighboring counties share state Medicaid and food assistance policies, regional economies, and food environments, so they aren't fully independent. Pearson was still the right method for two continuous variables; this is a property of the data, not a wrong choice.
**Limit:** r = 0.737 is likely about right, but because similar neighboring counties are treated as independent, the p-value is likely too small and the confidence interval too narrow. The true uncertainty is wider than [0.720, 0.752].

#### Additional note: state-level differences
County Health Rankings notes that state-level effects in BRFSS-based measures can create differences across state lines, so comparing counties in different states adds some error.

### 7.4 My dominant limits

> My dominant limits are **correlation ≠ causation**, **confounding combined with shared modeled inputs**, and the **ecological fallacy**. Confounding and measurement are linked: poverty is both a real-world factor that could drive both variables *and* an ingredient in both estimates, so it could make the number itself misleading, not just limit how it's used. These three most affect what a care team can do with the finding and how much to trust its size.

### 7.5 AI pushback on the checklist

I ran the full checklist past AI as a generic reviewer, with explicit questions about thin "doesn't apply" reasoning, missing limits, connections between items, and vague phrasing. Then I decided item by item:

| AI's point | Decision | Why |
|---|---|---|
| Item 6 is more serious than I ranked it; shared inputs are documented | **Revise** + promote | The overlap is real, not hypothetical |
| "Upper bound" in Item 2 isn't justified | **Revise** | Undercounted diabetes could make r too low |
| Race/ethnicity missing; obesity may be a mediator | **Revise** | Fair and specific |
| Item 3: Connecticut coverage, phone-survey gaps, "no meaningful bias" too absolute | **Revise** | I checked: Connecticut is covered via planning regions |
| Item 5: Pearson ≈ Spearman isn't a reason against multiple comparisons | **Revise** | It rules out outliers, not chance |
| Item 7: equal weighting = typical county, not typical resident | **Stand by "No"** + add a note | No join, but the point is fair |
| Item 8: a snapshot can't show which came first | **Revise** | Links to reverse causation |
| Item 9: which direction is "overstated"? | **Revise** | The p-value is too small, the interval too narrow |
| State-level BRFSS differences | **Add a note** | Real but secondary |
| Significance vs. strength | **Stand by** | r already carries the finding |

**Reflection:**
> AI raised about ten specific concerns about my checklist. I revised items 2, 3, 6, 8, and 9, most importantly item 6, because AI showed that the overlap in modeling inputs is documented rather than hypothetical, so I moved it into my top limits alongside confounding. I stood by my "No" on item 7 because I didn't join any files, but I added a note that equal county weighting means the finding describes the typical county, not the typical resident. The most useful thing AI raised was the connection between confounding and measurement bias: poverty is both a real-world confounder and an input to both estimates, which made me realize the correlation's size, not just its meaning, needs a caution.

### 7.6 Revised interpretation (four parts)

The program's four-part structure: **Pattern → Strength → Limits → Implication**.

> Across 3,144 U.S. counties, places where more residents struggle to afford enough food tend to have noticeably more adults with diabetes: about 14 in 100 in the most food-insecure quarter of counties, compared with about 9 in 100 in the least, a strong and steady pattern. This doesn't show that food insecurity causes diabetes, because household income may shape both and is also part of how both numbers are estimated, and it describes counties rather than individual patients. Care teams at rural and community hospitals might consider county food-insecurity levels as one signal for where diabetes prevention and food-assistance referrals may be most needed, not as a way to judge any single patient's risk.

**From preliminary to revised:**

| Preliminary | Revised | Why |
|---|---|---|
| "Substantially higher" | "About 14 vs. 9 in 100" | A plain comparison instead of an unsupported size word |
| "Strong and consistent (r = 0.737, p < 0.001)" | "A strong and steady pattern" | No statistics for a practitioner audience |
| Income as a confounder | Income as a confounder **and** an input to both estimates | The stress test's most important finding |
| No implication | A soft "might consider" + a scope note | Something a care team can act on, or set aside |

---

## 8. Project 5: Communicating to practitioners

The final project was about packaging: same finding, three forms, for a busy reader who will never read a nine-item checklist.

### 8.1 The chart: from "shows" to "states"

A default chart *shows* data; a practitioner-ready chart *states* the finding. My original Project 2 scatter plot was titled "Food Insecurity vs. Diabetes by U.S. County," which fails the **title test** (it names variables but not direction) and had no trend line. The final version:

| Check | Before | After |
|---|---|---|
| Title states the direction | "Food Insecurity vs. Diabetes by U.S. County" ❌ | "U.S. Counties With Higher Food Insecurity Have Higher Diabetes Rates" ✅ |
| Plain-English axis labels with units | Close | "County Residents Who Are Food Insecure (%)" / "County Adults With Diabetes (%)" ✅ |
| Trend line | None ❌ | Red regression line ✅ |
| Clutter (gridlines, gray background) | None | None ✅ |
| One finding per chart | ✅ | ✅ |

A small technical lesson: in Colab, `plt.savefig()` must come **before** `plt.show()`, or the saved PNG comes out blank.

### 8.2 The practitioner brief

I wrote a 710-word, five-section brief (**Summary, Background, Methods, Finding, Implications**) for two readers: a TruBridge care team member ("Is this relevant to my patients and organization?") and a healthcare administrator ("What decision or resource question might this inform?").

Writing rules I followed: the Summary leads with the finding (never "This brief…"), no statistical jargon anywhere, Methods closes with exactly one limitation, and Implications use only soft verbs.

**AI clarity review.** I asked AI to read the draft as a non-statistician and flag anything confusing, without rewriting. It flagged 15 sentences, and I revised 14. Some of the most useful catches:
- "Food insecurity lines up with roughly half of the differences" would likely be misread as "causes half of diabetes cases," so I removed it.
- "The other half comes from other factors" sounded causal, so it became "other factors… are also likely involved."
- "Have more adults with diabetes" could mean raw counts (big counties have more of everything), so the title now says "higher **rates** of adult diabetes."
- "Rise and fall together" implied change over time in single-year data, so it became "whether counties higher on one tend to be higher on the other."
- "One signal of where *patients* may face both challenges" contradicted the counties-not-patients limit, so it became "which **communities**."

The brief is published as a standalone HTML page with the chart embedded: **[arailym-food-diabetes-brief.netlify.app](https://arailym-food-diabetes-brief.netlify.app)**.

### 8.3 The slide deck

The program's structure is four to five slides: **Headline → Visual → Finding + Limits → Implications → Background (optional)**. Only the headline slide carries a full sentence; every other slide should be readable in under five seconds.

| Slide | Title | Content |
|---|---|---|
| 1 | *Counties where more people struggle to afford enough food have higher rates of adult diabetes.* | The finding, standalone |
| 2 | 14 in 100 vs 9 in 100 | The chart + two big-number callouts |
| 3 | A strong pattern, with limits | Strong, steady pattern across 3,144 counties · Not proof of cause: income may shape both · Describes counties, not individual patients · **9 → 10 → 12 → 14 in 100** |
| 4 | What care teams might consider | One signal for diabetes prevention planning · Pairing diabetes education with food-assistance programs · For places and programs, not individual patient risk |
| 5 | Background | Data, counties, method |

I built the first draft in Gamma from my published brief, then **curated** it: I checked every phrase against the brief, deleted anything Gamma added that wasn't in it, put the slide titles in finding form ("14 in 100 vs 9 in 100" instead of "Visual"), and matched the theme to my portfolio's cream and sage colors.

### 8.4 The video presentation

A four-minute recorded presentation for a practitioner audience, built so that:
- The finding is stated in plain language within the first 30 seconds.
- No statistical jargon is used without explanation.
- Both main limits are named (not cause; counties, not people).
- It ends on what care teams might consider.

---

## 9. What this means for care teams

Using soft verbs on purpose: a correlational finding supports a possibility, not a prescription.

- **For TruBridge care teams:** county food-insecurity levels might be worth considering as **one signal** of which communities may face both challenges, for example when planning diabetes education or food-assistance programs at rural and community hospitals.
- **For healthcare administrators:** food insecurity may be worth looking at **alongside other county measures** when deciding where to focus prevention programs or community partnerships.
- **Scope:** this is a county-level pattern, best used for thinking about **places and programs**. Decisions about individual patients would need separate, patient-level evidence.

---

## 10. Limitations

All in one place, ordered by importance:

1. **Not proof of cause.** The analysis shows the two measures move together, not why. Reverse causation (diabetes → medical costs → food insecurity) is possible.
2. **Confounding and shared modeled inputs.** Income, rurality, obesity, and race/ethnicity may explain part of the link, and income and poverty are also ingredients in how both numbers are estimated, which could inflate the correlation.
3. **Counties, not people (ecological fallacy).** The finding can't be applied to individual patients.
4. **Measurement.** Diabetes counts only diagnosed, self-reported cases (possibly undercounted where healthcare access is low); food insecurity is a modeled estimate.
5. **Only part of the picture.** Food insecurity lines up with about half of the county differences in diabetes; counties with similar food insecurity still vary widely.
6. **Equal weighting.** Every county counts the same regardless of population, so the result describes the typical county, not the typical resident.
7. **Not fully independent.** Counties are nested in states, so the true uncertainty is wider than the reported confidence interval.
8. **One snapshot.** 2022 data can't show which came first or how the relationship changes over time.

---

## 11. Next steps

If I extended this analysis, in order of value:

1. **Account for income and obesity.** Both are already in the CHR&R file. A multiple regression with median household income (and, carefully, obesity as a possible mediator) would show how much of the link belongs to food insecurity itself.
2. **Check by region and rural vs. urban.** One national number can hide differences; the pattern may be stronger in some regions than others.
3. **Weight by population.** To describe the typical resident rather than the typical county.
4. **Handle the state nesting.** Methods that account for counties grouped within states would give a more honest measure of uncertainty.
5. **Read both model methodologies closely.** To understand exactly which inputs the food insecurity and diabetes estimates share.
6. **Compare years.** A future CHR&R release could show whether the relationship is stable over time, with care not to read a snapshot difference as real change.

---

## 12. What I learned

**Technical**
- Loading messy real-world Excel files correctly (sheet selection, header rows, keeping identifiers as text).
- Cleaning with documented decisions: why each row was dropped, how many, and whether it could bias the result.
- Choosing a statistical method by matching it to variable types and the shape of the data, and defending the choice.
- Reading statistical output honestly: r for strength, p for chance, the confidence interval for precision, r² for "how much," and a robustness check to rule out outliers.

**Analytical thinking**
- Stress-testing my own work. My biggest shift was from treating a strong result as "done" to asking what could make it misleading. The most important limit I found (income built into both estimates) was invisible until I pushed on how the data was made.
- Saying "doesn't apply" with real reasoning, not as a shortcut.

**Working with AI**
- Interpret first, ask AI second. AI caught real gaps (I had overstated size and missed reverse causation), and it also invented a limitation that didn't apply (age adjustment), which I disproved by checking the documentation. Agreeing or disagreeing with AI is fine, as long as there's reasoning behind it.

**Communication**
- Leading with the headline and translating statistics into "X in 100" comparisons.
- Writing for two different practitioner readers, and using soft verbs so a correlation reads as a possibility, not a directive.
- Taking feedback: my advisor's notes (lead with the finding; less process, more trust) changed how I structured everything after Project 2.

---

## 13. Tools and skills

| Category | Used |
|---|---|
| Languages and libraries | Python, pandas, NumPy, SciPy (`pearsonr`, `spearmanr`), Matplotlib, seaborn |
| Environment | Google Colab, Jupyter notebooks |
| Data | Excel (initial inspection), CSV |
| Statistics | Descriptive statistics, distributions and skew, missing-data analysis, Pearson and Spearman correlation, confidence intervals, robustness checks, assumption checks |
| Communication | Practitioner brief (HTML), Gamma slide deck, Loom video presentation |
| Publishing | Netlify, GitHub |
| AI | Structured AI review prompts as a second reader; critical evaluation of AI output |

---

## 14. How to reproduce this analysis

```text
trubridge-food-insecurity-diabetes/
├── README.md                          ← this report
├── data/
│   ├── analysis_ready_dataset.csv     ← 3,144 cleaned counties (FIPS, State, County, 2 variables)
│   └── README.md                      ← where the original file comes from
├── notebooks/
│   ├── 01_data_preparation.ipynb      ← raw Excel → analysis-ready CSV
│   └── 02_analysis.ipynb              ← EDA, Pearson, Spearman, groups, chart
├── images/                            ← all charts used in this report
├── docs/
│   ├── practitioner_brief.html        ← the published brief
│   ├── stress_test_checklist.md       ← full 9-item checklist
│   ├── ai_review_log.md               ← every AI review and my decisions
│   └── dataset_fitness_checklist.md   ← Project 1 evaluation
└── deck/
    └── slide_deck.pdf                 ← the 5-slide presentation
```

**To rerun the analysis** (no download needed):
1. Open `notebooks/02_analysis.ipynb` in Jupyter or Google Colab.
2. Make sure `data/analysis_ready_dataset.csv` is available at `../data/`.
3. Run all cells. Requires `pandas`, `numpy`, `scipy`, `matplotlib`, `seaborn`.

**To rerun the cleaning from scratch:**
1. Download the CHR&R 2025 national data file from [countyhealthrankings.org](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation).
2. Save it as `data/raw/2025 County Health Rankings Data - v4.xlsx`.
3. Run `notebooks/01_data_preparation.ipynb`.

---

## 15. Data sources and references

- **County Health Rankings & Roadmaps**, University of Wisconsin Population Health Institute. *2025 County Health Rankings National Data* (v4), Additional Measure Data. [countyhealthrankings.org](https://www.countyhealthrankings.org)
- **CHR&R 2025 Technical Documentation** (measure sources and years; age-adjusted measures) and **2025 Data Dictionary** (v060 Diabetes Prevalence; v139 Food Insecurity).
- **Feeding America, Map the Meal Gap** (food insecurity estimates, 2022 data). [map.feedingamerica.org](https://map.feedingamerica.org)
- **Centers for Disease Control and Prevention, Behavioral Risk Factor Surveillance System (BRFSS)** (diabetes prevalence, 2022 data). [cdc.gov/brfss](https://www.cdc.gov/brfss)

---

## Appendix A: Data dictionary

`data/analysis_ready_dataset.csv`, 3,144 rows × 5 columns:

| Column | Type | Description | Example |
|---|---|---|---|
| `FIPS` | text | 5-digit county code (2-digit state + 3-digit county). Read as text to keep leading zeros. | `01001` |
| `State` | text | State name | `Alabama` |
| `County` | text | County name | `Autauga` |
| `food_insecure_pct` | number | % of the county population that is food insecure (Map the Meal Gap, 2022) | `15.1` |
| `diabetes_pct` | number | % of adults (18+) with diagnosed diabetes, age-adjusted (BRFSS, 2022) | `11.3` |

---

## Appendix B: Plain-English glossary

| Term | Plain meaning |
|---|---|
| **SDOH** (social determinants of health) | Conditions where people live, work, and eat that affect health, like income, housing, and access to food |
| **Food insecurity** | Not having reliable access to enough affordable, nutritious food |
| **FIPS code** | A standard 5-digit ID for every U.S. county |
| **Unit of analysis** | What one row represents; here, one county |
| **Continuous variable** | A number that can take any value in a range, like a percentage |
| **Mean / median** | The average / the middle value. Mean above median means a tail of high values (right skew) |
| **Standard deviation** | How spread out the values are around the mean |
| **Missing data (MCAR, MAR, MNAR)** | Missing completely at random / related to other variables / related to the missing value itself |
| **Correlation (r)** | How tightly two measures move together, from −1 to +1 |
| **Pearson vs. Spearman** | Pearson uses the actual values; Spearman uses ranks, so extreme values can't drive it |
| **p-value** | How likely a pattern this strong would be if there were no real relationship |
| **Confidence interval** | The range where the true value probably sits |
| **r²** | The share of the differences in one measure that lines up with the other |
| **Confounder** | A third factor linked to both measures that could explain part of their relationship |
| **Mediator** | A step on the path between two measures (e.g., food insecurity → obesity → diabetes) |
| **Ecological fallacy** | Wrongly applying a group-level pattern to individuals |
| **Independence assumption** | The assumption that each row is a separate, unconnected piece of information |
| **Age-adjusted** | Adjusted so places with older or younger populations can be compared fairly |
| **Robustness check** | Re-checking a result a different way to see if it holds |
| **FDR correction** | A stricter threshold for "significant" when running many tests |

---

## Appendix C: Key code

**Load and clean**
```python
import pandas as pd

df = pd.read_excel('2025 County Health Rankings Data - v4.xlsx',
                   sheet_name='Additional Measure Data', header=1, dtype={'FIPS': str})
df = df.rename(columns={'% Adults with Diabetes': 'diabetes_pct',
                        '% Food Insecure': 'food_insecure_pct'})
df = df[df['County'].notna()]                                   # remove state + empty rows
df = df.dropna(subset=['diabetes_pct', 'food_insecure_pct'])    # drop 15 outdated geographies
df.to_csv('analysis_ready_dataset.csv', index=False)            # 3,144 counties
```

**Correlation, confidence interval, robustness check**
```python
from scipy.stats import pearsonr, spearmanr

result = pearsonr(df['food_insecure_pct'], df['diabetes_pct'])
ci = result.confidence_interval(confidence_level=0.95)
print(f"r = {result.statistic:.3f}, 95% CI [{ci.low:.3f}, {ci.high:.3f}], p < 0.001")

rho, p = spearmanr(df['food_insecure_pct'], df['diabetes_pct'])
print(f"Spearman rho = {rho:.3f}")
```

**Four equal groups**
```python
df['fi_group'] = pd.qcut(df['food_insecure_pct'], 4,
                         labels=['Lowest', 'Low-mid', 'High-mid', 'Highest'])
print(df.groupby('fi_group', observed=True)['diabetes_pct'].mean().round(1))
```

**Practitioner-ready chart**
```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(9, 6))
sns.regplot(data=df, x='food_insecure_pct', y='diabetes_pct',
            scatter_kws={'alpha': 0.4, 'color': '#2E5EAA', 's': 15},
            line_kws={'color': '#D62728', 'linewidth': 2.5})
plt.title('U.S. Counties With Higher Food Insecurity Have Higher Diabetes Rates', fontsize=14)
plt.xlabel('County Residents Who Are Food Insecure (%)')
plt.ylabel('County Adults With Diabetes (%)')
sns.despine()
plt.savefig('my_chart.png', dpi=150, bbox_inches='tight')   # save BEFORE show
plt.show()
```

---

*This project was completed as part of the TruBridge Healthcare Data Analytics Externship through Extern. All data is publicly available from County Health Rankings & Roadmaps.*

<style>
  table td, table td:first-child, table td * { color: #303a2f !important; opacity: 1 !important; }
  table td a { color: #4f6f4f !important; text-decoration: underline; }
  table th { color: #ffffff !important; }
</style>
