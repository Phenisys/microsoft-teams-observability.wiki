# License Estimation Guide

This page describes how to estimate the appropriate license size for the **MS Teams Observability Agent**.  
The licensing model is based on the **maximum number of distinct users observed over the last 30 days**, with a **10% tolerance** applied to absorb natural usage fluctuations.

## How to Estimate Your Volume of Teams Users

Microsoft Graph provides an endpoint that allows you to retrieve the number of active Teams users over a selected time range.  
This report can be used to determine the maximum number of distinct users within the past **7, 30, 90, or 180 days**.

Refer to the [official documentation](https://learn.microsoft.com/en-us/graph/api/reportroot-getteamsuseractivityusercounts?view=graph-rest-1.0&tabs=http#http-request) for full details.

### Step 1 — Request the Pre-Authenticated Report URL

Send a request to the reporting endpoint using Microsoft Graph:

```bash
curl "https://graph.microsoft.com/v1.0/reports/getTeamsUserActivityUserCounts(period='D180')" \
  -H "Authorization: Bearer ${access_token}"
```

Example Response : 
```bash
HTTP/1.1 302 Found
Content-Type: text/plain
Location: https://reports.office.com/data/download/abcdef123
```

### Step 2 — Download the Report File
```bash
curl "https://reports.office.com/data/download/abcdef123"
```