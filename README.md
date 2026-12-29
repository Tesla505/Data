# CO₂ Emissions Interactive Explorer: first version

This is my first version of an interactive D3.js dashboard comparing a CO₂ emissions dataset for China, the USA, India and Germany from 2000 to 2019.

**The newer version is here: [Data-visualization](https://github.com/Tesla505/Data-visualization).** It has a redesigned layout and includes the written project report. Please start there. I keep this repository to show how the project developed.

## What this version includes

- A main line chart with four metrics: absolute, growth rate, cumulative and 3-year average
- Yearly bar, growth and radial comparison charts
- Country grouping, time range selection and automatic insights

## Run it

```bash
git clone https://github.com/Tesla505/Data.git
cd Data
python -m http.server 8000
```

Then open <http://localhost:8000>. The "View Project Report" button does not work here, because the report is only in the newer version.

## Known limits of this version

I have left this version as it was. Its CO₂ figures do not match published national totals, and some controls, such as dark mode and zoom reset, do not work. Both are corrected in the [newer version](https://github.com/Tesla505/Data-visualization).

## Author

**Keziah Berwa** · [GitHub](https://github.com/Tesla505) · [LinkedIn](https://www.linkedin.com/in/keziah-berwa-a716083bb)
