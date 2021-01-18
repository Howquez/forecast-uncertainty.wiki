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
    #..first get a vector of event types
    vector = c()
    for(round in 1:6){
      col = glue("{app}.{round}.event_decision")
      vector = append(vector, mt[row, get(col)])
    }
    
    # consider composite events first and get the round numbers where composite events were shown
    cEvents = str_which(string = vector,
                         pattern = "composite")
    # now loop over these rounds to add the respective matching_probabilities
    CEPs = NULL # Compound-Event Probabilities
    for(compositeRound in cEvents){
      col <- glue("{app}.{compositeRound}.matching_probability")
      increment <- mt[row, get(col)]
      CEPs <- append(CEPs, increment)
    }
    # average
    ACEP = mean(CEPs, na.rm=TRUE)/100
    
    # do the same for single events
    sEvents <- str_which(string = vector,
                         pattern = "single")
    SEPs = NULL
    for(singleRound in sEvents){
      col <- glue("{app}.{singleRound}.matching_probability")
      increment <- mt[row, get(col)]
      SEPs <- append(SEPs, increment)
    }
    ASEP = mean(SEPs, na.rm=TRUE)/100
    
    # calculate Ambiguity Aversion Index (AAI)
    AAI = 1 - ACEP - ASEP
    
    # calculate  ambiguity-generated insensitivity (a-insensitivity) index (AGII)
    AGII = 3 * (1/3 - (ACEP - ASEP))
    
    # write indices into the table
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
