# User Events

eGov-User-Events service provides a common point to manage all the events generated for the user in the system. Events include updates from multiple applications like PT, PGR, TL etc, events created by the employee addressing the citizen etc. This service provides APIs to create, update and search such events for the user.

## Pre-requisites <a href="#pre-requisites" id="pre-requisites"></a>

Before you proceed with the documentation, make sure the following pre-requisites are met -

* _Java 8_
* The Kafka server is up and running
* egov-persister service is running and has egov-user-events persister config path added to it
* PSQL server is running and the database is created

## Key Functionalities <a href="#key-functionalities" id="key-functionalities"></a>

* Provide a common platform to create, manage and notify events.
* Events can be created either through an API call or by pushing records to the Kafka queue.

## Deployment Details <a href="#deployment-details" id="deployment-details"></a>

1. Add mdms configs required for egov-user-events.
2. Add Role-Action mapping for API’s.
3. Deploy the latest version of egov-user-events
4. Add egov-user-events file in config folder in git and add that path in persister. _(The file path is to be added in environment yaml file in a param called_ persist-yml-path _)_

## Configuration Details <a href="#configuration-details" id="configuration-details"></a>

Add master data in the MDMS service with the module name as **mseva**. Following is some sample master data for the service:&#x20;

**Event Categories**

```
{
  "tenantId": "pb",
  "moduleName": "mseva",
  "EventCategories": [
    {
      "code": "PUBLICHEALTH",
      "eventType":"EVENTSONGROUND",
      "active": true
    },
    {
      "code": "CULTURAL",
      "eventType":"EVENTSONGROUND",
      "active": true
    },
    {
      "code": "WARDCOMMITTEEMEETING",
      "eventType":"EVENTSONGROUND",
      "active": true
    }
  ]
}
```

**Event Types**:

```
{
  "tenantId": "pb",
  "moduleName": "mseva",
  "EventTypes": [
    {
      "code": "BROADCAST",
      "active": true
    },
    {
      "code": "EVENTSONGROUND",
      "active": true
    },
    {
      "code": "SYSTEMGENERATED",
      "active": true
    },
    {
      "code": "OTHERS",
      "active": true
    }
  ]
}
```

Using /localization/messages/v1/\_upsert , add localisation (templates) for notification messages to be sent. Following are the product notification templates:

Copy

```
{
  "messages": [
    {
      "code": "egovuserevents.notification.counterevent.ondelete",
      "message": "<event_name> has been deleted. Please remove from your calendar.",
      "module": "egov-user-events",
      "locale": "en_IN"
    },
    {
      "code": "egovuserevents.notification.counterevent.onupdate",
      "message": "Details of <event_name> have been updated.",
      "module": "egov-user-events",
      "locale": "en_IN"
    }
  ]
}
```

### **Configurable Properties**

Following are the properties in the application.properties file in the egov-user-events service which is configurable.

<table><thead><tr><th width="162">Property</th><th width="167">Value</th><th>Remarks</th></tr></thead><tbody><tr><td>kafka.topics.persister.save.events</td><td>save-user-events</td><td>This is the persister topic onto which user-events pushes records for persistence. This is for creating events.</td></tr><tr><td>kafka.topics.persister.update.events</td><td>update-user-events</td><td>This is the persister topic onto which user-events pushes records for persistence. This is for updating events.</td></tr><tr><td>kafka.topics.lat.details</td><td>user-events-lat</td><td>This is the persister topic onto which user-events pushes records for persistence. This is for storing last-access-time / last-login-time of the user.</td></tr><tr><td>kafka.topics.save.events</td><td>persist-user-events-async</td><td>Topic to which the user-events consumer is subscribed. Producers willing to create events must push records to this topic.</td></tr><tr><td>kafka.topics.update.events</td><td>update-user-events-async</td><td>Topic to which the user-events consumer is subscribed. Producers willing to update events must push records to this topic</td></tr><tr><td>mseva.notif.search.offset</td><td>0</td><td>Default pagination offset.</td></tr><tr><td>mseva.notif.search.limit</td><td>200</td><td>Default pagination limit.</td></tr></tbody></table>

**Entities:**

Events: Model to capture the events information. This object captures all the details of an event which is either being created or updated.

EventDetails: Captures details of the event such as organiser, location, time etc are captured here. This is the child object to the Events object. This has significance only because the type of the event is ‘EVENTSONGROUND’.

Action: This captures the user actions involved in the event. Say the pay now option, reopen option, download certificate option etc.

Recipient: Every event is addressed to a crowd to which a notification of the same is sent. This model captures information about the recipients of the notification of this event or can also be framed as details of the address of the event.

Event Type: Events are divided into multiple types as follows:

1. BROADCAST - These are messages broadcasted addressing a group of people. For instance, “There’s road blockage near the bus stand, please use a different route”
2. EVENTSONGROUND - These are events organised by a group of people addressing another group of people usually it is the ULB organising events for the citizens. It can be any activity like a 10K Marathon, Polio Drive, Property Tax collection drive etc.
3. SYSTEMGENERATED - These events are generated by different systems on the egov platform like PT, TL, PGR etc addressing a group of people. For instance, “Dear Citizen, Your TL has been approved please proceed to Pay here \<PAY\_NOW>”
4. OTHERS - Events that don’t belong to the types mentioned above.

These are configured in MDMS.

Event Category: Events are categorised into the following:

1. PUBLICHEALTH - Events related to public health.
2. CULTURAL - Cultural events
3. WARDCOMMITEEMEETING - Events for recurring meetings of the ward committee.

These event categories are mapped to event types internally. The categories mentioned here are for EVENTSONGROUND type. These are configured in MDMS.

**How does it work?**

This service manages user events on the egov-platform, which means all the events about which the user (essentially citizen) has to be notified are stored and retrieved through this service. Events can be created either by an API call or by pushing records to the Kafka queue.

Every event should contain information about the event type, event category, event name, description, recipient, actions, event details etc. Based on the type of the event, the list of mandatory fields varies. MDMS configurations required for this service to work can be found here: [https://github.com/egovernments/egov-mdms-data/tree/master/data/pb/mseva](https://github.com/egovernments/egov-mdms-data/tree/master/data/pb/mseva)

Once the event is sent for creation, the service validates all the required fields and assigns a recipient list to that event. An event can be addressed to a particular person, group of people, user type and also roles. Events like updates on the TL application are addressed to the owner of the TL only, Events like Polio Drive are addressed to the entire ULB, and Events like mass Bill generation are addressed only to those who are required to pay those bills. Similarly, a recipient list is generated based on the request and stored in the system.

When an event is updated a counter event is generated, Counter events are of 2 types: Counter event on Delete and Counter event on Update. When an event in ACTIVE status is made INACTIVE or CANCELLED, a counter-event on delete is generated. When details of an event are updated irrespective of the status a counter event on update is generated. These counter-events are stored along with the actual event in the system. However, when a counter-event on delete is generated, its corresponding actual event is marked INACTIVE.

One of the important aspects of this service is the search API. Searching for the events stored in the user-events system is different for different roles. When CITIZEN searches, all the events addressed to that citizen are retrieved, the events that contain corresponding counter-events are deduplicated and only the latest ACTIVE events are returned.

We have a use-case where past events have to be marked INACTIVE, this applies to all the BROADCAST and EVENTSONGROUND types of events which are time-capped. If a BROADCAST event is active from 1/Jan to 10/Jan, it’ll be marked inactive post 10/Jan, after which the CITIZEN stops receiving any updates to that event. This changing of the status of the events is achieved by a lazy-update technique instead of a cron job. Due to this, the search API not only returns the events but also updates the status of events before returning them to the user based on whether it has expired.

When an EMPLOYEE searches, all the EVENTSONGROUND posted in his particular ULB are returned by default irrespective of the status. He/She can perform actions on those events, which if active, are notified to the CITIZEN.

An EMPLOYEE can search event based on the date the range, whatever the event created or last modified in that range, will appear in the search response. So, to get the details about an event in a particular date range pass the value in the **fromDate** and **toDate** fields of search criteria.

_**fromDate**_ and _**toDate**_ fields accept epoch values only.

And to get details about the Delete event, pass Status as **CANCELLED** and to get details about the Broadcast event pass eventType as **BROADCAST.**

Review the code and descriptions of every method to understand the use cases and flow of logic in a better way.

## Integration Details <a href="#integration-details" id="integration-details"></a>

### Integration Scope <a href="#integration-scope" id="integration-scope"></a>

eGov-user-events can be integrated with any organisation or system which wants to send the events generated for the user in the system

### Integration Benefits <a href="#integration-benefits" id="integration-benefits"></a>

* Easy manages user events on the system, which means all the events about which the user (essentially citizen) has to be notified are stored and retrieved through this service.

### Integration Steps <a href="#integration-steps" id="integration-steps"></a>

1. An employee can create events in the system using /egov-user-event/v1/events/\_create endpoint
2. Employees can update events in the system using /egov-user-event/v1/events/\_update endpoint
3. Events are searched in the system using /egov-user-event/v1/events/\_search endpoint
4. /egov-user-event/v1/events/notifications/\_count API is used to fetch the count of total, unread, and read notifications.
5. /egov-user-event/v1/events/lat/\_update API is use to update the last-login-time of the user. We store the last login time of the user through this API thereby deciding which notifications have been read.

## Reference Docs <a href="#reference-docs" id="reference-docs"></a>

### **Doc Links**

| API Docs                                                                                                                                                               |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [API Swagger Documentation](https://editor.swagger.io/?url=https://raw.githubusercontent.com/egovernments/DIGIT-OSS/master/municipal-services/docs/user-events.yml#!/) |

### **API List**

| APIs                                                                                                            |
| --------------------------------------------------------------------------------------------------------------- |
| [_/egov-user-event/v1/events/\_create_](https://www.getpostman.com/collections/14812d58dff5565bd3d9)            |
| [_/egov-user-event/v1/events/\_update_](https://www.getpostman.com/collections/14812d58dff5565bd3d9)            |
| [_/egov-user-event/v1/events/\_search_](https://www.getpostman.com/collections/14812d58dff5565bd3d9)            |
| [/egov-user-event/v1/events/notifications/\_count](https://www.getpostman.com/collections/14812d58dff5565bd3d9) |
| [/egov-user-event/v1/events/lat/\_update](https://www.getpostman.com/collections/14812d58dff5565bd3d9)          |

_(Note: All the APIs are in the same Postman collection therefore same link is added in each row)._
