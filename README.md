# Jester Cruz | Computer Science ePortfolio

[Visit my portfolio](https://jestercruz.github.io/) · [Read my professional self-assessment](https://jestercruz.github.io/#assessment) · [Watch my code review](https://youtu.be/XuXaRn5sp_Y)

My background in electronics repair has shaped how I approach software. When a test fails, I want to know what changed, what evidence I can trust, and how to verify the fix. I brought that approach to my computer science capstone at Southern New Hampshire University.

## Featured project

**InventoryManager** is an Android inventory application built with Java and SQLite. I originally developed it in CS 360, Mobile Architecture and Programming. For CS 499, I revisited the same application to answer two questions that come up when managing parts. Which items should I replenish first? If a quantity looks wrong, how did it get there?

[Download the original CS 360 project](https://jestercruz.github.io/files/CS360-Original.zip) · [Download the completed CS 499 project](https://jestercruz.github.io/files/CS499-Final.zip)

## How the application changed

| Area | What I changed | Narrative |
| --- | --- | --- |
| Software design and engineering | I separated stock adjustments from the Android screen so I could test the workflow independently. | [PDF](files/01-Software-Design.pdf) · [Word](files/01-Software-Design.docx) |
| Algorithms and data structures | I used a priority queue to identify up to ten shortages and resolve ties consistently. | [PDF](files/02-Algorithms.pdf) · [Word](files/02-Algorithms.docx) |
| Databases | I added a stock movement history and a database migration. If a history entry fails to save, SQLite rolls back the quantity change. | [PDF](files/03-Databases.pdf) · [Word](files/03-Databases.docx) |

One of the most useful tests exposed a mistake in how I ranked tied shortages. Sorting the final list could put the items in the right order, but it could never bring back an item that the queue had already discarded. That experience changed how I test selection and ordering.

## About this repository

GitHub Pages serves the portfolio from [index.html](index.html) and [styles.css](styles.css). The [files folder](files/) contains both source archives, the narratives, and my professional self-assessment in [PDF](files/Professional-Self-Assessment.pdf) and [Word](files/Professional-Self-Assessment.docx).

The assessment and narratives describe my use of OpenAI ChatGPT during development and portfolio preparation. I also used ChatGPT to help draft this README.
