# Moneyball FC · What follows a player to a new club?

Of the 2,159 footballers in this study, **441 played for more than one club** in the sample. A transfer changes a player’s teammates, competitive environment and club profile. It also gives us a way to separate persistent differences between players from changes associated with their clubs.

[Read the paper](Project_Paper.pdf) · [Inspect the models](Project_Paper_files/source_code.R) · [Explore the data preparation](code/transfermarkt_data.qmd)

**Kevin Linares, Jianing Zou, Namit Shrivastava and Sagnik Chakravarti** · University of Maryland. This repository is a fork of the [team project hosted by Kevin Linares](https://github.com/klinares/Moneyball_FC).

![Relationship between the UEFA club coefficient and average player valuation in 2024 US dollars](code/Descriptive_statistics_files/figure-html/fig2-1.png)

*Each point is a club. The upward trend raises a question that club averages alone cannot answer. How much of the difference reflects the players each club fields?*

## One observation, two memberships

Each row represents a player in a season. When a player moves from Club A to Club B, the player ID stays the same and the club ID changes. A **cross-classified mixed model** lets each observation belong to both a player and a club, without assigning the player to one club for their entire career.

```mermaid
flowchart TD
    A["Transfermarkt valuations, players and appearances"] --> C["Build a player-season table"]
    B["UEFA rankings and club context"] --> C
    C --> D["Adjust values to 2024 US dollars and take logs"]
    D --> E["Player identity across seasons"]
    D --> F["Club membership in each season"]
    E --> G["Fit crossed player and club effects"]
    F --> G
    G --> H["Compare market trends and age profiles"]
```

## From 7,168 rows to the fitted model

| Stage | Decision | Where to look |
| --- | --- | --- |
| Select the sample | Focus on 21 European clubs selected using UEFA rankings, covering 2013–2024. | [Data preparation](code/transfermarkt_data.qmd) |
| Construct the outcome | Average valuations by season, convert currencies and adjust for inflation. The input contains 7,168 rows. | [Player-season data](inputs/player_df.parquet) |
| Prepare predictors | Center goals and assists within position, scale minutes within season, and center calendar time at 2020. Complete cases leave 7,023 observations. | [Data transformations](Project_Paper_files/source_code.R) |
| Fit and compare | Begin with player and club intercepts. Introduce cubic time trends, club-specific slopes, then player and club predictors. Compare nested models and information criteria. | [Paper source and appendices](Project_Paper.qmd) |

### What the fitted curve says

The paper estimates a peak in market value at **26.9 years**. Figure 4 shows how the fitted curve flattens around that point. In the final model, the linear and squared age terms determine the turning point. Adding the centering mean puts the result back on the age scale.

The outcome is a Transfermarkt valuation estimate. Actual transfer fees can differ. The sample concentrates on elite clubs, and the observed relationships among playing time, age and value do not establish causal effects.

## Check the sample in R

With the repository root as the working directory, this smaller check needs only `arrow` and `dplyr`. It reproduces the sample counts directly from the saved table.

```r
players <- arrow::read_parquet("inputs/player_df.parquet")
complete <- players[complete.cases(players), ]
memberships <- dplyr::distinct(complete, player_id, club_id)

c(rows = nrow(complete),
  players = dplyr::n_distinct(complete$player_id),
  clubs = dplyr::n_distinct(complete$club_id),
  multiple_clubs = sum(table(memberships$player_id) > 1))
```

The expected counts are **7,023 rows, 2,159 players, 21 clubs and 441 players with multiple clubs**.

For a full render, use the packages listed in [Project_Paper.qmd](Project_Paper.qmd), including `lme4` and `lmerTest`, plus Quarto and a LaTeX installation. The setup chunk uses machine-specific paths for the inputs and model script. Point both to your local checkout before rendering. The [earlier analyses](code/) and [draft manuscript](project_draft/) document how the specification evolved.
