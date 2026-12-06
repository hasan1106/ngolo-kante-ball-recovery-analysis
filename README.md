This project investigates the spatial distribution of N'Golo Kanté's ball recoveries during Leicester City's historic title-winning 2015/16 Premier League campaign. The objective is to quantify and visualise the areas of the pitch in which Kanté regained possession, providing a spatial perspective on his defensive contributions.

The analysis was conducted in Python using StatsBomb's open event-level data, with Pandas and NumPy utilised for data preparation, player-specific event filtering and spatial coordinate extraction. The pitch was subsequently divided into 12 equally sized spatial zones, with the percentage of total ball recoveries occurring within each zone calculated to assess Kanté's territorial distribution of possession regains.

The accompanying visualisations were developed using Matplotlib and mplsoccer, incorporating zonal percentage distributions and Kernel Density Estimation (KDE) to illustrate the spatial concentration of Kanté's ball recoveries throughout the campaign.

This repository contains the underlying Python implementation, methodological workflow and accompanying spatial visualisations, facilitating transparency and reproducibility.

Data source: StatsBomb Open Data.

Developed by Hasan Ali Ahmad, MSc Sports Analytics and Technologies, Loughborough University London.
