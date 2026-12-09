---
icon: burst-new
---

# HCM Declarative Statements & FAQs

## Declarative Statements

### Campaign setup (Console)

* HCM supports polio campaigns that vaccinate children at home (House-to-House), outside households (Outside Household), or both in the same campaign.
* Outside Household vaccination covers two location types: transit posts (such as bus stations, border crossings and checkpoints) and outside household places (such as schools, markets, health posts and community centres).
* Delivery conditions, such as age in months and the resource delivered (for example, nOPV2), are set separately for each delivery strategy in the Console. No technical resource is needed.
* The Outside Household module is configured in the Console. Transit Post and Outside Household Place can each be switched on or off, and page headings, descriptions and screen elements can be edited as per each campaign requirement with no code changes.

### Microplanning

* Transit posts and outside household places are loaded through the Outside Household sheet of the microplan template, mapped to boundaries down to village level.
* Each site has a Site Type, Category, Site Name and Site Status.
* Sites marked Permanent carry over to the next campaign’s microplan. Sites marked Temporary apply only to the current campaign.

### Users and roles

* Outside Household vaccination uses one role for each location type, assigned in the User List sheet of the microplan template:
* Transit Post Vaccinator vaccinates children at transit posts such as bus stations, border crossings and checkpoints.
* Community Creator vaccinates children at outside household places such as schools, markets and health posts.

### Field app

* Field workers can search sites in the selected village and filter by proximity, type and area.
* Field workers can create a transit post or an outside household place in the field when it is missing from the list.
* GPS location is captured for every new site and every added village.&#x20;
* Each vaccination is recorded against the site where it happened. The site overview shows today’s vaccinated children, split by female and male.
* Child details captured at a site are name, date of birth or age, and gender.
* Site search, site creation, vaccination and adding a missed village all work offline. Records are stored on the device and sync automatically when it reconnects.&#x20;

### Add Missed Village

* Field workers can add a village that is missing from the boundary list. It is linked to the locality selected above it.
* The form captures village name, village type (Urban, Rural or Slum), how safe it is to visit, how to reach it (such as by road or by water), and GPS location.
* Once added, the new village (the lowest level of the boundary hierarchy) can be selected straight away, and vaccinations can be recorded there.&#x20;

### Current limits

* In v2.2, Outside Household vaccination is available for the polio campaign type only. &#x20;

## Frequently Asked Questions

1.  **Can one campaign run both house-to-house and outside household vaccination?**

    Yes. Select both delivery strategies in the Console and set delivery conditions for each.
2.  **Do I need a technical resource to set up outside household vaccination?**

    No. Delivery strategy, the Outside Household module and the microplan are all set up through the Console.
3.  **What if a vaccination site is not in the microplan?**

    Field workers can create it in the app with Create Transit Post or Create Outside HH Place. Its GPS location is captured automatically.
4.  **What if a village is not in the boundary list?**

    Field workers can add it from Choose your boundaries, under Didn’t find your Village?, by selecting Add Missed Village.
5.  **Do I have to re-enter sites for every campaign?**

    No. Sites marked Permanent carry over to the next campaign’s microplan. Only Temporary sites need to be added again.
6.  **How accurate is the GPS location?**

    The app waits until accuracy is 5 m or less, or until the timer ends. If the signal is weak, it suggests moving to an open area away from buildings and trees.
7.  **Can field workers see how many children they vaccinated at a site?**

    Yes. Each site’s overview shows today’s vaccinated children, split by female and male.
8.  **Does this work without the internet?**

    Yes. The HCM app is offline-first. Once a field worker has logged in and downloaded data, they can search and create sites, add missed villages and record vaccinations offline. Data syncs when the device reconnects.&#x20;
