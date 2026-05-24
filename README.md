# Chords-Music-Analytics-Project


# Music Analytics Project

## Overview

This is an independent data analysis project exploring chord usage patterns in popular music from the 1960s to the 2010s.

The project combines song metadata, Spotify popularity information, and chord annotations in order to examine broad trends in chord usage, chord variety, chord combinations, and their relationship with song popularity.

The project was developed as an exploratory data analysis workflow using Python and Power BI.

## Background

This project began from a personal question I had years ago as an amateur guitar player: whether it is possible to identify patterns behind popular songs by analyzing the chords they use.

At the time, manually collecting and comparing chords song by song was impractical. This project revisits the same question using data analysis tools, larger datasets, and a more systematic workflow.

## Project goal

The goal of the project was to create a dataset that combines song popularity with detailed chord information, and then perform exploratory data analysis to identify patterns and trends in how chords are used in popular music.

## Initial approach

The initial approach attempted to combine the Chordonomicon dataset with a Billboard Hot 100 dataset.

The idea was to use Chordonomicon as the chord source, Billboard as an external chart-based popularity source, and Spotify metadata as a bridge between song titles, Spotify IDs, and chord information.

## Limitation

This approach produced too few usable matched songs. Only a few hundred matched tracks per decade, fewer than 2,000 songs in total, were available.

This was not enough for meaningful statistical analysis across decades, so I moved to a broader and more flexible matching approach.

## Revised approach

Instead of relying on Billboard chart rankings, I shifted to using the popularity scores provided directly in Spotify metadata datasets.

The Spotify metadata was merged with the Chordonomicon dataset using Spotify track IDs. This made it possible to attach chord information to songs while preserving a much larger dataset.

After cleaning, filtering, and combining two Spotify metadata sources, the final unified dataset contained roughly 29,000 songs with chord information and Spotify-related metadata.

## Data cleaning and processing

The project included several data preparation steps:

- Cleaning and filtering the Chordonomicon dataset
- Keeping relevant decades from the 1960s to the 2010s
- Merging Spotify metadata with chord information
- Handling missing values and duplicate Spotify IDs
- Combining two Spotify metadata datasets
- Standardizing chord notation
- Removing malformed or overly complex chord tokens
- Creating chord-related features such as chord sets and chord variety

The chord cleaning process focused on a simplified chord vocabulary, mainly major chords, minor chords, and selected dominant seventh chords.

## Analysis

The analysis focused on several main questions:

- How does chord usage change across decades?
- Do songs become more or less harmonically varied over time?
- Which chords and chord combinations are most common?
- Are certain chords or chord combinations associated with higher Spotify popularity?
- Do popularity-related chord patterns remain stable across decades?

## Main findings

The analysis suggests several broad trends:

- Songs tend to use fewer unique chords on average over time.
- Chord usage becomes more concentrated in recent decades.
- Minor chords become more prominent over time.
- Some classic major-based chord combinations decline in relative prominence.
- Chord-level features show only weak correlations with Spotify popularity.
- Minor chords show a small but persistent positive relationship with popularity across decades.
- Major and dominant seventh chords often show small negative relationships with popularity.

Overall, chord usage appears to reflect meaningful long-term stylistic changes in popular music, but it has limited explanatory power on its own when it comes to song popularity.

## Tools used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI

## Data sources

### Final analysis

- Chordonomicon dataset  
  Used for chord annotations and Spotify track IDs.  
  License: Apache License 2.0.
  Link: https://github.com/spyroskantarelis/chordonomicon

- Spotify Tracks Dataset by Maharshi Pandya, Kaggle  
  Used for Spotify metadata and popularity scores.  
  License listed on Kaggle: Database: Open Database, Contents: © Original Authors.  
  Link: https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset

- Spotify Tracks DB / Ultimate Spotify Tracks DB by Zaheen Hamidani, Kaggle  
  Commonly distributed as `SpotifyFeatures.csv`.  
  Used for additional Spotify metadata, audio features, and popularity information.  
  Link: https://www.kaggle.com/datasets/zaheenhamidani/ultimate-spotify-tracks-db

### Exploratory stage

- Billboard "The Hot 100" Songs by Dhruvil Dave, Kaggle  
  License: CC BY-NC-SA 4.0.  
  This dataset was initially tested as an external chart-based popularity source, but it was not included in the final analysis because the matching process produced too few usable tracks.  
  Link: https://www.kaggle.com/datasets/dhruvildave/billboard-the-hot-100-songs

## Data availability

The raw datasets are not included in this repository.

To reproduce the analysis, download the datasets directly from their original source pages and place them in the appropriate local data folder.

This avoids redistributing raw datasets whose licensing or content ownership terms may limit direct redistribution.

## Project structure

music-analytics-project/
│
├── README.md
├── requirements.txt
└── Music_chords_project_analysis.ipynb
