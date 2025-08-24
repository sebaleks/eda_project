# The Viral-to-Profit Pipeline: Analyzing Artist Performance on Low vs. High-Margin Platforms

### Project created by Jack Dawson, Rodrigo Cuadra, and Sebastian Steen on August 4, 2025.

## Background
During the summer bootcamp for the MSDS program at USF, we were asked to analyze and present on a datset as an entity of our choosing using data from kaggle: [Most Streamed Spotify Songs 2024](https://www.kaggle.com/datasets/nelgiriyewithana/most-streamed-spotify-songs-2024/data). After looking at the data, we concluded it would be interesting to analyze the dataset as a small record label. Being a small record label, the aspiration of signing artists who are already  popular may be difficult to sign as they are likely to have a more favorable contract with major labels. Assuming no inovation or advantage that can help compete with major labels, it was decided that it was best to find artists that have high predicted revenue potential but are currently generating little revevenue to attempt to sign. It may be implied that those artists have the highest revenue potential and do not have a label or a label that is not promoting their music well enough, this is where our label can advertise itself. Thus we tried to answer the question, by the end of 2024 which artists performed disproportionatily well on low revenue platforms?

### Data
As previously mentioned, the data is sourced from Kaggle. In this data, a list of the most popular songs from 2024 are compiled. 
They are given a score that presumably is calculated from all the other variables in the dataset which includes artist name, album name, song name, release date, streams/plays/views/spins, likes, playlist counts, and playlist reach on different kinds of platforms. Since there is no evidence that the score calculated in the dataset is used for any award ceremonies, it was not used to find high revenue potential artists. While all other variables were considered, the variables that could predict revenue was revenue were focused on.

## Presentation

### Descriptive Overview
The first visualization is a descriptive overview of all the data. This provides a rough overview of which platforms seem to have the most engagement. It shows that TikTok, Spotify, and YouTube are the most prominent platforms when it comes to new music exposure.

<img width="11786" height="7005" alt="image" src="https://github.com/user-attachments/assets/b53fa76e-f1bc-4056-9515-089619d4febb" />

It is important to note that the comparisons between platforms are not exactly apples to apples. For example, TikTok plays is determined by how many times a song was listened to when attached to a short TikTok video, likely inflating the number of times a song is played on TikTok. This is quite different from going onto a music exclusive platform like spotify and playing a full song. AirPlay plays, on the other hand, are determined by the number of times a song is played on the radio, not the number of people tuning into enjoy the song. However, we still believed it was a useful rough overview to visualize which platforms seem to have the most exposire to audiences.
_______________________________________________________________________________________________________________________________________________________
### Average Revenue by Platform
Next, we decided to compare average revenues by platform which allowed for a more direct comparison. This was done by indepenendly researching the revenue distribution for a song on each platform.
<img width="11880" height="6636" alt="image" src="https://github.com/user-attachments/assets/31bc8e8b-a182-49e9-8d0f-c32d66555db6" />
After controlling for revenue, Spotify and YouTube end up looking like the most desirable platforms for our record label to target. It can be observed that TikTok is not desirable in regards to revenue despite being dominatnt in exposure to audiences.
_______________________________________________________________________________________________________________________________________________________

### Artists with High Revenue Potential Songs
Now that the optimal revenue generating companies were identified, we can move on to finding artists that have achieved success on low rvenue platforms but are yet to achieve that success on high revenue platforms. This is done by finding an artist's song's TikTok views and Shazams and dividing both respectively by their Spotify streams. 
<img width="14280" height="7080" alt="image" src="https://github.com/user-attachments/assets/21ebb0c0-cb6b-4a65-bf31-cd8df5296989" />
The left-most graph presents the top ten artists who have had the most success on TikTok compared to Spotify. This may imply that these artists are up and coming with younger people. This could mean that signing them could pay dividends. The graph to the right, similarly, shows the number of times an artist's song has been Shazamed divided by the number of spotify streams. Since people generally Shazam a song they find noteworthy, it is assumed that songs that have not found traction on spotify but perform comparatively well on Shazam have great potential.


_______________________________________________________________________________________________________________________________________________________
### Predicted Revenue by Artist
Having compiled a list of artists that have done comparatively well on TikTok and Shazam, the potential revenue from these artists are modeled by using the average ratio of Shazam and TikTok to all other variables. The real values of those variables are then subtracted from the predicted values of those variuables to remove double counting. Then, the variables that are used for revenue generation are multipplied by their payout. 
<img width="14688" height="7716" alt="image" src="https://github.com/user-attachments/assets/03420af3-e44c-41fd-a2dc-63dd23cbe846" />
The results show the artists that have the greatest profit potential according to the model as of the end of 2024. A longer list of these high revenue potential artist is available and can be used by a team to prioritize which artists to attempt to sign.

_______________________________________________________________________________________________________________________________________________________

### Extra Consideration
An interesting addition from the data is that songs released in January tend to get more plays. It may be wise for our label to release in January!

<img width="14280" height="7079" alt="image" src="https://github.com/user-attachments/assets/3ff97257-0335-4a32-b5da-eebdd6395b9e" />

_______________________________________________________________________________________________________________________________________________________


