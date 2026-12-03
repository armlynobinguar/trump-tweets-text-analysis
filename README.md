# Project: A Text Analysis of Trump's Tweets

An R notebook that compares tweets sent from Donald Trump's Android phone with those sent from an iPhone during the 2016 campaign, using tidy text mining to look at timing, tweet style, word choice and sentiment.

![R](https://img.shields.io/badge/R-276DC3?logo=r&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## About

This is my completed copy of a guided DataCamp project (the notebook's images are served from DataCamp's project assets). The narrative text in the notebook comes from the project's instructions; the code cells hold the completed solutions. It tests a well-known hypothesis that the Android tweets were written by Trump himself and the iPhone tweets by his campaign staff.

## Repository at a glance

| | |
|---|---|
| Created | April 12, 2022 |
| Last content update | April 12, 2022 |
| Commits (before this README) | 2 |
| Main language | R, in a Jupyter notebook (IRkernel) |
| License | GPL-3.0 |
| Status | Archived learning project, no longer maintained |

## What's inside

| File | Description |
|---|---|
| `Project A Text Analysis of Trump's Tweets.ipynb` | The full analysis in 12 sections, with outputs and plots saved for most cells |
| `LICENSE` | GNU GPL v3 |

## How it works

1. **Load the tweets** from `datasets/trump_tweets.csv`, keeping those from June 1, 2015 to November 8, 2016.
2. **Clean** the data down to tweets sent from "Twitter for iPhone" and "Twitter for Android".
3. **Time of day:** compare the share of tweets per hour (EST) for each device.
4. **Quote tweets:** compare how often each device posts tweets that start with a quotation mark.
5. **Links and pictures:** compare how often each device shares a link or picture.
6. **Words:** split tweets into words with `tidytext::unnest_tokens()` and remove stop words.
7. **Most common words** across all tweets.
8. **Android vs. iPhone words:** compute a log odds ratio per word and plot the words most typical of each device.
9. **Sentiment:** join the words to the NRC lexicon (`datasets/nrc.rds`) and compare sentiment categories by device.
10. **Conclusion** on the difference in style and sentiment between the two sources.

Libraries used: `dplyr`, `readr`, `tidyr`, `lubridate`, `ggplot2`, `stringr`, `tidytext`.

## Getting started

1. Install R and the [IRkernel](https://irkernel.github.io/) for Jupyter, or open the code in RStudio.
2. Install the packages: `install.packages(c("dplyr", "readr", "tidyr", "lubridate", "ggplot2", "stringr", "tidytext"))`.
3. The notebook expects `datasets/trump_tweets.csv` and `datasets/nrc.rds`. These data files are not included in this repository, so you will need to provide them yourself.

## Commit history

- **Apr 12, 2022:** Repository created and the completed notebook uploaded, both on the same day.

## License

Released under the GNU General Public License v3.0. See [LICENSE](LICENSE).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
