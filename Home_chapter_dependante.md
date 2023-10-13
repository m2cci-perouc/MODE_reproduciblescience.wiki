## Organization of our objectives

**Title : Manipulating dependent data (space and time)**

Plan : 

**Introduction**

What happens when data are not independant ? --> Example

What is time and spatial series ? Autocorrelation ?

Why worrying about it?


**Part I : Time series**

1) Stationary and non-stationary process

2) Detecting temporal autocorrelation

3) Taking into account in the analysis: autoregressive models and ARIMA




**Part II : Spatial series**

1) Connection among neighbors

**Steps:**
1- Explore connections among points (i.e. the lag in space)
2- Give a weight to each pair of connected points
3- Calculate and test the autocorrelation index
- Global index: one value for all data, ok for stationary process
- Local index: one value per point, when non stationarity
4- Accounting for spatial autocorrelation in the analyses : autoregressive
models and geographically weighted regression



2) Detecting spatial autocorrelation at global and local scales



**3) Spatial modelling (Taking into account in the analysis: autoregressive models and geographically weighted regression)**

<img width="569" alt="image" src="https://github.com/cPerou/MODE_reproduciblescience/assets/145619465/c617a449-e354-4016-a2bc-3d84e574466d">

3.1) Lagrange Multiplier diagnostics (for spatial dependence in linear models)

Five statistics to detect spatial dependency in linear models
* Testing for spatial dependency in residuals (LMerr)
* Testing for spatial autocorrelation in response variable (LMlag)
* Robusts tests (RLMerr, RLMlag)

* Error lag model
* Spatial lag model

3.2) Geographically Weighted Regression (GWR)

