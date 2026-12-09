# Load Consumers For NalJalSeva

## Overview <a href="#overview" id="overview"></a>

This page provides step-by-step instructions for using a Python script to create consumers for NalJalSeva. Follow these guidelines to load consumer data into the system using the Python script provided.

## Steps <a href="#steps" id="steps"></a>

### **Step 1: Prepare Excel Sheet**

Before running the script, ensure you have a properly formatted Excel sheet. The sheet should include the following columns:

* Consumer Name (Mandatory, use "NA" if not available)
* Gender (Male/Female)
* Father Name (Mandatory, use "NA" if not available)
* Mobile Number (Mandatory)
* Old Connection Number
* Property Type
* Service Type (till now we have Non-metered only for data loading)
* Ward (Always set to "Ward 1")
* Meter Reading (If available, use the provided date; otherwise, default to "12/01/2022")
* GPWSC Name
* Arrears
* Previous Reading ((if arrears and previous reading are not given, write '0')

Ensure the format of the meter reading matches the provided sample format given in the Excel file below, as incorrect formatting may lead to loading failures.

### Step 2: Python Script Configuration <a href="#id-2.-python-script-configuration" id="id-2.-python-script-configuration"></a>

Edit the Python script with the following details:

* Set the host URL based on whether it's for production, QA, or UAT.
* Provide the username and password corresponding to your host URL.
* Specify the path where your Excel file is stored. It is recommended to store the Excel file in the same location as your Python script.

### Step 3: Running the Script <a href="#id-3.-running-the-script" id="id-3.-running-the-script"></a>

Execute the Python script after configuring the host URL, username, password, and file path. The script will load data into mGramSeva based on the information provided in the Excel sheet.

### Step 4: Post-Execution Steps <a href="#id-4.-post-execution-steps" id="id-4.-post-execution-steps"></a>

Do not open the Excel file until the script completes its task. After completion, open the Excel file to check the status. The status will indicate whether the operation was successful or if there was a failure. If there's a failure, refer to the reason for further investigation and resolution.

[6KBConsumers.xlsx](https://3004460086-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQx3WcyfCEvIVnLyuvkbo%2Fuploads%2F7zsWaTPkBSB4e9shFDF5%2FConsumers.xlsx?alt=media\&token=3f459ed3-aff6-4e42-bc7d-b79430de892f)

[13KBloadConsumer-uat.py](https://3004460086-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQx3WcyfCEvIVnLyuvkbo%2Fuploads%2FnKsK9GZcOPosdPC3qG4b%2FloadConsumer-uat.py?alt=media\&token=3b6852e6-35ca-43a9-82be-341840ca0c2d)<br>
