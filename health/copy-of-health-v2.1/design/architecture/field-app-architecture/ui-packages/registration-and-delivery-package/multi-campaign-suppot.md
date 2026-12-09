# Multi Campaign Suppot

#### What's new for users

**New campaign types supported out of the box:**

* **SMC (Seasonal Malaria Chemoprevention)** — full MR-DN flow including cycle tracking, target/delivered counts, redose handling, and "unable to deliver" guards. Householders, members, and delivery actions are config-driven, so campaign teams can tune target ages, dose counts, and cycle length from the console.
* **Polio** — including inside-household monitoring, LQA (Lot Quality Assurance) data collection, and a configurable daily return cap for vials. Polio-specific stock details and unable-to-deliver behavior are included.
* **Bednet** — including child-count validation on the Add Member action so a bednet allocation can't be created against a household with no eligible recipients.

The default registration\_delivery package now ships with these flows alongside the standard HCM flow, and a project is bound to its campaign type at runtime via per-project config.

**Registration / Delivery UX improvements:**

* **Smarter member display in householdOverview** — after adding a new member during SMC/Polio flows, the member appears immediately without requiring a re-entry.
* **Accurate computed values** — currentRunningCycle, deliveryLength, targetCycle, and currentDelivery are now resolved correctly across cycles.
* **Cleaner button & icon set** — Edit Household, Edit Individual, and Add Member icons unified across Polio and SMC; redose / unable-to-deliver guards added on ADMINISTERED\_SUCCESS, NOT\_VISITED tags and the Delivery button so users can't act on a state that has already been resolved.
* **Hidden-condition support in forms** — fields and groups can be hidden purely by config, simplifying campaign-specific tailoring.
* **Improved beneficiary search** — a new "no result" card guides the field worker when a search returns nothing, and search performance is materially better (see platform notes).
* **Localizations loaded on startup for every supported locale** — no more missing-key blanks when switching languages mid-flow.

&#x20;**Registration & Delivery (multi-campaign, config-driven)**

<figure><img src="../../../../../.gitbook/assets/image (516).png" alt=""><figcaption></figcaption></figure>
