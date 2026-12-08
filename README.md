# Oil & Gas Dashboard · Power BI

Where are oil and gas wells in Brazil concentrated, onshore and offshore, and how did well completions change over time? Data preparation in Python and Power Query, DAX measures, an interactive Power BI dashboard and data tests. The dashboard interface is in Portuguese.

<img width="1304" height="749" alt="Overview page: wells per month and year, onshore and offshore totals, and wells by basin" src="https://github.com/user-attachments/assets/b89b6bae-175a-4ce8-a77a-60117958548e" />

## 🎯 Business problem

A historical base with about 30 thousand wells does not give a quick view of where the wells are and how activity changed. The dashboard brings those answers together, filtered by field, completion date, category, basin and state.

## ✅ Results

- **29.8k wells** in the overview: **23,085 onshore** and **6,746 offshore**
- **Potiguar is the largest basin**, with 9.25k wells (about 31%), followed by Recôncavo (6.73k) and Sergipe (4.69k)
- Completions range from 1922 to August 2020

<img width="1437" height="799" alt="Overview page with the filter panel: field, completion date, category, basin and state" src="https://github.com/user-attachments/assets/5e10dbf2-18f7-4e8a-9efa-63f8524b5a08" />

## 🧱 Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/arquitetura-dark.png">
  <img alt="Architecture: well spreadsheet prepared in Python, Power BI model with Power Query and DAX, dashboard and DAX tests with Power Automate notification" src="img/arquitetura.png" width="100%">
</picture>

## 🧰 Stack

- **Power BI:** DAX, Power Query, measures, calculated columns, data modeling and visualization
- **Python:** Jupyter Notebook, Pandas, exploratory analysis and ETL
- **Power Automate:** scheduled run of the DAX tests with e-mail notification

## 🏅 Data quality

[`unit_testing.dax`](unit_testing.dax) checks data freshness and well totals, and a Power Automate flow runs the query and e-mails the result.

<img width="302" height="535" alt="Power Automate flow: recurrence, query on the dataset, HTML table and e-mail" src="https://github.com/user-attachments/assets/01e0aece-ba77-49f7-a733-ee2977b712ec" />

## 💻 Run it yourself

1. Download `dashboard_oleo_gas.pbix` and open it in Power BI Desktop
2. If Power BI asks, point the data source to `Tabela-de-pocos-limpa.xlsx`
3. The tests are in `unit_testing.dax`

## ⚠️ Known limitations

- The data is historical and ends in August 2020, so the freshness test fails by design of the check
- The "last 5 years" visual on the results page shows no data
- Totals differ between pages (29.8k in the overview, 29.4k in the results page)
