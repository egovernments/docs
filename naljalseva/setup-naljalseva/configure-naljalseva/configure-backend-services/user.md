# User

User service is responsible for user data management and providing functionality to log in and log out of the DIGIT system.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the configuration, make sure the following pre-requisites are met -

* _Java 8_
* Kafka server is up and running
* Encryption and MDMS services are running
* PSQL server is running and the database
* Redis is running

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* Store, update and search user data
* Provide authentication
* Provide login and logout functionality to the NalJalSeva platform
* Store user data PIIs in encrypted form

## Interaction Diagram <a href="#interaction-diagram" id="interaction-diagram"></a>

<figure><img src="https://mgramseva.digit.org/~gitbook/image?url=https%3A%2F%2F3004460086-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252FQx3WcyfCEvIVnLyuvkbo%252Fuploads%252FmjN9WPX25o1X16cozeXt%252Fimage.png%3Falt%3Dmedia%26token%3D6eb464fe-ec57-4c63-bd4f-a2f7185b3792&#x26;width=768&#x26;dpr=4&#x26;quality=100&#x26;sign=b085dca6&#x26;sv=1" alt=""><figcaption></figcaption></figure>

<div align="left"><figure><img src="../../../.gitbook/assets/image (12).png" alt=""><figcaption></figcaption></figure></div>

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

1. Setup latest version of egov-enc-service and egov-mdms- service
2. Deploy the latest version of the egov-user service
3. Add Role-Action mapping for APIs

## Configuration Details <a href="#configuration-details" id="configuration-details"></a>

The following properties in the application.properties file in user service are configurable.

<table><thead><tr><th>Property</th><th width="100">Value</th><th>Description</th></tr></thead><tbody><tr><td><code>egov.user.search.default.size</code></td><td>10</td><td>default search record number limit</td></tr><tr><td><code>citizen.login.password.otp.enabled</code></td><td>true</td><td>whether citizen login otp based</td></tr><tr><td><code>employee.login.password.otp.enabled</code></td><td>false</td><td>whether employee login otp based</td></tr><tr><td><code>citizen.login.password.otp.fixed.value</code></td><td>123456</td><td>fixed otp for citizen</td></tr><tr><td><code>citizen.login.password.otp.fixed.enabled</code></td><td>false</td><td>allow fixed otp for citizen</td></tr><tr><td><code>otp.validation.register.mandatory</code></td><td>true</td><td>whether otp compulsory for registration</td></tr><tr><td><code>access.token.validity.in.minutes</code></td><td>10080</td><td>validity time of access token</td></tr><tr><td><code>refresh.token.validity.in.minutes</code></td><td>20160</td><td>validity time of refresh token</td></tr><tr><td><code>default.password.expiry.in.days</code></td><td>90</td><td>expiry date of a password</td></tr><tr><td><code>account.unlock.cool.down.period.minutes</code></td><td>60</td><td>unlock time</td></tr><tr><td><code>max.invalid.login.attempts.period.minutes</code></td><td>30</td><td>window size for counting attempts for lock</td></tr><tr><td><code>max.invalid.login.attempts</code></td><td>5</td><td>max failed login attempts before account is locked</td></tr><tr><td><code>egov.state.level.tenant.id</code></td><td>pb</td><td></td></tr></tbody></table>

## Integration Details <a href="#integration" id="integration"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

User data management and functionality to log in and log out into the DIGIT system using OTP and password.

### Integration Benefits <a href="#integration-benefits" id="integration-benefits"></a>

Providing the following functionality to citizen and employee-type users

* Employee:
  * User registration
  * Search user
  * Update user details
  * Forgot password
  * Change password
  * User role mapping (Single ULB to multiple roles)
  * Enable employees to login into the DIGIT system based on the password.
* Citizen:
  * Create user
  * Update user
  * Search user
  * User registration using OTP
  * OTP based login

### Integration Steps <a href="#steps-to-integration" id="steps-to-integration"></a>

* To integrate, the host of egov-user should be overwritten in the helm chart.
* Use `/citizen/_create` endpoint for creating users into the system. This endpoint requires the user to validate his mobile Number using OTP. The first OTP will be sent to his mobile number and then that OTP will be sent as `otpReference` in the request body
* Use `/v1/_search` and `/_search` endpoints to search users in the system depending on various search parameters
* Use `/profile/_update` for updating the user profile. The user will be validated (either by OTP-based validation or password validation) when this API is called
* `/users/_createnovalidate` and `/users/_updatenovalidate` are endpoints to create user data into the system without any validations (no OTP or password required). They should be strictly used only for creating/updating users internally and should not be exposed outside
* **Forgot password:** In case the user forgets the password it can be reset by first calling `/user-otp/v1/_send` which will generate and send OTP on the employee’s mobile number, the password can then be updated using this OTP by calling the API `/password/nologin/_update` in which a new password along with the OTP has to be sent.
* Use `/password/_update` to update the existing password by logging in. In the request body, both old and new password has to be sent. Details of the API can be found in the attached Swagger documentation
* Use `/user/oauth/token` for generating tokens, `/_logout`for logout and `/_details` for getting user information from his token
* **Multi-Tenant User**: The multi-tenant user functionality allows a user to perform actions across multiple ULBs. For example, an employee belonging to Amritsar can perform the role of Trade License Approver for Jalandhar by assigning a tenant-level role of tenantId pb.jalandhar to him. Following is an example of such a user:

```
 {
        "id": 24226,
        "uuid": "11t0e02b-0145-4de2-bc42-c97b96264807",
        "userName": "xyz",
        "name": "abc",
        "mobileNumber": "9999999999",
        "emailId": "abc@gmail.com",
        "locale": null,
        "type": "EMPLOYEE",
        "roles": [
            {
                "name": "GP Admin",
                "code": "GP_ADMIN",
                "tenantId": "pb.massewal"
            },
            {
                "name": "Collector",
                "code": "COLLECTION_OPERATOR",
                "tenantId": "pb.lodhipur"
            }
        ],
        "active": true,
        "tenantId": "pb"
    }
```

If an employee has a role with a state-level `tenantId` he can perform actions corresponding to that role across all tenants

* **Refresh Token:** Whenever the `/user/oauth/token` is called to generate the `access_token` , along with the `access_token` one more token is generated called `refresh_token` . The refresh token is used to generate new `access_token` whenever the existing one expires. Till the time the refresh token is valid the user won’t have to log in even if his `access_token` get’s expired, as it will be generated using `refresh_token`. The validity time of the refresh token is configurable and can be configured using the property: `refresh.token.validity.in.minutes`

## Reference Docs <a href="#reference-docs" id="reference-docs"></a>

<table><thead><tr><th width="218">Docs</th><th>APIs</th></tr></thead><tbody><tr><td><a href="https://core.digit.org/platform/core-services/encryption-service">Encryption Service</a></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/citizen/_create</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/users/_createnovalidate</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/_search</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/v1/_search</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/_details</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/users/_updatenovalidate</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/profile/_update</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/password/_update</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/password/nologin/_update</code></a></td></tr><tr><td></td><td><a href="https://www.getpostman.com/collections/15443fcb25c8aacd8897"><code>/_logout</code></a></td></tr><tr><td></td><td><a href="https://www.postman.com/collections/15443fcb25c8aacd8897"><code>/user/oauth/token</code></a></td></tr></tbody></table>

_(Note: All the APIs are in the same Postman collection therefore the same link is added in each row)_
