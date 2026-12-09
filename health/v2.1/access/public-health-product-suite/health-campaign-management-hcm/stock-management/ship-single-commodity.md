---
description: Shipping a single commodity via the Commodity Management web module
---

# Ship Single Commodity

## Overview

Use this when you want to ship stock to one destination, such as a store, warehouse, or staff member, without a spreadsheet.

## Steps

{% stepper %}
{% step %}
### Open the Stock Overview page

In the Commodity Management module, go to the Warehouse Stock Overview tab (Tab 2).
{% endstep %}

{% step %}
### Click Action

Click on Ship Commodity. This opens the Commodity Shipment modal.

<div align="left"><img src="../../../../.gitbook/assets/unknown (103).png" alt="" height="246" width="535"></div>
{% endstep %}

{% step %}
### Check the From field

This is auto-filled with your current store or warehouse and is read-only.

<div align="left"><img src="../../../../.gitbook/assets/unknown (104).png" alt="" height="289" width="549"></div>
{% endstep %}

{% step %}
### Select the To field

Search and select the destination staff member, warehouse, or distribution point.
{% endstep %}

{% step %}
### Choose the shipment completion option

Check Complete Shipment Immediately if the stock should be marked Completed right away, or leave it unchecked to mark it In Transit until the destination confirms receipt.
{% endstep %}

{% step %}
### Add commodities

Select a commodity, enter the quantity, and click Add. Repeat for each commodity in the shipment. Quantity cannot exceed the available stock in the source store.
{% endstep %}

{% step %}
### Enter a Waybill Number

This is mandatory and must be unique. Add an optional short code and comment.
{% endstep %}

{% step %}
### Click Ship

This creates the shipment record, deducts stock from the source store, and, if marked Complete Immediately, credits the destination store right away.
{% endstep %}
{% endstepper %}
