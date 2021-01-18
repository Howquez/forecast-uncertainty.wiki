# Overview
oTree writes data for different scopes such as participants, sessions, apps, rounds and players. One participant appears once per session and in only one session. Within a given session, she responds to several apps that may consist of multiple rounds. In each of these rounds, the participant takes the role of a player.

A participant's information is stored in one row. The first columns contain participant-scope information such as a `participant.code` that serves as a unique identifier, `participant._current_page_name` documenting the participant's progress or `participant.time_started` and `participant.payoff`. Subsequently, session-scope variables that are not of interest for the analysis follow. Finally, player scope variables contain information about the participant's decisions in each app and in each round. As a consequence, the variables names are relatively long as the follow this naming convention: `[app].[round].player.[oTree-variable]`. The variable `Baillon.2.player.matching_probability` therefore lists the participant's matching probability in round 2 of the Baillon app.

The participants answered the Baillon as well as the MPP tasks twice. With the Baillon task consisting of 6 rounds, one may wonder where to find round 7,8,...,11,12 or the second MPP round. For oTree specific reasons the second set of Baillon and MPP tasks was played in separate (cloned) apps that have a `post`-suffix. As a consequence the corresponding data is stored in apps called `postBaillon` or `postMPP`. The information stored in `Baillon.2.player.matching_probability` and `postBaillon.2.player.matching_probability` are therefore different -- the latter describes the post-treatment decisions, that is, the second set of Baillon tasks.

Having 6 apps and in some cases multiple rounds, the resulting data contains more than 300 columns that need to be processed. The following  text shows the variables selected for the analysis.

# Relevant Variables
In [this script](https://github.com/Howquez/forecast-uncertainty/blob/mpp-split/analysis/R/data.R), we select the relevant variables using two regular expressions (regex):
- one for main variables that we are interested in analyzing and 
- one for control variables that are not of primary interest.

## Variables used for the `main` data table

The main variables are marked by the following regex:
```"^participant\\.code$|_index_in_pages|Location$|Information$|matching_probability$|event_decision$|lower_bound$|best_guess$|upper_bound$|Accuracy$|Authenticity$|Credibility$|Comprehension$"```

and capture the following variables:
| name                                            | function                                                   | comment                                                                         |
|-------------------------------------------------|------------------------------------------------------------|---------------------------------------------------------------------------------|
| `participant.code`                                | unique participant ID                                      | required to merge data tables                                                                                |
| `participant._index_in_pages`                     | documents participants progress                            | ...and thus, whether she completed the survey                                   |
| `initialize.1.player.Location`                    | treatment information                                      | documents which forecast was shown to participant                               |
| `initialize.1.player.Information`                 | treatment information                                      | documents the level of information provided in the treatment                    |
| `Baillon.[1-6].player.matching_probability`       | needed for the calculation of Baillon et al.'s indexes     | is the main variables (and the only choice to be made on corresponding screens) |
| `Baillon.[1-6].player.event_decision`             | documents whether the given choice was composite or single |                                                                                 |
| `MPP.1.player.lower_bound`                        | states lower belief quantile (25%)                         | elicited with asymmetric costs where overstating is more costly                 |
| `MPP.1.player.best_guess`                         | states the belief's 50% quantile                           | elicited with symmetric costs                                                   |
| `MPP.1.player.upper_bound`                        | states the upper belief quantile (75%)                     | elicited with asymmetric costs where understating is more costly                |
| `postBaillon.[1-6].player.matching_probability`   | same as Baillon.[1-6].player.matching_probability          |                                                                                 |
| `postBaillon.[1-6].player.event_decision`         | same as Baillon.[1-6].player.event_decision                |                                                                                 |
| `postMPP.1.player.lower_bound`                    | same as MPP.1.player.lower_bound                           |                                                                                 |
| `postMPP.1.player.best_guess`                     | same as MPP.1.player.best_guess                            |                                                                                 |
| `postMPP.1.player.upper_bound`                    | same as MPP.1.player.upper_bound                           |                                                                                 |
| `terminate.1.player.Comprehension`                | may be used to ignore participants                         |                                                          |
| `terminate.1.player.Accuracy`                     | states accuracy of treatment                               | unincentivized question                                                         |
| `terminate.1.player.Authenticity`                 | states authenticity of treatment                           | unincentivized question    |                                                      
| `terminate.1.player.Credibility`                  | states credibility of treatment                            | unincentivized question         |                                                
  

## Variables used for the `control` data table
These variables are captured using the following regex:
```"^participant\\.code$|time_started$|visited$|participant\\.payoff$|^Baillon.1.player.window.*|^Baillon.1.player.browser$|review_|Age$|Gender$|Education$|Income$|Usage$"```

This results in a list of variables called `.*.review_instructions` as well as `.*.review_weather` which count how often the participant reviewed the instructions respectively the weather information in a given app and round. In addition, we track the `window_width` as well as the `window_height` and the `browser` used. The former two variables are of interest because the decision screens are not optimized for smartphones in portrait orientation. The browser is interesting in case we experience any bugs in certain browsers. oTree also tracks the times a participant visited the survey (`participant.visited`), the first time she visited (`participant.time_started`) as well as her eventual payoff (`participant.payoff`) which does not include the showup-fee.

Finally, we use demographics as control variables: `terminate.1.player.Age`, `terminate.1.player.Gender`, `terminate.1.player.Education`, `terminate.1.player.Income`. We also asked the participant how often she uses weather forecasts in `terminate.1.player.Usage`.