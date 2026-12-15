# Demand Planner X Inventory Sandbox (DPX MCP)

A hosted MCP server with inventory planning tools for e-commerce brands. This sandbox runs on demo store data, so you can try every tool with no login and no store connection.

Built by [SupliiChain](https://www.supliichain.io).

## Server URL

```
https://dpx-mcp.vercel.app/api/sandbox/mcp
```

Transport: Streamable HTTP. Auth: none. All tools are read-only.

## Connect

**Claude (web or desktop):** Settings > Connectors > Add custom connector, then paste the server URL.

**Claude Code:**

```
claude mcp add --transport http dpx-sandbox https://dpx-mcp.vercel.app/api/sandbox/mcp
```

**Other MCP clients:** add a remote server with the URL above and Streamable HTTP transport.

## Tools (11)

| Tool | What it does |
|---|---|
| get_started | Explains the sandbox and the demo store data |
| get_stock_levels | Current on-hand stock by SKU and location |
| get_velocity_metrics | Sales velocity per SKU |
| predict_stockout_horizons | Days until each SKU runs out |
| identify_dead_stock | SKUs with little or no movement and the cash tied up in them |
| run_abc_xyz_classification | Ranks SKUs by value and demand variability |
| run_time_series_forecast | Demand forecast per SKU |
| calculate_safety_stock_drift | Where safety stock no longer matches demand |
| get_purchase_orders | Open purchase orders and expected arrivals |
| get_supplier_performance_scorecard | Supplier lead time and on-time performance |
| get_exception_digest | One summary of the issues that need attention |

## Demo data

Every result comes from a sample store, never from your own data. To run the same analysis on your store, start with the free inventory audit: https://www.supliichain.io/audit

## Registry

Listed in the Official MCP Registry as `io.github.AMinerSolution/dpx-sandbox`.

## Support

ryanw@supliichain.io
