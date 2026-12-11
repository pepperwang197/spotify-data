Spotify Songs Analysis
================
Pepper Wang, Amia Georges, Becca Cramer
2026-12-10

- [Spotify Songs Analysis](#spotify-songs-analysis)
  - [Background](#background)
    - [Sourcing and Credibility](#sourcing-and-credibility)
  - [Question and Hypothesis](#question-and-hypothesis)
  - [EDA](#eda)
    - [Importing and wrangling data](#importing-and-wrangling-data)
    - [Basic info](#basic-info)
    - [EDA!](#eda-1)
  - [Analysis](#analysis)
    - [Potential Errors, Uncertainties, and
      Ambiguities](#potential-errors-uncertainties-and-ambiguities)
  - [Conclusion](#conclusion)

# Spotify Songs Analysis

#### Pepper Wang, Amia Georges, Becca Cramer

## Background

Spotify is a digital music streaming platform that allows users to
access and listen to music from artists around the world. In addition to
providing access to music, Spotify collects and calculates information
about individual tracks, albums and listening habits, including
popularity and audio characteristics. These audio features describe
different aspects of a song, like danceability, key, energy, valence,
acousticness, instrumentalness, and speechiness. For example, valence is
a measure of how positive (ex:cheerful) or negative (ex: sad, angry) a
song sounds, while danceability is how suitable a song is for dancing
based on elements like tempo, beat, regularity, etc.

As music trends change over time, so do the audio features of popular
music. By looking into the relationship between a song’s release year
and audio features, we can identify trends through time.

### Sourcing and Credibility

The dataset in this project is from Kaggle and was created by Solomon
Ameh. According to the dataset description, the information was
collected through the Spotify API using Python scripts. The variables
include track and artist information, release dates, popularity,
playlist genres and subgenres, and audio characteristics like loudness,
valence, and speechiness.

These are collected from 550 playlists, each with a genre and subgenre.
The data was collected in 2020 and has significantly more recently
released songs than older songs.

Because the dataset draws information directly from Spotify, its audio
and popularity scores can be considered to be credible, as it originates
directly from the platform’s analytics. However, the dataset creator’s
collection and sampling procedures are not documented, so we should not
assume this is fully credible, and it only represents a sampling of
songs available on Spotify.

## Question and Hypothesis

Question: **How have the prevalences of different audio characteristics
varied across release years?**

Null Hypothesis: There are no changes in audio features across release
years.

Alternative Hypothesis: There are trends in audio features across
release years.

## EDA

### Importing and wrangling data

``` r
library("tidyverse")
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
df_songs <- read_csv("data/spotify_songs.csv")
```

    ## Rows: 32833 Columns: 23
    ## ── Column specification ────────────────────────────────────────────────────────
    ## Delimiter: ","
    ## chr (10): track_id, track_name, track_artist, track_album_id, track_album_na...
    ## dbl (13): track_popularity, danceability, energy, key, loudness, mode, speec...
    ## 
    ## ℹ Use `spec()` to retrieve the full column specification for this data.
    ## ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
df_songs |> glimpse()
```

    ## Rows: 32,833
    ## Columns: 23
    ## $ track_id                 <chr> "6f807x0ima9a1j3VPbc7VN", "0r7CVbZTWZgbTCYdfa…
    ## $ track_name               <chr> "I Don't Care (with Justin Bieber) - Loud Lux…
    ## $ track_artist             <chr> "Ed Sheeran", "Maroon 5", "Zara Larsson", "Th…
    ## $ track_popularity         <dbl> 66, 67, 70, 60, 69, 67, 62, 69, 68, 67, 58, 6…
    ## $ track_album_id           <chr> "2oCs0DGTsRO98Gh5ZSl2Cx", "63rPSO264uRjW1X5E6…
    ## $ track_album_name         <chr> "I Don't Care (with Justin Bieber) [Loud Luxu…
    ## $ track_album_release_date <chr> "2019-06-14", "2019-12-13", "2019-07-05", "20…
    ## $ playlist_name            <chr> "Pop Remix", "Pop Remix", "Pop Remix", "Pop R…
    ## $ playlist_id              <chr> "37i9dQZF1DXcZDD7cfEKhW", "37i9dQZF1DXcZDD7cf…
    ## $ playlist_genre           <chr> "pop", "pop", "pop", "pop", "pop", "pop", "po…
    ## $ playlist_subgenre        <chr> "dance pop", "dance pop", "dance pop", "dance…
    ## $ danceability             <dbl> 0.748, 0.726, 0.675, 0.718, 0.650, 0.675, 0.4…
    ## $ energy                   <dbl> 0.916, 0.815, 0.931, 0.930, 0.833, 0.919, 0.8…
    ## $ key                      <dbl> 6, 11, 1, 7, 1, 8, 5, 4, 8, 2, 6, 8, 1, 5, 5,…
    ## $ loudness                 <dbl> -2.634, -4.969, -3.432, -3.778, -4.672, -5.38…
    ## $ mode                     <dbl> 1, 1, 0, 1, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 0, …
    ## $ speechiness              <dbl> 0.0583, 0.0373, 0.0742, 0.1020, 0.0359, 0.127…
    ## $ acousticness             <dbl> 0.10200, 0.07240, 0.07940, 0.02870, 0.08030, …
    ## $ instrumentalness         <dbl> 0.00e+00, 4.21e-03, 2.33e-05, 9.43e-06, 0.00e…
    ## $ liveness                 <dbl> 0.0653, 0.3570, 0.1100, 0.2040, 0.0833, 0.143…
    ## $ valence                  <dbl> 0.518, 0.693, 0.613, 0.277, 0.725, 0.585, 0.1…
    ## $ tempo                    <dbl> 122.036, 99.972, 124.008, 121.956, 123.976, 1…
    ## $ duration_ms              <dbl> 194754, 162600, 176616, 169093, 189052, 16304…

The columns of this dataset are as follows.

| Column Name | Type | Description |
|:---|:--:|---:|
| `track_id` | string | The Spotify ID for the track. |
| `track_name` | string | The name of the track. |
| `track_artist` | string | The artist of the track. |
| `track_popularity` | integer, 0-100 | The popularity of the song, as measured by Spotify. It is based, in the most part, on the total number of plays the track has had and how recent those plays are. Generally, songs that are being played a lot now will have a higher popularity than songs that were played a lot in the past. Duplicate tracks (e.g. the same track from a single and an album) are rated independently. Artist and album popularity is derived mathematically from track popularity. |
| `track_album_name` | string | The name of the album. In case of an album takedown, the value may be an empty string. |
| `track_album_release_date` | string | The date the album was first released. |
| `playlist_name` | string | The name of the playlist where the track is included. |
| `playlist_genre` | string | The main genre associated with the playlist (e.g., pop, rock, classical). |
| `playlist_subgenre` | string | A more specific subgenre tied to the playlist (e.g., indie pop, punk rock). |
| `danceability` | number, 0-1 | Danceability describes how suitable a track is for dancing based on a combination of musical elements including tempo, rhythm stability, beat strength, and overall regularity. A value of 0.0 is least danceable and 1.0 is most danceable. |
| `energy` | number, 0-1 | Energy is a measure from 0.0 to 1.0 and represents a perceptual measure of intensity and activity. Typically, energetic tracks feel fast, loud, and noisy. For example, death metal has high energy, while a Bach prelude scores low on the scale. Perceptual features contributing to this attribute include dynamic range, perceived loudness, timbre, onset rate, and general entropy. |
| `loudness` | number, 0-1 | The overall loudness of a track in decibels (dB). Loudness values are averaged across the entire track and are useful for comparing relative loudness of tracks. Loudness is the quality of a sound that is the primary psychological correlate of physical strength |
| `mode` | integer, 0 or 1 | Mode indicates the modality (major or minor) of a track, the type of scale from which its melodic content is derived. Major is represented by 1 and minor is 0. |
| `speechiness` | number, 0-1 | Speechiness detects the presence of spoken words in a track. The more exclusively speech-like the recording (e.g. talk show, audio book, poetry), the closer to 1.0 the attribute value. Values above 0.66 describe tracks that are probably made entirely of spoken words. Values between 0.33 and 0.66 describe tracks that may contain both music and speech, either in sections or layered, including such cases as rap music. Values below 0.33 most likely represent music and other non-speech-like tracks. |
| `acousticness` | number, 0-1 | A confidence measure from 0.0 to 1.0 of whether the track is acoustic. 1.0 represents high confidence the track is acoustic. |
| `liveness` | number, 0-1 | Detects the presence of an audience in the recording. Higher liveness values represent an increased probability that the track was performed live. A value above 0.8 provides strong likelihood that the track is live. |
| `valence` | number, 0-1 | A measure from 0.0 to 1.0 describing the musical positiveness conveyed by a track. Tracks with high valence sound more positive (e.g. happy, cheerful, euphoric), while tracks with low valence sound more negative |
| `tempo` | number | The overall estimated tempo of a track in beats per minute (BPM). In musical terminology, tempo is the speed or pace of a given piece derived directly from the average beat duration. |
| `duration_ms` | number | The duration of the track in milliseconds. |
| `instrumentalness` | number, 0-1 | Predicts whether a track contains no vocals. “Ooh” and “aah” sounds are treated as instrumental in this context. Rap or spoken word tracks are clearly “vocal”. The closer the instrumentalness value is to 1.0, the greater likelihood the track contains no vocal content. Values above 0.5 are intended to represent instrumental tracks, but confidence is higher as the value approaches 1.0. |
| `key` | integer, -1-11 | The key the track is in. Integers map to pitches using standard Pitch Class notation. E.g. 0 = C, 1 = C♯/D♭, 2 = D, and so on. If no key was detected, the value is -1. |

``` r
df_unique <- df_songs |>
  distinct(track_id, .keep_all = TRUE) |>
  mutate(
    release_date = as.Date(track_album_release_date),
    decade = floor(year(release_date) / 10) * 10,
    duration_minutes = duration_ms / 60000,
    key = fct_relevel(as.factor(case_match(
      key,
      0 ~ "C",
      1 ~ "C♯",
      2 ~ "D",
      3 ~ "D♯",
      4 ~ "E",
      5 ~ "F",
      6 ~ "F♯",
      7 ~ "G",
      8 ~ "G♯",
      9 ~ "A",
      10 ~ "A♯",
      11 ~ "B"
    )), c(
      "C", "C♯", "D", "D♯", "E", "F", "F♯", "G", "G♯", "A", "A♯", "B"
    )),
  ) |>
  select(-c(track_album_release_date, playlist_name, playlist_id, duration_ms))
```

    ## Warning: There was 1 warning in `mutate()`.
    ## ℹ In argument: `key = fct_relevel(...)`.
    ## Caused by warning:
    ## ! `case_match()` was deprecated in dplyr 1.2.0.
    ## ℹ Please use `recode_values()` instead.

``` r
df_unique |> glimpse()
```

    ## Rows: 28,356
    ## Columns: 22
    ## $ track_id          <chr> "6f807x0ima9a1j3VPbc7VN", "0r7CVbZTWZgbTCYdfa2P31", …
    ## $ track_name        <chr> "I Don't Care (with Justin Bieber) - Loud Luxury Rem…
    ## $ track_artist      <chr> "Ed Sheeran", "Maroon 5", "Zara Larsson", "The Chain…
    ## $ track_popularity  <dbl> 66, 67, 70, 60, 69, 67, 62, 69, 68, 67, 58, 67, 67, …
    ## $ track_album_id    <chr> "2oCs0DGTsRO98Gh5ZSl2Cx", "63rPSO264uRjW1X5E6cWv6", …
    ## $ track_album_name  <chr> "I Don't Care (with Justin Bieber) [Loud Luxury Remi…
    ## $ playlist_genre    <chr> "pop", "pop", "pop", "pop", "pop", "pop", "pop", "po…
    ## $ playlist_subgenre <chr> "dance pop", "dance pop", "dance pop", "dance pop", …
    ## $ danceability      <dbl> 0.748, 0.726, 0.675, 0.718, 0.650, 0.675, 0.449, 0.5…
    ## $ energy            <dbl> 0.916, 0.815, 0.931, 0.930, 0.833, 0.919, 0.856, 0.9…
    ## $ key               <fct> F♯, B, C♯, G, C♯, G♯, F, E, G♯, D, F♯, G♯, C♯, F, F,…
    ## $ loudness          <dbl> -2.634, -4.969, -3.432, -3.778, -4.672, -5.385, -4.7…
    ## $ mode              <dbl> 1, 1, 0, 1, 1, 1, 0, 0, 1, 1, 1, 1, 1, 0, 0, 1, 0, 0…
    ## $ speechiness       <dbl> 0.0583, 0.0373, 0.0742, 0.1020, 0.0359, 0.1270, 0.06…
    ## $ acousticness      <dbl> 0.10200, 0.07240, 0.07940, 0.02870, 0.08030, 0.07990…
    ## $ instrumentalness  <dbl> 0.00e+00, 4.21e-03, 2.33e-05, 9.43e-06, 0.00e+00, 0.…
    ## $ liveness          <dbl> 0.0653, 0.3570, 0.1100, 0.2040, 0.0833, 0.1430, 0.17…
    ## $ valence           <dbl> 0.518, 0.693, 0.613, 0.277, 0.725, 0.585, 0.152, 0.3…
    ## $ tempo             <dbl> 122.036, 99.972, 124.008, 121.956, 123.976, 124.982,…
    ## $ release_date      <date> 2019-06-14, 2019-12-13, 2019-07-05, 2019-07-19, 201…
    ## $ decade            <dbl> 2010, 2010, 2010, 2010, 2010, 2010, 2010, 2010, 2010…
    ## $ duration_minutes  <dbl> 3.245900, 2.710000, 2.943600, 2.818217, 3.150867, 2.…

As each row in the dataset is an instance of a song from a playlist,
there are many songs that are repeated (especially popular songs, which
are in many different playlists). `df_unique` is the de-duplicated
version of `df_songs`. Additionally, we converted `release_date` to an R
date object instead of a string, converted duration from milliseconds to
minutes (`duration_minutes`), and converted `key` to the music note
names instead of numbers.

### Basic info

``` r
df_unique |>
  ggplot(aes(playlist_genre)) +
  geom_bar()
```

![](report_files/figure-gfm/unnamed-chunk-3-1.png)<!-- -->

This plot shows the tracks included in the dataset based on genre. In
this graph, EDM has the most tracks and rock has the least. Based on
this, we can infer that the creator of the dataset selected songs across
genres to be represented almost equally in the dataset.

``` r
df_unique |>
  ggplot(aes(release_date)) +
  geom_histogram()
```

    ## `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

    ## Warning: Removed 1681 rows containing non-finite outside the scale range
    ## (`stat_bin()`).

![](report_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

This plot shows the distribution of release dates of songs in the data
set. There are many songs from recent years and very few songs from the
past, which means the further in the past, the less information on songs
there will be.\`

### EDA!

``` r
df_unique |>
  group_by(playlist_genre) |>
  summarize(
    mean_popularity = mean(track_popularity),
    median_popularity = median(track_popularity)
  ) |>
  pivot_longer(
    cols = c(mean_popularity, median_popularity),
    names_to = "statistic",
    values_to = "value"
  ) |>
  ggplot(aes(playlist_genre, value, fill = statistic)) +
  geom_col(position = "dodge")
```

![](report_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

This exploration shows the mean and median popularity of tracks included
in the dataset based on genre. Because the popularities are fairly close
between genres, it further suggests that this was a choice made by the
creator of the dataset. Here, we can see that pop has the highest
average popularity, with a higher median popularity. This suggests that
pop songs are more popular on average.

``` r
df_genre_proportions <- df_unique |>
  group_by(decade, playlist_genre) |>
  summarize(n_genre = n()) |>
  mutate(
    n_decade_total = sum(n_genre),
    p_decade_genre = n_genre / n_decade_total
  )
```

    ## `summarise()` has regrouped the output.
    ## ℹ Summaries were computed grouped by decade and playlist_genre.
    ## ℹ Output is grouped by decade.
    ## ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ## ℹ Use `summarise(.by = c(decade, playlist_genre))` for per-operation grouping
    ##   (`?dplyr::dplyr_by`) instead.

``` r
df_genre_proportions |>
  ggplot(aes(decade, p_decade_genre, fill = playlist_genre)) +
  geom_col()
```

    ## Warning: Removed 6 rows containing missing values or values outside the scale range
    ## (`geom_col()`).

![](report_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

This graph shows the proportion of tracks in each genre by decade. There
is a large number of songs from the 1960’s and 1970’s in the rock
playlists included in this dataset. Later on, the rock songs decrease,
and there is a moderately even split of all genres for songs released in
the 2010’s and 2020’s. It should also be noted that there are only two
songs from the 1950’s that are in the dataset, so the proportions for
that decade are skewed and not representative.

``` r
df_key_proportions <- df_unique |>
  group_by(decade, key) |>
  summarize(n_key = n()) |>
  mutate(
    n_decade_total = sum(n_key),
    p_decade_key = n_key / n_decade_total
  )
```

    ## `summarise()` has regrouped the output.
    ## ℹ Summaries were computed grouped by decade and key.
    ## ℹ Output is grouped by decade.
    ## ℹ Use `summarise(.groups = "drop_last")` to silence this message.
    ## ℹ Use `summarise(.by = c(decade, key))` for per-operation grouping
    ##   (`?dplyr::dplyr_by`) instead.

``` r
df_key_proportions |>
  ggplot(aes(decade, p_decade_key, fill = key)) +
  geom_col()
```

    ## Warning: Removed 12 rows containing missing values or values outside the scale range
    ## (`geom_col()`).

![](report_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

This plot shows the proportion of songs from each decade that are in
each musical key. Like the last plot, the 1950’s bar is not
representative of the decade because the dataset only contains two songs
from that decade. Starting from the 1960’s, A was the most common,
followed by D and C. Over the next few decades, the most common keys
gradually change to be more evened out. By the 2020’s, most keys are
used about the same amount, with C# being the most, and D# being the
least popular by far.

``` r
df_features <- df_unique |>
  pivot_longer(
    cols = c(
      danceability,
      energy,
      loudness,
      speechiness,
      acousticness,
      instrumentalness,
      liveness,
      valence,
      tempo,
      duration_minutes
    ),
    names_to = "feature",
    values_to = "value"
  )

df_features |> glimpse()
```

    ## Rows: 283,560
    ## Columns: 14
    ## $ track_id          <chr> "6f807x0ima9a1j3VPbc7VN", "6f807x0ima9a1j3VPbc7VN", …
    ## $ track_name        <chr> "I Don't Care (with Justin Bieber) - Loud Luxury Rem…
    ## $ track_artist      <chr> "Ed Sheeran", "Ed Sheeran", "Ed Sheeran", "Ed Sheera…
    ## $ track_popularity  <dbl> 66, 66, 66, 66, 66, 66, 66, 66, 66, 66, 67, 67, 67, …
    ## $ track_album_id    <chr> "2oCs0DGTsRO98Gh5ZSl2Cx", "2oCs0DGTsRO98Gh5ZSl2Cx", …
    ## $ track_album_name  <chr> "I Don't Care (with Justin Bieber) [Loud Luxury Remi…
    ## $ playlist_genre    <chr> "pop", "pop", "pop", "pop", "pop", "pop", "pop", "po…
    ## $ playlist_subgenre <chr> "dance pop", "dance pop", "dance pop", "dance pop", …
    ## $ key               <fct> F♯, F♯, F♯, F♯, F♯, F♯, F♯, F♯, F♯, F♯, B, B, B, B, …
    ## $ mode              <dbl> 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1…
    ## $ release_date      <date> 2019-06-14, 2019-06-14, 2019-06-14, 2019-06-14, 201…
    ## $ decade            <dbl> 2010, 2010, 2010, 2010, 2010, 2010, 2010, 2010, 2010…
    ## $ feature           <chr> "danceability", "energy", "loudness", "speechiness",…
    ## $ value             <dbl> 0.7480000, 0.9160000, -2.6340000, 0.0583000, 0.10200…

``` r
df_features |>
  filter(
    !feature %in% c("tempo", "loudness", "duration_minutes", "liveness")
  ) |>
  ggplot(aes(release_date, value)) +
  geom_smooth() +
  facet_wrap(~ feature) +
  scale_x_date(
    breaks = seq(as.Date("1960-01-01"), as.Date("2020-01-01"), by = "10 years"),
    date_labels = "%Y",
    limits = as.Date(c("1960-01-01", "2020-01-01"))
  ) +
  guides(x = guide_axis(angle = 45))
```

    ## `geom_smooth()` using method = 'gam' and formula = 'y ~ s(x, bs = "cs")'

    ## Warning: Removed 13674 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

![](report_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

This graph shows how different audio features have changed according to
their release date. On average, danceability and energy are high and
have been increasing over time. Valence was fairly even up until right
before the 2010s. Interestingly, we see acousticness decrease over time,
which makes sense based on the high prevalence of studio mixing and
electric instruments in more modern songs.

``` r
df_features |>
  filter(feature %in% c("tempo", "loudness", "duration_minutes")) |>
  ggplot(aes(release_date, value)) +
  geom_smooth() +
  facet_grid(feature ~ ., scales = "free_y") +
  scale_x_date(
    breaks = seq(as.Date("1960-01-01"), as.Date("2020-01-01"), by = "5 years"),
    date_labels = "%Y",
    limits = as.Date(c("1960-01-01", "2020-01-01"))
  ) +
  guides(x = guide_axis(angle = 45))
```

    ## `geom_smooth()` using method = 'gam' and formula = 'y ~ s(x, bs = "cs")'

    ## Warning: Removed 6837 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

![](report_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

This graph shows trends in tempo, duration, and loudness over time.

- On average, loudness has increased drastically, with specific points
  for changes in the mid 2000s, where it decreased, about 2008, where
  loudness began to increase again, and in the early to mid 2010s where
  it began to drop again.
- Duration of songs has declined overall over time, but began to
  decrease much more sharply in the early 2010s.
- Tempo has much larger confidence bands, suggesting that it varies
  greatly or there is not much data. Tempo overall has changed
  drastically over time, decreasing and then increasing between the
  1980’s and the 2000’s.

``` r
df_unique |>
  ggplot(aes(release_date, duration_minutes, color = playlist_genre)) +
  geom_smooth()
```

    ## `geom_smooth()` using method = 'gam' and formula = 'y ~ s(x, bs = "cs")'

    ## Warning: Removed 1681 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

![](report_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->

This is a more detailed version of the release date / duration plot that
was shown in the previous figure. The shaded confidence band shows 95%
confidence intervals for the smoothed average at each release date.
There is high variance in the earlier release dates, as seen with the
confidence band being much larger. This is most likely due to less data
available. As we go into the 2010s, this lessens, showing that there is
more data available.

Seperating out genres from each other, it can be seen that each genre’s
trend looks slightly different - for example, rap has had the steepest
drop in duration. However, all genres have had an overall decrease in
average duration, which began accelerating around 2013.

## Analysis

``` r
df_features |>
  filter(
    !feature %in% c("tempo", "loudness", "duration_minutes", "liveness")
  ) |>
  ggplot(aes(release_date, value)) +
  geom_smooth() +
  facet_wrap(~ feature) +
  scale_x_date(
    breaks = seq(as.Date("1960-01-01"), as.Date("2020-01-01"), by = "10 years"),
    date_labels = "%Y",
    limits = as.Date(c("1960-01-01", "2020-01-01"))
  ) +
  guides(x = guide_axis(angle = 45))
```

    ## `geom_smooth()` using method = 'gam' and formula = 'y ~ s(x, bs = "cs")'

    ## Warning: Removed 13674 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

![](report_files/figure-gfm/unnamed-chunk-12-1.png)<!-- -->

Overall, several audio features differ across release date here. The
largest changes are acousticness, danceability, energy, and valence.
Acousticness falls from about 4.0 in the early 1960s to about 0.15 by
1990, then stays within that range, with the highest peaking up at 0.2
in the late 2010s. Over the entire release date range, danceability
rises from about 0.45 to about 0.70, and energy rises from about 0.55 to
0.70. Valence stays near 0.6 until the late 2000s, then begins to drop
just before 2010.

This means that the recent songs in this dataset sound less positive on
average, even though they are still danceable and energetic.

Speechiness and Instrumentals stay low around 0.15 throughout the entire
release date range, though instrumentalness has fluctuations after 2008.

``` r
df_features |>
  filter(feature %in% c("tempo", "loudness", "duration_minutes")) |>
  ggplot(aes(release_date, value)) +
  geom_smooth() +
  facet_grid(feature ~ ., scales = "free_y") +
  scale_x_date(
    breaks = seq(as.Date("1960-01-01"), as.Date("2020-01-01"), by = "5 years"),
    date_labels = "%Y",
    limits = as.Date(c("1960-01-01", "2020-01-01"))
  ) +
  guides(x = guide_axis(angle = 45))
```

    ## `geom_smooth()` using method = 'gam' and formula = 'y ~ s(x, bs = "cs")'

    ## Warning: Removed 6837 rows containing non-finite outside the scale range
    ## (`stat_smooth()`).

![](report_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

Duration, loudness, and tempo also vary by release year. Average
duration in milliseconds has a fairly steady rise from about 3.5 minutes
in the early 1960s to about 4.5 minutes around 1990. Following this, it
fell to about 3.25, with a sharp decline after 2010. Average loudness
rises from about -10 dB around 1980 to a -6 - -6.5 db range in the most
recent decades. Tempo follows a different pattern, decreasing from about
124 BPM in the 1970s to about 115 BPM in the late 1990s, before
returning to about 122 BPM.

While this is an interesting trend, taking into account the genre split
of the dataset helps us draw conclusions. Rock makes up about 90% of the
tracks from the 60s and 70s, while recent decades are split more evenly.
Some of the changes in the combined curves above may reflect the genre
sampled instead of general trends in music. The genre specific plots in
our EDA show that the drop in duration and increase and loudness appear
across all genres, so those findings are most likely general music
trends.

### Potential Errors, Uncertainties, and Ambiguities

There are multiple potential sources of uncertainty. Mainly, because
this is based on Spotify’s metrics, we can not be fully sure how
accurate or relevant these calculations are to the actual song. For
example, Spotify’s popularity score is calculated using an algorithm
based on a track’s total number of plays and how recently it has been
played. Because of this, popularity scores are estimates of a track’s
popularity at the time of data collection instead of historically. Other
possible issues include duplicate tracks due to popularity across
playlists and differences in how playlists are categorized by genre.

It is important to note that relationships between release year, audio
features, and popularity do not necessarily indicate causation. The
dataset alone cannot establish possible reasons behind the changes seen.

## Conclusion

In conclusion, we reject the null hypothesis. The visible trends support
the alternative hypothesis that audio features have changed across
release years.

Our main questions remaining:

- What caused the decrease in song length in the 2010s?
- What caused the decrease in positive songs in the 2010s? Is this
  related to events in the world?
