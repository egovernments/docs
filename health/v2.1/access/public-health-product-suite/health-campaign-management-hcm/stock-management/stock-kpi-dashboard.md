# Stock KPI Dashboard

## Overview

Use this to get a real-time, hierarchy-wide view of stock position without waiting for manual reports.

{% hint style="info" %}
#### What is on the dashboard

**Summary indicators:** Total Stock Received, Issued, Returned, Available Balance, Facilities with Low Stock, Facilities with No Stock.

**Stock Position Table:** one row per facility or distribution point, with columns for State, LGA, Ward, Health Facility, DP, Qty Received, Qty Issued, Qty Returned, Available Balance.

**Risk and exception flags:** facilities are automatically highlighted where balance is below the configured minimum threshold, issued quantity is far higher than received (an anomaly), no transactions have been recorded for a configurable period, or returns exceed a configurable percentage of issued stock.
{% endhint %}

## Steps

{% stepper %}
{% step %}
### Apply filters

Filter by Campaign, Commodity, State, LGA, Ward, Health Facility, or Date Range. Filters recalculate the KPIs and persist for your session.

<div align="left"><img src="../../../../.gitbook/assets/unknown (135).png" alt="" height="298" width="623"></div>
{% endstep %}

{% step %}
### Drill down

Click through State, LGA, Ward, Facility, Transaction List. Clicking any row opens that facility's stock details and transaction history.
{% endstep %}
{% endstepper %}

The dashboard requires an internet connection. If you go offline, it displays the last refresh timestamp and disables filters and refresh until you reconnect.

<div align="left"><img src="../../../../.gitbook/assets/unknown (136).png" alt="" height="297" width="617"></div>



<br>
