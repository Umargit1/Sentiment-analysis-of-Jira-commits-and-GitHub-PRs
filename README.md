# OSS Sentiment & Social Network Analysis

## 🎯 Overall Goal

This research project analyzes open-source software (OSS) projects to uncover the relationships between developer communication patterns (sentiment and emotion), social network structures, and organizational anti-patterns (social smells).

Ultimately, the goal is to understand how these socio-technical factors impact project success and health, evaluated through metrics such as bug rates, bug resolution time, and feature velocity. The analysis pipeline uses the [Kaiaulu](https://github.com/sailuh/kaiaulu) toolkit.

## 📊 Target Projects

We are collecting and processing JIRA and code review data for the following Apache projects:

- Kafka
- HBase
- Camel
- Flink
- NiFi
- Solr
- Ignite

## 💻 Sentiment Analysis & Interactive Colab Notebooks

For the sentiment analysis phase, we use the [SEntiMoji](https://github.com/SEntiMoji/SEntiMoji) framework. The models were trained directly on the datasets provided in the SEntiMoji repository.

After training, we tested the models on datasets downloaded via Kaiaulu:

### JIRA Model (trained on `JIRA.txt`)

- Tested on the Kaiaulu issue comments dataset, downloaded using `download_github_issue_comments.Rmd`.
- Also applied to the Kafka JIRA comments dataset, downloaded using `download_jira_issues.Rmd`.

### Code Review Model

- Tested on Pull Request (PR) comments from the Kaiaulu repository, downloaded using `download_github_pull_request_comments.Rmd`.

### Colab Notebooks

The core workflows are available as interactive Google Colab notebooks:

| Notebook | Description |
|----------|-------------|
| `SEntiMoji_Notebook_Kaiaulu_PR_Analysis.ipynb` | Code review model: sentiment analysis of Kaiaulu PR comments |
| `sentimoji_Notebook_Jira_Analysis.ipynb` | JIRA model: sentiment analysis of JIRA comments |
| `sentimoji_Notebook_Jira_Analysis.py` | Python script version of the JIRA analysis notebook |

By cloning and running these notebooks, you can:

- Test the sentiment analysis pipeline using the custom-trained SEntiMoji models.
- Automatically generate bar graphs of the sentiment distributions (0/1 polarities) for a clear visual understanding of the project data.

All environment setup and dependency installation is handled within the notebook cells.

## 🔗 Key Links & Deliverables

### Published Sentiment Networks (RPubs)

- **Kaiaulu Core Network:** [View on RPubs](https://rpubs.com/Umar-Mazhar/1445719)
- **Kafka Project Network:** [View on RPubs](https://rpubs.com/Umar-Mazhar/1445857)
