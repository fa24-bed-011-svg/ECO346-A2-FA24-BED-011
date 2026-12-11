# ECO346-A2-FA24-BED-011
**QUESTION#01**
The results show that changing the indicators from I1 to I3 affected country rankings more than changing the aggregation formula from I1 to I2. The total absolute rank change across the six countries was 26 positions for I1 to I3, compared with only 6 positions for I1 to I2. This suggests that adding female labour force participation has a greater influence on rankings than changing the arithmetic mean to a geometric mean. The relatively small changes between I1 and I2 may reflect positive correlations among the first five development indicators, as they capture overlapping dimensions of development. Pakistan experienced the largest change under I3, moving from 116th to 128th position. However, a single ranking cannot represent every aspect of a country's development or explain why these differences occur.
**Focus Country: Mexico (MEX)**
Mexico's world rankings under the three development indices are:
I1 (Arithmetic Mean): 75th
I2 (Geometric Mean): 76th
I3 (Including Female Labour Force Participation): 76th

### Figure 1: Development Index Rankings of Six Countries
![Figure 1 - Updated Country Rankings](figures/Figure1_Country_Rankings.svg)

**QUESTION#02**
The Spearman correlation heatmap shows that female labour force participation is the least correlated indicator with the other seven indicators. Its correlation values are close to zero, suggesting that it captures a relatively independent dimension of development. Including it in a composite index can therefore provide additional information and affect country rankings. Zimbabwe provides an example of a different development profile. Despite having relatively low GDP per capita, tertiary enrollment and internet use, it has comparatively high female labour force participation. This departure shows that countries do not always follow the general development pattern. I selected small multiples because they make it easy to compare the six indicators within each country. However, comparing the same indicator across all six countries is less convenient because the profiles appear in separate panels.
### Figure 2a: Spearman Correlation Heatmap

![Figure 2a](figures/Figure2a_Spearman_Heatmap.svg)

### Figure 2b: Development Profiles of Six Countries

![Figure 2b](figures/Figure2b_Country_Profiles.svg)

### Question 3: Interpretation

The logarithmic graph (Panel b) provides a truer picture of GDP per capita growth because it makes percentage changes and long-term growth patterns easier to understand. The linear graph shows absolute changes more clearly but may hide earlier fluctuations as GDP per capita increases over time.
I selected 2000 as the base year because it provides a useful reference point for comparing GDP per capita over the period. The index value is 100 in 2000. Choosing a different base year would change the index values and reference point, but the underlying growth pattern would remain the same.
In the last five years (2018–2022), the centered moving average and HP trend show slightly different patterns. The moving average was higher than the HP trend in 2018, while the two were almost equal in 2019. In 2020, the moving average was lower. It is unavailable for 2021 and 2022 because centered averages require future observations. The HP trend remains available and provides a smoother estimate of long-term movement.

### Figure 3: Mexico GDP per Capita, 1950–2022

![Figure 3: Mexico GDP per Capita](figures/Figure3_Mexico_Four_Panels.svg)
**Base Year:** 2000
**Average Annual GDP per Capita Growth Rate (1950–2022):** 2.13%

### Question 4: Interpretation

The standard deviation of log GDP per capita increased from 0.94 in 1950 to 1.19 in 2022 for the six selected countries. This indicates overall divergence, meaning that income differences among these countries increased. The same pattern appears across all 141 countries, where the standard deviation increased from 0.94 to 1.27. Therefore, the world as a whole also experienced overall divergence.
Figure 4a presents the historical GDP per capita paths using calendar years. However, it does not clearly show how countries' growth paths compare relative to their own doubling years. Figure 4b solves this problem by setting each country's doubling year as time zero and showing the ten years before and up to twenty-five years after that point. This makes it easier to compare countries at similar stages of their growth process.
However, the six selected countries are only a small group and may not represent all countries. Their economic conditions and growth experiences differ, so conclusions based on this group should not be generalized to the entire world.

**Mexico's Doubling Year:** 1972
**Standard Deviation of Log GDP per Capita (Six Countries):**
- 1950: 0.94
- 2022: 1.19

### Figure 4a: World GDP per Capita Trajectories
![Figure 4a](figures/Figure4a_World_Trajectories.svg)

### Figure 4b: GDP per Capita Around the Doubling Year
![Figure 4b](figures/Figure4b_Event_Time.svg)

### Figure 4c: Sigma Convergence
![Figure 4c](figures/Figure4c_Sigma_Convergence.svg)
