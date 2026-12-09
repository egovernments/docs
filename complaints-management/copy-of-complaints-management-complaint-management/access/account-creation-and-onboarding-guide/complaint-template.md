# Complaint Template

## Overview

This step determines what citizens can report, which department handles each problem, and how quickly it should be fixed (Service-Level Agreement).

#### How complaints are organised

* A complaint category is the broad problem a citizen picks. Example: Street lighting.
* A subcategory is a more specific problem inside it. Example: Broken lamp or Lamp on during the day.
* Each category is handled by one department.
* Each category has a resolution time assigned to it. After this time, the complaint shows as overdue.

{% hint style="info" %}
**Note:** This resolution time added here factors into auto-escalation at various intervals before and after an SLA (resolution time) is breached, as well as notifications triggered.
{% endhint %}

<div align="left"><img src="../../.gitbook/assets/unknown (196).png" alt="" height="391" width="624"></div>

## Steps

### Step 1. Add a complaint category

1. Select Start from scratch (or Add category).
2. Type the Name. Example: Street lighting.
3. Under Handled by, choose the department. All subcategories go to the same department.
4. Under Subcategories, type one per line. This is optional; you can add more later.
5. Choose a Resolution time: 1 day, 3 days (the default), 1 week, 2 weeks, or a number of hours.
6. Select Add category to add the next complaint category.&#x20;

{% hint style="info" %}
**Note:** If a category has no subcategories, citizens report the category itself.

The level of hierarchy of complaint types is also configurable by the admin.
{% endhint %}

### Step 2. Save your onboarding progress

{% hint style="info" %}
**Important:** Your categories are kept as a draft, marked Unsaved, until you select Finish setup. Nothing is saved before then.

Finish in one sitting where you can. If someone else changes the categories in the meantime, your unsaved changes are dropped.
{% endhint %}

#### Before you finish

Finish setup stays greyed out until:

* You have added at least one complaint category with a department and a resolution time.
* Every department that receives complaints has at least one employee with the Complaint Assessor (GRO) role, and that department is their main department.

If a GRO is missing, you will see "No one can assign complaints for…" and the department names. Select Add a GRO in Employees, give someone in that department the Complaint Assessor role, then come back.

### Step 3. Add many categories at once (bulk upload)

1. Select Bulk upload.
2. Under Levels, the levels are set to two by default: a category level and a subcategory level. You can add more levels to this.&#x20;
3. Download the template, and fill in one row per subcategory. Repeat the category name on each of its rows.
4. Fill in Department Name with the department code, Resolution Time (Hours), and Search Words that citizens might type to find these categories.
5. Upload, check the results, and select Create.

<div align="left"><img src="../../.gitbook/assets/unknown (197).png" alt="" height="391" width="624"></div>

{% hint style="info" %}
**Important:** The upload suggests four levels by default. If you keep four levels, you cannot edit the categories in this step afterwards; you will have to do it in the management area.&#x20;
{% endhint %}

### Step 4. Finish setup

1. Review your categories, departments and resolution times.
2. Select Finish setup. You will see a confirmation such as "6 complaint categories are ready".
3. You are taken to the management area. Your account is now ready for citizens to report complaints.

{% hint style="info" %}
**Remember:** You can still change your branding, add departments, employees and complaint categories later in the management area.
{% endhint %}
