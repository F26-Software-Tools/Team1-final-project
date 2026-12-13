# Expiring Tax-Credit Affordability and Rent Burden in Massachusetts
**Team 1:** Tin Vu and Jason Sauer · ADAN/ADEC7900 Software Tools

## 1. Introduction
Our decision maker is the Low-Income Housing Tax Credit staff of the Massachusetts Executive Office of Housing and Livable Communities (EOHLC). EOHLC is the Commonwealth's allocating agency for the federal and state low-income housing tax credits. In that role it writes the Qualified Allocation Plan, which sets out how it will award and administer the federal credit ([EOHLC, 2025–2026 QAP](https://www.mass.gov/doc/2025-2026-lihtc-qap/download); [Mass.gov, LIHTC](https://www.mass.gov/service-details/low-income-housing-tax-credit-lihtc)). The staff decides which developments receive credits and how the Commonwealth's tax-credit housing is monitored over time. That includes deciding which aging properties need attention before their affordability rules run out.

The decision climate is shaped by a fixed calendar. Under the federal program, tax-credit properties must remain affordable for at least 30 years which means properties placed in service between 1997 and 2001 reach Year 30 between 2027 and 2031. HUD's national LIHTC database lists 136 such properties in Massachusetts, reporting 10,869 low-income apartments. The neighborhoods where they sit are already more strained than the state as a whole. In the median census tract containing one of these properties, 55.5% of renters spend at least 30% of their income on rent and utilities, compared with a median of 51.5% across all Massachusetts tracts (ACS 2020–2024). At the federal level, the One Big Beautiful Bill Act, signed July 4, 2025, permanently raised each state's 9% credit allocation by 12% beginning in 2026 ([EY](https://taxnews.ey.com/news/2025-1421-final-tax-reconciliation-legislation-modifies-low-income-housing-credit); [Nixon Peabody](https://www.nixonpeabody.com/insights/alerts/2025/07/16/low-income-housing-and-community-development-tax-credits-in-the-big-beautiful-bill)). EOHLC will have more credits to award at the same moment that a wave of older properties reaches its 30-year mark. That makes the balance between preserving existing affordable housing and building new units a real decision.

The stakes extend well beyond the agency. When a property passes Year 30 without a longer agreement or a preservation deal in place, its owner may raise rents toward market levels. The tenants affected are low-income by definition, and in these neighborhoods they are already stretched, so rent increases can mean displacement. The community also loses homes that are typically cheaper to preserve than to replace. One study of tax-credit properties found that new construction cost 25 to 45 percent more per unit over a 50-year lifecycle than acquiring and rehabilitating existing housing ([National Housing Conference](https://nhc.org/tight-budget-think-preservation/)). For EOHLC, checking affordability agreements early costs little next to discovering an expiration after rents have already reset. Knowing where large numbers of low-income apartments are approaching Year 30  and where renters already face high housing costs overlap tells staff where to look first.


## 2. Data Summary
For this project, we combined two datasets to study affordable rental housing in Massachusetts. Our first source is the U.S. Department of Housing and Urban Development (HUD) which provides the property location, the year each property was placed in service, and the number of low income apartments it reports under the Low Income Housing Tax Credit (LIHTC) program. The usage of properties placed in service from 1997-2001 was chosen because they reach their 30th year between 2027-2031. That is an important milestone to help with identifying properties whose affordability agreements may need additional review. For this project, there are a total of 10,869 reported low income apartments in Massachusetts.

Our second source was the 2020-2024 American Community Survey (ACS) because it provides estimates for each census tract. A tract is a small geographic area that is used to describe the neighborhood around a property. The ACS dataset was mainly used to measure the size of each tract’s rental market and the share of renter households who spend at least 30% of their income on rent and utilities. We included only renter households with enough information to calculate how much of their income went toward rent and utilities.

We combined the datasets by using each property’s coordinates to identify its census tract. An initial issue was that out of the 136 HUD records, only 129 records had usable coordinates. These records covered 113 census tracts. For each tract we added up the reported low income apartments and then matched the tract to its ACS data. One of the tracts had no reported unit count so it couldn’t be used. The remaining 112 tracts were used to compare the number of low income apartments with the share of renters experiencing cost burden.

## 3. Data Analytics

Figure 1 compares the 112 Massachusetts census tracts. Each dot represents one tract. Moving to the right on the x-axis means a larger share of renters who spend at least 30% of their income on rent and utilities. While moving up along the y-axis means that the tract has more low income apartments in properties reaching 30 years between 2027-2031. The dashed line is the threshold for tracts who should be reviewed. There are 18 blue dots where at least 52.5% of renters are experiencing cost burden and at least 115 low income apartments are in properties approaching year 30. Across these tracts we found that there is very little relationship between the two measures (r = 0.05). Tracts with more apartments reaching 30 years do not have a significant relationship with a higher share of renters experiencing cost burden.

To identify where both conditions overlap more, we looked at tracts with at least 118 low income apartments in properties approaching 30 years and a renter cost burden rate of at least 51.5%. The first cutoff identifies the top quarter of tracts in our study by apartment count. The second is the median rent burden rate. 16 tracts met both conditions, which represents 3,919 low income apartments or about 37% of the reported apartments in the matched tracts.

The tract containing Mission Park … 

## 4. Conclusion

## 5. Policy Recommendation

## 6. Version Control

## 7. Repository Guide and How to Rerun

## Video

## AI Assistance Disclosure
GenAI tools are not a replacement for critical thinking skills and should not interfere with the stated course outcomes. The wholistic outputs of GenAI tools are not submitted as our own work. GenAI was used to organize thoughts and research, expand the creative aspects of given solution, audit for grammatical or programming errors.
