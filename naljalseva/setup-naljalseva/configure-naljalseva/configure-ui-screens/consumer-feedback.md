# Consumer Feedback

Users can provide their feedback by giving a rating. It's an Open URL. It does not require any Authentication user.

**Link** → {baseURL}mgramseva/feedBack?paymentId={}\&connectionno={}\&tenantId={}

![](https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FOrOI6QaZCY2UEk0mrrL7%252Fimage.png%3Falt%3Dmedia%26token%3D73bab942-d7aa-431a-9c61-878723c0f420\&width=300\&dpr=4\&quality=100\&sign=5f8384cc\&sv=1)

Users can switch to multiple languages.

After submitting the feedback, users are navigated to the feedback submitted successfully acknowledgement screen.

### **API Details** <a href="#api-details" id="api-details"></a>

<table><thead><tr><th width="135">API</th><th width="409">Params</th><th>Description</th></tr></thead><tbody><tr><td><code>ws-services/wc/_submitfeedback</code></td><td><p><code>connectionno</code>,<code>paymentId</code>,</p><p><code>tenantId</code></p><p><code>additionaldetails":{"CheckList":[{"code":"HAPPY_WATER_SUPPLY","type":"SINGLE_SELECT","value":"3"},{"code":"WATER_QUALITY_GOOD","type":"SINGLE_SELECT","value":"5"},{"code":"WATER_SUPPLY_REGULAR","type":"SINGLE_SELECT","value":"5"}]}</code></p></td><td>API to submit user feedback</td></tr></tbody></table>
