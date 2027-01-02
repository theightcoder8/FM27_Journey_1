# FM27 Journey 1

I manage Crewe Alexandra in Football Manager 2027 and analyse every week like a club analyst would: a question first, then SQL, Python and a conclusion.

It is one long save. Every season gets its own folder, whatever club I am at.

## Latest match

<img src="Crewe_26_27/match/2026-09-12_colchester_away/result.png" width="620" alt="Colchester United 6-2 Crewe Alexandra, 12 September 2026, score and match statistics">

After the match: [match report](Crewe_26_27/match/2026-09-12_colchester_away/colchester_crewe.ipynb), [physical](Crewe_26_27/physical/2026-09-12_colchester_away/colchester_physical.ipynb), [training](Crewe_26_27/development_training/2026-09-12_colchester_away/colchester_training.ipynb), [league standings](Crewe_26_27/leagues/2026-09-12_colchester_away/)

Before the match: [line-ups and league table](Crewe_26_27/matchday/2026-09-12_colchester_away/)

## 2026/27, Crewe Alexandra, League Two

| Result | Pre-match | Match | Physical | Training | Leagues |
|---|---|---|---|---|---|
| 12 Sep 2026, Colchester 6-2 Crewe | [line-ups, table](Crewe_26_27/matchday/2026-09-12_colchester_away/) | [report](Crewe_26_27/match/2026-09-12_colchester_away/colchester_crewe.ipynb) | [report](Crewe_26_27/physical/2026-09-12_colchester_away/colchester_physical.ipynb) | [report](Crewe_26_27/development_training/2026-09-12_colchester_away/colchester_training.ipynb) | [standings](Crewe_26_27/leagues/2026-09-12_colchester_away/) |

Before the season: [transfers and squads of 8 leagues](https://theightcoder8.github.io/FM27_Journey_1/Crewe_26_27/preseason/)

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

Real players are people, and their private life, friendships in the dressing room, confidence and daily work on the training pitch all change how they play. This project uses only Football Manager 27 data, so its findings should not be applied to real clubs or players.

This is a personal project with no connection to Sports Interactive, SEGA or any club.
