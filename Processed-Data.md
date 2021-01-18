# Overview
The processing of the data is done [here](https://github.com/Howquez/forecast-uncertainty/blob/mpp-split/analysis/R/data.R). We'll briefly explain what the script does, how it does that and what the outcome is.

## Baillon
The raw data contains a `matching_probability` as well as an `event_decision` for each round in both Baillon-apps. Both variables are tied to a choice Baillon et al present as follows: _Receiving €20 under event E is equivalent to receiving €20 with probability m._ _m_ denotes the matching probability and _E_ the event decision which is either a single event or a composite event. 

Both information are needed to calculate the ambiguity attitude indexes we are interested in. Namely:
- Ambiguity Aversion Index (AAI):  <a href="https://www.codecogs.com/eqnedit.php?latex=b=1-\overline{m_{c}}-\overline{m_{s}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?b=1-\overline{m_{c}}-\overline{m_{s}}" title="b=1-\overline{m_{c}}-\overline{m_{s}}" /></a>
- Ambiguity-Generated Insensitivity Index (AGII): <a href="https://www.codecogs.com/eqnedit.php?latex=a=3\times&space;\bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a=3\times&space;\bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" title="a=3\times \bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" /></a>

Where the subscript denotes whether the matching probability _m_ (or the average thereof) belongs to single or composite events.

Because `event_decision` (_E_) takes the values [E1, E2, E3, E12, E23, E13] a simple count of characters can identify single and composite events:

```r
# mt is a data table
for(app in c("Baillon", "postBaillon")){
  for(round in 1:6){
    
    col = glue("{app}.{round}.event_decision")
    
    set(x = mt,
        i = which(mt[[col]] %>% as.character() %>% nchar() > 2),
        j = col,
        value = "composite")
    
    set(x = mt,
        i = which(mt[[col]] %>% as.character() %>% nchar() == 2),
        j = col,
        value = "single")
  }
}
```

We can use this information to do the following:
1. create a vector showing each participant's sequence of event types (composite or single).
2. create a vector for matching probabilities of composite events `cEvents`
3. calculate the average
4. repeat 2. and 3. for single events
5. calculate indexes and write them into the table

```r
for(row in 1:NROW(mt)){
  
  for(app in c("Baillon", "postBaillon")){

    # STEP 1
    vector = c()
    for(round in 1:6){
      col = glue("{app}.{round}.event_decision")
      vector = append(vector, mt[row, get(col)])
    }
    
    # STEP 2
    cEvents = str_which(string = vector,
                         pattern = "composite")
    CEPs = NULL # Compound-Event Probabilities
    for(compositeRound in cEvents){
      col <- glue("{app}.{compositeRound}.matching_probability")
      increment <- mt[row, get(col)]
      CEPs <- append(CEPs, increment)
    }

    # STEP 3
    ACEP = mean(CEPs, na.rm=TRUE)/100
    
    # STEP 4
    sEvents <- str_which(string = vector,
                         pattern = "single")
    SEPs = NULL
    for(singleRound in sEvents){
      col <- glue("{app}.{singleRound}.matching_probability")
      increment <- mt[row, get(col)]
      SEPs <- append(SEPs, increment)
    }
    ASEP = mean(SEPs, na.rm=TRUE)/100
    
    # STEP 5
    AAI = 1 - ACEP - ASEP
    
    AGII = 3 * (1/3 - (ACEP - ASEP))
    
    if(app == "postBaillon"){
      mt[row, `:=` (post_AAI=AAI)]
      mt[row, `:=` (post_AGII=AGII)]
    }else{
      mt[row, `:=` (prior_AAI=AAI)]
      mt[row, `:=` (prior_AGII=AGII)]
    }
  }
}
```

## MPP

### Distance
This tasks elicits the respondents' beliefs' quantiles. As a consequence, the values are temperatures. By design, respondents see weather forecasts for two different locations - Ilomantsi in Finland and Weiskirchen in Germany - and are paid according to the temperature outcome in these locations. To make the quantiles comparable, we'll normalize them by the forecasts. Instead of analyzing the temperatures of the respective quantiles, we thus analyze the distance of these temperatures to corresponding forecasts (irrespective of whether the respondent has seen the forecast yet or not).

Considering the prior 25% quantile stored in the raw data's `MPP.1.player.lower_bound` for instance, we calculate `prior_LB` as 
```r

FC_LB <- ifelse(test = mt$initialize.1.player.Location == "Weiskirchen",
                yes  = GER_LB,
                no   = FIN_LB)

prior_LB = MPP.1.player.lower_bound - FC_LB
``` 
Where `FIN_LB` and `GER_LB` are hard-coded variables describing the forecasts' lower bounds for Finland and Germany, respectively. The same procedure is applied to the upper bound (75% quantile) as well as the best guess (50% quantile).

### Update
While the distance of the posterior belief is interesting, the more important variables describe the update between the prior and the posterior beliefs. We therefore calculate variables as posterior minus prior
```r
# update in distance
diff_BG = postMPP.1.player.best_guess - MPP.1.player.best_guess

# update in uncertainty (measured as the quantile width)
diff_width = (MPP.1.player.lower_bound - MPP.1.player.upper_bound) - (postMPP.1.player.lower_bound - postMPP.1.player.upper_bound)
```
and denote the resulting variables by a _diff_-prefix.
