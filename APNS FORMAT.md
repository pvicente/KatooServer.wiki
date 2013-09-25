##Apple Push Notifications

One task of KatooServer is to send notification to mobile devices when they are in background.

## Apple Push Notification Format
A push notification is a JSON document in apple binary format

[Here](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/RemoteNotificationsPG/Chapters/ApplePushService.html) there is a reference to apple developer docs.

All push notifications have a common fields like: token, message, badgenumber, sound.

But Notifications can have extra parameters and they can be used by applications to notify about some application events.

###Chat Message Format
|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|
|**token**|optional|**String**: OAUTH2 token to login with Google XMPP service|
|**refreshtoken**|optional|**String**: OAUTH2 refresh token to generate new tokens|
|**resource**|optional|**String**: xmpp resource of app
|**pushtoken**|optional|**String**: Push Notification Token. Client identifier to be used with the APNS to send notifications. Empty String if client doesn't have enabled push notifications |
|**badgenumber**|optional|**Integer**: Badge number of app
|**pushsound**|optional|**String**: Push Notification Sound. Sound name (including extension) configured by the user for notifications|
|**favoritesound**|optional|**String**: Push Notification Favorite Sound. Sound name (including extension) configured to favorite user notifications|
|**lang**|optional|**String**: User language for custom push notification|

