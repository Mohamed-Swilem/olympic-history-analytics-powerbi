# Olympic History & Athlete Analytics

![Olympic History & Athlete Analytics - project cover](images/project-cover.svg)

**Power BI · Featured**

Athletes and Medals report pages exploring the supplied 1896-2016 Olympic history dataset by sport, gender, country, season, and Games.

[Back to portfolio](https://github.com/Mohamed-Swilem/data-analytics-portfolio) · [Open source artifact](artifacts/Olympic%20Dashboard.pbix)

![Olympic History & Athlete Analysis - original report export](images/page-01.png)

## Analytical question

How do athlete participation and medal records vary across sports, countries, and Olympic editions?

## What the supplied files show

- The Athletes export displays 135,571 athletes, 66 sports, and 1,184 teams.
- Michael Phelps appears at the top of the displayed athlete medal table with 28 medal records.
- The Medals page displays 39,783 medal records; its US gold series displays 2,474.

## Report navigation

| Page | Referenced fields / measures | Visual containers |
|---|---:|---:|
| Athletes | 13 | 38 |
| Medals | 14 | 45 |

See [report inventory](metadata/report-inventory.json) for exact field references. Counts include decorative objects and do not indicate analytical depth.

## How to inspect

1. Download the `.pbix` file from `artifacts/` and open it in Power BI Desktop on Windows.
2. Inspect the saved report pages and existing filter state.
3. Before refreshing, review **Transform data → Data source settings**. Original source files, databases, and credentials are not bundled separately.
4. Inspect DAX measures and model relationships in Desktop; refresh may need the original environment.

Static exports: [Olympic Dashboard.pdf](artifacts/Olympic%20Dashboard.pdf).

<details>
<summary>All exported pages</summary>

![Olympic Dashboard, page 1](images/page-01.png)

![Olympic Dashboard, page 2](images/page-02.png)

</details>

## Interpretation & limitations

- Medals are represented at athlete/event level. Team events can contribute multiple athlete medal rows for one event medal. These totals must not be presented as official country medal-table totals.
- Country/region mappings may combine historical delegations differently between report pages.
- The athlete page includes a summed Age field in its visual metadata; inspect that visual before interpreting its average-age title.
- The report covers its supplied historical period, not subsequent Olympic Games.

## Next improvements

- [ ] Add an explicit medal-grain definition and a separate event-level medal calculation.
- [ ] Review historical country mappings and the age aggregation.
- [ ] Publish the data-source citation and transformation notes.

## Provenance

The artifact was supplied by Mohamed Swilam. Documentation and report inventories were prepared from that artifact; original source attribution is incomplete unless explicitly identified above. Source files are preserved without modification. Static exports capture one filter state and are not independent recomputations.

## Project structure

![Project structure](images/project-structure.svg)

Diagram extracted from report layout metadata; not a rendered dashboard screenshot.
