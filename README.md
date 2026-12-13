# Expiring Tax-Credit Affordability and Rent Burden in Massachusetts
**Team 1:** Tin Vu and Jason Sauer · ADAN/ADEC7900 Software Tools

## 1. Introduction
Our decision maker is the Low-Income Housing Tax Credit staff of the Massachusetts Executive Office of Housing and Livable Communities (EOHLC). EOHLC is the Commonwealth's allocating agency for the federal and state low-income housing tax credits. In that role it writes the Qualified Allocation Plan, which sets out how it will award and administer the federal credit ([EOHLC, 2025–2026 QAP](https://www.mass.gov/doc/2025-2026-lihtc-qap/download); [Mass.gov, LIHTC](https://www.mass.gov/service-details/low-income-housing-tax-credit-lihtc)). The staff decides which developments receive credits and how the Commonwealth's tax-credit housing is monitored over time. That includes deciding which aging properties need attention before their affordability rules run out.

The decision climate is shaped by a fixed calendar. Under the federal program, tax-credit properties must remain affordable for at least 30 years which means properties placed in service between 1997 and 2001 reach Year 30 between 2027 and 2031. HUD's national LIHTC database lists 136 such properties in Massachusetts, reporting 10,869 low-income apartments. The neighborhoods where they sit are already more strained than the state as a whole. In the median census tract containing one of these properties, 55.5% of renters spend at least 30% of their income on rent and utilities, compared with a median of 51.5% across all Massachusetts tracts (ACS 2020–2024). At the federal level, the One Big Beautiful Bill Act, signed July 4, 2025, permanently raised each state's 9% credit allocation by 12% beginning in 2026 ([EY](https://taxnews.ey.com/news/2025-1421-final-tax-reconciliation-legislation-modifies-low-income-housing-credit); [Nixon Peabody](https://www.nixonpeabody.com/insights/alerts/2025/07/16/low-income-housing-and-community-development-tax-credits-in-the-big-beautiful-bill)). EOHLC will have more credits to award at the same moment that a wave of older properties reaches its 30-year mark. That makes the balance between preserving existing affordable housing and building new units a real decision.

The stakes extend well beyond the agency. When a property passes Year 30 without a longer agreement or a preservation deal in place, its owner may raise rents toward market levels. The tenants affected are low-income by definition, and in these neighborhoods they are already stretched, so rent increases can mean displacement. The community also loses homes that are typically cheaper to preserve than to replace. One study of tax-credit properties found that new construction cost 25 to 45 percent more per unit over a 50-year lifecycle than acquiring and rehabilitating existing housing ([National Housing Conference](https://nhc.org/tight-budget-think-preservation/)). For EOHLC, checking affordability agreements early costs little next to discovering an expiration after rents have already reset. Knowing where large numbers of low-income apartments are approaching Year 30  and where renters already face high housing costs overlap tells staff where to look first.

**Research Question.** Which Massachusetts census tracts have both a large number of low-income apartments in tax credit properties reaching Year 30 between 2027 and 2031 and a high share of renter households spending at least 30% of their income on rent and utilities?

## 2. Data Summary
For this project, we combined two datasets to study affordable rental housing in Massachusetts. Our first source is the U.S. Department of Housing and Urban Development (HUD) which provides the property location, the year each property was placed in service, and the number of low income apartments it reports under the Low Income Housing Tax Credit (LIHTC) program. The usage of properties placed in service from 1997-2001 was chosen because they reach their 30th year between 2027-2031. That is an important milestone to help with identifying properties whose affordability agreements may need additional review. For this project, there are a total of 10,869 reported low income apartments in Massachusetts.

Our second source was the 2020-2024 American Community Survey (ACS) because it provides estimates for each census tract. A tract is a small geographic area that is used to describe the neighborhood around a property. The ACS dataset was mainly used to measure the size of each tract’s rental market and the share of renter households who spend at least 30% of their income on rent and utilities. We included only renter households with enough information to calculate how much of their income went toward rent and utilities.

We combined the datasets by using each property’s coordinates to identify its census tract. An initial issue was that out of the 136 HUD records, only 129 records had usable coordinates. These records covered 113 census tracts. For each tract we added up the reported low income apartments and then matched the tract to its ACS data. One of the tracts had no reported unit count so it couldn’t be used. The remaining 112 tracts were used to compare the number of low income apartments with the share of renters experiencing cost burden.

**Table 1. Summary statistics for the census tracts in the study**

| Measure | Tracts | Mean | Median | Min | Max |
| --- | ---: | ---: | ---: | ---: | ---: |
| Reported low-income units | 112 | 94.3 | 51.0 | 6.0 | 620.0 |
| Units per 100 renter households | 112 | 10.4 | 6.2 | 0.9 | 76.0 |
| Rent-burdened renters (%) | 113 | 55.4 | 55.5 | 20.9 | 84.5 |

Table 1 summarizes the three main measures used in the analysis. Rent burden estimates were available for all 113 matched tracts, while there was one missing tract from the reported unit count which resulted in the 112 tracts for the two unit measures.

The use of the February 2025 Expiring Use Inventory from the Community Economic Development Assistance Corporation (CEDAC) was to compare listed Section 8 housing contracts with the calculated LIHTC Year 30 milestone for selected properties. This lets us observe how varying the dates may be for some of these agreements. The Expiring Use Inventory is useful for housing staff to identify and verify agreements or renewals that may be coming up. The inventory reflects the dates available at the time but CEDAC notes that there can be delays in the reporting renewals.

## 3. Data Analytics
One of the main goals was to identify Massachusetts census tracts where many low-income apartments are in properties approaching Year 30 and where renters already face high housing costs. Figure 1 shows where those two conditions overlap across the 112 tracts in our analysis.

![Scatterplot of renter cost burden and reported low-income units by census tract, with 18 tracts highlighted for review](images/fig1_burden_vs_expiring_units.png)

*Figure 1. Renter cost burden and reported low-income units in properties reaching Year 30, 2027–2031.*

Figure 1 compares 112 Massachusetts census tracts. Each dot represents one tract. Moving to the right on the x-axis means a larger share of renters who spend at least 30% of their income on rent and utilities. While moving up along the y-axis means that the tract has more low income apartments in properties reaching 30 years between 2027-2031. 

We decided to use review thresholds to identify tracts who should be reviewed and to assist housing staff in deciding where to look first. The two dashed lines mark those cutoffs. The apartment count cutoff identifies the top quarter in our study which is used to focus on tracts with relatively large numbers of apartments in properties approaching Year 30. The renter cost cutoff is the median burden rate across the Massachusetts census tracts which comes out to ~52%. The statewide median provides a benchmark for identifying tracts where cost burden is at least as common as in the typical Massachusetts tract. 

The 18 blue dots represent census tracts that met both review thresholds. Where at or above the statewide tract median (51.5%) of renters are experiencing cost burden and at least 115 low income apartments are in properties approaching year 30. Together, these tracts account for 4,359 apartments, or ~41% of all reported low-income apartments in the matched tracts.

Across the 112 tracts in figure 1, using Pearson’s correlation coefficient to measure whether tracts with more reported low income apartments in properties approaching Year 30 also tended to have higher rates of renter cost burden. Pearson’s method was chosen because both measures are numerical and to observe if both measures increase together in a linear pattern. The correlation was r = 0.06, close to zero. So in reality, there was little relationship between the two measures and tracts with more apartments approaching Year 30 did not consistently have a significant relationship with higher renter cost burden.

The Boston census tract containing Mission Park had the highest reported low income unit count in the study, with 620 low income apartments at the property. Across that tract, an estimated 66% of renter households with measurable housing costs spent at least 30% of their income on rent and utilities. The tract met both review thresholds, making Mission Park a candidate for reviewing its affordability agreement as the property approaches Year 30 in 2030.

![Chart comparing census tract rankings by total reported low-income units and by units per 100 renter households](images/fig2_followup_rank_shift.png)

*Figure 2. How tract rankings change when low-income units are measured per 100 renter households.*

Figure 2 shows how tract rankings change when we account for the different number of renter households in each tract. The gray dots represent each tract’s rank by total reported low income apartments in properties approaching Year 30. While the blue dots rank tracts by the number of low income apartments in properties approaching Year 30 per 100 renter households. This makes comparisons of tracts with different sized rental markets more evenly weighted. The figure includes tracts that ranked in the top 10 under either measure. 

Across all 112 tracts, the two rankings were strongly correlated, with a Spearman rank correlation of ρ = 0.89. We used Spearman because we wanted to observe how much the order of tracts changed when we accounted for the size of each rental market. Comparing each tract’s position in the two rankings. Because a value of 1 would mean that the rankings were identical, a value of 0.89 indicates that tracts with higher total unit counts typically also are ranked higher in units per 100 households. 

The tract containing Leyden Woods in Greenfield (Tract 410, Franklin County) moved considerably from 22nd by total units to 2nd per 100 renter households. It has 164 reported apartments which amounts to ~49 per 100 renter households in that tract. The tract containing Mission Park in Boston (Tract 810.01, Suffolk County) also moved from 1st to 11th. Mission Park had the greatest number of reported apartments in the study but Leyden Woods accounted for a much larger share of its tract’s rental market.

The two rankings help  housing staff  decide where to prioritize review. Ranking by total count highlights the largest number of low-income apartments in properties approaching Year 30. This is beneficial for housing staff to review affordability agreements that would cover the most units.
While ranking units per 100 renter households shows how large that count is compared to the tract’s rental market since a property with fewer apartments can potentially still be important to a tract with a small rental market. Housing staff should consider using both rankings with renter cost burden to identify the tracts where maintaining the affordability agreement is most impactful.

The rankings show where the apartments are concentrated while the review cutoffs determine which tracts are strong candidates for review. To have effective review thresholds, you need to balance the cutoffs. Having a higher cutoff gives housing staff a smaller list to work through since it highlights the most drastic of tracts, while a lower cutoff includes more tracts that may still warrant review. We chose these cutoffs in our analysis, but when we compare different review threshold combinations. We can observe which tracts consistently qualify when criteria are more and less restrictive. 

**Table 2. How changing the review thresholds affects tract selection**

| Unit percentile | Rent burden cutoff (%) | Unit cutoff | Tracts selected | Reported units |
| ---: | ---: | ---: | ---: | ---: |
| 70 | 51.5 | 98.7 | 22 | 4,779 |
| 75 | 51.5 | 115.0 | 18 | 4,359 |
| 80 | 51.5 | 148.6 | 14 | 3,874 |
| 70 | 60.0 | 98.7 | 18 | 4,205 |
| 75 | 60.0 | 115.0 | 15 | 3,898 |
| 80 | 60.0 | 148.6 | 13 | 3,658 |

R was used to apply six combinations of review cutoffs to the same tract data and compare the results in one table. The main challenge is determining what combination of review thresholds give housing staff a manageable tract reviewing list. So testing different combinations highlights how the list changes under more and less restrictive conditions. One technical challenge was matching the HUD property coordinates to the Census tract boundaries. The 'sf' package from R was used to put the property points and tract boundaries in the same coordinate system.

As shown in Table 2, we tested six combinations of unit count and renter cost burden cutoffs to observe how much the tract candidates change. The least restrictive combination used 70th percentile for unit counts and the statewide tract median for renter cost burden. It identified 22 tracts with 4,779 reported low income units. In comparison, our original thresholds identified 18 tracts with 4,359 units. The strictest combination used 80th percentile for low income unit counts and a renter cost burden rate of at least 60%. It identified 13 tracts with 3,658 reported units. Those 13  tracts met the criteria in all six scenarios which make them a realistic starting point for housing staff reviewing affordability agreements.

**Table 3. Census tracts that met the review thresholds in all six scenarios**

| Tract ID | HUD properties | Reported low-income units | Rent burden (%) |
| --- | --- | ---: | ---: |
| 25025081001 | Mission Park LP | 620 | 66.0 |
| 25025080401 | Beryl Gardens Apts; Grant Manor; Mandela Homes LP; Orchard Park Off Site Phase I; Ruggles Assisted Living | 468 | 63.0 |
| 25013801101 | Chestnut Park Apts | 412 | 63.5 |
| 25017310102 | River Place Towers | 362 | 61.0 |
| 25025081302 | Academy Homes I; Wardman Apts | 238 | 67.3 |
| 25027731002 | Coes Pond Village | 227 | 61.2 |
| 25021400900 | Village at Brookline | 217 | 61.7 |
| 25013801902 | Maple Commons (Springfield); Maple Properties | 202 | 65.0 |
| 25003921300 | Mohawk Forest | 190 | 67.7 |
| 25027707100 | Olde English Village | 190 | 68.7 |
| 25025010500 | Symphony Plaza East | 188 | 72.1 |
| 25009206900 | Leisure Tower | 180 | 60.2 |
| 25011041000 | Leyden Woods | 164 | 60.3 |

*Unit counts are totals for each tract across the HUD properties listed.*

The 13 tracts in Table 3 met the review thresholds in all six scenarios and account for about 84% of the 4,359 reported low-income units on our original candidate list. Starting with these tracts would let housing staff focus on a smaller list since they satisfy the most restrictive criteria, which may indicate a more drastic situation. While also still reviewing affordability agreements for properties that account for most of the units originally flagged.

**Table 4. CEDAC cross-check for four selected properties**

| Property | LIHTC Year 30 | Listed Section 8 end date |
| --- | ---: | --- |
| Mission Park | 2030 | March 31, 2025 |
| Leyden Woods | 2027 | October 6, 2035 |
| Symphony Plaza West | 2031 | December 31, 2027 |
| Coes Pond Village | 2029 | Not listed |

*Source: [CEDAC February 2025 Expiring Use Inventory](https://cedac.org/wp-content/uploads/2025/03/ExpiringUseInventoryFeb2025.pdf).*

After identifying potential tract candidates for review, we compared the LIHTC Year 30 milestone for four properties with the Section 8 contract end dates listed in CEDAC’s February 2025 inventory. Table 4 highlights why housing staff need to review affordability agreements and rental assistance contracts separately. A past date is a reason to check for renewal. “Not listed” means the cross-check found no date for that property. Mission Park reaches Year 30 in 2030 but its listed Section 8 end date is March 31, 2025. Leyden Woods reaches Year 30 in 2027 but its listed Section 8 end date is October 6, 2035. Symphony Plaza West reaches year 30 in 2031 but its listed Section 8 end date is December 31, 2027. While there is no listed Section 8 end date for Coes Pond Village. These examples highlight how housing staff need to validate both the LIHTC affordability agreement and the status of any rental assistance contract for each property.

## 4. Conclusion
This study set out to find where Massachusetts' next wave of aging tax-credit housing meets neighborhoods where renters are already under strain. We selected the 136 properties in HUD's LIHTC database that were placed in service between 1997 and 2001, the cohort that reaches its 30th year between 2027 and 2031. We located 129 of them in 2020 census tracts using their coordinates and added up their reported low-income apartments by tract. We then merged those totals with 2020–2024 American Community Survey estimates of renter cost burden. A tract met both review thresholds if its renter cost-burden rate was at or above the statewide median (51.5%) and it had at least 115 reported low-income apartments in properties approaching Year 30. The unit cutoff was the 75th percentile among the tracts in the study. We then tested whether the list changes when apartments are measured per 100 renter households, and checked the flagged properties against CEDAC's inventory of expiring Section 8 contracts.

The answer to the research question is concentrated and specific. 18 census tracts combine many apartments reaching Year 30 with high renter cost burden. Together, these 18 tracts accounted for 4,359 low-income apartments, or about 41.3% of all reported low income apartments in the matched tracts. Some of the largest are around Mission Park in Boston (620 apartments, 66% of renters burdened), Chestnut Park in Springfield (412, 63.5%), and River Place Towers in Lowell (362, 61%). Overall, the neighborhoods around this cohort are already more strained than the typical Massachusetts tract: a median of 55.5% of renters are cost-burdened, against 51.5% statewide. Across all 112 tracts with both measures available, however, the size of a tract's expiring stock tells us almost nothing about how strained its renters are (r = 0.06). Identifying the overlap therefore requires both measures.

The two excursions sharpen that picture. Measured per 100 renter households, the ranking is broadly similar to the total-apartment ranking (Spearman ρ = 0.89), but smaller markets rise to the top. Greenfield and Gardner move into the top four because their expiring properties make up a large share of their local rental markets. The CEDAC cross check shows that Symphony Plaza West's Section 8 contract is listed to expire at the end of 2027, four years before it reaches LIHTC Year 30 in 2031. This gap gives housing staff a reason to verify the contract’s current status ahead of the Year 30 milestone.

These findings have limits. Reaching Year 30 marks a date to check a property's agreement, not a confirmed loss of affordability, and many Massachusetts properties carry longer commitments. ACS tract estimates have wide margins of error, especially in tracts with fewer renters, such as the Brockton tract whose high per-renter rate rests on an estimated 263 renter households. Seven HUD properties, including the Orchard Park developments, could not be located and are excluded from the tract analysis. The overlap thresholds are reasonable but not unique, and the CEDAC records were transcribed from a published PDF.

Future work could replace the 30-year milestone with the actual end dates recorded in each property's affordability agreement, follow rents at properties that have already passed Year 30, and extend the same approach to the 2002–2006 cohort that follows.

## 5. Policy Recommendation
**The Decision:** Facing limited administrative capacity, EOHLC staff must determine which tax-credit developments to prioritize for compliance and affordability checks entering 2027.

**Policy Recommendation:** We recommend organizing property evaluations into three distinct analytical tiers based on dataset findings:

1. Properties subject to overlapping expiration timelines
2. High-density developments lacking recorded Section 8 dates in CEDAC
3. Smaller housing markets identified via the relative concentration metric

**First-order effects.** Staff confirm agreement end dates early and preservation talks with owners begin before rents can reset. Tenants in the flagged properties get earlier notice and protection.

**Second-order effects.** Staff time and preservation funding shift away from other priorities. Owners may treat the review list as leverage when negotiating. Preserving these properties may compete with new construction for the expanded credits.

**Benefits and risks.** The benefits are lower cost per unit kept affordable than building new, and protection for the most stretched neighborhoods. The risks are spending effort on properties that already have longer agreements.

## 6. Repository Guide and How to Rerun

| Location | Contents |
| --- | --- |
| `README.md` | Final written report, figures, and key results |
| `code/CourseProject.qmd` | Quarto document containing the R analysis |
| `data/` | HUD property data and saved ACS and merged tract datasets |
| `images/` | Figures embedded in this report |
| `output/` | Results tables exported as CSV files when the analysis is run |

### Rerun the analysis

1. Clone or download this repository. Open `ADEC7900 Course Project.Rproj` in RStudio.
2. Make sure R, Quarto, and a LaTeX distribution such as TinyTeX are available for PDF rendering. Install the required R packages from the RStudio Console if needed.

   ```r
   install.packages(c("ggplot2", "tidycensus", "sf", "tigris", "rmarkdown", "knitr"))
   ```

3. If you do not already have a Census API key configured in R, [request a free key](https://api.census.gov/data/key_signup.html). Run the command below in your local RStudio Console using your own key, then restart R. Keep the key in your local R configuration and out of GitHub.

   ```r
   tidycensus::census_api_key("YOUR_CENSUS_API_KEY", install = TRUE)
   ```

4. With an internet connection, open `code/CourseProject.qmd` in RStudio and click **Render**. The document reads the included HUD file, downloads ACS estimates and Census tract boundaries, and generates the PDF, figures, and CSV results. The root `_quarto.yml` sets the working directory, so the file paths work as written.

## 7. Individual Contributions
- **Tin Vu:** Narrowed the research question to Massachusetts, set up the team repository, and created the Checkpoint 1 branch. Prepared the HUD and Census data, ran the R analysis, and created the figures. Worked with Jason to cross-check selected HUD properties against the CEDAC inventory. Wrote the Data Summary and Data Analytics sections, organized the repository files, and tested the Quarto render from a fresh clone.
- **Jason Sauer:** Proposed the project topic and developed the initial, broader research question. Coordinated the meeting with the professor, contributed to data research and R analysis, and worked with Tin to cross-check selected HUD properties against the CEDAC inventory. Created the Checkpoint 2 branch, edited the checkpoint report, and submitted it on GitHub. Found sources for the Introduction and wrote the Introduction, Conclusion, and Policy Recommendation sections.

## 8. Version Control & GitHub Collaboration
One challenge in using Git was simply getting into the habit of version control and making sure that we kept consistently updating it. Another was moving the analysis, data, and figures/images from R into separate folders for organization in Git while also keeping the QMD file still runnable. Using separate branches for version control was pretty straight forward a good habit to get into. We didn't really merge the different branches too often, so there is definitely some room for improvement still in terms of that.

## 9. AI Assistance Disclosure
GenAI tools are not a replacement for critical thinking skills and should not interfere with the stated course outcomes. The wholistic outputs of GenAI tools are not submitted as our own work. GenAI was used to help organize thoughts and research, brainstorm and identify potential data sources, expand the creative aspects of given solution, audit for grammatical errors, simplify and troubleshoot R and Quarto code, assist in joining data sets and creating visuals, and format the GitHub README. GenAI was used to draft and format the Individual Contributions section based on the work that each member completed. GenAI was used to create the Rerun the analysis section and document the steps for rerunning the analysis from a fresh clone. 
