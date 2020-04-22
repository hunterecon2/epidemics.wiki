## Coronavirus data sources

- [Covdata package in R](https://kieranhealy.org/blog/archives/2020/04/10/covdata-package/)
- [covid library in python](https://ahmednafies.github.io/covid/) 

https://github.com/nytimes/covid-19-data

https://www.ft.com/coronavirus-latest

https://covidtracking.com/

https://www.worldometers.info/coronavirus/country/us/

https://github.com/emily-crawford/covid19-facemask-study

[Covid19 Dashboards](https://covid19dashboards.com/)


Partha's code to read from NYTimes using stata:
```
clear all
set scheme s1color

import delimited using "https://raw.githubusercontent.com/nytimes/covid-19-data/master/us-states.csv", clear

gen sdate = date(date,"YMD")
format sdate %td

gen lncases = ln(cases)
gen lndeaths = ln(deaths)

twoway scatter lncases lndeaths sdate if state=="New York"

```