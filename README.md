[post_9-11_stargazer.html](https://github.com/user-attachments/files/36907039/post_9-11_stargazer.html)# Did 9/11 affect film review sentiment? Romcoms vs Spies

Research Question: Did 9/11 affect people's general sentiment toward comedy, crime, horror movies, etc. as reflected through IMDb reviews?

Findings: Following 9/11, there was no significant change detected in review sentiment. However, reviews for horror and crime movies (anxiety, espionage, etc.) showed significant declining trends in comparison to romcom movies.

Data: Reviews are scraped off Internet Movie Database (IMDb) using Selenium. Since April 2026, IMDb has imposed restrictions to prevent bot-scraping, so the scraping code is outdated, and a different data collection approach might be warranted.

Research Method: In R, I conduct a monthly time-series analysis.
Through genre interaction determined are the various effects across types of movies, namely Romantic Comedy, Fantasy or Sci-Fi, Horror, Crime Thriller, and War.
Each genre is embodied with 30 films that are more or less popular, representative, and heterogeneous.

<img width="1024" height="286" alt="Screenshot 2026-12-28 at 01 43 30" src="https://github.com/user-attachments/assets/87b91005-7d70-4096-9d07-da371a6cf4b0" />

[Uploading post_9-11_st
<style>
  table {
    width: 50%;
    margin: auto;
  }
</style>


<table style="text-align:center"><caption><strong>The Impact of 9/11 on Film Review Sentiment</strong></caption>
<tr><td colspan="3" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left"></td><td>Sentiment Score</td><td>Sentiment Score</td></tr>
<tr><td style="text-align:left"></td><td>Pooled Model</td><td>Genre Interactions</td></tr>
<tr><td style="text-align:left"></td><td>(1)</td><td>(2)</td></tr>
<tr><td colspan="3" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left">Post 9/11</td><td>-0.002</td><td>0.037<sup>*</sup></td></tr>
<tr><td style="text-align:left"></td><td>(0.015)</td><td>(0.022)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Crime Thriller Score</td><td></td><td>-0.238<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.023)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Fantasy/Sci-Fi Score</td><td></td><td>-0.179<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.023)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Horror Score</td><td></td><td>-0.667<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.023)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">War Score</td><td></td><td>-0.471<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.023)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Unemployment Rate</td><td>-0.0001</td><td>-0.0001</td></tr>
<tr><td style="text-align:left"></td><td>(0.0004)</td><td>(0.0004)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">UMich Consumer Sentiment</td><td>-0.007<sup>**</sup></td><td>-0.007<sup>**</sup></td></tr>
<tr><td style="text-align:left"></td><td>(0.003)</td><td>(0.003)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Comedy Dominance</td><td>-0.169<sup>*</sup></td><td>-0.169<sup>*</sup></td></tr>
<tr><td style="text-align:left"></td><td>(0.092)</td><td>(0.089)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Crime Dominance</td><td>0.134</td><td>0.134</td></tr>
<tr><td style="text-align:left"></td><td>(0.154)</td><td>(0.149)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Fantasy Dominance</td><td>-0.002</td><td>-0.002</td></tr>
<tr><td style="text-align:left"></td><td>(0.190)</td><td>(0.183)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Horror Dominance</td><td>-0.197</td><td>-0.197</td></tr>
<tr><td style="text-align:left"></td><td>(0.233)</td><td>(0.225)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">War Dominance</td><td>0.508<sup>*</sup></td><td>0.508<sup>*</sup></td></tr>
<tr><td style="text-align:left"></td><td>(0.301)</td><td>(0.291)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Sci-Fi Dominance</td><td>-0.073</td><td>-0.073</td></tr>
<tr><td style="text-align:left"></td><td>(0.176)</td><td>(0.170)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Thriller Dominance</td><td>0.017</td><td>0.017</td></tr>
<tr><td style="text-align:left"></td><td>(0.139)</td><td>(0.134)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Post 9/11 x Crime Thriller</td><td></td><td>-0.107<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.026)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Post 9/11 x Fantasy/Sci-Fi</td><td></td><td>-0.002</td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.026)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Post 9/11 x Horror</td><td></td><td>-0.060<sup>**</sup></td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.026)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Post 9/11 x War</td><td></td><td>-0.027</td></tr>
<tr><td style="text-align:left"></td><td></td><td>(0.026)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td style="text-align:left">Constant</td><td>0.560<sup>***</sup></td><td>0.871<sup>***</sup></td></tr>
<tr><td style="text-align:left"></td><td>(0.064)</td><td>(0.064)</td></tr>
<tr><td style="text-align:left"></td><td></td><td></td></tr>
<tr><td colspan="3" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left">Observations</td><td>174</td><td>870</td></tr>
<tr><td style="text-align:left">R<sup>2</sup></td><td>0.121</td><td>0.862</td></tr>
<tr><td style="text-align:left">Adjusted R<sup>2</sup></td><td>0.067</td><td>0.859</td></tr>
<tr><td style="text-align:left">Residual Std. Error</td><td>0.046 (df = 163)</td><td>0.100 (df = 851)</td></tr>
<tr><td style="text-align:left">F Statistic</td><td>2.251<sup>**</sup> (df = 10; 163)</td><td>295.802<sup>***</sup> (df = 18; 851)</td></tr>
<tr><td colspan="3" style="border-bottom: 1px solid black"></td></tr><tr><td style="text-align:left"><em>Note:</em></td><td colspan="2" style="text-align:right"><sup>*</sup>p<0.1; <sup>**</sup>p<0.05; <sup>***</sup>p<0.01</td></tr>
</table>
argazer.html…]()

