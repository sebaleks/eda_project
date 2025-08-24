# The Viral-to-Profit Pipeline: Analyzing Artist Performance on Low vs. High-Margin Platforms

### Project created by Jack Dawson, Rodrigo Cuadra, and Sebastian Steen on August 4, 2025.

## Background
During the summer bootcamp for the MSDS program at USF, we were asked to analyze a datset as an entity of our choice using data from kaggle: [Most Streamed Spotify Songs 2024](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024/data). After looking at the data, we concluded it would be interesting to analyze the dataset as a small record label. Being a small record label, the aspiration of signing artists who are already  popular may be difficult to sign as they are likely to have a more favorable contract with major labels.
Assuming no inovation or advantage that can help compete with major labels, it was decided that finding artists that have high revenue potential but are currently generating little revevenue to attempt to sign. It may be implied that those artists have the highest revenue potential and do not have a label or a good label to promote their music in a way that maximmizes their revenue potential. Thus we tried to answer the question, by the end of 2024 which artists performed disproportionatily well on low revenue platforms?

### Data
As previously mentioned, the data is sourced from Kaggle. In this data, a list of the most popular songs from 2024 are compiled. 
They are given a score that presumably is calculated from all the other variables in the dataset which includes artist name, album name, song name, release date, streams/plays/views/spins, likes, playlist counts, and playlist reach on different kinds of platforms. Since there is no evidence that the score calculated in the dataset is used for any award ceremonies, it was not used to find high revenue potential artists. While all other variables were considered, the variables that could predict revenue was revenue were focused on.

<img width="11786" height="7005" alt="image" src="https://github.com/user-attachments/assets/b53fa76e-f1bc-4056-9515-089619d4febb" />
