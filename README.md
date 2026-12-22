# minimum-wage-analysis-project
This project is an analysis of data from A Case Study of the Fast-Food Industry in New Jersey and Pennsylvania regarding how an increase minimum wage effects employment

Project Title
ECON 3015A | Programming for Economics and Analytics
Cal Poly | Fall 2026
## Project Overview
I am extending the original study's question regarding
how an increase of minimum wage might effect employment
to comparing stores within a state that already pay
their employees above the new policy rate with stores
that pay their employees less than the policy rate
to see if there is a distinction there that can reveal
more of the effect of minimum wage on employment.
## Data and Methodology
My program method is a difference in differences 
calculation where I see whether the change in
employment among the two aforementioned groups
provides information regarding the overall 
state-wide change.
## My Contribution
I contributed an additional program and analysis
focusing on the in-state observations and then
reflecting on the conclusions of the study as 
a whole in light of my new analysis.
## Results
| Comparison | Before (FTE/restaurant) | After (FTE/restaurant) | Change (FTE/restaurant) |
|---|---:|---:|---:|
| New Jersey (state comparison sample) | 20.431 | 20.897 | +0.467 |
| Pennsylvania (state comparison sample) | 23.380 | 21.097 | -2.283 |
| New Jersey restaurants starting below $5.05 | 19.963 | 20.648 | +0.685 |
| New Jersey restaurants starting at or above $5.05 | 25.190 | 20.340 | -4.850 |

The New Jersey–Pennsylvania difference-in-differences estimate is **+2.750 FTE per restaurant**. The difference between the two New Jersey starting-wage groups' changes is **+5.535 FTE per restaurant**. Reweighting part-time employees from 0.5 to 0.6 FTE changed the state estimate only slightly, to 2.682.

### New Jersey compared with Pennsylvania
![Average fast-food employment before and after the wage increase in New Jersey and Pennsylvania](state_comparison.png)

### New Jersey restaurants by starting wage
![Average New Jersey employment before and after the wage increase, split by starting wage](results.png)
## Conclusions and Limitations
In this sample, employment in New Jersey rose relative to Pennsylvania, and the New Jersey restaurants that started below the new $5.05 minimum wage had a small average increase in FTE employment. Restaurants already paying at least $5.05 had a larger average decline. Together, these findings do not support the idea that a minimum-wage increase necessarily reduces employment; they do not prove the policy caused the observed changes.

The state comparison depends on the assumption that New Jersey and Pennsylvania would otherwise have had similar employment trends. With only one pre-policy observation, the analysis cannot check that assumption or separate the policy from other economic changes. Results are based on restaurants with complete employment data, and 16 missing starting wages limit the within-New-Jersey comparison. Splitting the data also reduces sample sizes and makes estimates more sensitive to variation.
## Project Resources
- [Jupyter Notebook](https://github.com/aludwigj/minimum-wage-analysis-project/blob/main/ECON3015A_Minimum_Wage_Final_FINAL%20(1).ipynb)
- [Federal Reserve Economic Data](https://fred.stlouisfed.org/)
- [Original Project](insert-original-project-URL)
This project was completed as part of ECON 3015A
at California Polytechnic State University.
