---
description: Update the app in case of new release/enhancements
---

# Update App

Show Update App popup to end users in case there is a new release in the Google Play Store or IOS App Store.

### MDMS Configuration <a href="#mdms-configuration" id="mdms-configuration"></a>

Add the file (link below) in the common-masters MDMS -

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">mdms-mgramseva/AppVersion.json at UAT · misdwss/mdms-mgramseva](https://github.com/misdwss/mdms-mgramseva/blob/UAT/data/pb/common-masters/AppVersion.json)

Update the version in the above-mentioned file whenever a new release is deployed to the Play Store or App Store.

{% hint style="info" %}
**Note: The version deployed in the Play Store and App Store should match the version in** [<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">mdms-mgramseva/AppVersion.json at UAT · misdwss/mdms-mgramseva](https://github.com/misdwss/mdms-mgramseva/blob/UAT/data/pb/common-masters/AppVersion.json).
{% endhint %}

```
{  "tenantId": "pb", 
 "moduleName": "common-masters",  
"AppVersion": [    
{      
"latestAppVersion": "1.2.0",      
"packageName": "com.dwss.mgramseva"    
} ]  
}{  "tenantId": "pb", 
 "moduleName": "common-masters",  
"AppVersion": [    
{      
"latestAppVersion": "1.2.0",      
"packageName": "com.dwss.mgramseva"    
} ]  
}
```

### **Version Check Logic** <a href="#version-check-logic" id="version-check-logic"></a>

```
commonProvider.getAppVersionDetails();
```

The MDMS call is made every time a user opens the app.

Once the ViewBuild() displays a pop-up on the landing page widget, it validates if the package version matches the version in MDMS.

```
await commonProvider.getAppVersionDetails();
CommonMethods()
    .checkVersion(context, commonProvider.appVersion!.latestAppVersion);
```

```
CommonMethods()
    .checkVersion(context, commonProvider.appVersion!.latestAppVersion);
```

### Primary Files <a href="#primary-files" id="primary-files"></a>

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/main.dart at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/main.dart)

[<img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2Fgithub.com%2Ffluidicon.png&#x26;width=40&#x26;dpr=4&#x26;quality=100&#x26;sign=b2153b95&#x26;sv=1" alt="" data-size="line">punjab-mgramseva/common\_methods.dart at master · misdwss/punjab-mgramseva](https://github.com/misdwss/punjab-mgramseva/blob/master/frontend/mgramseva/lib/utils/common_methods.dart)
