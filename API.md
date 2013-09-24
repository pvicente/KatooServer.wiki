#REST API 1 Resources

Version 1 of KatooServer REST/API

## Control Methods
Resources to manage app activity with Google XMPP service

* [GET /1/google/:appid](API_1_STATUS_APP) - Return resource connected status
* [POST /1/google/:appid](API_1_LOGIN_APP) - Create a new connection to Google XMPP Chat Servers for **appid**
* [DELETE /1/google/:appid](API_1_LOGOUT_APP) - Remove the connection to Google XMPP Chat Servers for **appid**
* [PUT /1/google/:appid](API_1_UPDATE_APP) - Updated data of **appid**

## Messages Methods
Resources to manage app messages

* [GET /1/google/messages/:appid](API_1_GET_MESSAGES) - Get current messages of **appid**
* [DELETE /1/google/messages/:appid](API_1_FLUSH_MESSAGES) - Flush messages of **appid**

## Contacts Methods
Resources to manage app contacts

* [PUT /1/google/contacts/:appid](API_1_UPDATE_CONTACTS) - Update contact of **appid**

## Presence Methods
Resources to manage contacts presence notifications

* [PUT /1/google/presence/:appid](API_1_UPDATE_PRESENCE) - Update contact presence notification of **appid**

