---
title: "Paradata & Methodological Reflection"
permalink: /paradata/
---

# Paradata: Choices, Issues, and Implications

This document records the decisions, obstacles, and consequences across every stage of the project.

---

## 1. Defining the Question
* **Choices made:** This project began as curiosity rather than a formal question. After noticing that some campus locations sold the same teas while others sold different ones, I narrowed my interest to three things: where each tea was grown, what category it belongs to, and how it is sold.
* **Issues encountered:** Opening and closing hours of each location.
* **Implications:** The framing focuses on sourcing and classification. It leaves out price, taste, ingredients beyond the tea itself.

## 2. Designing & Building the Collection Strategy / Tool
* **Choices made:** I used KoboToolbox because it suits a large number of repetitive entries, supports dropdown menus, and was a tool I already knew how to use. Location, and Product Name were typed; Botanical Source, Geographical Origin, Tea Category, and Steeping Method were dropdowns.
* **Issues encountered:** Not every detail was printed on the packaging, so I had to rely on company websites and conversations with employees to fill gaps.
* **Implications:** Dropdowns keep the data consistent, but tea is so vast, that having to put every tea into a preset category could misconstrue. A blend that does not match has to be recorded as "Combination," which hides what that blend actually contains.

## 3. Collecting & Transforming the Data
* **Choices made:** I collected all data in a single morning (7:00 a.m. to 11:00 a.m.) across all 10 locations. Most of the information came from tea packaging, with the rest from company websites and employees. Because the categorical fields were dropdowns, I did not manually sort the data, and KoboToolbox generated the summary tables and charts.
* **Issues encountered:** Some stores, espeically those of the same name would sell the same products so while documenting, it felt meaningless.
* **Implications:** The dataset was collected across only December, and menus and products can change.

## 4. Communicating Findings on a One-Page Website
* **Choices made:** I used the GitHub Pages term-project template. I presented the data as small frequency tables with pie charts and captioned each figure in Chicago style so readers can see both the exact counts and the overall proportions.
* **Issues encountered:** Moving my writing, tables, and charts from a document into Markdown and a Jekyll site was the hardest technical step. The pie charts are small images exported from KoboToolbox, and I am so tech illiterate when it comes to this.
* **Implications:** Pie charts make it easy to see which category is largest, but they make small differences, such as 35 versus 38 harder to judge.
