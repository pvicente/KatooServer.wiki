[API](API) ▸ **Update Contact Presence Notifications**

###PUT /1/google/presence/:appid

Update a prensece notification for a contact of appid

###Resource URL
https://katooserver.herokuapp.com/1/google/presence/:appid

|**Parameters**|   |   |
|:-------------|:--|:--|
|**appid**|required|**String**: Application ID|
|**jid**|required|**String**: Bare JID of contact to updated|
|**nextTimeAvailable**|optional|**Boolean**: notify only next time available (Default False if not exist)|

** String values can be cleared with " " blank space.

### State Machine
|**appid**|**Status Connected**|**Actions**|
|:-------------|:--|:--|:--|:--|:--|
| Found | T | OK Response  |
| Found | F | 404 Not Found |
| Not found | - | 404 Not Found |
 
###OK Response
**JSON**
```
{
 "success": True, 
 "reason": "ok", 
}
```

###success
True or False

###reason
ok when **success == True** or string message when **success == False**