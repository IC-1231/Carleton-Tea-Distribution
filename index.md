---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

**What teas are sold on the Carleton University campus, where were they grown, which categories do they fall into, and how are they sold?**

The Carleton University campus has 10 current locations across 7 separate companies that offer tea as a product: Booster Juice, Bridgehead, Riverbank Social, Roosters, Starbucks, Tim Hortons, and Tunnel Junction. Between them, there are 97 teas for purchase. I set out to figure out exactly what these teas are, where they are from, and how they are prepared.

This project started out of curiosity. While walking around campus, I noticed that several locations sold the same teas while others sold different ones, and I realized how little I actually knew about tea. I wanted to learn where the tea on campus comes from, what type of tea it is, and how it is steeped and sold. I collected the data for my own learning, but the results could also help other students see what they are really buying when they order a cup of tea.

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

To collect all of this data, I used [KoboToolbox](https://www.kobotoolbox.org/). I chose it because it was the most practical option for gathering a large number of entries in a consistent format. Each tea needed the same repetitive details recorded, and KoboToolbox's structured form made that extremely easy. It also automatically summarizes responses into counts and charts, which helped with a project built on sheer quantities.

Before collecting any data, I used the [Carleton Dining Services](https://dining.carleton.ca/locations/) website to look through the menus and see which tea products each location offered. I then built a form with seven fields. Location, Building / Area, and Product Name were entered by typing. The other four fields were dropdown menus with preset options, which kept answers consistent so the same category could not be recorded under different spellings or names.

* **Source / target:** Every tea for sale at the 10 campus locations that offer tea.
* **Tool built:** A six-field KoboToolbox form (Location, Product Name, Botanical Source, Geographical Origin, Tea Category, Steeping Method).
* **Collection rules / scope:** One entry per tea at each location. At each location, I spoke with an employee and explained that I was interested in the origin of their tea. I did not taste or consume any of the teas.

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

Most of the information came directly from the tea packaging. About 80% of the details, including origin and tea category, were printed on the boxes that the teas came in. When something was not on the box, I checked the company's website.

Because the form used dropdown menus for the categorical fields, the responses were already standardized, so I did not need to manually sort the data. KoboToolbox then automatically generated the summary tables and pie charts from my submissions. Those frequency tables and charts, for botanical source, tea category, and steeping method, are included below. Altogether, the data covers 97 teas.

**Table 1.** Number of teas listed at each Carleton University campus location

| Location | Building / Area | Number of Teas Listed |
| :--- | :--- | ---: |
| Tim Hortons | Athletics Building | 8 |
| Riverbank Social | Richcraft Hall | 7 |
| Starbucks | Teraanga Commons | 13 |
| Bridgehead | Nicol Building | 19 |
| Tunnel Junction | MacOdrum Library | 7 |
| Bridgehead | MacOdrum Library | 8 |
| Tim Hortons | Nideyinan | 8 |
| Booster Juice | Nideyinan | 3 |
| Roosters | Nideyinan | 11 |
| Starbucks | Nideyinan | 13 |
| **Total** | | **97** |

**Table 2.** Frequency of teas by botanical source

| Botanical Source | Frequency |
| :--- | ---: |
| Camellia sinensis | 38 |
| Combination | 35 |
| Tisane | 27 |

<img width="431" height="367" alt="source" src="https://github.com/user-attachments/assets/b52724cd-f7c5-4625-92bd-2604f526b96d" />

**Figure 1.** Botanical source of teas sold at Carleton University campus locations. "Combination" refers to blends of tea leaves and other botanicals.



**Table 3.** Frequency of teas by tea category

| Tea Category | Frequency |
| :--- | ---: |
| Black | 44 |
| Herbal Tea | 29 |
| Green | 27 |

<img width="360" height="377" alt="category" src="https://github.com/user-attachments/assets/c90a9901-c6b9-4892-b0f9-179b2bd3362b" />

**Figure 2.** Tea categories of teas sold at Carleton University campus locations.



**Table 4.** Frequency of teas by steeping method

| Steeping Method | Frequency |
| :--- | ---: |
| Tea Bags | 64 |
| Loose Leaf | 29 |
| Powdered Tea | 5 |
| Liquid Concentrate | 2 |

<img width="595" height="343" alt="steep" src="https://github.com/user-attachments/assets/c2a533a5-9050-4b73-921e-fd3d61ba7367" />

**Figure 3.** Steeping method (how the tea is sold) of teas sold at Carleton University campus locations.



Raw data and the form design are stored in the repository under [`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw) and [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools). The counts above are summarized in [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

Throughout researching the many different teas, a few things stood out to me.

1. **Black tea is the most popular product, and tea bags are the norm.** Black tea was the most common category with 44 teas, followed by herbal tea with 29 and green tea with 27 (see figure 2). Tea bags were by far the most common way tea is sold on campus, with 64 teas (see figure 3). They were followed by loose leaf with 29, all of which are from Bridgehead. Powdered tea and liquid concentrate are each sold at only one location.

2. **Where the tea comes from.** I was surprised by how much of the tea came from India: 28 teas. There was also a pattern with herbal teas, which often came from Egypt. This makes sense, since herbal teas are made from flowers, leaves, and other botanicals that may thrive around the Nile River.

3. **One plant, many teas.** I was amazed by how many different teas can be made from a single plant. Black and green tea both come from *Camellia sinensis*, and the difference comes down to how the leaves are processed (see figure 1).

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.category }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

This Personal Digital Archaeology Project helped answer my original curiosities about tea, and taught me far more than I expected. Tea on campus is mostly black tea sold in tea bags, much of it comes from India, while herbal teas tend to come from Egypt. I also learned that "tea" covers a substantially large range of beverages, and that unless a drink comes from *Camellia sinensis*, it is not considered a true tea.

</section>
