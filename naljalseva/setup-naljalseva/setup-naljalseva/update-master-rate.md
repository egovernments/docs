# Update Master Rate

This page outlines the step-by-step process for using a Python script to change master rates for NalJalSeva in bulk. The script reads data from an Excel file, updates the master rates, and generates a new CSV file containing the modified information. Once the script is successfully executed, changes can be pushed to the local MDMS repository on GitHub.

## **Pre-requisites** <a href="#pre-requisites" id="pre-requisites"></a>

* Python script
* MDMS repository cloned on the local system
* Excel file with tenant names, old master rates, and new master rates

## **Steps** <a href="#steps" id="steps"></a>

**1. Prepare Excel File:**

* Ensure the Excel file contains three columns: Tenant Name (in lowercase), Old Master Rate, and New Master Rate.
* If the columns are not present, add them to the Excel file.

**2. Clone and Create Branch:**

* Clone the MDMS repository to your local system.
* Create a new branch from the branch where you intend to make changes.

**3. Update Python Script:**

* Open the Python script and locate the variables:
  * `updatedfile`: Provide the path to your Excel sheet.
  * `localFilePath`: Specify the path where your MDMS repository is cloned.
  * Identify the columns in the Excel file where the Tenant Name, Old Master Rate, and New Master Rate are stored. Update the script accordingly:

```
uniqueVillageName = row[2].value
oldMasterRate = row[7].value
newMasterRate = row[8].value
```

* Run the script.

**4. Script Execution:**

* Do not open the Excel file during script execution.
* The script will generate a new file named `new_updated_file4.csv` containing information about whether rates were updated or not.

**5. Verification:**

* Check `new_updated_file4.csv` to verify if all rates were updated successfully.

**6. Push Changes to Git:**

* If all rates are updated, the local changes will affect the MDMS repository.
* Raise a pull request and merge changes from the Git repository.

{% hint style="info" %}
**Note:**

* It is crucial not to open the Excel file while the script is running to avoid data inconsistencies.
* Ensure that the Python environment and dependencies are properly set up.
{% endhint %}

Follow the above steps to update NalJalSeva master rates in bulk, and ensure precise and streamlined changes to the MDMS repository.

[9KBMaster Rate Tracking.xlsx](https://3004460086-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQx3WcyfCEvIVnLyuvkbo%2Fuploads%2FvPDSW9eBQSL2yHuTi3go%2FMaster%20Rate%20Tracking.xlsx?alt=media\&token=72905756-322b-4771-ab60-2dc6eceb2ec3)

[3KBChangeTariffOfVillage.py](https://3004460086-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FQx3WcyfCEvIVnLyuvkbo%2Fuploads%2FIBijR9EjLL27MdBjrTcm%2FChangeTariffOfVillage.py?alt=media\&token=b4c2cf4c-6e92-4a82-b9ce-ab1fb77aee42)
