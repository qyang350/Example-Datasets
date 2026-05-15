# **Synthetic Datasets**

A collection of synthetic datasets used to build and prototype Power BI dashboards across different domains. *All data is artificially generated - no real users, orders, or transactions are represented.* 

## Folder structure

```
synthetic-datasets/
├── AB Test/
│   ├── Daily Metrics.csv
│   └── Funnel.csv
│   └── Segment Performance.csv
│   └── Test Summary.csv
├── Marketing/
│   ├── Core_KPIs.csv
│   ├── Core_KPIs_by_Vendor.csv
│   └── Sales_by_Channel.csv
├── Supply Chain/
│   ├── Raw.csv
│   └── KPI_Summary.csv
└── README.md
```

## Datasets

### `AB Test/`

Simulates a 14-day A/B test on a homepage hero redesign. Contains daily metrics, funnel performance, and segment breakdowns for two variants - control A and treatment B.

|File|Description
-|-
`Daily Metrics.csv`|One row per day - visitors, conversions, CVR, revenue
`Funnel.csv`|User counts and drop-off rates at each funnel step
`Segment Performance.csv`|CVR and lift by device, user type, region, and channel
`Test Summary.csv`|Flat reference table of all KPIs, statistical results, and recommendation

### `Marketing/`

Simulates digital marketing performance across paid vendors and owned/earned channels. Includes top-level KPI summaries with week-over-week and year-over-year comparisons, vendor-level metrics, and sales and traffic breakdowns by channel.

| File | Description |
|---|---|
| `Core_KPIs.csv` | Top-level marketing KPIs — current week, prior week, and prior year with WoW and YoY change rates |
| `Core_KPIs_by_Vendor.csv` | KPI performance broken down by paid media vendor — current year vs prior year |
| `Sales_by_Channel.csv` | Digital sales, web traffic, demand conversions, and clicks by marketing channel — current year vs prior year with YoY % change |

### `Supply chain/`

Simulates purchase order fulfilment, inventory, freight, and supplier performance across four warehouses, four suppliers, and five product categories. Contains 5,000 order-level records alongside a pre-aggregated KPI summary for dashboard card visuals.

| File | Description |
|---|---|
| `Raw.csv` | Order-level data — 5,000 rows, one row per purchase order |
| `KPI_Summary.csv` | Pre-aggregated top-level KPIs for use in summary cards |