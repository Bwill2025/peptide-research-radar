# Peptide Research Radar

**TripleTen AI Automation | Final Project (Project 7)**
**Tools:** n8n, RSS Feed Trigger, OpenAI (Message a Model node), JavaScript Code node, IF node, Google Sheets, Gmail

## Problem

Keeping up with peptide research for my YouTube channel was fully manual. I searched PubMed, opened each new paper, read the abstract, checked it against my channel's editorial guardrails, and copied the good ones into notes. It was slow and repetitive, and on busy days it didn't get done.

## Solution

An n8n workflow that does the searching, reading, and sorting for me. New studies come in automatically, AI scores them against my channel's rules, every result is saved to a Google Sheet, and the best ones land in my inbox.

## How it works

![n8n workflow diagram](screenshots/workflow-diagram.png)

1. **RSS Feed Trigger** checks a PubMed search feed every hour for new studies.
2. **Message a Model** summarizes each study and scores it against a rubric based on my channel's guardrails.
3. **Code node (JavaScript)** splits the AI's answer into separate fields and sets the final status.
4. **Google Sheets** logs every study with its summary, score, and status.
5. **IF node** checks whether the study is a strong lead.
6. **Gmail** sends strong leads to my inbox. Everything else stays in the sheet for review.

## Benefits

- **Never miss a study:** PubMed is checked every hour, even on busy days.
- **Read only what matters:** AI summarizes and scores each study, and only strong leads reach my inbox.
- **Built-in safety checks:** studies outside my guardrails, or ones the AI is unsure about, are flagged for my review instead of trusted blindly.

## Challenges and fixes

| Challenge | Fix |
|-----------|-----|
| The AI returned one block of text | Added a Code node to split the answer into separate fields for Google Sheets |
| The AI broke its own rules when setting status | Moved the final status decision into code so it is always consistent |
| Field and node names didn't match between steps | Corrected the RSS field and node names so data flowed through |

## Next improvements

1. Add FDA and Federal Register feeds to catch regulatory news.
2. Send top-scoring studies straight to my AI scriptwriting tool.
3. Compare AI scores with video performance and tune the rubric.

---

Built by **Brandon Williams** as part of the TripleTen AI Automation program. See the full portfolio on my [GitHub profile](https://github.com/Bwill2025).
