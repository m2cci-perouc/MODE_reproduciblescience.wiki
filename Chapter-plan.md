**Title : Manipulating dependent data (space and time)**

Plan : 


**Introduction**

* What happens when data are not independant ? --> Example

Some properties of spatial data contradict the assumptions necessary to the use of standard statistical
methods. For instance, the hypothesis that observations are independent, a requirement in most models, is not verified when spatial dependence exists – when the value of observation i influences the value of the neighbouring j observation.

* What is time and spatial series ? Autocorrelation ?

* Why worrying about it?




**Part I : Time series**

Time series : linear, 1 dimension, in order

**1) Stationary and non-stationary process**

**2) Detecting temporal autocorrelation**

**3) Taking into account in the analysis: autoregressive models and ARIMA**





**Part II : Spatial series**

Spatial series : 2 dimensions, no order 

**1) Connection among neighbors // 1- Explore connections among points (i.e. the lag in space) 2- Give a weight to each pair of connected points**

* Neighborhood criterion

In order to determine which points are close to each other, it's essential to establish specific criteria rather than just distance on the x-axis. This approach will enable us to clearly define the parameters that determine proximity between points in our analysis.

1) We define connection criteria: this point A is connected to point B, which will be connected to point C, and so on. It has to be translated into a numerical value.
2) We will transform this information into a numerical value
3) We will be able to calculate an autocorrelation coefficient
4) If we've detected spatial autocorrelation, how do we integrate it into our analyses? --> we'll see how


* Neighborhood weights




**2) Detecting spatial autocorrelation at global and local scales // 3- Calculate and test the autocorrelation index**

Spatial autocorrelation indices measure the spatial dependence between values of the same variable
in different places in space. The more the observation values are influenced by observation values
that are geographically close to them, the greater the spatial correlation.

a) Global index: one value for all data, ok for stationary process
In order to detect spatial autocorrelation at a global scale,
Given a set of features and an associated attribute, it evaluates whether the pattern expressed is clustered, dispersed, or random. 

*Quand tu parleras de l'autocorrélogramme, si tu peux mettre des exemples pour différencier les processus stationnaires des non stationnaires* --> Okay :)

Moran Index I : formula
When I=0, no autocorrelation
- When I>0, positive autocorrelation, the Zi close in space are similar
- When I<0, negative autocorrelation, the Zi close in space are dissimilar



b) Local index: one value per point, when non stationarity

Local Moran Index



**3) Spatial modelling (4- Taking into account in the analysis: autoregressive models and geographically weighted regression)**

<img width="569" alt="image" src="https://github.com/cPerou/MODE_reproduciblescience/assets/145619465/c617a449-e354-4016-a2bc-3d84e574466d">




_3.1) Lagrange Multiplier diagnostics (for spatial dependence in linear models)_

Five statistics to detect spatial dependency in linear models
* Testing for spatial dependency in residuals (LMerr)
* Testing for spatial autocorrelation in response variable (LMlag)
* Robusts tests (RLMerr, RLMlag)
_
* Error lag model
* Spatial lag model



_3.2) Geographically Weighted Regression (GWR)_

