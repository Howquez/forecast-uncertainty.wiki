# Overview
The processing of the data is done [here](https://github.com/Howquez/forecast-uncertainty/blob/mpp-split/analysis/R/data.R). We'll briefly explain what the script does, how it does that and what the outcome is.

## Baillon
The raw data contains a `matching_probability` as well as an `event_decision` for each round in both Baillon-apps. Both variables are tied to a choice Baillon et al present as follows: _Receiving €20 under event E is equivalent to receiving €20 with probability m._ _m_ denotes the matching probability and _E_ the event decision which is either a single event or a composite event. 

Both information are needed to calculate the ambiguity attitude indexes we are interested in. Namely:
- Ambiguity Aversion Index (AAI):  <a href="https://www.codecogs.com/eqnedit.php?latex=b=1-\overline{m_{c}}-\overline{m_{s}}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?b=1-\overline{m_{c}}-\overline{m_{s}}" title="b=1-\overline{m_{c}}-\overline{m_{s}}" /></a>
- Ambiguity-Generated Insensitivity Index (AGII): <a href="https://www.codecogs.com/eqnedit.php?latex=a=3\times&space;\bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?a=3\times&space;\bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" title="a=3\times \bigg(\frac{1}{3}-(\overline{m_c}-\overline{m_s})\bigg)" /></a>

Where the subscript denotes whether the matching probability _m_ belongs to singe or composite events.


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