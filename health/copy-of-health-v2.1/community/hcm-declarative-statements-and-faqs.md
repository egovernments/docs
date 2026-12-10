---
icon: burst-new
---

# HCM Declarative Statements & FAQs

## Declarative Statements

### Campaign setup (Console)

* HCM supports polio campaigns that vaccinate children at home (House-to-House), outside households (Outside Household), or both in the same campaign.
* Outside Household vaccination covers two location types: transit posts (such as bus stations, border crossings and checkpoints) and outside household places (such as schools, markets, health posts and community centres).
* Delivery conditions, such as age in months and the resource delivered (for example, nOPV2), are set separately for each delivery strategy in the Console. No technical resource is needed.
* Configure the Outside Household module in the Console. Transit Post and Outside Household Place can each be switched on or off, and page headings, descriptions and screen elements can be edited as per each campaign requirement with no code changes.

### Campaign templates

HCM v2.2 includes 17 campaign templates across 6 campaign types: SMC (2), ITN (3), NTD (4), Immunisation (3), Co-delivery (4) and Spray (1).

Each template is a ready-made campaign setup based on a campaign that has run in the field.

Campaign Managers choose a template in the Console under Create Campaign, and can search by name or filter by campaign type and disease. No technical resource is needed.

Co-delivery templates deliver more than one intervention in one visit, such as SMC + Vitamin A or Polio + Measles + River Blindness.

Settings from a template can be changed for each campaign.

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
9.  **Which campaign templates are available?**

    17 templates across 6 campaign types: SMC (DOT 1, DOT N), ITN (door to door, fixed post, combined), NTD (azithromycin, schistosomiasis, lymphatic filariasis, zero dose), Immunisation (polio, measles-rubella, measles-rubella + vitamin A), Co-delivery (4) and Spray (IRS).
10. **Can I change a template after I select it?**

    Yes. A template is a starting point. You can change settings such as delivery conditions, resources and dates before you create the campaign.
11. **What if no template matches my campaign?**

    Choose the closest template and change it, clone an earlier campaign, or create a new campaign from scratch.
