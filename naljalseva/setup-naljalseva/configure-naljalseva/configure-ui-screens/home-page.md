# Home Page

Users are redirected to the home page screen after successful login. ​ This screen consists of multiple sections and user interactions. If the user is mapped to multiple tenants then a dropdown appears. The user can select the desired tenant to proceed further. Once the user selects the tenant, the feature cards are displayed on the screen based on the roles mapped for the selected tenant.

### **First Time Login** <a href="#first-time-login" id="first-time-login"></a>

YES → WalkThrough/User Guidance Enabled

NO → Home Screen

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FCIt83kwj51s69Q9vpX85%252Fimage.png%3Falt%3Dmedia%26token%3Dc2248405-f500-4183-a4f7-43361c0b1b48\&width=300\&dpr=4\&quality=100\&sign=59d5b95b\&sv=1)

If the user logs in for the first time a system walkthrough begins automatically.

Otherwise, users can view walkthroughs at any time by clicking on the help icon.

#### **Logic Implemented For Walkthrough** <a href="#logic-implemented-for-walkthrough" id="logic-implemented-for-walkthrough"></a>

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252F16qSfs4lr5CKd2gwsKpy%252Fimage.png%3Falt%3Dmedia%26token%3D35e2f275-21c5-4c01-afd3-fd3cd3b96fd1\&width=300\&dpr=4\&quality=100\&sign=8e277dc\&sv=1)

Create a global key for each card.

Create placeholder cards, pointers and description widgets.

On click, the position of the card is determined and the placeholder card appears on the overlay exactly.

#### **Files Path** <a href="#files-path" id="files-path"></a>

Primary Files:

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/HomeWalkThroughContainer.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Home/HomeWalkThrough/HomeWalkThroughContainer.dart),

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Home/HomeWalkThrough/HomeWalkThroughList.dart)[punjab-mgramseva/HomeWalkThroughList.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Home/HomeWalkThrough/HomeWalkThroughList.dart)

Next → Changes the active index of the global key and repeat the same process outlined in the implementation logic skip,&#x20;

End → closes the overlay

Home Screen - consists of multiple feature cards

Cards are displayed based on Role Access.

### Notifications <a href="#notifications" id="notifications"></a>

The home screen also consists of notifications. The notifications are customized for each user ID and user role.

#### **Logic Implemented For Notifications** <a href="#logic-implemented-for-notifications" id="logic-implemented-for-notifications"></a>

Individual API calls are made with the user ID and with the user role that merges both and notifications are displayed accordingly.

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FHH19pKizTD8Lxns8Y98Q%252Fimage.png%3Falt%3Dmedia%26token%3D55beee66-6e0c-4c3c-8ef1-9ccc63a87c01\&width=300\&dpr=4\&quality=100\&sign=19fbfe34\&sv=1)

#### **Files Path** <a href="#files-path-1" id="files-path-1"></a>

Primary Files:

[ <img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/Home.dart at develop · egovernments/punjab-mgramseva](https://github.com/egovernments/punjab-mgramseva/blob/develop/frontend/mgramseva/lib/screeens/Home/Home.dart)
