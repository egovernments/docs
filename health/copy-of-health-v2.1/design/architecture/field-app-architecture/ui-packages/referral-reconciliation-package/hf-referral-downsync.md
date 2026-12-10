# HF Referral Downsync

#### HF Referral — what's new

HF Referral downsync is now reliable — the single biggest improvement in the registration\_delivery area for HCM v2.1.

* **Beneficiary referral downsync** correctly pulls referrals raised at the facility back into the field-worker device, so a returning beneficiary's referral history is visible at the doorstep.
* **Multi-cycle HF Referral support** — re-entering a beneficiary into a new cycle now resolves the correct referral state instead of carrying forward stale data.
* **Notifications unified** — stock and referral notifications share a single notification handler; new referrals are surfaced to the relevant worker.
* **Referral reason logic** — referral reasons are read from navigation context and threaded into the symptoms field consistently. A default reason (`DRUG_SE_CC`) is applied when no symptom-derived reason is found, so a partially-completed referral is never blocked.
* **Multiple-reason cases** are handled correctly — a single referral can carry more than one reason without losing data.
* **Age handling** — HF referral age model corrected to use months (max 59) with a custom age function, fixing the prior age-mismatch behavior that caused referrals to be rejected.
* **Boundary module wired** for HF referral and complaint flows, enabling boundary-scoped referral searches and pickups.
* **Pagination** on HF referral lists now works correctly for high-volume facilities.
* **Referral metrics** updated to reflect the new model.

### **HF Referral (bidirectional, multi-cycle, boundary-scoped) Sequence Diagram**

<figure><img src="../../../../../.gitbook/assets/image (517).png" alt=""><figcaption></figcaption></figure>
