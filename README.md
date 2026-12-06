# Tweet Sentiment Analysis
## 📌 Overview
What's the vibe on Twitter? I analyzed **3,534 English tweets** labeled **positive**, **negative**, or **neutral**, then dug into the words behind each mood using word clouds and word frequency analysis.
## 📂 Dataset
- **File:** `test.csv`
- **Size:** 3,534 tweets
- **Columns:** `textID`, `text`, `sentiment`
- **Source:** <!-- TODO: add dataset source/link -->
## 🛠️ Tools
Python, Google Colab, <!-- TODO: add libraries, e.g. pandas, matplotlib, wordcloud -->
## 📊 Sentiment Distribution
![Sentiment Distribution](images/sentiment_distribution.png)

| Sentiment | Count | Percentage |
|---|---|---|
| Neutral | 1,430 | 40.5% |
| Positive | 1,103 | 31.2% |
| Negative | 1,001 | 28.3% |
 Most tweets are just chill everyday talk (neutral), but when people do feel something, positive vibes slightly beat negative ones.

---

## 😊 Positive

| Word Cloud | Top 10 Words |
|---|---|
| ![Positive Cloud](images/cloud_positive.png) | ![Positive Frequency](images/frequency_positive.png) |

**💬 Interpretation:** Gratitude and good vibes run the show. *Happy* (98), *thanks* (74), and *mothers* (69) lead the pack.

---

## 😢 Negative

| Word Cloud | Top 10 Words |
|---|---|
| ![Negative Cloud](images/cloud_negative.png) | ![Negative Frequency](images/frequency_negative.png) |

**💬 Interpretation:** Big feelings, big apologies. *Sad* (56), *feel* (42), and *sorry* (38) show people sharing emotions and venting.

---

## 😐 Neutral

| Word Cloud | Top 10 Words |
|---|---|
| ![Neutral Cloud](images/cloud_neutral.png) | ![Neutral Frequency](images/frequency_neutral.png) |

**💬 Interpretation:** Just daily life, no drama. *Last* (42), *night* (41), and *twitter* (33) point to casual updates about time and routines.

---

## 💡 Key Takeaways

- The mood is **mostly chill with a slightly sunny side**.
- Each sentiment has its own word signature: gratitude for positive, emotion for negative, and routine for neutral.
- Word-level patterns make it easy to read the room, which is useful for brand monitoring and feedback analysis.

## 📁 Repository Structure

```
├── sentiment_analysis.ipynb
├── test.csv
├── images/
│   ├── sentiment_distribution.png
│   ├── cloud_positive.png
│   ├── frequency_positive.png
│   ├── cloud_negative.png
│   ├── frequency_negative.png
│   ├── cloud_neutral.png
│   └── frequency_neutral.png
└── README.md
```

## 👩‍💻 Author

**Fawnia Aline Tabina Budianto**
Statistics Student, Universitas Brawijaya

[LinkedIn](https://www.linkedin.com/in/fawnia-aline) | [GitHub](https://github.com/fawniaaline) | alinespl4net@gmail.com
