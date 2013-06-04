#REST API 1 Resources

Version 1 of KatooServer REST/API

## Control Methods
Resources to manage app activity with Google XMPP service

* [POST /1/google/:appid](API_1_LOGIN_APP) - Create a new connection to Google XMPP Chat Servers for **appid**
* [DELETE /1/google/:appid](API_1_LOGOUT_APP) - Remove the connection to Google XMPP Chat Servers for **appid**
* [PUT /1/google/:appid](API_1_UPDATE_APP) - Updated data of **appid**

## Message Methods
Resources to manage app messages

* [GET /1/google/messages/:appid](API_1_GET_MESSAGES) - Get current messages of **appid**
* [DELETE /1/google/messages/:appid](API_1_FLUST_MESSAGES) - Get current messages of **appid**