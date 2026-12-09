# View Tabular Dashboard For Expense

## Overview

The View Tabular Dashboard for expenses provides a view of all expenses incurred during the month.

## Design & Workflows

Clicking on the Dashboard on the home screen navigates the user directly to the revenue dashboard of the current month. From here, the user can switch to the expenditure tab to get a view of expenses. This provides a tabular view of all expenses incurred in that month.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdffbMi9GTE6pzQTx5GC6clfaHQEXxI9iXK5FFp_RJR6BPYihq3RAQ6UK3pwwCYpEdL59VHzVYrIgjCsBAY-pp6ypr7CSgHOBnXrtnTPJejf2-xalnsNSmhMJa94J576L_YmAUD7g?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

### Data Points <a href="#data-points" id="data-points"></a>

Following are the data points/actions needed on the screen:

<table><thead><tr><th width="155">Item</th><th>Description</th></tr></thead><tbody><tr><td>Search Expense Bills</td><td><ul><li>Search by Bill ID or Vendor</li><li>The Vendor Name should be a partial match. As the user starts typing a consumer name, respective vendors get filtered in the table displayed below</li><li>Bill ID should be a partial match. As the user starts typing a New Bill ID, respective Bills should get filtered in the table displayed below</li></ul></td></tr><tr><td>Filters</td><td><ul><li>Default is “All” View. Switching to Paid or Pending filters the table accordingly. Alongside the filter, how many Bills fall into that filter is shown in numbers</li><li>The table also has sort options for each column (ascending, descending)</li></ul></td></tr><tr><td>Columns</td><td><ul><li><p>Bill ID - Vendor Name</p><ul><li>Bill ID is assigned to each bill while creating an expense entry record</li><li>Sort happens on the Bill ID</li></ul></li><li><p>Expense Type</p><ul><li>Under which expense head the bill is tagged to</li></ul></li><li>Amount</li><li>Bill Date</li><li><p>Paid Date</p><ul><li>If Bill is not paid, this should show pending in RED</li></ul></li></ul></td></tr></tbody></table>

The table on the screen is a horizontal scrollable one with the leftmost column fixed.
