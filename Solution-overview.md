The application has messaging extension capability to invoke task module.

The application has following main components –

## Open Badges app

- The app service implements the Bot experience by providing end points for user communication. The app service hosts the react app to render as HTML based task module for bot.

- Generic OAuth 2 service provider from Azure bot service for user authentication using Badgr service

- App endpoint is registered as messaging end point in bot registration portal and provides an endpoint /api/messages to process bot requests/response.

- App service hosts React application for task module and provides custom APIs in back end to call API.

- The HTML based task modules are authorized by using a custom JWT created by app using user id, service URL and unique signing keys.

- **Badgr:** Application leverages Badgr REST APIs to show and award badges. All API calls are done from app service backend using access token.

![Solution Overview](/wiki/images/<TODO>)

## Badgr APIs

Open badges leverages below Badgr APIs for authorization and various scenarios. 

|**Use cases**|**EndPoint**|
|-|-|
| Get user profile | https://api.badgr.io/v2/users/self|
|Base Url|https://api.badgr.io|
|Get issuer| https://api.badgr.io/v2/issuers/issuerentityId|
|Get earner badges|https://api.badgr.io/v1/earner/badges|
|Award badge to users|https://api.badgr.io/v1/issuer/issuers/{issuerentityId}/badges/{BadgeClassId}/batchAssertions|
|Get issuer group detail|https://api.badgr.io/v2/issuers/issuerentityId|
|Add user in issuer group|https://api.badgr.io/v1/issuer/issuers/{issuerentityId}/staff|
|Get user access token|https://api.badgr.io/v2/auth/tokens|
|Revoke user access token|https://api.badgr.io/v2/auth/tokens/entityid|
