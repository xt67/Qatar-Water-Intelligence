<h1 align="center">Qatar Water Intelligence</h1>
<p align="center"><strong>KAHRAMAA · 2023 station data · Python · SQL</strong></p>
<p align="center"><a href="https://qatar-water-intelligence-web.vercel.app"><b>Compare reservoir capacity ↗</b></a></p>

Which stations account for the largest share of Qatar’s water storage capacity? Explore [KAHRAMAA’s 2023 station data](https://www.data.gov.qa/explore/dataset/water-storage-in-km-reservoirs-2023/) and compare the sizes of individual reservoirs.

![Storage capacity by station](charts/01_capacity_by_station.png)

Capacity describes how much water a reservoir can hold. Actual water levels vary.

## What the data shows

| 2023 snapshot | Installed capacity |
| --- | --- |
| Operational station subtotal | **2,415.53 million imperial gallons** |
| Equivalent volume | Approximately **10.98 million m³** |
| Rawdat Rashed PRPS and Umm Salal PRPS | 386 million imperial gallons each |
| Thumama PRPS | 261 million imperial gallons |

### Explore the network

1. Switch from the top ten stations to the complete ranking to see the smaller sites.
2. Follow the cumulative capacity curve to see how concentrated storage is across the network.
3. Search for **Thumama** in the directory, compare the two volume units and download the full CSV for further analysis.

The browser dashboard uses a published snapshot. The Python pipeline and SQL files support deeper analysis of the same reporting year.

## Run locally

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

[Detailed setup and technical notes](https://github.com/xt67/Qatar-Water-Intelligence/blob/e72a801be73ad86f28a9a2fb3a06899d2847fa1e/README.md)

