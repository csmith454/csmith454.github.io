---
layout: post
title: "Complications in Calculating Market Size"
date: 2026-12-29
published: true
---
The data I accessed from Moody's Orbis dataset has opened many doors, but I have encountered a locked one that I am hoping to pick open.  In order to calculate the variables I need to analyze an economic network in aggregate, I first need to calculate the market size of each sector I am studying.  While there are some data available for certain sectors' market size, others are much more nebulous, and all sectors bring methodological problems that I have to solve.  Moreover, the Kremlin's escalation of the war in Ukraine further complicates access to such data, as Moscow has limited reporting for organizations important to sanctioned Russian industries.  But, not all is lost!

One approach I consider involves synthesizing disparate calculations from various sources.  For example, Statista reports the size of the Russian pharamceutical industry (shown in the table below).  However, these reports are not available for oil and gas, maritime shipping, and agriculture sectors.  To calculate the market size of these other sectors, I could use what data is available from the Russian Ministry of Finance and reported by the Russian Federal Tax Service to supplement what it already available.  Furthermore, the Russian Financial Statements Database, published in 2025 by Bondarkov et al., provides financials on private and public, filing and non-filing companies across all of Russia's regions until 2023.  This database could provide a strong supplement and verification of other source's calculations, but still various problems arise from this approach.  Most notably, such disparate sourcing harms robustness as each report uses a different manner of calculation, and combining them without respect for their unique methods may create overlap or gaps.  

| Year | Commercial Market | Public Procurement | Parapharmaceuticals |
| :---: | ---: | ---: | ---: |
| 2020 | 1131 | 632 | 279 |
| 2021 | 1171 | 832 | 290 |
| 2022 | 1350 | 894 | 327 |
| 2023 | 1435 | 798 | 346 |
| 2024 | 1645 | 819 | 397 |
| 2025 | 1869 | 1029 | 464 |

*In billions of roubles*

Another approach involves using easily accessible sector turnover numbers from Russian Statistical Yearbooks.  This method brings consistency and replicability to the calculation of market size; a singular, widely-available source is a transparent way to obtain the numbers needed, but of course brings methodological problems.  First, yearly turnover is reported in aggregate sectors that do not always line up with the sectors I am hoping to calculate.  The 2025 Russian Statistical Yearbook reports turnover for enterprises and organizations in 'crop and animal production, hunting and related service activities,' 'extraction of petroleum and natural gas,' 'manufacture of basic pharmaceutical and pharmaceutical preparations,' and 'transportation and storage.'  Each sector is aggregated based on OKVED 2 codes (similar to U.S. NAICS codes), and do not easily align to the sanctioned sectors I want to study, nor to the NAICS codes that are used to filter the Orbis database.  The next step would be to determine the percentage of total sector turnover that correlates with the specific NAICS/OKVED codes in each reported sector.  This could be accomplished with a proxy such as percentage of total freight transported by maritime shipping compared to other modes after subtracting the total market size of the 'storage' sector.  Each sector would require a unique calculation based on context. Second, the data does not inlcude many small or medium-sized businesses, which is an important part of each economic network I plan to investigate.  I could add these after the fact, but would run in to similar problems of disparate sourcing as discussed above.  The following table reports potentially useful data from the 2021, 2024, and 2025 yearbooks.

| Year | Crop and Animal Production, Hunting and Related Service Activities | Extraction of Petroleum and Natural Gas | Manufacture of Basic Pharmaceutical and Pharmaceutical Preparations | Transportation and Storage |
| :---: | ---: | ---: | ---: | ---: |
| 2020 | 3272.8 | 9385.3 | 953.0 | 12679.2 |
| 2021 | 3753.7 | 16172.0 | 1392.1 | 15678.6 |
| 2022 | 4142.5 | 18686.4 | 1375.6 | 18159.6 |
| 2023 | 4637.5 | 20047.5 | 1425.7 | 20736.1 |
| 2024 | 5283.4 | 23856.9 | 1776.2 | 24288.4 |

*In billions of roubles*

The methodological problem of disparate sourcing rears its ugly head between these two tables.  The commercial market market size reported by Statista differs significantly from the manufacturing sector turnover reported in the statistical yearbook.  Manufacturing, as reported by Rossstat, does not take into account related services that make up the market size of the pharmaceutical industry at large.  One solution in this example would involve narrowing the chosen NAICS/OKVED 2 codes to those that are explicitly defined by the yearbook and using the reported total turnover to calculate the market share of each business reported in my Orbis query.  Ultimately, there is no easy solution; using the reported turnover still does not include small and medium-sized enterprises.  

Finding a unified and robust solution to this problem is one of the main tasks I have undertaken during the Winter holidays as I gear up to complete the data analysis needed for my thesis this semester.  Unfortunately, there is no perfect solution, so my task is to choose the best solution based on robustness, clarity, and consistency among other values.  Additionally, I can choose multiple solutions and conduct analysis across all of them, choosing one to highlight, while reporting the others to provide different perspectives that may alter my findings.  There is much work to do!




