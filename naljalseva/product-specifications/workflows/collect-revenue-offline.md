# Collect Revenue Offline

## Overview

Once the demand is generated for metered and non-metered connections, revenue collectors come to this screen to collect payments.

## Desgin & Workflow

Users can see the consumer billing information on the screen.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXfW22mM0JzOA859O9ybzMizNHzCaWuTd4kFNoJRMLqafbgGD9qCGg5LEgoZoGwWizO4rVmp2v7ilORMVwoCyx0iRQHXILXABhYa9P524onUhF27fIvj1DXn9uGyVqLDuyKmdSrOtw?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

1. Clicking on View Details expands the card and shows more details. Clicking on the Hide Details collapses the card to show only the Connection ID, Consumer Name & Total Due Amount.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXffcaxk6MOXfcdWgsMtjnvFiCYeoUV4mlyLcoUFuu_kzn7a8ZBG8vK0QlFjM61uKBfoKu9s6iyxLhl3gUs3hYYtV9nYZxEwpVXY-1Y3UlRg9en5YX9_BaW1go2GqaEQbRYfGgWvjw?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

2. Payment amount - can either pay

* The full amount, or
* Custom amount - Users can enter the custom amount in the input field - this cannot be zero or greater than the total due amount.

3. Payment methods

* Cash - select cash and proceed to payment takes the user to the successful collection screen
* Online - The online payment option displays a Q/R code on the user screen that can be scanned by another phone to pay the due.
* Post payment via any mode - payment success screen is shown
* Receipt ID format - RB-dd/mm/yyyy-yy/running\_sequence\_number

4. User Actions

* Download receipt - download the PDF version of the receipt with the receipt ID as the name of the PDF while downloading.
* Share receipt via WhatsApp - opens the Phone OS sharing options.
* back to home - takes the user back to the home screen.

5. SMS to Household

* As soon as the amount is paid and the Revenue collector reaches the Payment success screen SMS is sent to Household.
  * SMS 1 - Dear ‘Username’, Paid Rs. X for water charges for bill period \<Cycle>. Download receipt \<link>
  * SMS 2 - Dear ‘Username’, Please leave a review on water supply at \<GP> at \<Link>
  * HH can leave a review for water charges. Refer [Feedback - Post Payments](https://ifix.digit.org/exemplar/mgramseva/features/feedback-post-payment)

**Details on the card**

<table><thead><tr><th width="181">Detail</th><th>Comments</th><th></th></tr></thead><tbody><tr><td>Connection ID</td><td>New Connection ID will be displayed here</td><td></td></tr><tr><td>Consumer Name</td><td>Consumer Name (Should take updated consumer name)</td><td></td></tr><tr><td>Bill ID number</td><td>ID of the Bill</td><td></td></tr><tr><td>Bill period</td><td><p>For non-metered connections</p><ol><li>This is the latest billing cycle for which demand is generated</li></ol><p>For metered connections</p><ol><li>This is the new bill generated from the meter reading between the 2 most recent billing dates</li></ol></td><td><p>Format</p><ol><li>Month &#x3C;space> Financial Year</li><li>Previous meter reading date - New meter reading date</li></ol></td></tr><tr><td>Water charges</td><td>Amount for the latest billing cycle</td><td>For metered, calculate charges as per rate master between the latest 2 billing dates</td></tr><tr><td>Arrears</td><td>All old arrears accumulated for HH</td><td>Expansion should breakup of arrears by individual billing cycles/bill generation dates</td></tr><tr><td>Total Due amount</td><td>Net amount consumer has to pay</td><td></td></tr></tbody></table>

* When an online payment method is selected, the “Collect Payment” option is disabled. Since the household scans the QR, the Revenue collector does not have control over the online process.
* The partial amount cannot be greater than the full amount.

