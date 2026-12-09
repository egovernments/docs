# Add Expense

## Overview

The Add Expense feature enables users to add expense details.

## Design & Workflows

The expense entry for the O\&M is captured on this screen.

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXeWwSH-aRdp0nLU8gIMjXEAUE86H-BXM9BO_DWEk50WEQUOjos4R_HkUQ-ijavx4ECLz3GAb59nP_hG65I_fYl6M1HHJRglAnuJBe3mA2azb4MQFgj3qnzroW7R3tKLKdjiIWPh4Q?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

### Expense Types&#x20;

<figure><img src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdjozhZEh2jkCYyG6EigQptxM0lWuFPTfbSUhE0mANLYdCFc6VOTs_R8-EmP4FVU8bnZkR6GiYd1e09UzVe8MrV4M95kBGx1s8INCAU9kCiFV84ecWY-377YfAdZ3KebSEKmVe0rg?key=UNn5j4VprJFS1DILnb4gyn2p" alt=""><figcaption></figcaption></figure>

On selecting the option “Add Expense Record” from the list of tiles/cards on the home page, the user is navigated to the expense entry screen. The screen displays the following fields.

<table><thead><tr><th width="137">Field Name</th><th width="123">Type</th><th width="146">Mandatory Y/N</th><th>Description</th></tr></thead><tbody><tr><td>Vendor Name</td><td>Text (With Suggestions dropdown)</td><td>Y</td><td>Name of the Vendor. The suggestion list is shown as the user entry is done for every character. The new Name will also create a Vendor Register.</td></tr><tr><td>Type of Expense</td><td>Drop Down</td><td>Y</td><td>Type of expense list From Master</td></tr><tr><td>Amount</td><td>Numeric</td><td>Y</td><td>Expense amount for the Bill</td></tr><tr><td>Bill Date</td><td>Date</td><td>Y</td><td>Date on which the bill is to be recorded in the registers. Validation - Before Current Date and after party Bill Date.</td></tr><tr><td>Party Bill Date</td><td>Date</td><td>N</td><td>Date on which the Party/vendor bill was issued. Validation - Before the Bill Date.</td></tr><tr><td>Bill Paid</td><td>Radio Buttons</td><td>N</td><td>With option Yes/No. To update status if it is paid. If yes, “Paid Date” is captured.</td></tr><tr><td>Paid Date</td><td>Date</td><td>N</td><td>Date on which the bill is paid. Displayed if the Bill paid option is selected as “Yes”. Validation - After Bill date and less than current Date.</td></tr><tr><td>Attach Documents</td><td>Doc Attachments</td><td>N</td><td>Option to upload documents (Max of 5). Supported files - PDF, JPEG, PNG. Should show required validation for other types of files.</td></tr><tr><td>Submit</td><td>Button</td><td>-</td><td>On click, the consumer master gets created with the detail entered above. The new connection id also should get generated as per the configuration.</td></tr></tbody></table>

On Submitting, the Expense entry gets created with a Bill number assigned. The Bill number generated would be based on logic defined as - “EB-\<FY>-<4 digits running seq No>”

On Successful creation of expense entry, an acknowledgement screen is shown “Expense Entry successful” along with the Bill Number.
