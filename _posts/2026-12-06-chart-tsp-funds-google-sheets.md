---
layout: post
title: "How to chart TSP fund performance in Google Sheets"
permalink: /tsp-google-sheets/
tags: [tsp, spreadsheets]
---

What would $100 invested in each individual Thrift Savings Plan fund on the same day be worth over time? You can answer that in a spreadsheet using daily share prices going back to June 2, 2003.

### Import the CSV

Name a blank tab **Prices**. Paste this formula in A1 and allow external data access if prompted. Leave room below and to the right for the results.

```excel
=IMPORTDATA("https://raw.githubusercontent.com/CAshad0w/tsp-share-price-history/main/data/tsp-share-price-history.csv")
```

Column A contains the price date. Columns B through F contain the G, F, C, S and I fund prices. The last populated row gives the latest date in the mirror.

### Give every fund the same starting value

Create a second tab called **Growth**. Copy the headers from Prices!A1:F1 into its first row. Enter `=Prices!A2` in A2 and format column A as a date. Enter this formula in B2:

```excel
=100*Prices!B2/Prices!B$2
```

Fill B2 across through F2, then fill A2:F2 down through the last imported price row. The dollar sign fixes the starting row while the column changes for each fund. Each series should begin at 100. A later value of 140 means the initial $100 grew to $140, assuming no further contributions or withdrawals.

### Plot the result

Select the populated range in **Growth**, choose **Insert → Chart**, and pick **Line chart**. Use column A for the horizontal axis, row 1 for headers and columns B through F as the five series. To compare a different starting date, use that date’s prices as the denominators and plot from that date forward.

The CSV is an independently maintained mirror. [Dataset and Python example](https://github.com/CAshad0w/tsp-share-price-history) · [Official TSP share price history](https://www.tsp.gov/share-price-history/)
