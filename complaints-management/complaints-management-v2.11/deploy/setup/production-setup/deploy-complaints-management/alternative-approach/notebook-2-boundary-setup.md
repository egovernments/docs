---
metaLinks:
  alternates:
    - >-
      https://app.gitbook.com/s/szvWp0bRxYU0P0l6DKOo/deploy/setup/production-setup/deploy-complaints-management/alternative-approach/notebook-2-boundary-setup
---

# Notebook 2: Boundary Setup

## Overview

Create the boundary hierarchy and upload boundary masters for a city tenant.

File: `2_BoundarySetup.ipynb`

Creates:

* Boundary hierarchy definition (example: City → Zone → Ward → Block → Locality)
* Boundary values for all levels

{% hint style="warning" %}
Boundary setup runs at the **city/ULB level**. Re-authenticate using **city tenant** credentials (example tenant: `pg.citya`).
{% endhint %}

![](<../../../../../.gitbook/assets/unknown (82).png>)

## Steps

### Step 1: Open the notebook

* Open Jupyter and go to the `Notebooks` folder.
* Open `2_BoundarySetup.ipynb`.

![](<../../../../../.gitbook/assets/unknown (83).png>)

### Step 2: Authenticate (city-level)

Authenticate the same way as Notebook 1, but use the **city tenant** credentials.

Use these typical values:

* **User Type**: `EMPLOYEE`
* **Tenant ID**: `pg.citya` (your city tenant)

### Step 3: Select tenant

Enter your tenant code (example: `pg.citya`).

### Step 4: Create or select the boundary hierarchy

#### Option A: Create a new hierarchy (first-time setup)

1. Select **Create New Hierarchy**.

![](<../../../../../.gitbook/assets/unknown (84).png>)

2. Enter **Hierarchy type**: `ADMIN`.
3. Define the levels.

<table><thead><tr><th width="316.37890625">Level</th><th>Boundary Type</th></tr></thead><tbody><tr><td>Level 1</td><td>City</td></tr><tr><td>Level 2</td><td>Zone</td></tr><tr><td>Level 3</td><td>Ward</td></tr><tr><td>Level 4</td><td>Block</td></tr><tr><td>Level 5</td><td>Locality</td></tr></tbody></table>

4. Click **Create Hierarchy**.

#### Option B: Use an existing hierarchy

If a hierarchy already exists, select it from the dropdown.

![](<../../../../../.gitbook/assets/unknown (85).png>)

### Step 5: Generate and download the template

1. Click **Generate Boundary Template**.
2. Wait for generation (typically 30–60 seconds).
3. Click **Download Template**.

![](<../../../../../.gitbook/assets/unknown (86).png>)

### Step 6: Fill the boundary template

Open the downloaded Excel file and fill in the boundary rows.

Example:

| Code              | Name   | Parent Code   |
| ----------------- | ------ | ------------- |
| PG\_CITYA         | City A | (empty)       |
| PG\_CITYA\_Z1     | Zone 1 | PG\_CITYA     |
| PG\_CITYA\_Z1\_W1 | Ward 1 | PG\_CITYA\_Z1 |

**Rules:**

* Level 1 has **no** parent (leave Parent Code empty).
* All other levels must have a valid Parent Code.
* Codes must be unique.

### Step 7: Upload and process boundaries

1. Upload the filled template.

![](<../../../../../.gitbook/assets/unknown (87).png>)

2. Click **📤 Upload File**.

![](<../../../../../.gitbook/assets/unknown (88).png>)

3. Click **⚙️ Process Boundaries**.

![](<../../../../../.gitbook/assets/unknown (89).png>)

4. Wait for processing (typically 1–5 minutes).
5. Click **Check processing status**.

![](<../../../../../.gitbook/assets/unknown (90).png>)

6. Download the processed template and review the results.

![](<../../../../../.gitbook/assets/unknown (91).png>)

### Step 8: Handle errors (if any)

If any rows fail in the processed file:

* Filter to rows with `FAILED`.
* Read the error message column.
* Fix the source data in those rows.
* Delete the status columns (example: `_STATUS`, `_STATUS_CODE`, `_ERROR_MESSAGE`).
* Re-upload the corrected file.

The system skips rows that were already successful.
