Badgr bot web app logs telemetry to [Azure Application Insights](https://azure.microsoft.com/en-us/services/monitor/). You can go to the Application Insights blade of the Azure App Service to view basic telemetry about your services, such as requests, failures, and dependency errors.

Badgr bot integrates with Application Insights to gather bot activity analytics, as described [here](https://blog.botframework.com/2019/03/21/bot-analytics-behind-the-scenes/).

The `Activity` event:

-   Basic activity info: `ActivityId`, `ActivityType`, `Event Name`
-   Basic user info: `UserObjectId`

The  `customEvents`  event:

-   Basic activity info:  `Event Name`    
-   Basic user info:  `UserObjectId`

*Application Insights queries:*
- This query gives number of times user opened create badge page for given period of time.
  - Datetime format example - 2020-02-16T13:39:00.000Z

```
customEvents
| extend User = tostring(customDimensions.User)
| project User, name, timestamp
| where User == "<<User AD object ID>>" and name == "Create badge" and (timestamp >= datetime(<<Start date time>>) and timestamp <= datetime(<<End date time>>))
```

- This query gives number of times user awarded a badge for given period of time.
  - Datetime format example - 2020-02-16T13:39:00.000Z

```
customEvents
| extend User = tostring(customDimensions.User)
| project User, name, timestamp
| where User == "<<User AD object ID>>" and name == "Award badge" and (timestamp >= datetime(<<Start date time>>) and timestamp <= datetime(<<End date time>>))
```

- This query gives number of users for given period of time.
  - Datetime format example - 2020-02-16T13:39:00.000Z

```
customEvents
| extend User = tostring(customDimensions.User)
| where (timestamp >= datetime(<<Start date time>>) and timestamp <= datetime(<<End date time>>))
| summarize dcount(User)
```