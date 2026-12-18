---
layout: post
title: Earthquake Tracker – Interactive Tableau Dashboard
image: "earthquake-banner.png"
tags: [Tableau, Data Visualization, Dashboard Design, Data Validation]
---

A client needed one dashboard to analyze global earthquake patterns from a 30-day sample of 2,228 earthquakes (July 11 – August 10, 2022). I built an interactive Tableau dashboard where every view is linked to one date filter, so users can step through the data day by day and watch everything update together.

[View the live dashboard](https://public.tableau.com/app/profile/arailym.amir5535/viz/Earthquakedashboard_17975297215690/EarthquakeTracker) · [GitHub repository](https://github.com/arailym-amir/earthquake-tracker-dashboard)

![Earthquake Tracker dashboard](/img/earthquake-dashboard.png)

---

## The question
Where do earthquakes happen, how strong are they, and how do frequency and intensity differ by location?

## Key findings
1. **North America dominates by count.** 53% of all earthquakes were in North America, followed by Central America (20%) and Asia (12%).
2. **Most frequent ≠ strongest.** Puerto Rico (386), Hawaii (348) and Alaska (270) had the most earthquakes, but mostly low magnitudes.
3. **Fewer but bigger.** Japan and Indonesia had far fewer earthquakes but much higher average magnitudes.
4. **The largest earthquake was in the Philippines**, and Chile appears 3 times in the top 10.

## Tools & method
- **Tableau:** maps, Top N filtering, percent-of-total, calculated fields, one shared date filter across all sheets
- **Data validation:** checked raw magnitude values against the real-world scale and documented the difference

## Limitations
- Only a 30-day sample, so seasonal or long-term patterns can't be seen.
- Magnitude values are a scaled index from the course dataset, not the standard Richter scale. They still rank earthquakes correctly.

---

*Data source: Data Science Infinity course dataset.*
