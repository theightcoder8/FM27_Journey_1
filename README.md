# FM27 Journey 1

I manage Crewe Alexandra in Football Manager 2027 and analyse every week like a club analyst would: a question first, then SQL, Python and a conclusion.

It is one long save. Every season gets its own folder, whatever club I am at.

<img src="Crewe_26_27/matchday/2026-09-12_colchester_away/prematch_card.png" width="620" alt="Pre-match card, Colchester United v Crewe Alexandra">

## 2026/27, Crewe Alexandra, League Two

Before the season: [transfers and squads of 8 leagues](https://theightcoder8.github.io/FM27_Journey_1/Crewe_26_27/preseason/)

| Match | Matchday | Match | Physical | Training | Leagues |
|---|---|---|---|---|---|
| 12 Sep 2026, Colchester 6-2 Crewe | [card](Crewe_26_27/matchday/2026-09-12_colchester_away/prematch_card.png), [table](Crewe_26_27/matchday/2026-09-12_colchester_away/league_table_before_match.png) | [report](Crewe_26_27/match/2026-09-12_colchester_away/colchester_crewe.ipynb) | [report](Crewe_26_27/physical/2026-09-12_colchester_away/colchester_physical.ipynb) | [report](Crewe_26_27/development_training/2026-09-12_colchester_away/colchester_training.ipynb) | [report](Crewe_26_27/leagues/2026-09-12_colchester_away/colchester_leagues.ipynb) |

## How it works

1. I play one week in the game and copy the save file.
2. Python reads the save file and puts everything in a SQLite database: matches, shots, line-ups, fitness, training, league tables.
3. Each report takes its own small CSV files from that database.
4. SQL answers the questions, Python compares and draws.

The reports are Jupyter notebooks. Every notebook has its CSV files in the `data` folder next to it, so it runs as it is:

```
pip install pandas matplotlib jupyter
```

## Note

All matches and numbers come from a video game, not from real football. This is a personal project with no connection to Sports Interactive, SEGA or any club.
