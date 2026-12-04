# nsw-public-transport-powerbi-dashboard
Interactive Power BI dashboard analysing NSW public transport ridership recovery after COVID-19, passenger satisfaction and fare card trends, with DAX measures and insights for senior managers and the public.
# NSW Public Transport Insights Dashboard (Power BI)

An interactive Power BI report analysing how New South Wales public transport has recovered since COVID-19, how satisfied passengers are with each travel mode, and how different fare card groups are travelling.

Built as a university Business Analytics project at Macquarie University (2025).

---

## Business questions

1. Has public transport ridership recovered to pre-COVID (2019) levels, and is the recovery even across travel modes?
2. How has passenger satisfaction changed over time for each mode?
3. Which passenger groups (Adult, Concession, Child/Youth, Senior/Pensioner) are travelling more or less, and what does this suggest about affordability?

---

## Dashboards

The report has two pages, each designed for a different audience.

**1. Senior Manager view**
- KPI cards for total trips, average satisfaction and **Recovery % vs 2019**
- Annual recovery and usage pattern (combo chart)
- Monthly ridership trends by travel mode
- Yearly passenger satisfaction trends by mode
- Trip distribution and ridership trends by fare card type
- Slicers for year, travel mode and card type

**2. Public view**
- Share of total trips by travel mode
- Monthly ridership trend
- Passenger satisfaction trends by mode
- Monthly trip volume by passenger category
- KPI cards for the most popular mode and highest trip volume

<!-- Add screenshots here, e.g.
![Senior Manager dashboard](images/senior-manager.png)
![Public dashboard](images/public.png)
-->

---

## Data and model

- Public NSW public transport datasets covering trips by travel mode and fare card type, plus customer satisfaction results
- Separate train, bus and ferry datasets combined into one trips table
- **10-table data model**, including calendar tables for monthly and yearly analysis
- **DAX measures**, including:
  - `Recovery % vs 2019`
  - `Recovery % Latest Year`
  - `Avg Satisfaction`
  - `Most Popular Mode (Name)` and `Most Popular Mode (Trips)`

---

## Key insights

- **Uneven recovery:** train and bus trips remain below 2019 levels, while ferry, metro and light rail have grown beyond them.
- **Satisfaction:** satisfaction was very high across all modes in 2016. Train and bus have since declined, while other modes have kept improving.
- **Fare cards:** Adult Opal users are the largest group but have recovered more slowly than Concession and Youth users, suggesting cost sensitivity and limited awareness of fare caps. Concession usage keeps increasing.
- **Seasonal peaks:** monthly trends show clear demand peaks, highlighting the need for better capacity planning.

## Recommendations

- Prioritise service and facility upgrades on the busiest train and bus routes.
- Improve passenger experience on train and bus services to lift satisfaction.
- Improve fare communication (such as fare caps) to support Adult Opal users.
- Use seasonal demand patterns for capacity planning and better integration across modes.

---

## Tools

Power BI Desktop · DAX · Power Query · Data modelling

## How to open

1. Download `Assignment 3 power bi.pbix` from this repository.
2. Open it in **Power BI Desktop** (free from Microsoft).

---

**Author:** Duc Anh Nguyen, Bachelor of Business Analytics, Macquarie University
[LinkedIn](https://www.linkedin.com/in/anh-nguyen-duc/)
