# Bulk Shipment Template

## Overview

Use the bulk shipment template to create several stock shipments in one upload.

Each row defines a shipment to a receiving facility. Add valid facility and commodity codes, then specify the quantity to dispatch. You can optionally associate a shipment with an existing campaign.

Ensure the issuing facility has enough available stock before submitting the template.

## Details

<table><thead><tr><th width="178.12109375">Field</th><th>Description</th></tr></thead><tbody><tr><td>Facility code</td><td>The receiving facility's code. Must already exist in master data.</td></tr><tr><td>Commodity code</td><td>The commodity being dispatched. Must already exist in master data.</td></tr><tr><td>Quantity</td><td>Must be numeric and greater than zero. Cannot exceed the issuing facility's available stock at time of submission.</td></tr><tr><td>Campaign identifier</td><td>Optional, but if provided, must be a valid, existing campaign.</td></tr></tbody></table>
