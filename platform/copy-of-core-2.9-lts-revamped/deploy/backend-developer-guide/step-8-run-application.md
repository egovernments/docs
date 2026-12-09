# Step 8: Run Application

It is time to test our completed application! Follow the steps on this page to test and run the application.

### Steps

To run and test our sample application, follow the below steps -

1 . Run the PGR service that we just created.

```java
mvn clean install
mvn spring-boot:run
```

If the application starts running, that's great; there are no compilation or runtime errors!

1. Hit access token

```bash
curl --location 'http://localhost:8080/keycloak/realms/SHILLONG/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'grant_type=password' \
--data-urlencode 'client_id=auth-server' \
--data-urlencode 'client_secret=<client-secret>' \
--data-urlencode 'username=<username>' \
--data-urlencode 'password=<password>'
```

a. Hit the \_create API request to create a service request.

```bash
curl --location 'http://localhost:8083/citizen-service/create' \
--header 'Content-Type: application/json' \
--header 'x-tenant-id: SHILLONG' \
--header 'x-client-id: kuiyt' \
--data-raw '{
  "service": {
    "serviceCode": "PGR001",
    "description": "Garbage not collected",
    "accountId": "CITIZEN-123",
    "fileStoreId": "3b28b8ed-9b8c-4227-9166-810c545ff0bf",
    "boundaryCode": "TESTgg010",
    "applicationStatus": "ACTIVE",
    "email": "srujana.dadi@egovernments.org",
    "mobile": "9876543210"
  },
  "workflow": {
    "action": "APPLY"
  }
  }'
```

b. Hit the \_search API request to search for the created service request.

```bash
curl --location 'http://localhost:8083/citizen-service/search?serviceRequestId=pgr-20260127-0003-WR' \
--header 'x-tenant-id: SHILLONG' \
--header 'X-client-id: iuyuy' \
--header 'Authorization: Bearer <access-token>'
```

c. Hit \_update API request to update your service request or transition it further in the workflow by changing the actions.

```bash
curl --location 'http://localhost:8083/citizen-service/update' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <access-token>' \
--header 'x-tenant-id: SHILLONG' \
--header 'x-client-id: kuiyt' \
--data-raw '{
  "service": {
    "serviceCode": "PGR001",
    "serviceRequestId": "pgr-20260127-0003-WR",
    "description": "Garbage not collected",
    "accountId": "CITIZEN-123",
    "fileStoreId": "3b28b8ed-9b8c-4227-9166-810c545ff0bf",
    "boundaryCode": "TESTgg010",
    "email": "srujana.dadi@egovernments.org",
    "mobile": "9876543210"
  },
  "workflow": {
    "action": "ASSIGN"
  }
  }'
```

If these tests pass, fantastic, you have successfully built the CMS module on DIGIT 3.0!
